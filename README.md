# Personal Space (`app.personalspace.vault`)

**Personal Space** is a private, offline-first, end-to-end encrypted personal information and record management vault for Android, built with **Kotlin**, **Jetpack Compose**, **Room + SQLCipher**, **Argon2id + AES-256-GCM**, **BIP-39 24-word Recovery Keys**, **Android Keystore Biometrics**, and **ciphertext-only Google Drive Backup & Multi-Device Synchronization**.

Designed around a single **Minimal Bauhaus** warm cream visual language (`#FDF6EC`) and optimized specifically for the **POCO F7** (`6.83"`, `1280 × 2772`, `20:9` AMOLED, edge-to-edge safe areas with generous extra top breathing space) while scaling cleanly across Android 9–15 (`API 28–35`) phones.

---

## Core Capabilities

- **Multi-Level Encrypted Vault Organization**
  - Arbitrary-depth folders and subfolders with Bauhaus accent indicators (`#E94528` Red, `#FEBD03` Yellow, `#25559A` Blue, `#101010` Black), breadcrumb trails, sorting, moving, and cycle-prevention guards.
  - Structured records with rich formatted descriptions (Bold, Italic, Headings, Bullet Lists, Numbered Lists), optional categories, typed custom fields (`TEXT`, `NUMBER`, `DATE`, `BOOLEAN`), crash-safe auto-saved drafts, record duplication, and non-destructive version history.
- **Streaming Encrypted Attachments**
  - Attach images, PDFs, documents, audio notes, and arbitrary files encrypted on disk in 64 KiB `AES-256-GCM` authenticated chunks (`AttachmentChunkCipher`) with in-app image preview, audio playback, metadata inspection, and scoped ephemeral sharing/saving.
- **Offline Full-Text Search & Filtering**
  - Instant local search powered by Room `FTS4` (`records_fts`) + substring/metadata matching across titles, descriptions, categories, custom fields, folder names, attachment filenames, and formatted dates, with folder, category, attachment-type, date-range, and sort filters.
- **Calendar, Reminders & Missed-Reminder Tracking**
  - Monthly Monday–Sunday Bauhaus calendar grid with record & reminder indicators and selected-day agenda.
  - Reminders with **24-hour (`HH:mm`)** scheduling, `ONCE` / `DAILY` / `WEEKLY` / `MONTHLY` recurrence, per-occurrence completion history, `AlarmManager` exact + graceful fallback scheduling, reboot/time-change rescheduling, and notification Complete / Snooze actions.
- **30-Day Recycle Bin & Vault Timeline**
  - Soft-deletion preserves full folder subtrees and records for 30 days with one-tap hierarchy restoration, automatic background expiry (`RecycleBinExpiryWorker`), manual permanent secure wipe, and chronological Vault Activity Timeline.
- **Real Vault Statistics & Honest Dashboard**
  - Zero fabricated demo data: a fresh vault displays genuine `0` counts across all summary cards and charts. Charts and storage breakdowns reflect real SQLCipher database, encrypted attachment, reminder, and backup metrics.
- **Encrypted `.psbackup` Packages, Readable Exports & Multi-Device Drive Sync**
  - Portable `PSBACKUP_V1` encrypted archives restorable with **either** the Master Password **or** the 24-word BIP-39 Recovery Key, with automatic pre-restore safety backups.
  - User-controlled exports to **Encrypted `.psbackup`**, **JSON**, **ZIP (JSON + decrypted attachments)**, and **Bauhaus A4 PDF** (with explicit plaintext export warnings).
  - Optional Google Drive (`drive.file` scope) resumable upload/download and immutable encrypted `.psbundle` multi-device synchronization with **zero silent conflict overwrites** (`CONCURRENT_EDIT` and `DELETE_VS_EDIT` preservation + side-by-side resolution UI).

---

## Product Boundaries (v1)

Per specification, Personal Space v1 intentionally **excludes**:
- AI assistants, AI research engines, or automated learning roadmaps
- Separate standalone Kanban/project task-management suites (only Vault Reminders are included)
- Dark mode or multi-theme pickers (strict single Minimal Bauhaus warm cream theme)
- Ads, third-party analytics SDKs, crash-reporting trackers, hidden telemetry, or custom backend servers

---

## Project Layout & Key Artifacts

| Path | Description |
| :--- | :--- |
| `app/src/main/java/app/personalspace/vault/` | Production Kotlin source code (`core`, `domain`, `data`, `di`, `presentation`) |
| `app/src/test/java/app/personalspace/vault/` | 24 automated unit, Robolectric, Room, Backup, MockWebServer Drive Sync, and POCO F7 Compose UI tests |
| `app/src/androidTest/java/app/personalspace/vault/` | Physical Android device / emulator instrumented SQLCipher test suite |
| `app/schemas/` | Exported Room database schema JSON (`version = 2`) |
| `app/build/outputs/apk/debug/app-debug.apk` | Signed universal Debug APK (`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`) |
| `apk/app-debug.apk` | Snapshot-persisted copy of `app-debug.apk` (SHA-256: `2e4b140a80fbd8f43746b412a033f91876f56ab4ca65f390a485340184c89b47`) |

---

## Documentation Suite

1. [`ARCHITECTURE.md`](./ARCHITECTURE.md) — Clean layered architecture, module responsibilities, navigation graph (38 routes), and POCO F7 viewport adaptations.
2. [`SECURITY.md`](./SECURITY.md) — Dual-envelope Vault Data Key (VDK) cryptography, Argon2id, BIP-39 24-word Recovery Key, SQLCipher, streaming AES-256-GCM attachments, Keystore biometrics, and threat model.
3. [`DATABASE_SCHEMA.md`](./DATABASE_SCHEMA.md) — Complete 16-entity Room + FTS4 schema, indexes, foreign keys, soft-delete invariants, and forward migration strategy.
4. [`BACKUP_AND_SYNC.md`](./BACKUP_AND_SYNC.md) — `PSBACKUP_V1` binary/ZIP specification, pre-restore safety backups, `.psbundle` multi-device sync protocol, and conflict resolution rules.
5. [`GOOGLE_DRIVE_SETUP.md`](./GOOGLE_DRIVE_SETUP.md) — Step-by-step Google Cloud Console OAuth 2.0 Android Client ID setup (`drive.file` scope) without hardcoded secrets.
6. [`BUILD_AND_INSTALL.md`](./BUILD_AND_INSTALL.md) — Prerequisites, Gradle build/test commands, ADB installation on POCO F7, and environment verification notes.
