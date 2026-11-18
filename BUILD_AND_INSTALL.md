# Build, Verification & POCO F7 Installation Guide (`BUILD_AND_INSTALL.md`)

---

## 1. Prerequisites

- **JDK**: JDK 17 (`Temurin 17` recommended)
- **Android SDK**:
  - `compileSdk = 35` (Android 15)
  - `targetSdk = 35`
  - `minSdk = 28` (Android 9+)
  - Android SDK Build-Tools `34.0.0` / `35.0.0` & Platform-Tools (`adb`)
- **Gradle**: Wrapper included (`./gradlew`, Gradle `8.10.2`)

---

## 2. Building the Debug APK from Source

From the repository root:

```bash
./gradlew assembleDebug
```

The universal signed debug APK (`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`) is emitted to:
- `app/build/outputs/apk/debug/app-debug.apk`
- Pre-built verified copy also preserved at: `apk/app-debug.apk`
  - **Application ID**: `app.personalspace.vault`
  - **Version**: `1.0.0` (`versionCode = 1`)
  - **APK Signature**: Verified (`APK Signature Scheme v2`)
  - **SHA-256**: `2e4b140a80fbd8f43746b412a033f91876f56ab4ca65f390a485340184c89b47`

---

## 3. Running Automated Tests

### 3.1 Unit, Integration, Room, Backup, Drive Sync & POCO F7 Compose UI Suite (JVM + Robolectric)
```bash
./gradlew testDebugUnitTest
```
Executes all **24 automated tests** across 7 test classes (`100% passing`):
- `VaultCryptoAndRecoveryTest` — Argon2id determinism, BIP-39 24-word checksum & normalization, dual-envelope VDK wrap/unwrap, Recovery Key password reset, Recovery Key rotation, and subkey memory wipe.
- `AttachmentChunkCipherTest` — Multi-chunk (210 KiB across 64 KiB boundaries) streaming AES-256-GCM roundtrip, empty-file tag authentication, ciphertext bit-flip rejection, cross-attachment AAD substitution rejection, and mid-chunk truncation detection.
- `ReminderRecurrenceAndDateFormatTest` — `ONCE` / `DAILY` / `WEEKLY` / `MONTHLY` (Jan 31 -> Feb 28 clamping) recurrence calculation and strict 24-hour (`HH:mm`) formatting.
- `RepositoryAndDatabaseIntegrationTest` — Fresh-install zero-metric verification, multi-level folder breadcrumbs & cycle prevention, crash-safe drafts, version deduplication & non-destructive version restore, encrypted attachment disk isolation, FTS4 + custom-field + attachment offline search, recurring reminder completion & missed detection, 30-day Recycle Bin subtree restore & expiry wipe, and Room `MIGRATION_1_2`.
- `BackupAndExportIntegrationTest` — `PSBACKUP_V1` roundtrip via both Master Password and 24-word Recovery Key, automatic pre-restore safety backup verification, corrupted archive rejection without active vault damage, and readable JSON / ZIP / ISO PDF-1.4 exports.
- `DriveSyncAndConflictIntegrationTest` — `OkHttpDriveRemoteDataSource` multi-chunk HTTP `308 -> 200` resumable upload/download + HTTP `401` handling against `MockWebServer`, plus two-device `MultiDeviceSyncEngine` encrypted `.psbundle` sync, `CONCURRENT_EDIT` (`KEEP_BOTH`) preservation, and `DELETE_VS_EDIT` preservation.
- `PersonalSpaceComposeUiTest` — Jetpack Compose UI tests on POCO F7 portrait viewport geometry (`w411dp-h891dp-440dpi`) verifying exact Minimal Bauhaus hex tokens, `>= 28dp` extra top header breathing space, `>= 48dp` touch targets, cold-start `0` metrics, 5-tab bottom navigation, vault creation flow, and Reduced Motion launch choreography.

### 3.2 Instrumented Android Device / Emulator Tests (`SQLCipher` Native Verification)
Compile check (no device required):
```bash
./gradlew compileDebugAndroidTestKotlin
```
Execute on an attached **POCO F7** or Android emulator:
```bash
./gradlew connectedDebugAndroidTest
```
Runs `PersonalSpaceInstrumentedTest` against native `libsqlcipher.so` on Android OS, verifying `PRAGMA integrity_check` and asserting that raw bytes of `personal_space_encrypted.db` contain neither `SQLite format 3` headers nor cleartext record strings.

---

## 4. Installing on POCO F7 (`1280 × 2772` AMOLED)

### Option A — Install via USB (`adb`)
1. On your **POCO F7** (HyperOS / Android), enable **Developer options** -> turn on **USB debugging** (and **Install via USB** if prompted).
2. Connect the phone via USB and verify detection:
   ```bash
   adb devices
   ```
3. Install the signed debug APK:
   ```bash
   adb install -r apk/app-debug.apk
   ```
4. Launch **Personal Space** from the home screen or via ADB:
   ```bash
   adb shell am start -n app.personalspace.vault/.presentation.MainActivity
   ```

### Option B — Direct On-Device APK Install
1. Copy `apk/app-debug.apk` to your POCO F7 (`Downloads` folder).
2. Tap `app-debug.apk` in the Files manager and allow installation from your file manager if prompted.

### Recommended Post-Install Permissions on POCO F7 (HyperOS)
- **Notifications (`POST_NOTIFICATIONS`)**: Requested contextually when saving reminders on Android 13+.
- **Alarms & Reminders (`SCHEDULE_EXACT_ALARM`)**: Ensure exact alarms are allowed under *App Info -> Alarms & reminders* for pinpoint 24-hour reminder triggers (Personal Space also automatically falls back to window alarms if revoked).
- **Biometrics**: Enroll fingerprint unlock anytime under *Settings -> Security -> Biometric Unlock* after creating your vault and acknowledging your 24-word Recovery Key.

---

## 5. Honest Build & Verification Environment Note

This build and automated verification suite was executed in a headless Linux x86_64 sandbox (`Temurin JDK 17.0.18`, `Android SDK 35`, `Gradle 8.10.2`) where hardware `/dev/kvm` virtualization and physical USB devices (`adb devices`) are not attached. Accordingly:
- All **24 JVM, Robolectric, Room, Cryptography, Backup, MockWebServer Drive Sync, and POCO F7 (`w411dp-h891dp-440dpi`) Compose UI tests** were executed and verified (`24 passed, 0 failed`).
- `compileDebugAndroidTestKotlin`, `assembleDebug`, `apksigner verify --verbose`, and `aapt2 dump badging` were executed and verified cleanly.
- Physical hardware testing (AMOLED cutout visual inspection, hardware biometric sensor prompt, HyperOS battery/alarm behavior, and live Google Play Services OAuth consent sheet) should be performed on an actual **POCO F7** using `apk/app-debug.apk` and `./gradlew connectedDebugAndroidTest`.
