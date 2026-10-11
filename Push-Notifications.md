# 🔔 Instant Phone Alerts (Push Notifications)

OurHome can wake the Android app instantly using Google's Firebase Cloud Messaging (FCM HTTP v1). Without it, the app checks about once an hour. With it, when a task becomes someone's, a request changes, a bug report comes in, a new app version is built, or the 15-minute check creates a new reminder, the right phones alert within seconds. This page is the technical setup reference; for what people see, see [Phone Notifications](Phone-Notifications).

---

### ⚡ At a glance

| Attribute | Details |
| --- | --- |
| **Messaging protocol** | Firebase Cloud Messaging HTTP v1 REST API (`https://fcm.googleapis.com/v1/projects/{project_id}/messages:send`). |
| **Authentication mechanism** | In-process RFC 7523 RSA-SHA256 JWT assertion exchanged for Google OAuth2 access tokens. |
| **Privacy guarantee** | Content-free data-only payload: `{ type: "sync", reason: "request" }`. Zero personal data, task names, or amounts pass through Google. |
| **Delivery priority** | Android high-priority data messages with a 3600-second time-to-live (TTL). |
| **Delivery fallback** | The app's hourly WorkManager check keeps running either way (it also repeats reminders for requests still waiting). |
| **Server configuration** | `FIREBASE_SERVICE_ACCOUNT` environment variable containing base64-encoded Google service account JSON. |
| **App configuration** | `google-services.json` placed in the Android app module folder matching your custom package ID. |
| **Service cost** | 100% free with unlimited message volume. |

---

## Zero-content privacy architecture

<!-- IMAGE PLACEHOLDER: fcm-architecture-data-flow.png -->
> 📷 **Image Placeholder: `fcm-architecture-data-flow.png`**  
> *End-to-end communication diagram comparing third-party cloud data flows with OurHome's local content-free wake-up architecture.*

Unlike conventional cloud platforms that transmit private household messages, usernames, and chore lists through third-party push servers, OurHome isolates all personal data on your self-hosted server:

```mermaid
flowchart TD
    subgraph SelfHosted["🏠 Self-Hosted Server (Private Network)"]
        Event["Household Event / 15-Min Sweep"] --> PushService["pushService.ts: Resolve Audience"]
        PushService --> TokenLookup[("PushDevice Collection<br/>Query User Device Tokens")]
        TokenLookup --> FCMSender["fcm.ts: In-Process HTTP v1 Client"]
    end

    subgraph GoogleFCM["☁️ Google Firebase Cloud"]
        FCMSender -->|OAuth2 Bearer Token| FCM_API["FCM v1 Send Endpoint"]
        FCM_API --> Wakeup["Content-Free Wake-up Signal<br/><code>{ type: 'sync', reason: 'reminder' }</code>"]
    end

    subgraph UserPhone["📱 User Android Device"]
        Wakeup -->|High-Priority Push| PushServiceMobile["PushMessagingService"]
        PushServiceMobile -->|Authenticated Fetch| LocalAPI["The app's normal check<br/>(notifications, requests, …)"]
        LocalAPI --> NotificationEngine["Local Notification Builder"]
        NotificationEngine --> Shade["Android System Notification Shade<br/>(Lock-screen rules applied locally)"]
    end

    LocalAPI -.->|Encrypted TLS| SelfHosted
```

### What Google sees vs. what stays private
* **What passes through Google**: Only an anonymous FCM device registration token and a minimal JSON data block:
  ```json
  {
    "type": "sync",
    "reason": "reminder"
  }
  ```
* **What stays strictly on your server**: Member names, chore descriptions, grocery item quantities, monetary balances, bill amounts, and media request titles never touch Google servers.
* **Local construction**: When your Android phone receives the wake-up ping, it contacts your OurHome server directly over your encrypted connection, retrieves pending items, and generates the notification locally.

---

## Step-by-step setup guide

Setting up instant push alerts requires configuring both your OurHome server and your custom Android app build.

### Automated setup via deploy script
The simplest way to configure Firebase is using the deployment setup script in the web repository:
```bash
./deploy.sh -s
```
*(On Windows PowerShell, run `.\deploy.ps1 -Setup`)*

Select **yes** when prompted for instant alerts. The script guides you through each step, checks your service account key, and prints configuration details for your mobile build.

---

### Manual step-by-step setup

<!-- IMAGE PLACEHOLDER: fcm-console-service-account.png -->
> 📷 **Image Placeholder: `fcm-console-service-account.png`**  
> *Google Firebase Console showing Project Settings, Android app registration, and Service Account private key generation.*

#### 1. Choose your application ID
Android applications require a unique reverse-domain package identifier. Select an identifier for your household, such as `com.yourfamily.ourhome` (using lowercase alphanumeric characters and dots).

> [!NOTE]
> Do not rename any Kotlin or Java source folders. OurHomeApp's internal codebase remains in `com.eosoclub.ourhome`; only the installed application ID changes.

#### 2. Create your Firebase project
1. Navigate to the [Google Firebase Console](https://console.firebase.google.com/) and click **Create a project**.
2. Enter a project name (e.g., `OurHome-Household`).
3. You can disable **Google Analytics for this project** since OurHome does not track user metrics.
4. Click **Create project**.

#### 3. Register your Android app
1. On the project overview page, click the **Android** icon to add an Android application.
2. In **Android package name**, enter the exact application ID you chose in Step 1 (e.g., `com.yourfamily.ourhome`).
3. App nickname is optional; leave the **Debug signing certificate SHA-1** blank.
4. Click **Register app**.
5. Download the `google-services.json` configuration file to your computer.

#### 4. Configure the Android companion app
In your local clone of the `OurHomeApp` repository:
1. Copy `settings.example.yml` to `settings.yml` in the root of the repository:
   ```yaml
   app:
     id: com.yourfamily.ourhome
   ```
2. Move the downloaded `google-services.json` file into the app module directory:
   ```text
   OurHomeApp/
   ├── settings.yml
   └── OurHomeApp/
       ├── google-services.json   <-- Place file here
       ├── build.gradle.kts
       └── src/
   ```
3. Compile and install the app on your device:
   ```bash
   ./gradlew installDebug
   ```

#### 5. Generate the server service account private key
1. Return to the Firebase Console, click the gear icon next to Project Overview, and select **Project settings**.
2. Select the **Service accounts** tab.
3. Verify that the **Firebase Admin SDK** configuration is selected, then click **Generate new private key**.
4. Confirm by clicking **Generate key**. A JSON file containing your private credentials will download to your computer.

> [!CAUTION]
> **Keep your key secret**: This private key permits sending push messages to all registered installations of your app. Store it securely and never commit it to public version control.

#### 6. Configure the server environment variable
Encode the JSON file onto a single base64 string so it fits cleanly into environment configuration files:

* **Linux / macOS**:
  ```bash
  base64 -w0 service-account.json
  ```
* **Windows PowerShell**:
  ```powershell
  [Convert]::ToBase64String([IO.File]::ReadAllBytes("service-account.json"))
  ```

Copy the resulting base64 string and paste it into your server's `.env` file:
```env
# Production Firebase service account key (base64-encoded JSON)
FIREBASE_SERVICE_ACCOUNT=ewogICJ0eXBlIjogInNlcnZpY2VfYWNjb3VudCIs...

# Keep empty during local development to disable push dispatch
DEV_FIREBASE_SERVICE_ACCOUNT=
```

#### 7. Restart the OurHome web container
Apply the configuration changes:
```bash
./deploy.sh --no-build
```

---

## Device registration & token lifecycle

OurHome manages mobile device tokens automatically through dedicated server endpoints:

```mermaid
sequenceDiagram
    autonumber
    actor User as Household Member
    participant Phone as Android App
    participant Server as OurHome Server
    participant DB as MongoDB (PushDevice)

    User->>Phone: Signs in with account
    Phone->>Phone: Firebase retrieves device token
    Phone->>Server: POST /api/push/devices { token }
    Server->>DB: Upsert PushDevice (token, userId, householdId)
    DB-->>Server: Stored successfully
    Server-->>Phone: HTTP 200 { pushEnabled: true }

    Note over Phone,Server: Device is now registered for instant alerts

    User->>Phone: Signs out of account
    Phone->>Server: POST /api/push/devices/delete { token }
    Server->>DB: Delete PushDevice where token and userId match
    Server-->>Phone: HTTP 200 OK
```

### Transparent device transfer
If a family member signs in to OurHome on a phone previously used by someone else, the database upsert logic automatically updates the `userId` associated with the token. Push notifications immediately route to the new account without orphaned records.

### Automated dead token pruning
When someone uninstalls the app or clears its data, Google stops accepting its token and answers `404 UNREGISTERED` (or an equivalent error). OurHome then deletes that token from the `PushDevice` collection, logging `dead token(s) removed`.

---

## Audience routing matrix

When something happens, `pushService.pushSync` works out whose phones to wake (a `PushAudience`):

| Trigger Event | Reason Code | Who Receives the Wake-up |
| --- | :---: | --- |
| **A task becomes someone's** (assigned, their turn, new cycle) | `task` | That person (not whoever caused it). |
| **A request is made, changed, accepted, finished or withdrawn** | `request` | The requester and the assignee (and, after a reassignment, the previous assignee). For movie/TV requests: everyone with the Requests **Approve** permission. |
| **Bug report filed** | `bug_report` | Everyone with the `bugs:manage` permission (the Head of House). |
| **New app version built** | `app_update` | Every registered phone on the server. |
| **New reminder from the 15-minute check** | `reminder` | The reminder's audience: the people tied to it plus that page's managers. |

Waking a phone doesn't always mean an alert: the phone checks for itself and only alerts about something new for that person.

---

## Verification & diagnostic logs

<!-- IMAGE PLACEHOLDER: fcm-server-log-diagnostics.png -->
> 📷 **Image Placeholder: `fcm-server-log-diagnostics.png`**  
> *Docker container logs showing successful push dispatch messages and token cleanup notices.*

To confirm that push notifications are functioning properly:
1. Open the OurHome app on your Android device and sign in.
2. From **another account**, send that person a maintenance request, or assign them a task. (Changes you make yourself don't alert you.)
3. Their phone should alert within a few seconds.
4. Check your server container logs:
   ```bash
   docker compose logs -f web | grep push
   ```

### Diagnostic reference table

| Log Output | Cause | Action Required |
| --- | --- | --- |
| `[push] sync (request): 1/1 device(s) reached` | **Success**: The wake-up signal was received by Firebase and routed to your phone. | None; working as expected. |
| `[push] sync (reminder): 2/2 device(s) reached, 1 dead token(s) removed` | **Success**: Active devices alerted; stale uninstalled device cleaned up. | Normal automated maintenance. |
| No `[push]` log entries appear | `FIREBASE_SERVICE_ACCOUNT` is unset, or the target user has no registered phone token. | Sign in to the mobile app; verify environment variables. |
| `[push] FIREBASE_SERVICE_ACCOUNT is not valid JSON...` | The environment variable was truncated or malformed during base64 encoding. | Re-encode the `service-account.json` file and verify no trailing linebreaks were added. |
| `token exchange failed (400/401)` | The Google private key was deleted or revoked in Firebase Console. | Generate a fresh private key in Firebase Console and re-encode. |
| `0/1 device(s) reached` and `FCM send failed (403)` | The server service account belongs to a different Firebase project than `google-services.json`. | Ensure both files originate from the exact same Firebase project. |
| Gradle build error: `No matching client found for package name` | The `app.id` defined in `settings.yml` does not match the package registered in `google-services.json`. | Verify spelling in `settings.yml` and match it to your Firebase configuration. |

---

## Troubleshooting mobile delivery

If server logs confirm delivery but notifications do not appear on your device:

1. **Check notification channels**: Open Android **Settings → Apps → Our Home → Notifications**. Ensure **Household reminders**, **Requests** and **Maintenance deadlines** are on.
2. **Disable aggressive battery savers**: Manufacturers like Samsung, Xiaomi, and OnePlus often suspend background processes. Open Android **Settings → Apps → Our Home → Battery** and select **Unrestricted**.
3. **Is it the right build?** The app must be built with the `google-services.json` from the same Firebase project as the server key. The Profile page's **Android app** card says "with instant alerts" when the server's build includes it.
4. **Verify background data access**: Ensure background data is allowed for the app (and while Data saver is on).
5. **Fallback**: If Firebase is unreachable, the app's hourly background check still delivers reminders, just later.

---

**Next:** [Email](Email) · Back to [Home](Home)
