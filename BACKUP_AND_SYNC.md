# Backup, Restore & Multi-Device Sync Specification (`BACKUP_AND_SYNC.md`)

Personal Space provides two complementary encrypted durability layers:
1. **Versioned Full `.psbackup` Packages (`PSBACKUP_V1`)** for local SAF file storage, manual/daily scheduled backups, and full device restoration.
2. **Immutable Encrypted Change Bundles (`.psbundle`)** for multi-device incremental synchronization over Google Drive (`drive.file` scope).

---

## 1. Portable Encrypted `.psbackup` Format (`PSBACKUP_V1`)

A `.psbackup` file is a standard ZIP container whose inner payloads are **100% cryptographically authenticated and encrypted**:

```text
backup_<timestamp>.psbackup (ZIP Archive)
├── manifest.json            # Versioned metadata, portable VDK key envelopes, SHA-256 digests & HMAC-SHA256
├── vault_snapshot.enc       # AES-256-GCM ciphertext of VaultSnapshotPayload (folders, records, versions,
│                            # attachments index, reminders, occurrences, recycle batches, timeline)
└── attachments/
    ├── <attId_1>.psenc      # 64 KiB chunked AES-256-GCM encrypted attachment stream
    └── <attId_2>.psenc
```

### Integrity & Atomic Restoration Guarantees (`BackupPackageManager.kt`)
1. **Structural & Hash Validation (`inspectAndValidatePackageStructure`)**:
   - Verifies `magic == "PSBACKUP_V1"`, `formatVersion == 1`, `SHA-256(vault_snapshot.enc) == manifest.encryptedSnapshotSha256Hex`, and `SHA-256` of every referenced `.psenc` attachment **before** requesting decryption or touching active vault files.
2. **Dual-Credential Unlock**:
   - Unlocks the backup's `VaultKeyEnvelopeBundle` using **either** the user's Master Password (Argon2id) **or** their 24-word BIP-39 Recovery Key (HKDF-SHA256). Device-bound biometric envelopes are never exported into backups.
3. **Manifest Authentication**:
   - Verifies `HMAC-SHA256(manifestWithoutHmac, candidateSubKeys.backupManifestKey)` and decrypts `vault_snapshot.enc` with `AES-256-GCM` (`AAD = PersonalSpace/v1/backup/snapshot/$backupId/$vaultId`).
4. **Automatic Pre-Restore Safety Backup**:
   - If an unlocked local vault already exists on the device, `restoreFromBackupFile(...)` automatically writes a `PRE_RESTORE_SAFETY` `.psbackup` into `filesDir/local_backups/` before replacing active state.
5. **Transactional Swap**:
   - Copies verified `.psenc` attachment files and commits all restored entities inside a single Room `withTransaction { ... }` block. Corrupted or wrong-password archives fail cleanly without modifying the active vault.

---

## 2. Scheduled & Incremental Background Execution (`SyncWorkers.kt`)

- **Scheduled Daily Backup (`ScheduledDailyBackupWorker`)**:
  - Configurable in **24-hour time (`HH:mm`, e.g., `02:00`)** via `BackgroundWorkCoordinator.configureDailyBackupSchedule(...)` using `PeriodicWorkRequestBuilder(24, TimeUnit.HOURS)` with exponential backoff.
- **Incremental Sync (`IncrementalSyncWorker`)**:
  - Enqueued automatically with `NetworkType.CONNECTED` constraints whenever local mutations occur while `autoIncrementalSync` is enabled.

---

## 3. Multi-Device Synchronization & Conflict Resolution (`MultiDeviceSyncEngine.kt`)

Rather than uploading a monolithic SQLite file where two devices would overwrite each other, Personal Space synchronizes **immutable encrypted change bundles (`.psbundle`)** inside the dedicated `PersonalSpace_EncryptedVault` folder on Google Drive:

1. **Outgoing Bundle Packaging**:
   - Pending rows in `sync_operations` (`UPSERT` or `TOMBSTONE` for `FOLDER`, `RECORD`, `ATTACHMENT`) are serialized into `ChangeBundleCleartextPayload` and encrypted locally with `AES-256-GCM` (`backupPayloadKey`, `AAD = PersonalSpace/v1/syncbundle/$vaultId/$bundleId`).
   - Any referenced `.psenc` attachment files are uploaded first via `OkHttpDriveRemoteDataSource.uploadEncryptedFileResumable(...)` (256 KiB HTTP `308 Resume Incomplete` chunks).
2. **Idempotent Pull & Reconciliation**:
   - Each device tracks `appliedBundleIds` in `sync_metadata` so bundles are applied at most once.
3. **Zero Silent Data Loss — Conflict Detection & Preservation**:
   - **`CONCURRENT_EDIT`**: If a remote `UPSERT` arrives for an entity that *also* has an unbundled local edit (`local.syncPending == true` from a different `deviceId`), **neither version is overwritten**. A `ConflictRecordEntity` (`CONCURRENT_EDIT`) is recorded (coalesced per entity) storing full JSON snapshots of both versions, transitioning sync state to `Attention Required`.
   - **`DELETE_VS_EDIT`**: If Device A edited a record locally while Device B pushed a `TOMBSTONE` (or vice-versa), the edited content is preserved alive and surfaced as a `DELETE_VS_EDIT` conflict.
4. **User-Controlled Resolution (`ConflictResolutionScreen`)**:
   - **Keep This Device's Version (`KEEP_LOCAL`)**
   - **Keep Other Device's Version (`KEEP_REMOTE`)**
   - **Keep Both (`KEEP_BOTH`)** — keeps local record intact and duplicates the remote snapshot as `<Title> (Remote Copy)`
   - **Manual Merge (`MANUAL_MERGE`)** — lets the user edit combined title & rich description directly before committing a new version.

---

## 4. Honest Sync Health States

Personal Space never fabricates cloud status. Displayed states correspond strictly to actual local & Drive state:
- `Not Connected` — No Google OAuth session configured (vault operates 100% offline).
- `Ready` — Connected to Google Drive, idle.
- `Syncing` — Active bundle upload/download in progress.
- `Synced` — All local changes uploaded and remote bundles reconciled (`0` conflicts).
- `Pending Changes` — Local edits queued offline awaiting connectivity or unlocked session.
- `Attention Required` — Unresolved data conflict(s) or expired Google OAuth token (`HTTP 401`) requiring user review.
- `Failed` — Last network/Drive request encountered an error, surfaced with exact diagnostic message.
