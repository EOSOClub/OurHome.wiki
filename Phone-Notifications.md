# 🔔 Phone Notifications

OurHome keeps you informed about tasks, requests, low inventory, and bills on your Android device. It uses a privacy-first push architecture that delivers alerts within seconds while keeping your private household data entirely off third-party servers.

---

### ⚡ At a glance

| Feature | Details |
| --- | --- |
| **Delivery methods** | Instant push via Firebase Cloud Messaging (FCM) or hourly WorkManager background check. |
| **Privacy guarantee** | Google receives zero task names, amounts, or personal data. Push payloads are content-free wake-up signals. |
| **Lock-screen safety** | Details are hidden on locked devices; actions modifying data require fingerprint or PIN unlock. |
| **Android channels** | Granular system channels for Requests, Tag scans, Household reminders, Deadlines, Bugs, and Updates. |
| **Battery footprint** | Zero persistent background sockets; negligible battery impact. |

---

## Two-tier notification architecture

<!-- IMAGE PLACEHOLDER: push-notification-shade.png -->
> 📷 **Image Placeholder: `push-notification-shade.png`**  
> *The Android notification shade displaying grouped household reminders, request notifications, and quick action tags.*

OurHome provides two complementary synchronization mechanisms:

```mermaid
flowchart TD
    subgraph ServerSide["OurHome Server"]
        Event["Household Event (Task, Bill, Request)"]
        Sweep["15-Minute Sweep Engine"]
        FCM_Sender["FCM HTTP v1 Client"]
    end

    subgraph GoogleCloud["Google Firebase Cloud"]
        Wakeup["Content-Free Wakeup Signal<br/><code>{ type: 'sync', reason: 'request' }</code>"]
    end

    subgraph AndroidDevice["Android Phone"]
        FCM_Receiver["PushMessagingService"]
        WorkMgr["WorkManager (Hourly Fallback)"]
        LocalFetcher["Direct Authenticated API Fetch"]
        SystemTray["Lock-Screen Safe Notification"]
    end

    Event --> FCM_Sender
    Sweep --> FCM_Sender
    FCM_Sender -->|Device Token Only| Wakeup
    Wakeup -->|Instant Push| FCM_Receiver
    FCM_Receiver --> LocalFetcher
    WorkMgr -->|Hourly Poll| LocalFetcher
    LocalFetcher -->|Fetch Details Directly| ServerSide
    LocalFetcher --> SystemTray
```

### 1. Hourly background poll (Default fallback)
Out of the box without any third-party configuration, the Android companion app schedules an hourly background job using Android WorkManager. Once an hour, the app checks your server for unread reminders, awaiting requests, or approaching deadlines and updates your notification shade.

### 2. Instant push alerts (Firebase Cloud Messaging)
When Firebase is enabled, notifications arrive within seconds. Whenever someone assigns you a task, accepts a maintenance request, logs a bug report, or the server's 15-minute sweep generates an overdue reminder, the server pushes an immediate wake-up signal to your phone.

---

## Privacy-first architecture

Unlike most cloud services that send message contents, usernames, and sensitive task descriptions through external push networks, OurHome protects your privacy by design:

- **What passes through Google**: Only a content-free JSON payload `{ type: "sync", reason: "request" }` and an anonymous device registration token.
- **What stays strictly on your server**: All names, amounts, task titles, inventory items, and request descriptions never touch Google.
- **Local assembly**: When your phone receives the wake-up ping, it contacts your self-hosted server directly over your encrypted connection, retrieves the unread items, and builds the notification locally on your device.

---

## Lock-screen security

<!-- IMAGE PLACEHOLDER: push-lock-screen-privacy.png -->
> 📷 **Image Placeholder: `push-lock-screen-privacy.png`**  
> *Side-by-side comparison of a notification on a locked screen showing generic placeholder text vs. unlocked screen showing full task details.*

All notifications created by OurHome adhere to strict device security standards:

- **Private visibility**: Notifications are configured with `VISIBILITY_PRIVATE`. When your phone is locked with a PIN, pattern, or biometrics, Android displays only generic titles such as `Household reminder` or `A request is waiting for you` alongside `Unlock to see details`.
- **Protected actions**: Every interactive button that mutates data (such as deducting stock from an NFC scan or completing a task) requires device authentication (`setAuthenticationRequired(true)`). Tapping an action on a locked screen prompts you to unlock your phone before the request is processed.
- **No lock bypass**: Tapping any notification opens the app normally and requires your device lock credentials first.

---

## Notification channels

OurHome registers separate Android Notification Channels, giving you complete control over how each type of alert behaves in your phone's system settings:

<!-- IMAGE PLACEHOLDER: push-android-notification-channels.png -->
> 📷 **Image Placeholder: `push-android-notification-channels.png`**  
> *Android System App Notification Settings screen showing granular channel toggles for Requests, Tag Scans, Household Reminders, and Deadlines.*

| Channel ID | Channel Name | Importance | Description |
| --- | --- | --- | --- |
| `requests` | **Requests** | Default | Reminders while a household request is waiting for you to accept or review. |
| `tag_scans` | **Tag scans** | High (Heads-up) | Instant action notification when scanning an inventory NFC tag configured for quick actions. |
| `household_reminders` | **Household reminders** | Default | Overdue tasks, low stock warnings, and bills coming due from the server's 15-minute automated sweep. |
| `deadlines` | **Maintenance deadlines** | Default | Alerts as an assigned maintenance request's committed due date approaches or becomes overdue. |
| `bug_reports` | **Bug reports** | Default | Alerts for household administrators when a member submits a new bug report. |
| `app_updates` | **App updates** | Default | Notifies household members when a newer APK build is available on the server. |

---

## Setting up instant push alerts (Firebase)

Setting up Firebase Cloud Messaging is optional, free, and does not require a paid Google Cloud account.

### Automated setup via deploy script
The simplest way to configure instant alerts is using the deployment setup script in the web repository:
```bash
./deploy.sh -s
```
Select **yes** when prompted for instant alerts. The script guides you through creating your Firebase project, prompts for your custom app package name, and configures the credentials automatically.

---

### Manual step-by-step setup

#### 1. Choose your application ID
Select a unique Android package identifier for your household, such as `com.yourfamily.ourhome` (using lowercase letters and dots).

#### 2. Create your Firebase project
1. Visit the [Firebase Console](https://console.firebase.google.com/) and click **Create a project**.
2. Give your project a name (you can disable Google Analytics).
3. Inside your new project, click **Add app → Android**.
4. In **Android package name**, enter the exact application ID you chose in Step 1 (e.g., `com.yourfamily.ourhome`).
5. Click **Register app** and download the `google-services.json` file.

#### 3. Place `google-services.json` in the Android app build
In the OurHomeApp project:
1. Copy `settings.example.yml` to `settings.yml` in the root of the app repository:
   ```yaml
   app:
     id: com.yourfamily.ourhome
   ```
2. Place your downloaded `google-services.json` file inside the `OurHomeApp/OurHomeApp/` module folder.
3. Build and install the app (`./gradlew installDebug` or compile a release APK).

#### 4. Configure the server service account
1. In the Firebase Console, go to **Project settings → Service accounts**.
2. Click **Generate new private key** and download the resulting JSON file. Treat this file like a secret password.
3. Base64 encode the JSON file onto a single string:
   - **Linux / macOS**:
     ```bash
     base64 -w0 service-account.json
     ```
   - **Windows PowerShell**:
     ```powershell
     [Convert]::ToBase64String([IO.File]::ReadAllBytes("service-account.json"))
     ```
4. Add the encoded string to your server's `.env` configuration:
   ```env
   FIREBASE_SERVICE_ACCOUNT=ewogICJ0eXBlIjogInNlcnZpY2VfYWNjb3VudCIs...
   ```
5. Restart your OurHome web container.

---

## Verifying & troubleshooting push delivery

Once configured, verify the connection:
1. Open the OurHome app on your phone and sign in. The app registers its device token with your server.
2. From another device or browser, create a request or assign a task to your account.
3. Your phone should alert within a few seconds.

### Server log diagnostic table

| Server log message | Cause & Solution |
| --- | --- |
| `[push] sync (request): 1/1 device(s) reached` | **Success**: The push was delivered to Firebase and routed to your device. |
| No `[push]` lines appearing | `FIREBASE_SERVICE_ACCOUNT` is unset, or the user account has no registered mobile device. |
| `FIREBASE_SERVICE_ACCOUNT is not valid JSON…` | The environment variable was truncated or improperly base64-encoded. Re-encode the JSON file and paste again. |
| `token exchange failed (400/401)` | The private key was revoked or deleted in Firebase Console. Generate a fresh key. |
| `0/1 device(s) reached` and `FCM send failed (403)` | The server key comes from a different Firebase project than the `google-services.json` file used in the mobile build. |
| App build error: `No matching client found for package name` | The `app.id` in `settings.yml` does not match the package name declared in `google-services.json`. |
| `dead token(s) removed` | Normal operation: an older installation was uninstalled or had its app storage wiped. |

---

## Battery optimization tips

Certain phone manufacturers (such as Samsung, Xiaomi, and OnePlus) employ aggressive battery optimization engines that can kill background processes and delay incoming push wake-ups:

- **Unrestricted battery setting**: Open Android **Settings → Apps → OurHome → Battery**, and select **Unrestricted**.
- **Background data**: Ensure **Allow background data usage** is enabled in the app's data settings.
- **Doze recovery**: If a push is slightly delayed during deep Doze, the high-priority FCM flag wakes the phone as soon as device movement or screen activity is detected.

---

**Next:** [Self-hosting Overview](Self-hosting-Overview) · Back to [Home](Home)
