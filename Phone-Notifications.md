# 🔔 Phone Notifications

The [Android app](Android-App) tells you about tasks, requests, low stock and bills on your phone. Out of the box it checks your server about once an hour. If whoever runs your server sets up instant alerts (free, using Google's Firebase), alerts arrive within seconds instead, and your household's details still never pass through Google.

> [!NOTE]
> **Just using OurHome?** You only need the first few sections. Everything from [Setting up instant push alerts](#setting-up-instant-push-alerts-firebase) down is for whoever runs the server.

---

### ⚡ At a glance

| Feature | Details |
| --- | --- |
| **Delivery methods** | Instant push via Firebase Cloud Messaging (FCM) or hourly WorkManager background check. |
| **Privacy guarantee** | Google receives zero task names, amounts, or personal data. Push payloads are content-free wake-up signals. |
| **Lock-screen safety** | Details are hidden on locked devices; actions modifying data require fingerprint or PIN unlock. |
| **Android channels** | Separate notification types for Requests, Tag scans, Household reminders, Maintenance deadlines, Bug reports and App updates, each switchable in Android's settings. |
| **Battery footprint** | No always-on connection; the app wakes up briefly to check. |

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
When Firebase is set up, notifications arrive within seconds. The server sends a wake-up signal when a task becomes yours, a request is made, changed, accepted, finished or withdrawn, a bug report comes in, a new app version is ready, or the 15-minute check creates a new reminder (overdue task, low or running-out stock, bill due). Your phone then checks straight away and alerts you if there's something new for you.

The hourly check keeps running too, as a backup and to repeat reminders about requests still waiting for you.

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
- **Protected actions**: The only notification buttons that change anything are the NFC [quick notification](Scanning-NFC-Tags#2-quick-notification-notify) buttons (**−1**, **Amount…**, **Add to list**), and each one asks you to unlock your phone first.
- **No lock bypass**: Tapping any notification opens the app normally and requires your device lock credentials first.

---

## Notification channels

OurHome registers separate Android Notification Channels, giving you complete control over how each type of alert behaves in your phone's system settings:

<!-- IMAGE PLACEHOLDER: push-android-notification-channels.png -->
> 📷 **Image Placeholder: `push-android-notification-channels.png`**  
> *Android System App Notification Settings screen showing granular channel toggles for Requests, Tag Scans, Household Reminders, and Deadlines.*

| Channel ID | Channel Name | Importance | Description |
| --- | --- | --- | --- |
| `requests` | **Requests** | Default | A request is waiting for you to accept (or, if you have Approve, to mark added). Repeats about once an hour until you've dealt with it. |
| `tag_scans` | **Tag scans** | High (pops up) | The quick-action notification after scanning an NFC tag set to **Quick notification**. |
| `household_reminders` | **Household reminders** | Default | Everything under your bell: overdue tasks, **Your turn**, low or running-out stock, and bills coming due. Alerts once per new reminder. |
| `deadlines` | **Maintenance deadlines** | Default | For a maintenance request you accepted: when it's due tomorrow, due today, then once a day while overdue. The person who asked gets one alert when it goes overdue. |
| `bug_reports` | **Bug reports** | Default | For the Head of House, when someone sends a bug report. |
| `app_updates` | **App updates** | Default | A newer version of the app is ready on your server. |

To turn a type off or make it silent: Android **Settings → Apps → Our Home → Notifications**.

---

## Setting up instant push alerts (Firebase)

Setting up Firebase Cloud Messaging is optional, free, and does not require a paid Google Cloud account.

### Automated setup via deploy script
The simplest way to configure instant alerts is the deploy script's settings walkthrough, run in the web app's `docker/` folder (see [Installation](Installation)):
```bash
./deploy.sh -s
```
On Windows PowerShell: `.\deploy.ps1 -Setup`.

Answer **yes** when asked about instant alerts. The script asks for your app id, links each Firebase page you need, waits while you create things, takes the server key file, checks it, and stores it. If the deploy script also builds the Android app for you, it builds it with Firebase included; otherwise it prints what to put in the app's settings.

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
2. From another account, send that person a maintenance request (or make a movie request, if they're the Head of House).
3. Their phone should alert within a few seconds. The server log shows a line like `[push] sync (request): 1/1 device(s) reached`.

Signing out of the app removes that phone from the server. If someone else signs in on the same phone, it moves to their account.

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

- **Unrestricted battery setting**: Open Android **Settings → Apps → Our Home → Battery**, and select **Unrestricted**. This also helps the hourly check run on time.
- **Background data**: Make sure background data is allowed for the app.
- **Still late?** Without instant alerts, the hourly check can be held back for a while when the phone is idle (Android's power saving). Instant alerts are the fix.

---

**Next:** [Self-hosting Overview](Self-hosting-Overview) · Back to [Home](Home)
