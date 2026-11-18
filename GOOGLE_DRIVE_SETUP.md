# Google Drive Setup Guide (`GOOGLE_DRIVE_SETUP.md`)

Personal Space works **100% offline out of the box** without a Google account or cloud setup. Google Drive integration is strictly optional and used solely to store **already-encrypted** `.psbackup`, `.psbundle`, and `.psenc` ciphertext files inside an app-created Drive folder (`PersonalSpace_EncryptedVault`).

Per security best practices, **no OAuth client secrets or signing keys are hardcoded in the repository**. Android Google Identity (`AuthorizationClient`) authenticates your APK directly via **Package Name + Signing Certificate SHA-1** registered in your Google Cloud Console project.

---

## 1. Least-Privilege Scope Used

Personal Space requests **only**:
```text
https://www.googleapis.com/auth/drive.file
```
This non-broad scope grants access **exclusively** to files and folders created by Personal Space (`PersonalSpace_EncryptedVault`), never reading unrelated personal files in the user's Google Drive.

---

## 2. Step-by-Step Google Cloud Console Setup

### Step 1: Get Your APK Signing SHA-1 Fingerprint

For the **Debug APK** on your development machine:
```bash
keytool -list -v \
  -keystore ~/.android/debug.keystore \
  -alias androiddebugkey \
  -storepass android \
  -keypass android | grep SHA1
```
*(Or run `./gradlew signingReport` inside the project root and copy the `SHA1` printed under `Variant: debug`.)*

For a **Release Keystore**, run `keytool -list -v -keystore <your-release.jks>` and record its `SHA1` as well.

### Step 2: Enable the Google Drive API
1. Open [Google Cloud Console](https://console.cloud.google.com/) and create or select a project.
2. Navigate to **APIs & Services -> Library**.
3. Search for **Google Drive API** and click **Enable**.

### Step 3: Configure the OAuth Consent Screen
1. Navigate to **APIs & Services -> OAuth consent screen**.
2. Choose **External** (for personal Gmail accounts) and click **Create**.
3. Fill in:
   - **App name**: `Personal Space`
   - **User support email** & **Developer contact email**: your email address.
4. Under **Scopes**, click **Add or Remove Scopes** and select:
   - `.../auth/drive.file` (*See, edit, create, and delete only the specific Google Drive files you use with this app*).
5. Under **Test users** (while Publishing status is *Testing*), add your Google account email address.

### Step 4: Create the Android OAuth 2.0 Client ID
1. Navigate to **APIs & Services -> Credentials -> + Create Credentials -> OAuth client ID**.
2. Select **Application type**: **Android**.
3. Enter:
   - **Name**: `Personal Space Android (Debug)`
   - **Package name**: `app.personalspace.vault`
   - **SHA-1 certificate fingerprint**: paste the `SHA-1` obtained in Step 1.
4. Click **Create**.
   - **Note**: Android OAuth 2.0 clients use OS-verified package + SHA-1 matching via Google Play Services (`Identity.getAuthorizationClient(context)`). **No `client_secret` JSON or hardcoded API key needs to be embedded in the Android source code.**

---

## 3. Connecting Inside Personal Space

1. Launch **Personal Space** on a device with Google Play Services (e.g., **POCO F7**).
2. Open **Settings -> Backup & Sync -> Google Drive Connection** (or **Restore Existing Vault -> Restore from Google Drive** during onboarding).
3. Tap **Connect Google Drive** and approve the `drive.file` consent sheet.
4. Once authorized:
   - Status transitions honestly from `Not Connected` to `Ready` / `Synced`.
   - Tap **Upload Encrypted Backup to Drive** or **Sync Now** to push ciphertext bundles to `PersonalSpace_EncryptedVault` in your Google Drive.
5. If an OAuthClient ID has not yet been registered for your signing certificate SHA-1, Personal Space displays a clear, honest configuration message referencing this guide rather than faking a cloud connection.
