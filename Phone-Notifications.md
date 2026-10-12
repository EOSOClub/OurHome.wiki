# 🔔 Phone Notifications

The [Android app](Android-App) tells you about tasks, requests, low stock and bills on your phone. Out of the box it checks your server about once an hour. If whoever runs your server has turned on [instant alerts](Push-Notifications), alerts arrive within seconds instead, and your household's details still never pass through Google.

---

### ⚡ At a glance

| | |
| --- | --- |
| **How fast** | About once an hour, or within seconds if your server has [instant alerts](Push-Notifications). |
| **What you get** | Requests waiting for you, your tasks and reminders, low stock, bills coming due, maintenance deadlines, tag scans, app updates, and, if you share your location, store reminders, chores due when you get home, and live location checks. |
| **On a locked phone** | Only a general title like *Household reminder* and *Unlock to see details*. |
| **Turning types off** | Each type can be switched off or silenced in Android's settings. |
| **Battery** | No always-on connection. The app wakes up briefly to check. |

**On this page:** [How alerts reach your phone](#how-alerts-reach-your-phone) · [Types of alerts](#types-of-alerts) · [Your lock screen](#your-lock-screen) · [Not getting alerts?](#not-getting-alerts)

---

## How alerts reach your phone

<!-- IMAGE PLACEHOLDER: push-notification-shade.png -->
> 📷 **Image Placeholder: `push-notification-shade.png`**  
> *The Android notification shade displaying grouped household reminders, request notifications, and quick action tags.*

There are two ways, and the second one is optional:

1. **The hourly check (always on).** About once an hour, the app asks your OurHome server whether there's anything new for you, and shows an alert if there is. It also repeats the reminder about any request still waiting for you.
2. **Instant alerts (if your server has them).** When something happens, the server sends your phone a tiny "check now" signal through Google's free Firebase service. The phone then checks straight away. The signal contains no names, amounts or task details: your phone fetches those directly from your own server, so Google never sees them.

Instant alerts are sent when a task becomes yours, a request is made, changed, accepted, finished or withdrawn, a bug report comes in, a new app version is ready, or OurHome's 15-minute check spots something new (an overdue task, low or running-out stock, a bill coming due). Changes you make yourself don't alert you. They also tell phones when the household's map places change, and start or stop a [live location check](Location-and-Map#live-location-checks) (which only works with instant alerts).

You can tell whether your server has instant alerts on your OurHome **Profile** page: the **Android app** card says *Built for this server, with instant alerts.*

---

## Types of alerts

Each type is a separate Android "notification category", so you can decide how each one behaves.

<!-- IMAGE PLACEHOLDER: push-android-notification-channels.png -->
> 📷 **Image Placeholder: `push-android-notification-channels.png`**  
> *Android System App Notification Settings screen showing granular channel toggles for Requests, Tag Scans, Household Reminders, and Deadlines.*

| Category | What it's for |
| --- | --- |
| **Requests** | A request is waiting for you to accept (or, if you're allowed to approve requests, to mark added). Repeats about once an hour until you've dealt with it. |
| **Tag scans** | The pop-up after you scan an NFC tag set to **Quick notification**. See [Scanning NFC Tags](Scanning-NFC-Tags#2-quick-notification). |
| **Household reminders** | Everything under your bell in OurHome: overdue tasks, **Your turn**, low or running-out stock, and bills coming due. One alert per new reminder. |
| **Maintenance deadlines** | For a maintenance request you accepted: when it's due tomorrow, due today, then once a day while it's overdue. The person who asked gets one alert when it goes overdue. |
| **Bug reports** | For the Head of House, when someone sends a bug report. |
| **App updates** | A newer version of the app is ready on your server. |
| **Store reminders** | You arrived at a store whose shopping lists still have something on them. Needs [location sharing](Location-and-Map#store-reminders). |
| **Home reminders** | You got home and some of your tasks are due today, at most once every 4 hours. Needs [location sharing](Location-and-Map#home-reminders). |
| **Live location checks** | Shown the whole time someone in the household is [checking where you are](Location-and-Map#when-someone-checks-on-you), with a **Stop** button. |

To turn a category off or make it silent, open Android **Settings → Apps → Our Home → Notifications**.

---

## Your lock screen

<!-- IMAGE PLACEHOLDER: push-lock-screen-privacy.png -->
> 📷 **Image Placeholder: `push-lock-screen-privacy.png`**  
> *Side-by-side comparison of a notification on a locked screen showing generic placeholder text vs. unlocked screen showing full task details.*

- **Nothing private shows while your phone is locked** (with a PIN, pattern, fingerprint or face). You only see a general title, such as *Household reminder*, *A request is waiting for you*, *Tag scanned*, *Shopping reminder*, *Chores reminder* or *Location check running*, and *Unlock to see details*.
- **Buttons that change something ask you to unlock first.** The only alert buttons that change anything are the tag-scan buttons (**−1**, **Amount…** and **Add to list**) and **Stop** on a live location check.
- **Tapping an alert never skips your lock.** Android asks you to unlock before the app opens.

---

## Not getting alerts?

Work through these in order:

1. **Are you signed in to the app?** Signing out stops alerts on that phone. If someone else signs in on the same phone, the alerts become theirs.
2. **Is the category on?** Open Android **Settings → Apps → Our Home → Notifications** and check the type you're missing (for example **Household reminders** or **Requests**).
3. **Let the app run in the background.** Some phones (Samsung, Xiaomi, OnePlus and others) stop apps in the background to save battery, which delays alerts. Look for **Battery** in the app's settings page and choose **Unrestricted** (the exact name differs between phones). Also make sure background data is allowed, including while Data saver is on.
4. **Still slow?** Without instant alerts, Android can hold back the hourly check for a while when the phone is idle. Instant alerts fix that: ask whoever runs your server about [setting them up](Push-Notifications).
5. **Was it something you did?** You aren't alerted about your own changes.

Still stuck? See [Troubleshooting](Troubleshooting), or use **Report a bug** in your account menu.

---

**Next:** [Self-hosting Overview](Self-hosting-Overview) · Back to [Home](Home)
