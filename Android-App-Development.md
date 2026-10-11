# 📱 Android App Development

OurHomeApp is the native Android companion for OurHome, developed with Kotlin and Jetpack Compose. It brings household tasks, shopping lists, inventory stock, NFC tag interactions, and lock-screen safe push notifications to Android devices.

---

### ⚡ At a glance

| Attribute | Specification | Notes |
| --- | --- | --- |
| **Language & Tooling** | Kotlin 2.4, Gradle 9 | Built-in AGP Kotlin compilation. |
| **UI Framework** | Jetpack Compose (Material 3) | Modern declarative UI, dynamic Material You theming. |
| **Minimum SDK** | API 31 (Android 12) | Required for runtime notification authentication locks. |
| **Target SDK** | API 37 | Latest Android platform capabilities. |
| **Networking** | OkHttp 4, kotlinx.serialization | Session authentication, JSON parsing. |
| **Background Work** | Android WorkManager | Hourly reminder poll and expedited push-sync execution. |
| **Instant Alerts** | Firebase Cloud Messaging (FCM) | Optional content-free push notification triggers. |

---

## Local environment setup

<!-- IMAGE PLACEHOLDER: android-dev-studio-overview.png -->
> 📷 **Image Placeholder: `android-dev-studio-overview.png`**  
> *Android Studio IDE showing project structure, Jetpack Compose preview, and device logcat output.*

### Prerequisites
1. **Android Studio**: Install the latest stable version of Android Studio (includes JDK 17 and the Android SDK).
2. **Physical test device**: Recommended for testing NFC tag interactions (the Android Emulator cannot read or write physical NFC stickers).
3. **Running OurHome server**: An active development or production instance of OurHomeWeb.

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

Edit `settings.yml` to specify your development server address:
```yaml
app:
  # The installed package name. Matches Firebase if testing push alerts.
  id: com.eosoclub.ourhome

server:
  # Default address pre-filled on the sign-in screen.
  # Can be a local LAN address or public domain.
  url: http://192.168.1.50:3000
```

> [!TIP]
> **Automatic HTTP security configuration**: If `server.url` uses an unencrypted `http://` address (for home-network testing), Gradle dynamically generates a `network_security_config.xml` that permits cleartext traffic strictly for that specific hostname while keeping all other traffic secure.

### Step 3: Optional Firebase push setup
If testing instant push notifications:
1. Set `app.id` in `settings.yml` to match the package name registered in your Firebase project.
2. Place your downloaded `google-services.json` inside the module directory:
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
        Screens["HomeScreen, TasksScreen, BillsScreen"]
        Sheets["ScanSheet, TaskEditorDialog"]
    end

    subgraph ViewModel["State Layer (Lifecycle & Coroutines)"]
        VMs["HomeViewModel, ScanViewModel, TasksViewModel"]
        StateFlow["StateFlow & UiState"]
    end

    subgraph Data["Data & Network Layer"]
        Session["SessionManager (Cookies & Auth)"]
        API["ApiClient (OkHttp & Kotlinx.Serialization)"]
    end

    subgraph Hardware["System & Hardware Services"]
        Nfc["NfcScans & TagWriter"]
        Push["PushMessagingService (FCM)"]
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
| `ui/` | Composable screens, reusable Material 3 components, theme palettes, and ViewModels. |
| `data/` | Data classes, DTOs, API client interfaces, and permission matrices. |
| `nfc/` | NFC tag reading (`NfcScans`), tag writing (`TagWriter`), and dispatch handlers (`QuickScanActivity`). |
| `notifications/` | WorkManager workers (`RequestReminders`), FCM listener (`PushMessagingService`), and lock-screen guards (`LockScreen.kt`). |

---

## Building, running & testing

<!-- IMAGE PLACEHOLDER: android-dev-compose-preview.png -->
> 📷 **Image Placeholder: `android-dev-compose-preview.png`**  
> *Jetpack Compose interactive UI preview showing the task list card and Material 3 bottom navigation.*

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
If you do not have physical NFC tags available, you can simulate tag dispatch intents using the Android Debug Bridge (ADB):

```bash
# Simulate scanning an inventory consumable tag
adb shell am start -a android.nfc.action.NDEF_DISCOVERED -d "ourhome://tag/pantry_coffee"

# Simulate scanning a Home Assistant legacy tag
adb shell am start -a android.nfc.action.NDEF_DISCOVERED -d "https://www.home-assistant.io/tag/123e4567-e89b-12d3-a456-426614174000"
```

---

## Critical development rules

### 1. Permission matrix synchronization
The permission matrix in `data/Permissions.kt` must remain in exact synchronization with `src/lib/permissions.ts` in the web application repository. When adding new roles, actions, or default access rules, ensure both files are updated together.

### 2. Lock-screen safety guarantees
Every notification displayed by OurHomeApp must uphold user privacy:
- Notifications must be created with `lockScreenSafe(...)`, masking private titles and hiding details behind "Unlock to see details".
- Any notification action that mutates server data (such as `-1`, custom amount entry, or task completion) must set `.setAuthenticationRequired(true)` so it cannot be invoked from a locked device without biometric or PIN verification.

### 3. Release builds and signing
Production release APKs compiled by the web server's deployment script are signed using environment variables:
- `OURHOME_KEYSTORE`: Path to the release `.jks` keystore.
- `OURHOME_KEYSTORE_PASSWORD`: Keystore password.
- `OURHOME_KEY_ALIAS`: Key alias name (defaults to `ourhome`).
- `OURHOME_KEY_PASSWORD`: Key password.
- `OURHOME_VERSION_CODE` and `OURHOME_VERSION_NAME`: Incremented build metadata.

---

**Next:** [MongoDB](MongoDB) · Back to [Home](Home)
