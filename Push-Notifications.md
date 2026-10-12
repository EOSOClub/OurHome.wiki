# 🔔 Instant Phone Alerts (Push Notifications)

Without this, the [Android app](Android-App) checks your server about once an hour. With it, phones are told to check straight away when something happens, so alerts arrive within seconds. It uses Google's free Firebase Cloud Messaging service ("FCM"), and it's **optional**.

This page is for whoever runs the server. For what household members see, and how they turn alert types on and off, see [Phone Notifications](Phone-Notifications).

---

### ⚡ At a glance

| | |
| --- | --- |
| **What you need** | A free Firebase project (a Google account, no payment details). |
| **What Google sees** | Only a "check now" signal and an anonymous phone id. No names, tasks or amounts. |
| **Server side** | One secret in the server's `.env`: `FIREBASE_SERVICE_ACCOUNT`. |
| **App side** | The Android app must be built with your Firebase file (`google-services.json`). |
| **Easiest setup** | The deploy script walks you through it: `./deploy.sh -s`. |
| **If it breaks** | The hourly check keeps working, so alerts are only slower. [Live location checks](Location-and-Map#live-location-checks) need it, though: without it they can't start. |

**On this page:** [What passes through Google](#what-passes-through-google) · [Setting it up with the deploy script](#setting-it-up-with-the-deploy-script) · [Setting it up by hand](#setting-it-up-by-hand) · [Checking it works](#checking-it-works) · [Server log messages](#server-log-messages) · [Whose phones are alerted](#whose-phones-are-alerted) · [For developers](#for-developers)

---

## What passes through Google

When something happens, OurHome sends each affected phone a message through Firebase that only says "sync", plus a one-word reason such as `request` or `reminder`. The phone then asks **your own server** directly what's new, and builds the alert itself.

A [live location check](Location-and-Map#live-location-checks) sends one other kind of message, to the person being checked: "start a live check" or "stop the live check", with the check's id (a code number). Their phone asks your server who is checking and for how long, and sends its location only to your server.

- **Google sees:** those messages and an anonymous id for each phone (a "device token").
- **Google never sees:** member names, task titles, stock, bill amounts, request details, places or anyone's location.

---

## Setting it up with the deploy script

The simplest way. In the web app's `docker/` folder (see [Installation](Installation)), run:

```bash
./deploy.sh -s
```

On Windows PowerShell: `.\deploy.ps1 -Setup`.

Answer **yes** to **Set up instant phone alerts?** The script:
1. Asks for your app id. It offers `com.<name>.ourhome`, where you choose `<name>` (2-30 lowercase letters, numbers or `_`, starting with a letter).
2. Links each Firebase page you need, and waits while you create the project and register the app.
3. Takes the server key file, checks it, and stores it in `.env`.
4. If it's also building the Android app for you, builds it with Firebase included. Otherwise it prints what to put in the app's settings.

---

## Setting it up by hand

<!-- IMAGE PLACEHOLDER: fcm-console-service-account.png -->
> 📷 **Image Placeholder: `fcm-console-service-account.png`**  
> *Google Firebase Console showing Project Settings, Android app registration, and Service Account private key generation.*

### 1. Choose your app id
Every Android app has an id, written like a reversed web address, for example `com.yourfamily.ourhome`. Use lowercase letters, numbers and `_`, with at least two parts separated by dots, each starting with a letter.

> [!NOTE]
> Left blank, the id is `com.eosoclub.ourhome`. **Changing the id installs a separate app**: uninstall the old one and sign in again. Only the installed id changes; the app's code stays as it is.

### 2. Create a Firebase project and register the app
1. Go to the [Firebase console](https://console.firebase.google.com/) and create a project (Google Analytics can be turned off).
2. In the project, add an **Android** app. For the package name, enter exactly the app id from step 1. Skip the SHA-1, then **Register app**.
3. Download the `google-services.json` file it gives you.

### 3. Build the app with that file
In your copy of the `OurHomeApp` code:
1. Copy `settings.example.yml` to `settings.yml` and set your id:
   ```yaml
   app:
     id: com.yourfamily.ourhome
   ```
2. Put `google-services.json` in the inner `OurHomeApp/` folder (next to `build.gradle.kts`).
3. Build and install the app. See [Android App Development](Android-App-Development).

### 4. Give the server its key
1. In the Firebase console, open **Project settings → Service accounts** and click **Generate new private key**. A JSON file downloads.

   > [!CAUTION]
   > Treat this file like a password: anyone with it can send messages to every phone running your app. Never commit it to Git.

2. Put it in the server's `.env` file (in the web app's folder). Base64 keeps it on one line:
   - **Linux / macOS:** `base64 -w0 service-account.json`
   - **Windows PowerShell:** `[Convert]::ToBase64String([IO.File]::ReadAllBytes("service-account.json"))`

   ```env
   FIREBASE_SERVICE_ACCOUNT=ewogICJ0eXBlIjogInNlcnZpY2VfYWNjb3VudCIs...
   ```
   Pasting the raw JSON on one line also works.
3. Restart OurHome: `./deploy.sh --no-build` from the `docker/` folder.

---

## Checking it works

1. Sign in to the Android app on a phone. The phone registers itself with your server.
2. On the website, check that person's **Profile** page: the **Android app** card should say *Built for this server, with instant alerts.*
3. From **another account**, assign them a task or send them a maintenance request. (Nobody is alerted about their own changes.)
4. Their phone should alert within a few seconds.
5. Look at the server's log for lines starting `[push]`:
   ```bash
   docker logs -f ourhome_web
   ```

---

## Server log messages

| Log line | What it means | What to do |
| --- | --- | --- |
| `[push] sync (request): 1/1 device(s) reached` | Working. The reason is in brackets. | Nothing. |
| `[push] live_check: 1/1 device(s) reached` | A live location check reached the person's phone (`live_check_stop` when it's stopped). | Nothing. || `…, 1 dead token(s) removed` | A phone that uninstalled the app, or cleared its data, was taken off the list. | Nothing, this is normal. |
| No `[push]` lines at all | Either `FIREBASE_SERVICE_ACCOUNT` isn't set, or that person has no phone signed in. | Check `.env`, restart, and sign in on the phone. |
| `FIREBASE_SERVICE_ACCOUNT is not valid JSON (or base64 of it); push is off.` | The value was cut short or encoded wrongly. | Encode the file again and paste the whole value. |
| `FIREBASE_SERVICE_ACCOUNT is missing project_id, client_email or private_key; push is off.` | It's not a service account key, or parts are missing. | Download a fresh key from **Service accounts**. |
| `FCM send failed: Error: token exchange failed (401): …` with `0/N device(s) reached` | Google refused the key, usually because it was deleted in Firebase. | Generate a new private key. |
| `FCM send failed` with a `403`, and `0/N device(s) reached` | Most likely the server key and the app's `google-services.json` come from different Firebase projects. | Use files from the same project. |
| App build error `No matching client found for package name` | The id in `settings.yml` doesn't match the one registered in Firebase. | Make them the same. |

If the server says phones were reached but nothing appears, the problem is on the phone. See [Not getting alerts?](Phone-Notifications#not-getting-alerts)

---

## Whose phones are alerted

Waking a phone doesn't always mean an alert: the phone checks for itself, and only alerts about something new for that person.

| When this happens | Phones woken |
| --- | --- |
| A task becomes someone's (assigned to them, their turn, or a new cycle) | That person's, unless they did it themselves. |
| A request is made, changed, accepted, finished or withdrawn | The person who asked and the person doing it (and the previous one, after a reassignment). For movie/TV requests: everyone allowed to approve requests. |
| A bug report is sent | Everyone who handles bug reports (the Head of House). |
| A new app version is built | Every signed-in phone in each household that hasn't been told about that version yet. |
| The 15-minute check finds a new reminder (overdue task, low stock, bill due) | The people the reminder is for, plus whoever manages that page. |
| A map place is added, changed or removed | Every phone in the household, so they watch the right places. |
| A live location check starts, or the person checking stops it | Only the phone of the person being checked. |

---

## For developers

<details>
<summary>Message format, endpoints and phone registration</summary>

**The message.** A data-only FCM HTTP v1 message, `{ "type": "sync", "reason": "<reason>" }`, where the reason is `task`, `request`, `bug_report`, `app_update`, `reminder` or `map_places`. Live location checks add `{ "type": "live_check", "checkId": "<id>" }` and `{ "type": "live_check_stop", "checkId": "<id>" }`, sent only to the checked member's phones; for those the server waits for Firebase's answer, and refuses the check when no phone was reached. Android only lets a high-priority push start the location service that a check runs in. Every message is sent as high priority with a one-hour time-to-live. The server signs its own Google OAuth requests from the service account key, so no Google SDK is needed.

**Phone registration.** After sign-in, the app sends its FCM token to `POST /api/push/devices` (`{ token }`). The server answers `{ ok: true, data: { pushEnabled } }`, where `pushEnabled` says whether the server has a key. Signing out calls `POST /api/push/devices/delete`, which answers `{ ok: true, data: { removed: true } }`.

**Changing hands.** Tokens are stored per phone (the `PushDevice` collection). If someone else signs in on the same phone, the token moves to their account.

**Dead tokens.** A send that fails with a 404, an `UNREGISTERED` error, or a 400 about the registration token removes that token.

**On the phone.** A push makes the app run its normal check straight away. The hourly WorkManager job runs whether or not push is set up.

**Local development.** `npm run dev` uses `DEV_FIREBASE_SERVICE_ACCOUNT` instead. Leave it empty to keep push off while developing.

</details>

---

**Next:** [Email](Email) · Back to [Home](Home)
