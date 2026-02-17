# VibeSQL Backup

**Encrypted database backups that never leave the CDE in plaintext. Your storage destination never sees your data.**

vsql-backup encrypts PostgreSQL dumps **inside the CDE** before they leave. The encrypted blob lands on S3, Azure Blob, or a local disk, and the destination receives opaque bytes — no keys, no plaintext, potentially no PCI scope.

Every backup is a governed, audited, evidence-generating event. Every restore is treated as a mass-data-access event requiring authorization.

---

## The Scope Reduction Architecture

```
Inside CDE                               Outside CDE
┌────────────────────────────────────┐   ┌──────────────────────────────┐
│                                    │   │                              │
│  VibeSQL Micro (:5432)             │   │  Protected Storage           │
│       │                            │   │  (S3, Azure Blob, disk)      │
│       ▼                            │   │                              │
│  vsql-backup                       │   │  Receives opaque blob.       │
│       │                            │   │  No keys. No plaintext.      │
│       ├─ pg_dump (pipe, no disk)   │   │  Cannot decrypt.             │
│       ├─ zstd compress (pipe)      │──►│  Cannot read contents.       │
│       ├─ AES-256-GCM encrypt       │   │  Potentially out of          │
│       ├─ SHA-256 manifest          │   │  PCI scope entirely.         │
│       └─ report to CryptAply       │   │                              │
│                                    │   └──────────────────────────────┘
└────────────────────────────────────┘
                                         ┌──────────────────────────────┐
                                         │  CryptAply                   │
                                         │  (key governance,            │
                                         │   chain of custody,          │
                                         │   compliance evidence)       │
                                         └──────────────────────────────┘
```

Per the [PCI SSC FAQ on encrypted cardholder data](https://blog.pcisecuritystandards.org/faq-how-does-encrypted-cardholder-data-impact-pci-dss-scope), an entity that receives only encrypted data, holds no keys, and performs no crypto operations may fall out of PCI scope. vsql-backup is built to pass that test.

---

## Why No Existing Tool Does This

Every PostgreSQL backup tool today has the same architecture problem: encryption is bolted on, keys live in config files, and no one tracks what happens after the dump.

| Tool | Encrypts in CDE | External KMS | Audit Trail | Compliance Evidence | Governed Restore |
|------|:-:|:-:|:-:|:-:|:-:|
| pg_dump | — | — | — | — | — |
| pgBackRest | — | — (passphrase in config) | — | — | — |
| WAL-G | — | Partial (Yandex KMS only) | — | — | — |
| Barman | — | — (GPG keyring or SSE) | — | — | — |
| AWS RDS snapshots | — (storage-side) | — (keys co-located) | CloudTrail | — | — |
| Azure DB backups | — (storage-side) | — (keys co-located) | Activity log | — | — |
| **vsql-backup** | **Yes** | **Yes** | **Yes** | **Yes** | **Yes** |

Not one existing tool encrypts inside the CDE, uses externally-managed KMS keys with proper separation, generates a cryptographic chain of custody, produces PCI DSS Req 3 compliance evidence automatically, and governs restore as a mass-data-access event.

vsql-backup does all five.

---

## The Two Modes

**Quick mode — dev/test only.**

```
WARNING: UNENCRYPTED BACKUP — NOT FOR PRODUCTION
```

No encryption, no audit, no compliance. A fast dump for developers. Not the product.

**Governed mode — production.**

Full pipeline: dump → compress → encrypt → upload → manifest → audit event → CryptAply report. This is the product.

---

## Quick Start

### 1. Configure

```toml
# vsql-backup.toml

[database]
url_env = "VSQL_BACKUP_DB_URL"

[backup]
mode = "governed"
compression = "zstd"
schedule = "0 2 * * *"           # daily at 2am (daemon mode)

[encryption]
algorithm = "AES-256-GCM"
key_provider = "azure-keyvault"

[encryption.azure_keyvault]
vault_uri_env = "AZURE_KV_VAULT_URI"
key_name = "vsql-backup-kek"

[destination]
type = "s3"

[destination.s3]
bucket = "payez-backups"
prefix = "vault/"
region = "us-east-1"

[retention]
default_days = 2555              # 7 years (PCI recommendation)

[cryptaply]
enabled = true
url_env = "CRYPTAPLY_URL"
agent_id_env = "CRYPTAPLY_AGENT_ID"
agent_token_env = "CRYPTAPLY_AGENT_TOKEN"
```

All secrets are environment variables. Never in the config file.

### 2. Run a Governed Backup

```bash
vsql-backup backup --config vsql-backup.toml
```

### 3. Run in Daemon Mode

```bash
vsql-backup daemon --config vsql-backup.toml
```

Runs on the configured cron schedule. Logs every operation. Reports to CryptAply. Purges expired backups with proof.

### 4. Quick Mode (Dev Only)

```bash
# Plaintext. Loud warning. Not for production.
vsql-backup quick --db postgres://localhost:5432/mydb --out /tmp/backup.sql.gz
```

---

## CLI Reference

### Backup

```bash
# Quick mode — dev/test only, unencrypted, loud warning
vsql-backup quick --db postgres://localhost/mydb --out /tmp/backup.sql.gz

# Governed backup — full pipeline
vsql-backup backup --config vsql-backup.toml

# Governed backup with overrides
vsql-backup backup --config vsql-backup.toml \
  --db postgres://localhost/mydb \
  --dest s3://my-bucket/backups/ \
  --retention-days 365
```

### Restore

```bash
# Restore a specific backup (restore is a governed event)
vsql-backup restore --config vsql-backup.toml \
  --backup-id bk-20260217-143022-a1b2c3 \
  --target postgres://localhost/restore_db \
  --reason "disaster-recovery" \
  --authorized-by "security-lead"

# Verify integrity without restoring
vsql-backup verify --config vsql-backup.toml \
  --backup-id bk-20260217-143022-a1b2c3
```

### Management

```bash
# List backups
vsql-backup list --config vsql-backup.toml
vsql-backup list --config vsql-backup.toml --database vibesql-vault --after 2026-01-01

# Inspect a backup
vsql-backup info --config vsql-backup.toml --backup-id bk-20260217-143022-a1b2c3

# Delete expired backups and write deletion proof
vsql-backup purge-expired --config vsql-backup.toml

# Show which KEK version encrypted which backups
vsql-backup key-map --config vsql-backup.toml

# Force KEK rotation
vsql-backup rotate-key --config vsql-backup.toml

# Run as a daemon on the configured cron schedule
vsql-backup daemon --config vsql-backup.toml
```

---

## Backup Pipeline

```
1. DUMP
   pg_dump --format=custom --compress=0
   Outputs raw PostgreSQL dump to a pipe
   Plaintext exists only in memory, never on disk

2. COMPRESS
   zstd (or gzip) compresses the stream
   Still in memory, still in the pipe

3. ENCRYPT
   Envelope encryption:
   a. Generate random 256-bit DEK (per-backup, from OS CSPRNG)
   b. Encrypt compressed stream with DEK using AES-256-GCM
   c. Wrap DEK with KEK from KMS (Azure KV, AWS KMS, etc.)
   d. Package: wrapped-DEK + nonce + ciphertext + GCM tag

4. HASH
   SHA-256 of the entire encrypted blob
   Stored in the manifest. Reported to CryptAply.

5. UPLOAD
   Push encrypted blob to destination (S3, Azure Blob, local path)
   Destination cannot decrypt

6. MANIFEST
   Write backup manifest (JSON) alongside the blob

7. AUDIT
   Log event locally + report to CryptAply (if enabled)
```

The entire pipeline is **streaming**:

```
pg_dump → pipe → zstd → pipe → AES-256-GCM encrypt → pipe → upload
```

No temporary files. No plaintext on disk at any point. If the process is killed mid-backup, there is no plaintext artifact. The only artifact is the encrypted blob at the destination, which is useless without KMS access.

---

## Envelope Encryption

```
┌──────────────────────────────────────────────────────┐
│  Encrypted Backup Blob                                │
│                                                        │
│  ┌────────────────────────────────────────────────┐   │
│  │ Header (plaintext JSON)                         │   │
│  │   backup_id, timestamp, algorithm,              │   │
│  │   kek_id, kek_provider                          │   │
│  └────────────────────────────────────────────────┘   │
│  ┌────────────────────────────────────────────────┐   │
│  │ Wrapped DEK (encrypted by KEK)                  │   │
│  │   256 bytes (RSA-OAEP wrapped AES-256 key)      │   │
│  └────────────────────────────────────────────────┘   │
│  ┌────────────────────────────────────────────────┐   │
│  │ Encrypted Data                                  │   │
│  │   AES-256-GCM(compressed pg_dump output)        │   │
│  │   12-byte nonce + ciphertext + 16-byte GCM tag  │   │
│  └────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────┘
```

- **DEK** (Data Encryption Key) — Random 256-bit AES key, unique per backup. Generated by OS CSPRNG. Never stored in plaintext. Zeroed from memory after use (`zeroize`).
- **KEK** (Key-Encrypting Key) — RSA-4096 or AES-256 key in the KMS. Wraps the DEK. Never leaves the KMS. vsql-backup holds wrap/unwrap permission only — not encrypt, decrypt, export, or delete.

To restore: unwrap the DEK using the KEK (requires KMS access), then decrypt with the DEK. Without KMS access, the blob is opaque bytes.

---

## Key Separation

The backup KEK is a separate key from all other keys in the system. Different key, different purpose, different access policy, different custodians.

```
KMS (Azure Key Vault / AWS KMS / HashiCorp Vault)
    │
    ├── purpose: "card"      → PayEz Encryption API
    ├── purpose: "vault"     → vsql-vault (blob encryption)
    ├── purpose: "signing"   → IDP (JWT signing keys)
    │
    └── purpose: "backup"    → vsql-backup (backup encryption ONLY)
                                 Permissions: wrap, unwrap
                                 NOT: encrypt, decrypt, export, delete
```

Why separate:
- **Blast radius** — compromised backup key does not compromise the database key
- **Lifecycle** — backup keys may need to live as long as the oldest backup (years)
- **Custodians** — backup team, DBA team, and application team hold different keys
- **NIST SP 800-57** — keys should be bound to a single purpose

---

## Restore Pipeline

Restoring a backup gives the restorer access to every row of cardholder data in the database at the time of backup. This is the highest-risk data access event in a PCI environment. vsql-backup treats it accordingly.

```
1. REQUEST
   vsql-backup restore --backup-id bk-20260217-143022-a1b2c3 \
     --target postgres://localhost:5432/restore_target \
     --reason "disaster-recovery" \
     --authorized-by "security-lead"

2. AUTHORIZE
   Verify --authorized-by identity has restore permission
   If CryptAply enabled: check for active restore directive
   If authorization fails: reject, log denial, report to CryptAply

3. DOWNLOAD
   Pull encrypted blob from storage destination

4. VERIFY
   Recompute SHA-256 of downloaded blob
   Compare against manifest hash
   Mismatch → reject, log tampering alert, report to CryptAply

5. DECRYPT
   Read header → extract kek_id, kek_provider
   Unwrap DEK using KEK from KMS
   Decrypt with DEK (AES-256-GCM — also verifies GCM integrity tag)
   Zero DEK from memory immediately after use

6. DECOMPRESS + RESTORE
   zstd decompress → pg_restore → target database
   Streaming — plaintext never on disk

7. AUDIT
   Log restore event locally + report to CryptAply as
   mass-data-access event
```

With CryptAply enabled, restore can require dual authorization (two identities must approve), time-limit the restore window, and track destruction of the restored data.

---

## Backup Manifest

Every backup produces a manifest stored alongside the blob. The manifest is not encrypted — it contains no sensitive data. It is the evidence artifact.

```json
{
  "version": "1",
  "backup_id": "bk-20260217-143022-a1b2c3",
  "database": "vibesql-vault",
  "database_version": "VibeSQL Micro 1.2.0",
  "timestamp": "2026-02-17T14:30:22Z",
  "initiated_by": "backup-scheduler",
  "dump_format": "pg_dump-custom",
  "compression": "zstd",
  "encryption": {
    "algorithm": "AES-256-GCM",
    "kek_provider": "azure-keyvault",
    "kek_id": "vsql-backup-kek",
    "kek_version": "v3",
    "dek_wrapped": true,
    "dek_wrap_algorithm": "RSA-OAEP-SHA256"
  },
  "blob": {
    "sha256": "a4f8e2c1d9b7f3e6a2c4d8e1f5a3b7c9d2e6f4a8b1c5d9e3f7a2b6c0d4e8f1",
    "size_bytes": 4821937,
    "destination": "s3://payez-backups/vault/2026/02/17/bk-20260217-143022-a1b2c3.vsqlbak"
  },
  "retention": {
    "policy_days": 2555,
    "expires_at": "2033-02-17T00:00:00Z"
  },
  "chain_of_custody": {
    "created_at": "2026-02-17T14:30:22Z",
    "created_by": "backup-scheduler",
    "verified_at": null,
    "restored_at": null,
    "deleted_at": null
  }
}
```

Store it alongside the blob, push it to CryptAply, hand it to your QSA.

---

## Key Lifecycle and Crypto-Shredding

### The Retention vs. Rotation Tension

PCI says rotate keys regularly. Backup retention says keep backups for years. Envelope encryption with versioned KEKs resolves this tension cleanly.

```
Backup Jan 2026:  DEK-1 wrapped by KEK v3
Backup Apr 2026:  DEK-2 wrapped by KEK v4  (KEK rotated)
Backup Jul 2026:  DEK-3 wrapped by KEK v4  (new DEK, same KEK version)
Backup Oct 2026:  DEK-4 wrapped by KEK v5  (KEK rotated again)
```

All four backups remain restorable. KEK rotation is cheap — it only affects how new DEKs are wrapped. Old backups need no re-encryption.

### Crypto-Shredding

When a backup exits its retention window:

1. Delete the blob from the destination
2. Record deletion proof (SHA-256 hash + timestamp + who)
3. If no other backups reference that KEK version, destroy the KEK version in KMS
4. Once the KEK version is destroyed, all blobs encrypted with it are cryptographically unrecoverable — even if copies exist on tape, in snapshots, or in forgotten storage accounts

This is the compliance-grade answer to "prove you destroyed the data." You do not need to track down every copy. Destroy the key. The data is gone.

### Key-to-Backup Mapping

vsql-backup maintains a mapping of which backup was encrypted with which KEK version, and when that KEK version becomes eligible for destruction.

```
backup_id              kek_version   retention_expires   kek_destroy_eligible
bk-20260117-..         v3            2033-01-17          after 2033-01-17
bk-20260417-..         v4            2033-04-17          after 2033-07-17
bk-20260717-..         v4            2033-07-17          after 2033-07-17
bk-20261017-..         v5            2033-10-17          after 2033-10-17
```

No other backup tool does this.

---

## CryptAply Integration

### Reporting (Backup → CryptAply)

Every backup and restore is reported to CryptAply as a structured event:

```json
{
  "agent": "vsql-backup",
  "event": "backup_created",
  "backup_id": "bk-20260217-143022-a1b2c3",
  "database": "vibesql-vault",
  "timestamp": "2026-02-17T14:30:22Z",
  "encryption": {
    "algorithm": "AES-256-GCM",
    "kek_id": "backup-kek-v3",
    "kek_provider": "azure-keyvault"
  },
  "blob_sha256": "a4f8e2c1...",
  "destination": "s3://payez-backups/vault/2026/02/17/"
}
```

Restore events additionally include: `restored_by`, `authorized_by`, `reason`, `target`, `blob_sha256_verified`.

### Directives (CryptAply → Backup)

| Directive | Effect |
|-----------|--------|
| `kek_approval` | KEK version is approved for wrapping new DEKs |
| `kek_rotation_required` | Rotate backup KEK by specified date |
| `kek_revocation` | KEK is compromised — all backups encrypted with it are flagged |
| `restore_authorization` | Pre-authorize a specific restore with conditions |
| `retention_override` | Extend or shorten retention for specific backups |
| `backup_schedule_compliance` | Compliance alert when backup cadence slips |

### Without CryptAply

CryptAply is optional. Without it, backups still encrypt, hash, and upload. Key rotation is timer-based from config. Restore authorization is local (flag-based). Compliance evidence is local manifests only.

Fine for dev and small deployments. For PCI production, CryptAply should be enabled.

---

## Backup Destinations

| Destination | Notes |
|-------------|-------|
| AWS S3 | Double encryption: vsql-backup envelope + S3 SSE (optional) |
| Azure Blob | Double encryption: vsql-backup envelope + Azure CMK (optional) |
| Local filesystem | Protected disk, separate mount from database volume |

Future: GCP Cloud Storage, SFTP, any S3-compatible (MinIO, Backblaze B2).

The destination receives an opaque blob. The manifest stored alongside it contains encryption metadata but no key material. The destination cannot decrypt the blob, read its contents, or determine what data is inside. Modifying the blob invalidates both the SHA-256 manifest hash and the AES-256-GCM authentication tag.

---

## Performance

| Operation | Target |
|-----------|--------|
| Backup throughput | Limited by pg_dump + zstd, not by encryption overhead |
| Encryption overhead | AES-256-GCM: < 1% of total backup time at streaming rates |
| Restore verify (SHA-256 check) | < 5s for blobs up to 10GB |
| Key rotation | < 1s (wraps only new DEKs, no re-encryption of old backups) |
| CryptAply report | < 500ms per event |

The streaming pipeline processes data block by block. Databases larger than available memory are handled without buffering to disk.

---

## Security Properties

| Property | Implementation |
|----------|---------------|
| Plaintext never on disk | Streaming pipeline: dump → compress → encrypt → upload, all through pipes |
| Key material never on disk | DEK in memory only, zeroed after use (`zeroize`). KEK in KMS only. |
| Destination cannot decrypt | Envelope encryption — DEK is wrapped, destination has no KEK access |
| Tamper detection | SHA-256 manifest hash + AES-256-GCM authentication tag |
| Restore is governed | Authorization required, audit logged, CryptAply-reportable |
| Crypto-shred on expiry | Destroy KEK version → all backups encrypted with it become unrecoverable |
| No static keys | DEK is random per backup. KEK rotates on schedule. No passphrase in config. |
| Container hardening | Rust binary, FROM scratch — no shell, no package manager |

---

## PCI DSS v4.0 Compliance Mapping

| PCI Req | Requirement | vsql-backup Control |
|---------|-------------|-------------------|
| **3.1.1** | Policies for protecting stored data | Backup config defines encryption, retention, and key lifecycle. Manifest documents every backup. |
| **3.5.1** | PAN rendered unreadable with strong cryptography | AES-256-GCM encryption of entire dump. PAN never in plaintext outside the CDE. |
| **3.6.1** | Key management processes implemented | KEK in KMS with defined access policy. DEK unique per backup, wrapped by KEK. Key-to-backup mapping maintained. |
| **3.6.1.1** | Keys generated using strong RNG | DEK from OS CSPRNG. KEK from KMS-certified RNG (FIPS 140-2). |
| **3.6.1.2** | Keys distributed securely | KEK never leaves KMS. DEK never leaves memory. Wrapped DEK sealed inside the blob. |
| **3.6.1.3** | Keys stored securely | KEK in KMS only (HSM-backed option). DEK in blob only (wrapped). No plaintext key on disk. |
| **3.6.1.4** | Keys changed at cryptoperiod end | KEK rotation on schedule or CryptAply directive. Old versions retained for existing backups. |
| **3.7.1** | Key management policies documented | Key-to-backup mapping. Crypto-shred on retention expiry. Manifest records KEK version per backup. |
| **3.7.2** | Procedures for key activities | Rotation via CLI or CryptAply directive. Crypto-shred via `purge-expired`. Compromise response via CryptAply revocation. |
| **9.5.1** | Backup media stored securely | Encrypted blob on protected storage outside CDE. Destination has no decryption capability. |
| **10.2.1** | Audit logs capture access to cardholder data | Every backup and restore logged with full detail. CryptAply integration for centralized evidence. |

---

## The PITR Addendum

`vsql-backup` ships with an optional pgBackRest wrapper that adds encrypted point-in-time recovery (PITR) via WAL archiving. Each WAL segment is encrypted per-segment using the same envelope encryption model, pushed to the same destination, and reported to CryptAply.

PITR addendum configuration, commands, and restore procedures are documented in [PITR.md](PITR.md) in this repository.

---

## The Product Position

```
Existing tools:
  pg_dump → plaintext → you figure out encryption
          → you figure out key management
          → you figure out audit
          → you figure out compliance evidence
          → good luck

vsql-backup:
  One command. Encrypted in the CDE. Opaque blob out.
  Keys governed. Every backup audited. Every restore authorized.
  Compliance evidence automatic.
  Hand the manifest to your QSA. Req 3 done.
```

vsql-backup is not a backup tool that also encrypts. It is a compliance tool that produces encrypted backups as a byproduct of doing its actual job: generating evidence that stored data is protected, governed, and auditable.

That's why it exists. That's why pgBackRest with a passphrase in a config file isn't the same thing.

---

## The VibeSQL Product Family

```
┌────────────┐  ┌────────────┐  ┌────────────┐  ┌──────────┐  ┌──────────────┐
│ VibeSQL    │  │ VibeSQL    │  │ VibeSQL    │  │ VibeSQL  │  │ VibeSQL      │
│ Micro      │  │ Vault      │  │ Backup     │  │ Audit    │  │ Edge         │
│ (database) │  │ (governed  │  │ (encrypted │  │ (Req 10) │  │ (auth)       │
│ 77MB       │  │  storage)  │  │  backups)  │  │          │  │              │
└────────────┘  └────────────┘  └────────────┘  └──────────┘  └──────────────┘
     │               │                │               │              │
     └─────────────── Micro + Vault + Backup = governed CDE ─────────┘
```

- [VibeSQL Micro](https://github.com/PayEz-Net/vibesql-micro) — Single-binary PostgreSQL. Dev tool and CDE companion.
- [VibeSQL Server](https://github.com/PayEz-Net/vibesql-server) — Production multi-tenant PostgreSQL server.
- [VibeSQL Vault](https://github.com/PayEz-Net/vibesql-vault) — Governed storage for encrypted data. PCI Req 3 storage compliance.
- [VibeSQL Edge](https://github.com/PayEz-Net/vibesql-edge) — Authentication gateway.
- [VibeSQL Audit](https://github.com/PayEz-Net/vibesql-audit) — PCI DSS compliant audit logging (Req 10).
- [Vibe SDK](https://github.com/PayEz-Net/vibe-sdk) — TypeScript ORM with live schema sync.

---

## License

Apache 2.0 License. See [LICENSE](LICENSE).

---

<div align="right">
  <sub>Part of <a href="https://vibesql.online">VibeSQL</a> · Powered by <a href="https://idealvibe.online">IdealVibe</a></sub>
</div>
