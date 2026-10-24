# 🔔 Phone Notifications

The [Android app](Android-App) tells you about tasks, requests, low stock and bills on your phone. Out of the box it checks your server about once an hour. With instant alerts, alerts arrive within seconds instead: either whoever runs your server has set up [Firebase](Push-Notifications), or you turn on **Stay connected** in the app. Either way, your household's details never pass through Google.

---

### ⚡ At a glance

| | |
| --- | --- |
| **How fast** | About once an hour, or within seconds with instant alerts (Firebase on your server, or Stay connected on your phone). |
| **What you get** | Requests waiting for you, answers to your own requests, your tasks and reminders, low stock, bills coming due, maintenance deadlines, tag scans, app updates, and, if you share your location, store reminders, chores due when you get home, and live location checks. |
| **On a locked phone** | Only a general title like *Household reminder* and *Unlock to see details*, once your phone is set to hide sensitive content ([how](#your-lock-screen)). |
| **Turning types off** | Each type can be switched off or silenced in Android's settings. |
| **Battery** | No always-on connection unless you turn on Stay connected. Otherwise the app wakes up briefly to check. |
| **Checking it works** | **Profile → Phone and sharing → Instant alerts** in the app shows when the last alert arrived, and sends you a test. |

**On this page:** [How alerts reach your phone](#how-alerts-reach-your-phone) · [The Instant alerts card](#the-instant-alerts-card) · [Types of alerts](#types-of-alerts) · [Your lock screen](#your-lock-screen) · [Not getting alerts?](#not-getting-alerts)

---

## How alerts reach your phone

![The Android notification shade with OurHome's notifications grouped: a test alert, and 4 requests are waiting for you with each request listed](images/push-notification-shade.png)

There are three ways. The first is always on; the other two are instant alerts, and you can have either or both:

1. **The hourly check (always on).** About once an hour, the app asks your OurHome server whether there's anything new for you, and shows an alert if there is. It also repeats the reminder about any request still waiting for you.
2. **Firebase (if your server has it).** When something happens, the server sends your phone a tiny "check now" signal through Google's free Firebase service. The phone then checks straight away. The signal contains no names, amounts or task details: your phone fetches those directly from your own server, so Google never sees them.
3. **Stay connected (your choice, on your phone).** Your phone keeps one connection open to your own server, and the server sends the same signals down it the moment they happen. It works even when your server has no Firebase, and nothing passes through Google at all. It uses a little more battery. Turn it on in [the Instant alerts card](#the-instant-alerts-card).

Instant alerts are sent when a task becomes yours, a request is made, changed, accepted, approved, declined, finished or withdrawn, a bug report comes in, a new app version is ready, or OurHome's 15-minute check spots something new (an overdue task, low or running-out stock, a bill coming due). Changes you make yourself don't alert you. They also tell phones when the household's map places change, start or stop a [live location check](Location-and-Map#live-location-checks), and [ring a child's phone](Location-and-Map#ringing-their-phone). Those last two only work with instant alerts.

You can tell whether your server has Firebase on your OurHome **Profile** page: the **Android app** card says *Built for this server, with instant alerts.*

---

## The Instant alerts card

In the app, open **⋮ → Profile**, then **Phone and sharing**, and find **Instant alerts**. It shows how alerts reach this phone, and lets you fix what slows them down.

![The Instant alerts section of Phone and sharing on the Android app's Profile: when the last alert arrived, the battery line, the Stay connected switch with Connected now, and the Send me a test notification button](images/android-instant-alerts-card.png)

- **When the last one arrived**, like *The last one arrived 5m ago, through Stay connected*, or *No instant alert has reached this phone yet.*
- **Battery.** If battery saving still applies to OurHome, tap **Allow unrestricted battery** and choose **Allow** in Android's question. Battery saving can delay alerts, rings and live checks, or stop OurHome in the background. Once it's done, the card says *Battery is Unrestricted*.
- **Steps for this phone.** Some phone makers (Samsung, Xiaomi, OnePlus, Huawei and others) also stop apps with their own battery settings. On those phones the card links to **dontkillmyapp.com**, which has the steps for your make.
- **Stay connected.** The switch turns it on or off for this phone. Below it, the card says **Connected now**, or that it's trying to connect. While it's on:
  - Android lists OurHome under its **Active apps**, and shows a quiet notification, *Staying connected*. You can swipe the notification away; it carries on.
  - If you press **Stop** in Android's Active apps, OurHome stays stopped until you open it again.
  - On a phone an adult in the household looks after, the switch is locked on, with *An adult who looks after you keeps this on*. See [Keeping OurHome running on their phone](Location-and-Map#keeping-ourhome-running-on-their-phone).
- **Send me a test notification.** Sends a test to your own phones. Within a few seconds you should see *Instant alerts work*, saying whether it came through Firebase or Stay connected. If it can't be sent, the card says why (for example, the server has no Firebase and Stay connected is off). You can send one every 10 seconds.

---

## Types of alerts

Each type is a separate Android "notification category", so you can decide how each one behaves.

![Android's notification settings for Our Home, listing its categories: Test notifications, Requests, Stay connected and Tag scans](images/push-android-notification-channels.png)

| Category | What it's for |
| --- | --- |
| **Requests** | A request is waiting for you to accept (or, if you're allowed to approve requests, to mark added). Repeats about once an hour until you've dealt with it. |
| **Tag scans** | The pop-up after you scan an NFC tag set to **Quick notification**. See [Scanning NFC Tags](Scanning-NFC-Tags#2-quick-notification). |
| **Household reminders** | Everything under your bell in OurHome: overdue tasks, **Your turn**, answers to your requests (approved, declined, accepted, done), low or running-out stock, and bills coming due. One alert per new reminder; with several, the alert names the new one and lists the rest when you open it out. |
| **Maintenance deadlines** | For a maintenance request you accepted: when it's due tomorrow, due today, then once a day while it's overdue. The person who asked gets one alert when it goes overdue. |
| **Bug reports** | For the Head of House, when someone sends a bug report. |
| **App updates** | A newer version of the app is ready on your server. |
| **Store reminders** | You arrived at a store whose shopping lists still have something on them. Needs [location sharing](Location-and-Map#store-reminders). |
| **Home reminders** | You got home and some of your tasks are due today, at most once every 4 hours. Needs [location sharing](Location-and-Map#home-reminders). |
| **Live location checks** | Shown the whole time someone in the household is [checking where you are](Location-and-Map#when-someone-checks-on-you), with a **Stop** button. |
| **Stay connected** | The quiet notification shown while [Stay connected](#the-instant-alerts-card) is on. It never makes a sound. |
| **Test notifications** | The test you send from **Profile → Phone and sharing → Instant alerts**. |

To turn a category off or make it silent, open Android **Settings → Apps → Our Home → Notifications**.

---

## Your lock screen

![The same live check notification on a locked phone (Location check running, Unlock to see details) and unlocked (Alex Morgan is checking where you are, until when, and a Stop button)](images/push-lock-screen-privacy.png)

- **Private details can stay hidden while your phone is locked** (with a PIN, pattern, fingerprint or face). OurHome marks every alert with private details, and gives Android a general version to show instead: a title such as *Household reminder*, *A request is waiting for you*, *Tag scanned*, *Shopping reminder*, *Chores reminder* or *Location check running*, and *Unlock to see details*.
- **Your phone's setting decides whether it uses it.** Out of the box, Android shows the full text even on a locked phone. To hide it, open Android **Settings → Notifications → Notifications on lock screen** and turn off **Show sensitive content**. (The wording can differ a little on Samsung and other phones.) It applies to every app on the phone, not only OurHome.
- **Buttons that change something ask you to unlock first.** The only alert buttons that change anything are the tag-scan buttons (**−1**, **Amount…** and **Add to list**) and **Stop** on a live location check.
- **Tapping an alert never skips your lock.** Android asks you to unlock before the app opens.

---

## Not getting alerts?

Work through these in order:

1. **Are you signed in to the app?** Signing out stops alerts on that phone. If someone else signs in on the same phone, the alerts become theirs.
2. **Send yourself a test.** In the app, **⋮ → Profile → Phone and sharing → Instant alerts → Send me a test notification**. If the test arrives, instant alerts work and the problem is elsewhere (steps 3 and 6).
3. **Is the category on?** Open Android **Settings → Apps → Our Home → Notifications** and check the type you're missing (for example **Household reminders** or **Requests**).
4. **Let the app run in the background.** In the same card, tap **Allow unrestricted battery**, and follow **Steps for this phone** if the card shows it. Also make sure background data is allowed, including while Data saver is on.
5. **Still slow?** Without instant alerts, Android can hold back the hourly check for a while when the phone is idle. Turn on **Stay connected** in the same card, or ask whoever runs your server about [setting up Firebase](Push-Notifications).
6. **Was it something you did?** You aren't alerted about your own changes.

Still stuck? See [Troubleshooting](Troubleshooting), or use **Report a bug** in your account menu.

---

**Next:** [Self-hosting Overview](Self-hosting-Overview) · Back to [Home](Home)
