# 🏷️ Scanning NFC Tags

OurHome works with NFC tags (small stickers your phone can read when you hold it close) and the [Android app](Android-App), so updating stock or opening a room is as easy as tapping a sticker. Tags belong to the Inventory feature, so the app only uses them while your household has Inventory turned on.

This page is about using tags day to day. Buying tags, setting them up from the website, and tags from Home Assistant are on the [NFC Tags](NFC-Tags) page.

---

### ⚡ At a glance

| | |
| --- | --- |
| **What a tag is for** | An **inventory item** (to use up or restock it) or a **room** (to open that room's tasks). |
| **What a scan does** | For item tags you choose: **Open the app** (a scan screen) or **Quick notification** (buttons in a notification). |
| **Who can set up tags** | In the app, anyone allowed to use Inventory (by default the Head of House, Managers, Adults and Teens). |
| **Locked phone** | Every change needs the phone unlocked, and item details can be hidden while it's locked ([how](Phone-Notifications#your-lock-screen)). |
| **Which tags to buy** | Ordinary NTAG213 stickers are fine. See [Buying tags](NFC-Tags#buying-tags). |

**On this page:** [Why use NFC tags?](#why-use-nfc-tags) · [What happens when you scan](#what-happens-when-you-scan) · [Open the app, or a quick notification](#open-the-app-or-a-quick-notification) · [Setting up a tag](#setting-up-a-tag) · [Your lock screen](#your-lock-screen) · [Seeing past scans](#seeing-past-scans)

---

## Why use NFC tags?

<!-- IMAGE PLACEHOLDER: nfc-tag-pantry-door.png -->
> 📷 **Image Placeholder: `nfc-tag-pantry-door.png`**  
> *Adhesive NFC tags placed on a kitchen pantry shelf near cereal boxes and on a laundry room doorframe.*

Instead of opening the app and searching for an item, you tap the sticker where the item lives:
- **Pantry shelves and fridge doors**: tap the tag by the coffee or the milk to log what you used, restock, or add it to the shopping list.
- **Room doorways**: tap the tag on the laundry room door to jump straight to that room's tasks.

---

## What happens when you scan

| Tag | What happens |
| --- | --- |
| **Item tag** | Shows the item and how many you have, and lets you use some up, restock, or add it to a shopping list. Or a quick notification (see below). |
| **Room tag** | Opens the app's **Tasks** tab on that room's tasks (or the room's stock, if your household doesn't use Tasks). The app shows *Opened <room>*, with **Change room** in case you want a different one. |
| **New tag** | Asks what the tag is for, if you're allowed to set up tags. Otherwise it says *This tag isn't set up yet. Ask someone who manages inventory to set it up.* |

---

## Open the app, or a quick notification

For item tags, you choose what happens when you scan the tag **while the app is closed**. (When the app is already open, it always shows the scan screen.) You pick this under **When scanned with the app closed** when you set up or change the tag.

![The scan sheet: the item and how many are on hand, Use one and Add one, Other amount with Use and Restock, and Open the app or Quick notification for when the app is closed](images/nfc-scan-bottom-sheet.png)

### 1. Open the app
Tapping the tag opens the app on a **Tag scanned** screen for the item:
- **Big buttons**: **−1 Use one** and **+1 Add one**.
- **Other amount**: type an amount (e.g. `2` or `0.5`) and tap **Use** or **Restock**.
- **Afterwards**: it shows the new count, and *Now running low.* if it is.
- **Change item for this tag**: point the tag at a different item (if you're allowed to).

If you can see stock but not change it, the screen says *You can view stock but not change it.* and the buttons are hidden.

### 2. Quick notification
Scanning the tag pops up a notification instead of opening the app:
- **−1**: logs one used.
- **Amount…**: type an amount, e.g. `-2` (used) or `3` (restocked).
- **Add to list**: adds the item to the shopping list chosen for this tag (**“Add to list” uses**, which starts as your first grocery list). If it's already there, it says so. This button also needs permission to add to shopping lists.
- **Afterwards**: the notification shows what happened (e.g. *Used 1 · now 3 rolls*), then disappears after 15 seconds.

Every button asks you to unlock your phone first.

![A quick-scan notification: Coffee beans, 1 bags on hand, running low, with the -1, Amount... and Add to list buttons](images/nfc-quick-notification-actions.png)

---

## Setting up a tag

1. Hold a blank NFC tag against the back of your phone. (For a blank tag, Android may ask which app to use: pick **Our Home**. Or open the app first, then scan.)
2. The app asks **New tag - what is it for?**
3. Choose:
   - **New item**: enter the **Item name**, **Unit (optional)**, how many you have (**On hand now**), **Low at**, and where it's **Kept in**. Creating a new item also needs permission to add items.
   - **Existing item**: pick the **Inventory item**.
   - **Room**: pick a room to make it a room tag (only offered if your household has [rooms](Rooms-and-Floors)).
4. For item tags, choose what happens **When scanned with the app closed** (see above).
5. Tap **Create item & link tag**, **Link tag**, or **Link tag to room**.
6. Tap **Write tag for Our Home** and hold the tag to the back of your phone again. Keep it still until the screen says *Tag written - it now opens Our Home.* From then on, scanning it always opens Our Home without Android asking which app to use.

To change a tag later, scan it and use **Change item for this tag** (or **Use this tag for an item instead** on a room tag).

**If writing fails:**

| Message | What to do |
| --- | --- |
| *Couldn't write - hold the tag still against the phone and try again.* | Try again, keeping the tag flat and still. |
| *This tag is locked (read-only).* | The tag can't be changed. Use a new one. |
| *This tag type can't be written.* | It's not a kind of tag the app can write. See [Buying tags](NFC-Tags#buying-tags). |
| *This tag is too small (N bytes).* | Use a tag with more memory, such as NTAG215. |

---

## Your lock screen

- **No getting past the lock screen**: the app never opens on top of a locked phone. Android asks for your PIN, fingerprint or face first.
- **Unlock to act**: every quick-notification button (**−1**, **Amount…**, **Add to list**) asks you to unlock before it does anything.
- **Nothing private shows**: on a locked phone, the notification only says *Tag scanned* and *Unlock to see details*, once your phone is set to hide sensitive content on the lock screen (see [Your lock screen](Phone-Notifications#your-lock-screen)).

---

## Seeing past scans

- **In the app**: open the **Stock** tab, and on the **Scan a tag** card tap **Recent scans**. It lists what was scanned, the change, who did it, when, and whether it came from the app or Home Assistant.
- **On the website**: every stock change, from a scan or not, shows on the household **Activity** page, which everyone can see. Filter it to **Stock** to see only those.

---

**Next:** [Phone Notifications](Phone-Notifications) · Back to [Home](Home)
