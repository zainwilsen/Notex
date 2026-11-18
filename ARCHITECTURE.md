# Architecture Overview (`ARCHITECTURE.md`)

Personal Space follows an offline-first, single-activity **Clean Layered Architecture** with unidirectional data flow (`UI -> ViewModel -> Repository / Domain Engines -> Encrypted Data Sources`), dependency injection via **Dagger Hilt**, and reactive state propagation via **Kotlin Coroutines + `StateFlow`**.

---

## 1. Layered Package Structure

```text
app.personalspace.vault
├── PersonalSpaceApp.kt                 # @HiltAndroidApp, WorkManager Configuration.Provider,
│                                       # ProcessLifecycleOwner auto-lock & screen-off lock observer
├── core/
│   ├── common/CommonUtils.kt           # TimeProvider, IdGenerator, 24h DateFormatters, AppResult
│   ├── crypto/
│   │   ├── VaultCryptoEngine.kt        # Argon2id (RFC 9106), HKDF-SHA256, AES-256-GCM + AAD
│   │   ├── Bip39Mnemonic.kt            # 24-word BIP-39 generator & SHA-256 checksum validator
│   │   ├── AttachmentChunkCipher.kt    # 64 KiB streaming AES-256-GCM chunked file cipher
│   │   ├── KeystoreBiometricManager.kt # Android Keystore hardware-backed AES-256-GCM cipher gating
│   │   └── VaultKeyManager.kt          # Dual-envelope VDK lifecycle, password reset & key rotation
│   ├── designsystem/
│   │   ├── Color.kt, Type.kt, Dimens.kt, Theme.kt
│   │   ├── PersonalSpaceLogo.kt        # Custom Canvas Bauhaus emblem + wordmark
│   │   ├── BauhausShapes.kt            # Corner accents & 7-day / distribution Canvas bar charts
│   │   └── BauhausComponents.kt        # POCO F7 safe-area scaffold, cards, inputs, 5-tab bar
│   └── security/
│       └── VaultSessionManager.kt      # In-memory subkey lifecycle, auto-lock timer, EncryptedTokenStore
├── domain/
│   ├── model/DomainModels.kt           # Immutable UI/domain models, enums, filters, statistics DTOs
│   └── repository/VaultRepositories.kt # PersonalSpaceRepository contract
├── data/
│   ├── attachment/EncryptedAttachmentStorage.kt
│   ├── backup/BackupPackageManager.kt  # Versioned PSBACKUP_V1 creator, verifier & transactional restorer
│   ├── export/VaultExportManager.kt    # JSON, streaming ZIP, Bauhaus A4 PDF & .psbackup exporters
│   ├── local/
│   │   ├── entity/Entities.kt          # 16 Room entities + RecordFtsEntity (FTS4)
│   │   ├── dao/Daos.kt                 # 9 @Upsert / reactive Flow DAOs
│   │   ├── db/PersonalSpaceDatabase.kt # SQLCipher SupportOpenHelperFactory + VaultDatabaseHolder
│   │   └── preferences/UserPreferencesDataSource.kt # Jetpack DataStore non-sensitive UI/lock prefs
│   ├── reminder/ReminderSystem.kt      # Recurrence calculator, AlarmManager scheduler & receivers
│   ├── repository/PersonalSpaceRepositoryImpl.kt
│   └── sync/
│       ├── GoogleDriveSyncService.kt   # Google Identity drive.file OAuth + OkHttp resumable v3 client
│       ├── MultiDeviceSyncEngine.kt    # Immutable .psbundle sync & conflict preservation/resolution
│       └── SyncWorkers.kt              # HiltWorkManager workers (Incremental, Daily Backup, Expiry)
├── di/AppModules.kt                    # Hilt @Binds bindings
└── presentation/
    ├── MainActivity.kt                 # FragmentActivity, enableEdgeToEdge, FLAG_SECURE
    ├── navigation/                     # ScreenRoutes (38 routes) & PersonalSpaceNavHost
    ├── launch/LaunchAnimationScreen.kt # ~900ms cold-start Bauhaus choreography (Reduced Motion aware)
    ├── auth/                           # Create, Unlock, Biometric, Recovery Key & Restore screens
    ├── dashboard/                      # Real 2x2 summary grid, 7-day chart, recent items & alerts
    ├── folders/                        # Root folders, multi-level FolderDetails, move & cycle guard
    ├── records/                        # AllRecords, Detail, Rich Editor, Versions & Attachment Viewer
    ├── search/                         # Offline FTS4 + filter/sort global search
    ├── calendar/                       # Mon–Sun monthly calendar + selected-day agenda
    ├── reminders/                      # Upcoming/Missed/Completed tabs, 24h editor & Missed screen
    ├── timeline/                       # Vault Activity Timeline, Statistics & 30-day Recycle Bin
    └── settings/                       # 14 dedicated Settings, Security, Sync, Conflict & Export screens
```

---

## 2. POCO F7 Display & Safe-Area Architecture

The **POCO F7** features a tall `6.83"` (`1280 × 2772`, `20:9`) AMOLED display with a centered top punch-hole camera cutout and gesture navigation bar:

1. **Edge-to-Edge Window Configuration (`MainActivity.kt`)**:
   - Calls `enableEdgeToEdge()` with light status/navigation bar appearance matched to Warm Cream (`#FDF6EC`) and Light Surface (`#FFFDF9`).
2. **Mandatory Extra Top Breathing Space (`BauhausScreenScaffold` / `BauhausTopHeader`)**:
   - Applies `WindowInsets.safeDrawing.only(WindowInsetsSides.Top + WindowInsetsSides.Horizontal)` **first** to clear the status bar and display cutout, **then** adds `BauhausDimens.HeaderExtraTopSpacing = 28.dp` of dedicated extra top breathing space so screen headers, back buttons, and primary actions sit comfortably lower for one-handed ergonomics and calm visual balance.
3. **Horizontal Rhythm & Touch Targets**:
   - `20.dp` horizontal page margins (`PageHorizontalPadding`), `12.dp` card grid gutters, and strict `>= 48.dp` (`MinTouchTarget`) minimum width/height across icon buttons, action chips, and the 5-tab bottom navigation bar.
4. **Motion Separation**:
   - Cold-start launch choreography (`LaunchAnimationScreen.kt`, ~900 ms) runs **at most once per process cold start** (`VaultSessionManager.hasPlayedColdLaunchAnimation`) and short-circuits immediately when Android's system animator scale is `0` or the in-app **Reduced Motion** toggle is enabled.
   - Functional screen transitions inside `PersonalSpaceNavHost` are crisp `180 ms` fades (`0 ms` under Reduced Motion).

---

## 3. Lifecycle & Vault Locking Flow

- **`VaultSessionManager`** holds `DerivedVaultSubKeys` strictly in volatile heap memory (`ByteArray` buffers).
- When `ProcessLifecycleOwner` enters `ON_STOP`, `VaultSessionManager.onAppBackgrounded()` records the timestamp; on `ON_START`, if elapsed time `>= autoLockSeconds` (configurable: Immediate, 30s, 1m, 5m, 15m, 30m), `lockVault()` zeroes every key `ByteArray` (`fill(0)`), closes the active `SQLCipher` `PersonalSpaceDatabase` handle (`VaultDatabaseHolder.closeDatabase()`), and purges ephemeral decrypted preview/share files (`EncryptedAttachmentStorage.purgeEphemeralCache()`).
- `ACTION_SCREEN_OFF` broadcast receiver immediately locks the vault when `lockOnScreenOff` is enabled.
- Reactive flows in `PersonalSpaceRepositoryImpl` wrap database queries with `unlockedFlow(...)` so locking immediately detaches live Room observers and redirects `PersonalSpaceNavHost` to `ScreenRoutes.UNLOCK`.
