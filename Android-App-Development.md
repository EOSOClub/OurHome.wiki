# 📱 Android App Development

OurHomeApp is the native Android companion for OurHome, developed with Kotlin and Jetpack Compose. It brings household tasks, shopping lists, inventory stock, NFC tag interactions, and lock-screen safe push notifications to Android devices.

---

### ⚡ At a glance

| Attribute | Specification | Notes |
| --- | --- | --- |
| **Language & Tooling** | Kotlin 2.4, Gradle 9.8, Android Gradle Plugin 9.4 | Versions in `gradle/libs.versions.toml`. |
| **UI Framework** | Jetpack Compose (Material 3) | Modern declarative UI, dynamic Material You theming. |
| **Minimum SDK** | API 31 (Android 12) | Required for runtime notification authentication locks. |
| **Target SDK** | API 37 | Latest Android platform capabilities. |
| **Networking** | OkHttp 5, kotlinx.serialization | Session cookies (kept in a persistent cookie jar), JSON parsing. |
| **Background Work** | Android WorkManager | Hourly reminder poll and expedited push-sync execution. |
| **Instant Alerts** | Firebase Cloud Messaging (FCM) | Optional content-free push notification triggers. |
| **Location** | Google Play services location, MapLibre (OpenGL build) | Geofences for presence and store reminders, a `location` foreground service for live checks, and the Map screen with OpenStreetMap tiles. |

**On this page:** [Local environment setup](#local-environment-setup) · [Architecture & code organization](#architecture--code-organization) · [Building, running & testing](#building-running--testing) · [Critical development rules](#critical-development-rules)

---

## Local environment setup

### Prerequisites
1. **Android Studio**: Install the latest stable version of Android Studio (includes JDK 17 and the Android SDK).
2. **Physical test device**: Recommended for testing NFC tag interactions (the Android Emulator cannot read or write physical NFC stickers).
3. **Running OurHome server**: a development or production OurHomeWeb, and an account on it. The app only talks to the server's API.

> [!TIP]
> **Just want the app on your phones?** You don't need Android Studio: the web server's deploy script can build it for you (answer yes to **"Build the Android app here?"**) and everyone downloads it from **Profile → Android app**. See [Installation](Installation#the-android-app). This page is for changing the app's code.

### Step 1: Clone the repository
```bash
git clone https://github.com/EOSOClub/OurHomeApp.git
cd OurHomeApp
```

### Step 2: Configure private development settings
The app uses a gitignored `settings.yml` file to store private local defaults. Create it from the template:

```bash
cp settings.example.yml settings.yml
```

Edit `settings.yml` (the build reads it, so rebuild after a change):
```yaml
server:
  # Your OurHomeWeb server, built in as the default address. Blank = the
  # sign-in screen asks for it (it can always be changed there under Server).
  url: http://192.168.1.50:3000

app:
  # The installed app id (Android package name). Blank = com.eosoclub.ourhome.
  # For instant alerts it must match the package name in your Firebase project.
  # Changing it installs a separate app: uninstall the old one, sign in again.
  id:
```

Only the installed id changes with `app.id`; the source code stays in the `com.eosoclub.ourhome` package.

> [!TIP]
> **Automatic HTTP security configuration**: If `server.url` uses an unencrypted `http://` address (for home-network testing), Gradle dynamically generates a `network_security_config.xml` that permits cleartext traffic strictly for that specific hostname while keeping all other traffic secure.

### Step 3: Optional Firebase push setup
If testing instant push notifications:
1. Set `app.id` in `settings.yml` to match the package name registered in your Firebase project.
2. Place your downloaded `google-services.json` inside the module directory (without it the app still builds and works, just without instant alerts):
   ```text
   OurHomeApp/
   ├── settings.yml
   └── OurHomeApp/
       ├── google-services.json   <-- Place here (gitignored)
       └── build.gradle.kts
   ```

---

## Architecture & code organization

```mermaid
flowchart TD
    subgraph UI["UI Layer (Jetpack Compose)"]
        Nav["Navigation & Tabs"]
        Screens["HomeScreen, DashboardScreen, TasksScreen, BillsScreen, …"]
        Sheets["ScanSheet, TaskEditor"]
    end

    subgraph ViewModel["State Layer (Lifecycle & Coroutines)"]
        VMs["DashboardViewModel, TasksViewModel, ScanViewModel, …"]
        StateFlow["StateFlow & UiState"]
    end

    subgraph Data["Data & Network Layer"]
        Session["SessionManager (Cookies & Auth)"]
        API["ApiClient (OkHttp & Kotlinx.Serialization)"]
    end

    subgraph Hardware["System & Hardware Services"]
        Nfc["NfcScans (incl. TagWriter)"]
        Push["PushMessagingService (Push.kt, FCM)"]
        Work["RequestReminders (WorkManager)"]
        Notifications["QuickScanNotifier & LockScreen Rules"]
    end

    UI --> ViewModel
    ViewModel --> Data
    Hardware --> Data
    Hardware --> UI
```

### Module and package structure
All source code lives under `OurHomeApp/src/main/java/com/eosoclub/ourhome/`:

| Package | Purpose |
| --- | --- |
| `ui/` | Composable screens (each with its ViewModel), shared components (`Common.kt`, `Editors.kt`) and the theme. |
| `data/` | `ApiClient`, models, session and cookies, app settings, in-app updates, and the rules mirrored from the web (`Permissions.kt`, `Features.kt`, `Places.kt`, `TaskPoints.kt`, `ProfileStyle.kt`, `RequestAttention.kt`). |
| `nfc/` | Tag reading and writing (`NfcScans.kt`, with `TagWriter` inside), tag ids (`TagIds.kt`), and `QuickScanActivity` (handles scans with the app closed). |
| `notifications/` | The hourly WorkManager check (`RequestReminders`, which also drives the deadline, household, bug-report and app-update alerts), the FCM listener (`Push.kt`), the quick-scan notification, and the lock-screen rules (`LockScreen.kt`). |
| `location/` | `Geofences.kt`: one geofence per map place (2-minute dwell for arriving, exit at once), reports through WorkManager, the store reminder, and re-registering after a reboot or update. `LiveChecks.kt`: `LiveCheckService`, the foreground service a live check runs in. The models and pure rules are in `data/Location.kt`; the Map screen is `ui/MapScreen.kt`. |

Unit tests live in `OurHomeApp/src/test/` (`data`, `nfc`, `ui`).

---

## Building, running & testing

### Building from the command line
You can compile and test the app using the Gradle wrapper without opening Android Studio:

```bash
# Run unit test suites
./gradlew testDebugUnitTest

# Assemble a debug APK
./gradlew assembleDebug

# Install debug build directly onto a connected USB / Wi-Fi device
./gradlew installDebug
```

### Testing NFC tag dispatch with ADB
If you don't have NFC tags to hand, you can send the same intent with the Android Debug Bridge (ADB). The app falls back to the intent's URI when there's no real tag, so this exercises the scan flow (not tag writing):

```bash
# Simulate scanning an inventory consumable tag
adb shell am start -a android.nfc.action.NDEF_DISCOVERED -d "ourhome://tag/pantry_coffee"

# Simulate scanning a Home Assistant legacy tag
adb shell am start -a android.nfc.action.NDEF_DISCOVERED -d "https://www.home-assistant.io/tag/123e4567-e89b-12d3-a456-426614174000"
```

---

## Critical development rules

### 1. Keep the mirrored rules in sync
`data/Permissions.kt` mirrors `src/lib/permissions.ts` in the web repository, and the same goes for `Features.kt`, `Places.kt`, `TaskPoints.kt`, `ProfileStyle.kt` and `RequestAttention.kt` (see [Contributing](Contributing#synchronization-with-the-android-app)). The app only uses them to hide controls and show numbers; the server enforces the real rules. Change both sides together.

Remember that people update the app when they choose to, so the server must keep working with older app builds.

### 2. Lock-screen safety guarantees
Every notification displayed by OurHomeApp must uphold user privacy:
- Notifications with private details must be created with `lockScreenSafe(...)`: `VISIBILITY_PRIVATE` plus a public version with a general title and "Unlock to see details". Android shows that public version on a secure lock screen only when the user has turned off **Show sensitive content** (it's on by default), so the user docs point people to that setting.
- Any notification action that changes server data (today: the quick-scan **−1**, **Amount…** and **Add to list**, and **Stop** on a live check) must set `.setAuthenticationRequired(true)` so it can't run from a locked device.
- Tapping a notification opens `MainActivity`, which must never use `showWhenLocked`, `turnScreenOn` or `requestDismissKeyguard`.

### 3. Release builds and signing
Release APKs built by the web server's deploy script (in Docker, `docker.example/android/Dockerfile`) are signed using these environment variables. Without `OURHOME_KEYSTORE`, a release build is unsigned:
- `OURHOME_KEYSTORE`: Path to the release `.jks` keystore.
- `OURHOME_KEYSTORE_PASSWORD`: Keystore password.
- `OURHOME_KEY_ALIAS`: Key alias name (defaults to `ourhome`).
- `OURHOME_KEY_PASSWORD`: Key password (defaults to the keystore password).
- `OURHOME_VERSION_CODE` and `OURHOME_VERSION_NAME`: the version (defaults `1` and `0.1.0`). Android only installs an update with a higher version code, signed with the same key.

---

Back to [Home](Home)
