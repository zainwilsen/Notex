# Security & Cryptography Architecture (`SECURITY.md`)

Personal Space is engineered so that **all sensitive user data is encrypted at rest locally and before ever leaving the device**. Neither Google Drive nor the Android OS backup subsystem ever receives plaintext vault records, attachments, Master Passwords, or Recovery Keys.

---

## 1. Key Hierarchy & Dual-Envelope Vault Data Key (VDK)

```text
                       ┌────────────────────────────────────┐
                       │   Random 256-bit Vault Data Key    │
                       │       (CSPRNG SecureRandom)        │
                       └─────────────────┬──────────────────┘
                                         │
          ┌──────────────────────────────┼──────────────────────────────┐
          ▼                              ▼                              ▼
┌───────────────────┐        ┌───────────────────────┐      ┌───────────────────────┐
│  Master Password  │        │  24-Word BIP-39 Key   │      │   Android Keystore    │
│ (NFKC Normalized) │        │ (256-bit + 8-bit CS)  │      │ Biometric AES-256-GCM │
└─────────┬─────────┘        └───────────┬───────────┘      └───────────┬───────────┘
          │ Argon2id v1.3                │ HKDF-SHA256                  │ Hardware/TEE
          │ (64 MiB, t=3, p=2,           │ (16B random salt,            │ CryptoObject
          │  16B random salt)            │  domain info)                │ (Device-Local)
          ▼                              ▼                              ▼
  AES-256-GCM Wrap               AES-256-GCM Wrap               AES-256-GCM Wrap
  (AAD: password/vaultId)        (AAD: recovery/vaultId)        (Never Synced/Exported)
```

### Purpose-Specific Subkey Isolation (`HKDF-SHA256`, RFC 5869)
Once the 256-bit VDK is unwrapped into memory, `VaultCryptoEngine.deriveSubKeys(vdk, vaultId)` derives cryptographically independent 256-bit subkeys using `HKDF-SHA256` with domain-separated `info` labels:
- `PersonalSpace/v1/sqlcipher-db-key` -> 256-bit passphrase key for `SQLCipher` database encryption
- `PersonalSpace/v1/attachment-master-key` -> Master IKM for per-attachment `HKDF-SHA256` file keys
- `PersonalSpace/v1/backup-payload-key` -> `AES-256-GCM` key for `.psbackup` snapshot & `.psbundle` sync payloads
- `PersonalSpace/v1/backup-manifest-key` -> `HMAC-SHA256` key authenticating `.psbackup` manifests

### Key Rotation Without Re-Encrypting Vault Bulk Data
- **Changing Master Password**: Unwraps VDK using current Master Password, generates a fresh 16-byte salt + 12-byte GCM IV, derives a new Argon2id wrapping key, and re-wraps VDK in `vault_envelopes.json` atomically.
- **Forgotten Master Password Recovery**: Unwraps the exact same VDK using the **24-word BIP-39 Recovery Key**, then creates a new Master Password envelope — zero data loss.
- **Rotating 24-Word Recovery Key**: Generates fresh 256-bit CSPRNG entropy, encodes 24 BIP-39 words + 8-bit SHA-256 checksum, and replaces `recoveryEnvelope` — immediately invalidating the previous recovery phrase.

---

## 2. Encrypted Local Database (`SQLCipher 4.6.1`)

- All structured entities (`folders`, `records`, `records_fts`, `record_drafts`, `record_versions`, `attachments`, `reminders`, `reminder_occurrences`, `timeline_events`, `deleted_items`, `sync_*`, `conflict_records`, `backup_metadata`) reside inside a single **SQLCipher-encrypted Room database** (`personal_space_encrypted.db`).
- No unencrypted side SQLite database exists.
- To support reboot alarm restoration while the vault is locked **without** leaking user content, `AlarmReminderScheduler` stores only opaque `{reminderId, triggerAtMillis, priority}` tuples in `alarm_schedule_mirror.json` — when an alarm fires while the vault is locked, the notification displays a generic privacy-preserving prompt (*"Personal Space Reminder — Unlock vault to view details"*).

---

## 3. Streaming Attachment Encryption (`AttachmentChunkCipher`)

Large PDFs, high-resolution photos, and audio recordings never load fully into heap memory:
1. Plaintext input is read in **64 KiB (`65,536`-byte)** chunks.
2. Each attachment generates a random 16-byte `fileSalt` and 8-byte `noncePrefix`, deriving a unique per-file 256-bit key via `HKDF-SHA256(attachmentMasterKey, fileSalt, "PersonalSpace/v1/attachment/$attachmentId")`.
3. Every chunk `i` is encrypted with `AES-256-GCM` (128-bit tag) using deterministic unique 12-byte nonce `noncePrefix || uint32BE(i)` and explicit Associated Authenticated Data (`AAD = attachmentId || chunkIndex || isFinalChunk`).
4. Binding `attachmentId`, `chunkIndex`, and `isFinalChunk` into GCM `AAD` prevents chunk reordering, cross-attachment file substitution, bit-flipping, and silent stream truncation.

---

## 4. Device-Local Biometric Unlock & Key Invalidation

- `KeystoreBiometricManager` generates a non-exportable `AES-256-GCM` secret key inside `AndroidKeyStore` with `setUserAuthenticationRequired(true)` and `setInvalidatedByBiometricEnrollment(true)`.
- Biometric authentication uses `BiometricPrompt.CryptoObject(cipher)` — raw biometric data is handled exclusively by Android's Trusted Execution Environment / StrongBox.
- If fingerprints/biometrics are added or removed in Android OS settings (`KeyPermanentlyInvalidatedException`), `VaultKeyManager` catches `BiometricKeyInvalidatedException`, deletes `device_biometric_envelope.json`, and cleanly falls back to Master Password or 24-word Recovery Key unlock.
- `device_biometric_envelope.json` is strictly excluded from `.psbackup` packages and Google Drive sync.

---

## 5. Platform Hardening

- **`AndroidManifest.xml`**: `android:allowBackup="false"`, `android:fullBackupContent="@xml/backup_rules"`, and `android:dataExtractionRules="@xml/data_extraction_rules"` prevent Android Auto Backup or cloud device-to-device transfer from exfiltrating vault files.
- **Task Switcher & Screenshot Protection**: `WindowManager.LayoutParams.FLAG_SECURE` is enabled by default in `MainActivity` (user-configurable in Security Settings).
- **Ephemeral Share Hygiene**: Viewing or sharing an attachment decrypts to `cacheDir/ephemeral_share/`, exposed only through non-exported `androidx.core.content.FileProvider` with temporary URI read grants, and wiped automatically on vault lock and process startup.
- **Plaintext Export Warnings**: Readable exports (`JSON`, `ZIP`, `PDF`) require explicit user confirmation acknowledging that exported files outside the vault are unencrypted, whereas `.psbackup` remains end-to-end encrypted.
