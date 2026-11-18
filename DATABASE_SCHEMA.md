# Database Schema & Migration Specification (`DATABASE_SCHEMA.md`)

All persistent structured vault data lives inside a single **SQLCipher-encrypted Room database** (`PersonalSpaceDatabase`, `personal_space_encrypted.db`, current `version = 2`, exported schema at `app/schemas/app.personalspace.vault.data.local.db.PersonalSpaceDatabase/2.json`).

All entity upserts use Room `@Upsert` (`INSERT ... ON CONFLICT DO UPDATE`) rather than `REPLACE` (`DELETE + INSERT`) so parent row updates never inadvertently trigger `ON DELETE CASCADE` or `ON DELETE SET NULL` on child versions, attachments, subfolders, or reminder occurrences.

---

## 1. Entity Tables Overview (16 Entities + FTS4 Virtual Table)

### 1.1 `vault_metadata` (`VaultMetadataEntity`)
Stores vault identity and cryptographic metadata inside SQLCipher.
- `vaultId: TEXT PRIMARY KEY`
- `schemaVersion: INTEGER NOT NULL`
- `createdAtMillis: INTEGER NOT NULL`
- `kdfAlgorithm: TEXT NOT NULL` (`Argon2id-v1.3`)
- `kdfParamsJson: TEXT NOT NULL`

### 1.2 `folders` (`FolderEntity`)
Supports multi-level hierarchical folder trees via self-referencing `parentFolderId`.
- `id: TEXT PRIMARY KEY`
- `name: TEXT NOT NULL`
- `parentFolderId: TEXT NULL` (`FOREIGN KEY REFERENCES folders(id) ON DELETE SET NULL`)
- `colorId: TEXT NOT NULL` (`RED`, `YELLOW`, `BLUE`, `BLACK`)
- `createdAt: INTEGER NOT NULL`, `modifiedAt: INTEGER NOT NULL`
- `sortOrder: INTEGER NOT NULL`
- `isDeleted: INTEGER NOT NULL`, `deletedAt: INTEGER NULL`, `deletedBatchId: TEXT NULL`
- `syncVersion: INTEGER NOT NULL`, `lastModifiedByDeviceId: TEXT NOT NULL`, `syncPending: INTEGER NOT NULL`
- **Indexes**: `parentFolderId`, `isDeleted`, `deletedBatchId`, `name`

### 1.3 `records` (`RecordEntity`)
Primary encrypted vault record table.
- `id: TEXT PRIMARY KEY`
- `title: TEXT NOT NULL`
- `description: TEXT NOT NULL` (Markdown-lite rich text)
- `folderId: TEXT NULL` (`FOREIGN KEY REFERENCES folders(id) ON DELETE SET NULL`)
- `category: TEXT NULL`
- `createdAt: INTEGER NOT NULL`, `modifiedAt: INTEGER NOT NULL`
- `customFieldsJson: TEXT NOT NULL` (serialized `List<CustomField>` with `TEXT | NUMBER | DATE | BOOLEAN`)
- `currentVersionNumber: INTEGER NOT NULL`, `currentVersionId: TEXT NOT NULL`
- `isDeleted: INTEGER NOT NULL`, `deletedAt: INTEGER NULL`, `deletedBatchId: TEXT NULL`
- `syncVersion: INTEGER NOT NULL`, `lastModifiedByDeviceId: TEXT NOT NULL`, `syncPending: INTEGER NOT NULL`
- **Indexes**: `folderId`, `category`, `modifiedAt`, `createdAt`, `isDeleted`, `deletedBatchId`

### 1.4 `records_fts` (`RecordFtsEntity` — SQLite `FTS4` External Content Table)
Provides fast offline full-text tokenized prefix search synchronized automatically with `records` via Room FTS triggers:
- Indexed columns: `title`, `description`, `category`, `customFieldsJson` (`contentEntity = RecordEntity::class`)

### 1.5 `record_drafts` (`RecordDraftEntity`)
Crash-safe auto-save drafts keyed by `"NEW_RECORD"` or `existingRecordId`, cleared automatically upon save or discard.
- `draftKey: TEXT PRIMARY KEY`, `folderId: TEXT NULL`, `title: TEXT`, `description: TEXT`, `category: TEXT NULL`, `customFieldsJson: TEXT`, `updatedAt: INTEGER`

### 1.6 `record_versions` (`RecordVersionEntity`)
Immutable committed content snapshots enabling non-destructive version browsing and restoration.
- `id: TEXT PRIMARY KEY`
- `recordId: TEXT NOT NULL` (`FOREIGN KEY REFERENCES records(id) ON DELETE CASCADE`)
- `versionNumber: INTEGER NOT NULL`
- `title: TEXT`, `description: TEXT`, `category: TEXT NULL`, `customFieldsJson: TEXT`
- `createdAt: INTEGER NOT NULL`, `createdByDeviceId: TEXT NOT NULL`, `changeSummary: TEXT NOT NULL`
- **Indexes**: `(recordId, versionNumber)`

### 1.7 `attachments` (`AttachmentEntity`)
Metadata pointing to chunk-encrypted `.psenc` files under `filesDir/encrypted_attachments/`.
- `id: TEXT PRIMARY KEY`
- `recordId: TEXT NOT NULL` (`FOREIGN KEY REFERENCES records(id) ON DELETE CASCADE`)
- `originalFileName: TEXT NOT NULL`, `mimeType: TEXT NOT NULL`, `attachmentKind: TEXT NOT NULL` (`IMAGE | PDF | DOCUMENT | AUDIO | OTHER`)
- `plaintextSizeBytes: INTEGER NOT NULL`, `encryptedSizeBytes: INTEGER NOT NULL`
- `encryptedRelativePath: TEXT NOT NULL`, `plaintextSha256Hex: TEXT NOT NULL`
- `createdAt: INTEGER`, `modifiedAt: INTEGER`, `isDeleted: INTEGER`, `deletedAt: INTEGER NULL`
- `syncVersion: INTEGER`, `lastModifiedByDeviceId: TEXT`, `syncPending: INTEGER`
- **Indexes**: `recordId`, `attachmentKind`, `isDeleted`

### 1.8 `reminders` (`ReminderEntity`) & 1.9 `reminder_occurrences` (`ReminderOccurrenceEntity`)
- `reminders`: `id`, `title`, `notes`, `scheduledAtMillis`, `recurrenceType` (`ONCE | DAILY | WEEKLY | MONTHLY`), `priority` (`NORMAL | HIGH`), `status` (`PENDING | COMPLETED | MISSED | SNOOZED`), `snoozedUntilMillis`, `linkedRecordId` (`ON DELETE SET NULL`), `createdAt`, `modifiedAt`, `isDeleted`, `syncVersion`.
- `reminder_occurrences`: `id`, `reminderId` (`ON DELETE CASCADE`), `reminderTitle`, `occurrenceScheduledMillis`, `actualHandledMillis`, `outcome` (`COMPLETED | MISSED | SNOOZED`) — preserves historical recurring completions when the parent reminder advances to its next occurrence.

### 1.10 `timeline_events` (`TimelineEventEntity`)
Chronological vault activity log (`RECORD_CREATED`, `RECORD_UPDATED`, `FOLDER_CREATED`, `REMINDER_COMPLETED`, `BACKUP_COMPLETED`, `SYNC_COMPLETED`, etc.) with Bauhaus accent tags.

### 1.11 `deleted_items` (`DeletedItemEntity`)
Tracks Recycle Bin deletion batches with 30-day retention (`expiresAtMillis = deletedAtMillis + 30 days`), capturing `rootEntityType`, `rootEntityId`, `parentFolderIdSnapshot`, `subfolderCount`, and `recordCount` so restoring a deleted folder restores its entire nested hierarchy.

### 1.12–1.15 Multi-Device Sync & Conflict Tables
- `sync_devices` (`SyncDeviceEntity`): Registered vault device IDs, human-readable names, models, and `lastSeenSyncMillis`.
- `sync_operations` (`SyncOperationEntity`): Outgoing local mutations (`UPSERT` / `TOMBSTONE`) awaiting packaging into an immutable `.psbundle`.
- `sync_metadata` (`SyncMetadataEntity`): Singleton row (`id = 1`) storing `syncStatus`, `lastSyncedAtMillis`, `lastErrorMessage`, `appliedBundleIdsJson`, and `driveVaultFolderId`.
- `conflict_records` (`ConflictRecordEntity`): Preserves both `localPayloadJson` and `remotePayloadJson` (`CONCURRENT_EDIT` or `DELETE_VS_EDIT`) until explicitly resolved by the user (`resolvedAtMillis`).

### 1.16 `backup_metadata` (`BackupMetadataEntity`)
Audit history of local and Google Drive backups (`FULL_MANUAL`, `FULL_SCHEDULED`, `INCREMENTAL`, `PRE_RESTORE_SAFETY`) including byte size, record/attachment counts, SHA-256 checksum, verification flag, and status.

---

## 2. Schema Versioning & Migration Strategy

- `PersonalSpaceDatabase` exports canonical Room JSON schemas (`exportSchema = true`) under `app/schemas/`.
- Destructive fallback migrations (`fallbackToDestructiveMigration`) are **never** enabled — user vault data is sacred.
- `MIGRATION_1_2` demonstrates forward non-destructive migration (`INSERT INTO records_fts(records_fts) VALUES('rebuild')`), verified in `RepositoryAndDatabaseIntegrationTest`.
