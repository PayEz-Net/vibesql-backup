# vsql-backup — v1 Build Spec

**Status:** draft for review · **Scope:** what gets built first, and why
**Companion to:** `README.md` (product vision — unchanged by this document)

The README describes the finished product. This spec narrows it to a first
build that produces a compliant, restorable, evidence-generating backup of one
real thing: **the VibeSQL Vault's data on production AKS**. Everything here is
grounded in what is actually deployed and what the schema actually looks like,
not in the README's assumptions.

---

## 1. What changed after looking at production

Three findings reshape the design. Each is load-bearing.

### 1.1 The vault has no database of its own

`vibesql-vault-api` (AKS `internal-services`, image `vibesql-vault-api:vibe-1.0`)
is an ASP.NET service with **no connection string**. Its two hostAliases say
where its data lives:

| Alias | Target |
|---|---|
| `encryption.payez.net` | encryption-api |
| `vibesql.payez.net` | vsql-server (ClusterIP) |

The vault's data is **rows inside vibesql-server**, and its keys come from
`payez-kv` via workload identity. There is nothing local to `pg_dump`.

> The Rust `vibesql-vault` repo in `E:\Repos\vsql` is **not** what is deployed.
> Do not design against it without confirming which implementation is canonical.

### 1.2 The store is two tables, and one is partitioned by tenant

From `vibesql-server/scripts/base-schema.sql`:

```
vibe.collection_schemas   -- schema registry, SERIAL pk, UNIQUE(client_id, collection, version)
vibe.documents            -- JSONB store, PARTITIONED BY LIST (client_id)
                          -- PRIMARY KEY (document_id, client_id)
                          -- shared sequence vibe.documents_document_id_seq
                          -- FK documents.collection_schema_id -> collection_schemas
vibe.documents_default    -- DEFAULT partition: catches any client without an explicit one
```

**Partitioning by `client_id` means PostgreSQL already draws the tenant
boundary for us.** A tenant-scoped backup is a natural unit, not something we
have to invent. That is the single most useful fact in this document.

### 1.3 Three constraints that will silently corrupt a naive restore

- **Shared sequence.** `documents_document_id_seq` spans all partitions. A
  restore that ignores sequence state either collides with live IDs or leaves
  the sequence behind the restored rows, so the next insert fails. Sequence
  position is part of the backup, not an afterthought.
- **Foreign key with an ordering requirement.** `documents.collection_schema_id`
  references `collection_schemas`. A tenant backup **must** carry the
  `collection_schemas` rows its documents reference, and restore must load
  schemas first. A documents-only backup restores to a constraint violation.
- **Partitions are not tenant boundaries.** Measured on 93 (`payez_vibe`),
  `vibe.documents` has three partitions and **every one that holds data holds
  multiple tenants**:

  | Partition | Bound | Rows | Distinct clients |
  |---|---|---:|---:|
  | `documents_dedicated_c999` | `FOR VALUES IN (999)` | 0 | — |
  | `documents_shared_0001` | `FOR VALUES IN (1..9)` | 4070 | 3 (2, 8, 9) |
  | `documents_default` | `DEFAULT` | 498 | 46 |

  Client 9 — the golden tenant and 3903 of those rows — lives in a partition it
  shares with clients 1–9. The only single-tenant partition is empty.

  **Therefore extraction is `WHERE client_id = N`, never partition-scoped.**
  Dumping a partition to back up one tenant would capture other tenants' data:
  a confidentiality incident wearing a backup's clothes. This is not a
  hypothetical edge case — it is the normal state of the system today.

  The extractor must additionally **assert that its output contains exactly one
  distinct `client_id`** before the blob is sealed. That check is nearly free
  and it is the difference between a bug and a breach.

---

## 2. Architecture: separate the extractor from the pipeline

The README describes one pipeline: `dump → compress → encrypt → upload →
manifest → audit`. That stays. What changes is that **the source is pluggable**,
because v1 and v2 read from fundamentally different shapes.

```
  ┌──────────────────┐
  │  Extractor       │   pluggable — knows the source
  ├──────────────────┤
  │ A. vibesql       │   tenant-scoped: collection_schemas + documents
  │    (v1)          │   for one client_id, plus sequence state
  ├──────────────────┤
  │ B. conventional  │   whole database: pg_dump --format=custom
  │    (v2)          │
  └────────┬─────────┘
           │  byte stream
           ▼
  ┌────────────────────────────────────────────────────────┐
  │  Pipeline  (identical for every extractor)             │
  │  compress → encrypt (envelope) → hash → upload →       │
  │  manifest → audit event                                │
  └────────────────────────────────────────────────────────┘
```

Everything compliance cares about — encryption, key handling, integrity,
evidence, retention, restore governance — lives in the pipeline and is written
**once**. Adding a source later is an extractor, not a new product.

This is the main structural decision in the spec and everything else follows
from it.

---

## 3. v1 scope — the vault

**Backup unit:** one VibeSQL tenant = `(client_id)` across the **canonical
product schema**, plus sequence state.

The product schema is defined by `VibeSQL.Core`'s entity configurations — eight
tables. Everything else in the `vibe` schema on any given deployment
(`page_permissions`, `license_keys`, `access_control_config`, …) is a
deployment-specific modification and is **out of scope for a VibeSQL backup**.
Verified against 93 for tenant scoping:

| Table | Scope | Role in a restore |
|---|---|---|
| `documents` | tenant | The data |
| `collection_schemas` | tenant | Schema registry; FK parent of `documents` — restore first |
| `encrypted_value_ownership` | tenant | Ownership of encrypted values. **Without it, restored ciphertext may be unclaimable** |
| `virtual_indexes` | tenant | Virtual FK / reference constraints. Omit and restored data loses declared integrity |
| `tier_configurations` | tenant | Per-tenant tier state |
| `audit_logs` | tenant | See note below — carry, but restore deliberately |
| `feature_usage_logs` | tenant | Usage history |
| `tier_features` | **join-scoped** | Child of `tier_configurations` — tenant data reached by join, not global. See below |

**`tier_features` has no `client_id`, but it is not global.** It carries
`tier_configuration_id`, a child of the tenant-scoped `tier_configurations`.
So its rows belong to a tenant *transitively*:

```sql
WHERE tier_configuration_id IN
      (SELECT tier_configuration_id FROM vibe.tier_configurations
       WHERE client_id = :client_id)
```

A `client_id`-only extractor **misses this table entirely** and restores a
tenant whose tiers exist but have no features. Scope by join, not by column.

### Row-Level Security is part of the schema

Seven of the eight tables have RLS **enabled and FORCED**, each with one
`tenant_isolation` policy:

```sql
(client_id = current_setting('app.client_id')::integer) OR (client_id = 0)
```

`tier_features` is the exception — RLS off, no policy — consistent with having
no `client_id`, but note it is reachable by join from tenant data.

Two consequences for this build:

1. **The `OR client_id = 0` clause defeats a naive single-tenant assertion.**
   An extractor that connects with `app.client_id` set and selects without an
   explicit predicate receives the tenant's rows **plus every `client_id = 0`
   row**. The §1.3 assertion ("exactly one distinct client_id") would then fail
   on a correct-looking backup, or worse, pass silently having captured shared
   rows. The extractor must filter explicitly with `WHERE client_id = :n` and
   treat RLS as defence-in-depth, not as the scoping mechanism.

2. **Whether `client_id = 0` rows belong in a tenant backup is a decision, not
   a default** — they are shared/global rows visible to every tenant. Excluding
   them is right for a tenant snapshot; including them may be right for a
   restore that must stand alone. Record the choice in the manifest.

**`audit_logs` needs a deliberate decision, not a default.** Audit records are
themselves compliance evidence with their own retention and immutability
expectations. Including them makes the backup a complete tenant snapshot;
restoring them risks re-writing history, and merging them into a server that has
its own audit trail is worse. Recommended: **back up, restore only on explicit
opt-in.** Flag it in the manifest either way so an auditor can see what the
artifact contains.

**Consistency.** Both tables must be read in a **single repeatable-read
transaction** so the FK relationship holds and no document references a schema
row the backup missed. A backup that reads the two tables independently can
produce an unrestorable artifact under concurrent writes, and will do so rarely
enough that testing may not catch it.

**Access path.** Two candidates, and this is **open item O-2**:

| | Direct PostgreSQL | Through vibesql-server API |
|---|---|---|
| Consistency | Native transaction | Must be built; may not be expressible |
| Fidelity | Exact types, JSONB verbatim | JSON round-trip risk |
| Scope discipline | Must self-enforce `client_id` filter | Enforced by the service |
| Credentials | Needs DB creds outside the service boundary | HMAC, already exists |
| Restore | Native `COPY` | Logical reload |

Direct PostgreSQL is the stronger engineering answer and the one that makes
restore trustworthy. Through-the-API is the smaller blast radius. Decide before
building — it changes the extractor entirely.

**Output format.** A self-describing logical archive, not a bare `pg_dump`:
schema rows, document rows, sequence state, and the tenant identity, so a
restore can be verified without a live catalogue to compare against.

---

## 4. v2 scope — conventional databases

Extractor B: `pg_dump --format=custom --compress=0` streamed into the same
pipeline. No new compliance surface — same encryption, same manifest, same
evidence. This is the README's original design and it is genuinely
straightforward **once the pipeline exists**, which is the argument for building
the pipeline against the harder case first.

---

## 5. Restore, and the part that is usually missing

The README specifies governed restore well. One addition, and it matters more
than anything else in this document:

> **A backup that has never been restored is a hypothesis, not a backup.**

**`restore-test` — a first-class command.** Restore into a scratch database,
assert, tear down, emit evidence. Automated, scheduled, unattended.

Assertions, at minimum:
- Row counts per collection match the manifest
- Sequence position is ≥ the maximum restored `document_id`
- Every `documents.collection_schema_id` resolves — the FK holds
- A content digest over restored rows matches the digest recorded at backup time

The artifact it emits — what was restored, when, what was asserted, pass or
fail — is the evidence. Hash verification alone proves the bytes survived; it
proves nothing about whether the data is loadable or complete.

**Restore isolation.** Restoring one tenant into a live multi-tenant database
is dangerous by default: wrong `client_id`, ID collisions, partition routing.
v1 restores **only to a separate target database**. Restore-in-place into the
live server is deliberately out of scope until the isolated path is proven.

---

## 6. Evidence

Manifest as specified in the README, plus the fields the tenant-scoped shape
requires:

```
tenant:        client_id, collection list
counts:        rows per collection, total documents
sequence:      documents_document_id_seq position at snapshot
consistency:   transaction isolation level used, snapshot timestamp
digest:        content digest over extracted rows (independent of blob hash)
```

The **content digest is distinct from the blob SHA-256** and both belong in the
manifest. The blob hash proves the ciphertext is unmodified. The content digest
proves the *restored data* matches what was captured — it is the only one that
survives a restore and can be re-checked afterwards.

---

## 7. Explicitly out of v1

Not "later maybe" — **deliberately excluded**, so the first build lands:

- CryptAply directives (restore authorization, KEK rotation, revocation). The
  `cryptaplyapi` service is deployed and 126d up, so integration is *possible* —
  but v1 must work standalone. Reporting to CryptAply, yes; depending on it, no.
- PITR / WAL archiving.
- Multiple destinations. Pick one, build one.
- `rotate-key`, `key-map`, `purge-expired` — key *lifecycle*. v1 wraps DEKs with
  a KEK and records the version. Rotation and crypto-shred are the next
  increment, and neither is needed to take or restore a backup.
- Restore-in-place to a live database.

---

## 8. Open items — decisions needed before build

| # | Question | Why it blocks |
|---|---|---|
| ~~O-1~~ | ~~Dedicated partition or default?~~ **ANSWERED** — neither matters. Measured on 93: every populated partition is multi-tenant (§1.3). Extraction is `WHERE client_id = N` with a single-tenant assertion before sealing. | Closed. |
| ~~O-6~~ | ~~Which of the ~20 `vibe` tables are the vault's data?~~ **ANSWERED** — the canonical schema is the 8 tables configured in `VibeSQL.Core`; everything else is a deployment modification and out of scope. 7 are tenant-scoped, `tier_features` is global (§3). | Closed. |
| **O-7** | Does the vault store anything outside `payez_vibe`? The `vsql_vault` database on 93 has 74 tables of its own. | If the vault's state spans two databases, a `payez_vibe`-only backup is incomplete — the same failure mode O-6 was raised to prevent, one level up. |
| **O-2** | Direct PostgreSQL or through vibesql-server's API? | Changes the extractor, the consistency guarantee, and the credential model. |
| **O-3** | Which vault implementation is canonical — deployed .NET, or the Rust repo? | Determines whose data model wins if they diverge. |
| **O-4** | Which KMS and destination for v1? Vault already uses `payez-kv` via workload identity. | Reusing that path is likely cheapest; needs a *separate key with `purpose: backup`* per the README's own key-separation rule. |
| **O-5** | Implementation language. Family precedent is Rust (vault, audit, sync); the deployed vault is .NET. | Team maintainability vs. family consistency. |

---

## 9. Recommended build order

1. **Pipeline first, against a throwaway source.** Compress → envelope-encrypt →
   hash → upload → manifest. Prove the crypto and evidence path in isolation.
2. **Extractor A** (vibesql tenant-scoped), targeting the vault.
3. **`restore-test`**, immediately after A — before any second extractor. This
   is what converts "we take backups" into "we have backups."
4. **Extractor B** (conventional `pg_dump`). Cheap once 1–3 exist.
5. Key lifecycle: rotation, crypto-shred, purge with proof.
6. CryptAply integration.

The ordering is deliberate: the compliance surface is built once, at the start,
against the harder data shape — and proven restorable before scope grows.
