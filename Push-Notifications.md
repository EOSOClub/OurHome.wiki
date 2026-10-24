# 🔔 Instant Phone Alerts (Push Notifications)

Without this, the [Android app](Android-App) checks your server about once an hour. With it, phones are told to check straight away when something happens, so alerts arrive within seconds. It uses Google's free Firebase Cloud Messaging service ("FCM"), and it's **optional**.

There's also a way without Google: **Stay connected**, which each phone turns on for itself in the app. See [Stay connected (no Firebase needed)](#stay-connected-no-firebase-needed). Many households use both.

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
| **If it breaks** | The hourly check keeps working, so alerts are only slower. [Live location checks](Location-and-Map#live-location-checks) and [ringing a child's phone](Location-and-Map#ringing-their-phone) need instant alerts, though: without Firebase they only reach phones with Stay connected on. |
| **Without Firebase** | Phones with **Stay connected** on get every alert straight from your server. Your reverse proxy must let the connection stream. |

**On this page:** [What passes through Google](#what-passes-through-google) · [Setting it up with the deploy script](#setting-it-up-with-the-deploy-script) · [Setting it up by hand](#setting-it-up-by-hand) · [Stay connected (no Firebase needed)](#stay-connected-no-firebase-needed) · [Checking it works](#checking-it-works) · [Server log messages](#server-log-messages) · [Whose phones are alerted](#whose-phones-are-alerted) · [For developers](#for-developers)

---

## What passes through Google

When something happens, OurHome sends each affected phone a message through Firebase that only says "sync", plus a one-word reason such as `request` or `reminder`. The phone then asks **your own server** directly what's new, and builds the alert itself.

A few other messages go to one person's phones only, and carry no more than a code number:

- **Live location check:** "start a live check" or "stop the live check", with the check's id. Their phone asks your server who is checking and for how long, and sends its location only to your server.
- **Ring:** "ring", with the id of the adult ringing. The phone asks your server for their name.
- **App usage:** "send your app usage now", when an adult opens [People you look after](Location-and-Map#their-app-usage).
- **Test:** "test", when someone taps **Send me a test notification** in the app.
- **Ping:** "ping", when a supervised child's phone has dropped its Stay connected connection and not come back. A phone that's on checks in; Firebase's answer can also say the app is no longer installed (see [When their phone goes quiet](Location-and-Map#when-their-phone-goes-quiet)).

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

## Stay connected (no Firebase needed)

Each phone can turn on **Stay connected** in the app (**⋮ → Profile → Phone and sharing → Instant alerts**). The phone then keeps one connection open to your server, and every alert the server would send through Firebase also goes down that connection, the moment it happens. A phone that gets an alert both ways acts on it once. Phones of children and teens that an adult looks after have it on all the time (see [Keeping OurHome running on their phone](Location-and-Map#keeping-ourhome-running-on-their-phone)).

There's nothing to set up on the server, except that the connection has to pass through your **reverse proxy or tunnel** unharmed:

- **No buffering.** The server sends `X-Accel-Buffering: no`, which nginx honours by itself. Other proxies need response buffering turned off for `/api/phone/stream`.
- **Idle timeout over 45 seconds.** The server sends a small keep-alive every 45 seconds. nginx's default (60 s) and Cloudflare's (100 s) are fine.
- **Long responses.** Each connection lasts up to 30 minutes, then the phone reconnects at once.

Without Firebase, the website and the app say ringing and live checks need "Firebase on this server, or Stay connected turned on in the app on their phone".

> [!NOTE]
> The open connections are kept in the server's memory. OurHome runs as one server process, which is what the Docker setup does. If you ran several copies behind a load balancer, a phone would only get alerts from the copy it's connected to.

---

## Checking it works

1. Sign in to the Android app on a phone. The phone registers itself with your server.
2. On the website, check that person's **Profile** page: the **Android app** card should say *Built for this server, with instant alerts.*
3. In the app, open **⋮ → Profile → Phone and sharing → Instant alerts** and tap **Send me a test notification**. *Instant alerts work* should appear within a few seconds, saying whether it came through Firebase or Stay connected.
4. To check real alerts: from **another account**, assign them a task or send them a maintenance request. (Nobody is alerted about their own changes.) Their phone should alert within a few seconds.
5. Look at the server's log for lines starting `[push]` or `[stream]`:
   ```bash
   docker logs -f ourhome_web
   ```

---

## Server log messages

| Log line | What it means | What to do |
| --- | --- | --- |
| `[push] sync (request): 1/1 device(s) reached, 0 connected` | Working. The reason is in brackets; "connected" counts phones reached through Stay connected. | Nothing. |
| `[push] live_check: 1/1 device(s) reached, 1 connected` | A message to one person's phones (`live_check`, `live_check_stop`, `ring`, `usage_refresh` or `test`). | Nothing. |
| `[push] sync (request): 1 connected phone(s) reached, no Firebase` | No Firebase on this server; the alert went to phones with Stay connected on. | Nothing. |
| `…, 1 dead token(s) removed` | A phone that uninstalled the app, or cleared its data, was taken off the list. | Nothing, this is normal. |
| `[push] FCM send failed (503), retrying in 500 ms: …` | Firebase was busy for a moment. The server tries up to 3 times. | Nothing, unless it keeps happening. |
| `[push] 2 stale device(s) forgotten` | Phones that hadn't re-registered for 60 days (the app does it daily) were taken off the list. | Nothing. |
| `[stream] phone connected (user …)` / `[stream] phone disconnected (user …)` | A phone with Stay connected opened or closed its connection. Each phone reconnects every 30 minutes, and after network changes. | Nothing. If phones connect and disconnect every minute or so, see the proxy notes in [Stay connected](#stay-connected-no-firebase-needed). |
| `[phone] quiet phone pinged: sent` | A supervised child's phone dropped its connection and didn't come back, so the server asked Firebase about it. `gone`: Firebase says the app is no longer installed. `none`: no Firebase, or no token for that phone. | Nothing; the adults who look after them are told if it stays quiet. |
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
| A request is made, changed, accepted, approved, declined, finished or withdrawn | The person who asked and the person doing it (and the previous one, after a reassignment). For movie/TV, purchase and permission requests: everyone who decides them (the asker's supervisors where they decide, the chosen people, or everyone allowed to approve requests). The person who asked is alerted when someone else answers. |
| A bug report is sent | Everyone who handles bug reports (the Head of House). |
| A new app version is built | Every signed-in phone in each household that hasn't been told about that version yet. |
| The 15-minute check finds a new reminder (overdue task, low stock, bill due) | The people the reminder is for, plus whoever manages that page. |
| A map place is added, changed or removed | Every phone in the household, so they watch the right places. |
| A live location check starts, or the person checking stops it | Only the phone of the person being checked. |
| An adult rings a child's phone | Only that child's phones. |
| An adult opens People you look after, or changes app usage sharing or location required | The phones of the children concerned, to send their usage or pick up the change. |
| A child's phone finds a new app, while their app usage is shared | The phones of the adults who look after them. |
| The Head of House changes who supervises whom | Those children's phones, so they know whether to stay connected. |
| Someone taps **Send me a test notification** | Only their own phones. |
| A supervised child's phone drops its Stay connected connection and doesn't come back within about 8 minutes | Only that phone (a silent ping). |

---

## For developers

<details>
<summary>Message format, endpoints and phone registration</summary>

**The message.** A data-only FCM HTTP v1 message, `{ "type": "sync", "reason": "<reason>", "id": "<uuid>" }`, where the reason is `task`, `request`, `bug_report`, `app_update`, `reminder`, `map_places`, `location`, `usage` or `supervision`. Messages to one member's phones: `live_check` and `live_check_stop` (with `checkId`), `ring` (with `ringerId`), `usage_refresh`, `test` and `ping`. For those the server waits for Firebase's answer: a live check or ring is refused when no phone was reached. The server signs its own Google OAuth requests from the service account key, so no Google SDK is needed.

**Priority.** Anything the phone handles without showing a notification (`map_places`, `location`, `usage`, `supervision`, `usage_refresh`, `ping`) is sent at **normal** priority; the rest at **high**. Firebase quietly demotes an app's high-priority messages when they keep ending without a visible notification, and that would slow rings and live checks, which need high priority to start their foreground services. Most messages have a one-hour time-to-live; a ring one minute, a usage refresh two, a test five, a ping ten.

**Retries.** A 429, a 5xx, or a request that got no answer is tried again, up to 3 tries in all, after 0.5 s and 1 s, or after Firebase's `Retry-After` when it's 10 s or less. A timeout isn't retried, because the message may have been delivered.

**The `id`.** Every message has a random id. A phone that gets it both through Firebase and Stay connected acts on it once (the app remembers the last 64).

**Phone registration.** After sign-in, the app sends its FCM token and its install id to `POST /api/push/devices` (`{ token, installId }`), and again once a day. The server answers `{ ok: true, data: { pushEnabled } }`, where `pushEnabled` says whether the server has a key. Signing out calls `POST /api/push/devices/delete`, which answers `{ ok: true, data: { removed: true } }`. Tokens not registered again for 60 days are dropped by the 15-minute sweep.

**Changing hands.** Tokens are stored per phone (the `PushDevice` collection). If someone else signs in on the same phone, the token moves to their account.

**Dead tokens.** A send that fails with a 404, an `UNREGISTERED` error, or a 400 about the registration token removes that token, and marks its phone (`PhoneStatus.pushGoneAt`, by install id). A supervised child's phone marked this way that has also gone quiet is reported as "OurHome may have been removed". The mark clears when the phone registers or checks in again.

**Stay connected.** `GET /api/phone/stream?installId=<id>` (signed in) answers with server-sent events: `event: hello` on connect, then each message as `data: <json>`, the same fields as the Firebase message, and a `: ping` comment every 45 s. The server ends the stream after 30 minutes. The phone reconnects after 100 s of silence, with backoff from 2 s to 5 minutes, sooner when a network comes back. A supervised child's phone adds its status as query fields (`battery`, `charging`, `network`, `signal`). Opening and closing are recorded on `PhoneStatus.streamAt`; see `phoneStatusService.recordStream`.

**On the phone.** A push makes the app run its normal check straight away. The hourly WorkManager job runs whether or not push is set up.

**Local development.** `npm run dev` uses `DEV_FIREBASE_SERVICE_ACCOUNT` instead. Leave it empty to keep push off while developing.

</details>

---

**Next:** [Email](Email) · Back to [Home](Home)
