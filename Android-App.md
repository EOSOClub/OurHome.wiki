# 📱 Android App

**OurHomeApp** is the native Android companion for your self-hosted OurHome server. It puts your entire household into your pocket, featuring physical NFC tag scanning, instant push notifications, and a responsive Material 3 mobile design.

---

### ⚡ At a glance

| Feature | How it works |
| --- | --- |
| **Full mobile command center** | Tasks with checklists, shopping lists, inventory stock, bills, and requests. |
| **Physical NFC tag scanning** | Tap adhesive NFC stickers on pantry shelves or doors to adjust stock or open rooms. |
| **Instant push notifications** | Real-time alerts via Firebase Cloud Messaging without battery drain. |
| **Lock-screen privacy** | Notification contents hide on lock screens; data changes require unlocking the phone. |
| **Optimistic mobile sync** | Buttons and steppers respond instantly, syncing with the server in the background. |
| **Dark by default** | Sleek dark theme styled with Material You dynamic color palettes. |

---

## The mobile experience

<!-- IMAGE PLACEHOLDER: android-app-overview.png -->
> 📷 **Image Placeholder: `android-app-overview.png`**  
> *The Android app Home screen showing bottom navigation tabs, task cards with checklist badges, and quick-action buttons.*

OurHomeApp is built with Kotlin and Jetpack Compose, designed specifically for one-handed thumb navigation:
- **Bottom navigation bar**: Quick access to **Home**, **Tasks**, **Shopping**, **Inventory**, **Bills**, and **Requests**.
- **Role-aware interface**: The app automatically hides actions your household role cannot perform, keeping the screen clean and focused.

---

## Installation & Setup

<!-- IMAGE PLACEHOLDER: android-app-install-qr.png -->
> 📷 **Image Placeholder: `android-app-install-qr.png`**  
> *The Android App card on the web Profile page showing the Download APK button and mobile QR code.*

### System requirements
- Android 12 (API level 31) or newer.
- An existing user account on your household's OurHome server.
- Optional: An NFC-capable phone for physical tag scanning.

### Installing the APK
1. Open your OurHome website in your mobile browser.
2. Open your account menu and tap **Profile**.
3. Scroll to the **Android app** card and tap **Download APK** (or scan the QR code with your phone camera).
4. Tap the downloaded `.apk` file to install it. If prompted by Android, allow installation from your browser.
5. Launch the **OurHome** app.
6. Enter your server address (e.g. `https://home.example.com`) if it was not pre-configured, and sign in with your username and password.

---

## Physical NFC tag scanning

One of the biggest advantages of the mobile companion app is physical NFC interaction.

<!-- IMAGE PLACEHOLDER: android-app-nfc-scan.png -->
> 📷 **Image Placeholder: `android-app-nfc-scan.png`**  
> *The NFC Scan bottom sheet appearing on an Android phone, displaying item details and quantity adjustment buttons.*

Stick inexpensive NFC tags around your home:
- **Pantry & Fridge tags**: Tap a tag on a shelf to instantly deduct a consumed unit, restock items, or send them to the shopping list.
- **Doorway location tags**: Place a tag near a room entrance. Tapping it opens that specific room's chore checklist and supplies.
- **Writing tags**: The app can program blank tags or adopt existing Home Assistant tag IDs.

For a complete step-by-step tutorial on buying, placing, and programming tags, see [Scanning NFC Tags](Scanning-NFC-Tags).

---

## Instant phone notifications

Stay in the loop without battery-draining polling:
- **Instant push alerts**: When tasks become overdue, bills come due, or someone assigns you a maintenance request, your phone alerts you immediately.
- **Privacy first**: Push payloads carry no private personal data. The notification acts as a secure wake-up signal, prompting your phone to fetch details directly from your private server.
- **Lock-screen safety**: Notification details are hidden while your phone is locked. Any action that changes data requires device unlock.

For setup details on Google Firebase Cloud Messaging, see [Phone Notifications](Phone-Notifications).

---

## Updating the app

When a new version of OurHomeApp is compiled on your server:
1. You will receive an in-app system notification on the web and phone.
2. Visit **Profile → Android app** and download the new APK.
3. Tap the file to install the update directly over your existing installation. Your login session and settings are preserved.

---

**Next:** [Scanning NFC Tags](Scanning-NFC-Tags) · Back to [Home](Home)
