# 📱 Android App

**Our Home** (the OurHomeApp project) is the Android app for your OurHome server. It puts your household in your pocket, and adds three things the website can't do: tapping NFC tags, notifications on your phone, and (if you choose) sharing your location.

---

### ⚡ At a glance

| Feature | How it works |
| --- | --- |
| **Your household on your phone** | Home screen, tasks with checklists, shopping lists, inventory, bills, requests, notifications, points and activity. |
| **NFC tag scanning** | Tap NFC stickers on pantry shelves or doorways to update stock or open a room. |
| **Phone notifications** | Reminders on your phone: about once an hour by default, or instantly if your server has [instant alerts](Phone-Notifications) turned on. |
| **Location (optional)** | Share whether you're home or out, get store reminders, and see everyone on the Map. Off until you turn it on. |
| **Lock-screen privacy** | Notification details can be hidden on a locked phone ([how](Phone-Notifications#your-lock-screen)), and anything that changes data needs the phone unlocked. |
| **Dark by default** | A dark theme using your phone's colours (Material You). You can switch to Light or follow your phone's setting. |

---

## The mobile experience

![The Android app Home screen: the greeting, shortcut buttons, Needs you with overdue tasks and requests, and the bottom bar](images/android-app-overview.png)

The app is designed for one-handed use:
- **Bottom bar**: **Home**, **Tasks**, **Shop**, **Stock** (inventory), **Bills** and **Requests**. Tabs for features your household doesn't use are hidden.
- **Top bar**: the **bell** opens your notifications, and the **⋮** menu has **Profile**, **Points**, **Map**, **People you look after** (adults who look after a child or teen, see [Location & Map](Location-and-Map#people-you-look-after)), **Set up this phone** (a child or teen someone looks after, see [Location & Map](Location-and-Map#set-up-this-phone)), **Activity**, **Household** (Head of House and Managers: add and manage members, see [Members & Roles](Members-and-Roles#on-the-android-app)), **Settings** (Head of House and Managers), **Report a bug**, the theme (**Dark**, **Light** or **System default**) and **Sign out**.
- **Your role counts**: buttons for things your role can't do are hidden, just like on the website.

> [!NOTE]
> There's no **Calendar** in the app yet. Use the website for the calendar.

---

## Installation & Setup

![The Android app card on the Profile page, on a phone, with the Download for Android button](images/android-app-install-qr.png)

### System requirements
- Android 12 or newer.
- An account on your household's OurHome server (your Head of House creates it).
- Optional: a phone with NFC, for tag scanning.
- The app isn't in the Play Store. Whoever runs your server builds it, and you download it from your own OurHome site.

### Installing the APK
1. On your phone, open your OurHome website in the browser and sign in.
2. Open your account menu and tap your name (**Profile**).
3. Scroll to the **Android app** card and tap **Download for Android**. (No card? Your server hasn't built the app yet; ask whoever runs it.)
4. Open the downloaded file to install it. Android asks once to allow installs from your browser.
5. Open the **Our Home** app.
6. Sign in with your **Username** and **Password**. If the app doesn't already know your server's address, a **Server** box appears: type your OurHome address (e.g. `https://home.example.com`). You can change it later from the sign-in screen.

If you still have a temporary password, the app asks you to choose your own straight after you sign in, before anything else opens. Type the temporary password once more, then your new one twice, and tap **Set password & continue**. On a child's or teen's phone that an adult looks after, **Set up this phone** opens next.

![The app's Choose your password screen: Temporary password, New password and Confirm new password, then Set password & continue and Sign out](images/android-choose-password.png)

A child or teen can skip steps 1 to 3: the Head of House's **Set up a child** shows a QR code that downloads the app without signing in, and opens it with their username filled in. See [The setup link](Members-and-Roles#the-setup-link).

On a child's or teen's phone, the app then opens **Set up this phone**, a checklist of what the adults who look after them asked for. See [Set up this phone](Location-and-Map#set-up-this-phone).

---

## Physical NFC tag scanning

One of the biggest advantages of the mobile companion app is physical NFC interaction.

![The scan sheet in the Android app after scanning a tag: Laundry detergent with 25 loads on hand, Use one and Add one buttons, an amount box, and what the tag does when scanned with the app closed](images/android-app-nfc-scan.png)

Stick inexpensive NFC tags around your home:
- **Pantry & fridge tags**: Tap a tag on a shelf to use some up, restock, or add the item to the shopping list.
- **Doorway location tags**: Put a tag near a room's entrance. Tapping it opens that room's tasks.
- **Setting up tags**: Tap a new tag and the app asks what it's for. It can also write blank tags, and works with tags you already set up in Home Assistant.

Tags only work while your household uses Inventory.

For a complete step-by-step tutorial on buying, placing, and programming tags, see [Scanning NFC Tags](Scanning-NFC-Tags).

---

## Location

If you turn it on in **⋮ → Profile → Phone and sharing → Location**, your phone tells the household when you get to or leave home and the household's other saved places, reminds you about the shopping list when you walk into a store, and tells you how many of your chores are due when you get home. It needs **precise** location **all the time**; the Location section walks you through both permissions. Nothing is shared until you turn it on, and only your latest spot is kept.

**⋮ → Map** shows the household's places and who is where. If you allow **live checks**, an adult can see where you are for a few minutes; your phone shows a notification the whole time.

Everything about it, including the permission steps: [Location & Map](Location-and-Map).

---

## Instant phone notifications

Your phone tells you about the things that need you:
- **What you're told about**: requests waiting for you, tasks that become yours or go overdue, stock running low, bills coming due, bug reports (Head of House), new app versions, and, if you share your location, store reminders, chores due when you get home, and live checks on you.
- **How fast**: the app checks about **once an hour** in the background. With instant alerts it alerts you **straight away** instead: either whoever runs your server has set up Firebase, or you turn on **Stay connected** in **⋮ → Profile → Phone and sharing → Instant alerts**.
- **Privacy first**: even with Firebase, Google only passes on a "something changed" signal. Your phone then fetches the details from your own server. Stay connected doesn't involve Google at all.
- **Lock-screen safety**: notification details can be hidden while your phone is locked (turn off Android's **Show sensitive content**, see [Your lock screen](Phone-Notifications#your-lock-screen)), and anything that changes data needs the phone unlocked.

To check alerts reach your phone, or to fix them, see [Phone Notifications](Phone-Notifications#the-instant-alerts-card). For setting up Firebase on the server, see [Instant Phone Alerts](Push-Notifications).

---

## Updating the app

When whoever runs your server builds a new version:
1. Everyone gets a notification (*"Android app … is ready"*) on the website and on their phone.
2. In the app, open **⋮ → Profile** and find the **Android app** section. Tap **Download and install**. The first time, Android asks you to **Allow installs from Our Home**.
3. Confirm the install. It goes over the old version, so you stay signed in and keep your settings.

You can also download the new version from **Profile → Android app** on the website, as when you first installed it.

---

**Next:** [Scanning NFC Tags](Scanning-NFC-Tags) · Back to [Home](Home)
