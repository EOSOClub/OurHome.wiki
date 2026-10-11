# 🏷️ Scanning NFC Tags

OurHome works with NFC tags (small stickers your phone can read when you hold it close) and the [Android app](Android-App), so updating stock or opening a room is as easy as tapping a sticker. Tags belong to the Inventory feature, so they only work while your household uses Inventory.

---

### ⚡ At a glance

| Feature | Details |
| --- | --- |
| **Supported tag types** | Standard NTAG213, NTAG215, or NTAG216 adhesive stickers and key fobs. |
| **What a tag is for** | An **inventory item** (to use up or restock it) or a **room** (to open that room's tasks). |
| **What a scan does** | For item tags: **Open the app** (a scan screen) or **Quick notification** (buttons in a notification). |
| **What gets written on the tag** | `ourhome://tag/<id>`, plus a marker so Android always opens Our Home. |
| **Home Assistant tags** | Tags you already set up in Home Assistant keep working. |
| **Lock-screen security** | Every change needs the phone unlocked; item details are hidden while it's locked. |

---

## Why use NFC tags?

<!-- IMAGE PLACEHOLDER: nfc-tag-pantry-door.png -->
> 📷 **Image Placeholder: `nfc-tag-pantry-door.png`**  
> *Adhesive NFC tags placed on a kitchen pantry shelf near cereal boxes and on a laundry room doorframe.*

Instead of opening the app and searching for an item, you just tap the sticker where the item lives:
- **Pantry shelves & fridge doors**: Tap a tag by the coffee beans or the milk to log what you used, restock, or add it to the shopping list.
- **Room entrances**: Tap a tag on a bedroom or laundry room doorway to jump straight to that room's tasks.

---

## Tag types & behaviors

When you scan a tag, what happens depends on what it's linked to:

| Tag type | Linked to | What happens on scan |
| --- | --- | --- |
| **Item tag** | One inventory item | Shows the item and how many you have, and lets you use some up, restock, or add it to a shopping list. (Or a quick notification; see below.) |
| **Location tag** | One room | Opens the app's **Tasks** tab on that room's tasks (or the room's stock, if your household doesn't use Tasks). |
| **New tag** | Nothing yet | Asks what the tag is for, if you're allowed to set up tags. Otherwise it says the tag isn't set up yet. |

On the website, the **Represents** list also offers *Action*, *Maintenance point* and *Process*. These are labels only: such tags behave exactly like item tags.

---

## Scan actions: App vs. Quick notification

For item tags, you choose what happens when you scan the tag **while the app is closed** (when the app is already open, it always shows the scan screen). The choice is made in the app, under **When scanned with the app closed**, when you set up or change the tag:

<!-- IMAGE PLACEHOLDER: nfc-scan-bottom-sheet.png -->
> 📷 **Image Placeholder: `nfc-scan-bottom-sheet.png`**  
> *The Scan Sheet bottom modal displaying item stock steppers, custom amount input, and scan action configuration.*

### 1. Open the app (`open`)
Tapping the tag opens the app on a **Tag scanned** screen for the item:
- **Big buttons**: **−1 Use one** and **+1 Add one**.
- **Other amount**: type an amount (e.g. `2` or `0.5`) and tap **Use** or **Restock**.
- **Afterwards**: it shows the new count, and *Now running low* if it is.
- **Change item for this tag**: point the tag at a different item (if you're allowed to).

If you can see stock but not change it, the screen says so and the buttons are hidden.

### 2. Quick notification (`notify`)
Scanning the tag pops up a notification instead of opening the app:
- **−1**: logs one used.
- **Amount…**: type an amount, e.g. `-2` (used) or `3` (restocked).
- **Add to list**: adds the item to the shopping list you picked when setting up the tag (**"Add to list" uses**). If it's already there, it says so.
- **Confirmation**: after a button runs, the notification shows the result (e.g. *Used 1*) and the new count, then disappears after 15 seconds.

Every button asks you to unlock your phone first.

<!-- IMAGE PLACEHOLDER: nfc-quick-notification-actions.png -->
> 📷 **Image Placeholder: `nfc-quick-notification-actions.png`**  
> *Android heads-up quick notification showing the item title, stock level, -1 button, typed amount field, and Add to list button.*

---

## Setting up and programming tags

You can set up tags in the Android app (easiest) or type a tag's id in on the website. In the app, anyone with any Inventory permission can set up tags (by default the Head of House, Managers, Members and Teens; creating a *new* item also needs permission to add items). On the website, only the Head of House and Managers can.

### Method A: Writing tags using the Android app (Recommended)
1. Hold a blank NFC tag against the back of your phone. (For a blank tag, Android may ask which app to use: pick Our Home. Or open the app first, then scan.)
2. The app asks **"New tag — what is it for?"**
3. Choose:
   - **New item**: enter the **Item name**, **Unit** (optional), how many you have (**On hand now**), **Low at**, and where it's kept.
   - **Existing item**: pick an item you already have in Inventory.
   - **Room**: pick a room to make it a location tag (only offered if you have rooms).
4. For item tags, choose what happens **When scanned with the app closed** (see above).
5. Tap **Create item & link tag**, **Link tag**, or **Link tag to room**.
6. Tap **Write tag for Our Home** and hold the tag to your phone again until the screen changes. This writes `ourhome://tag/<id>` to the tag plus a marker, so future scans always open Our Home without Android asking which app to use.

### Method B: Registering tags via the Web dashboard
1. Go to **Settings → NFC tags** on the website (Head of House and Managers).
2. Enter the **Tag id** (for example the id Home Assistant reports, or your own like `pantry_coffee`).
3. Enter a friendly **Label** (e.g. `Coffee shelf`).
4. Choose what it **Represents**: **Location** for a room, or **Consumable** (or another label) for an item.
5. Pick the **Inventory item**, or for a location tag the room under **Opens room**, then click **Map tag**.

Tags added this way don't choose a scan action; they open the app until someone changes them in the app.

> [!TIP]
> **Tags from Home Assistant:** If you already set up tags with Home Assistant, Our Home recognises them and keeps their links. **Open the Our Home app first** (otherwise Home Assistant's app grabs the scan), scan the tag, and tap **Write tag for Our Home** to convert it. It keeps the same id, so its item stays linked; afterwards it always opens Our Home, and Home Assistant no longer sees it.

---

## Lock-screen privacy & security

OurHome enforces strict lock-screen protections to safeguard your household data:

- **No getting past the lock screen**: the app never opens on top of a locked phone. Android always asks for your PIN, fingerprint or face first.
- **Unlock to act**: every quick-notification button (**−1**, **Amount…**, **Add to list**) asks you to unlock before it does anything.
- **Private notifications**: on a locked phone (with a PIN, pattern or biometric lock), the notification only says *Tag scanned* and *Unlock to see details*.

---

## Recommended tag hardware & placement tips

- **Tag standard**: Choose **NTAG213** (144 bytes) or **NTAG215** (504 bytes) NFC tags. They are affordable, widely available, and fully compatible with all modern Android phones.
- **Metal surfaces**: If placing tags on stainless steel refrigerators, canned goods racks, or metal shelving, purchase **anti-metal (ferrite shielded)** NFC stickers. Standard tags will not scan when affixed directly to bare metal.
- **Convenient placement**: Place stickers underneath cabinet shelves, inside pantry doors next to shelf labels, or directly on laundry hampers and detergent dispensers.

---

## Scan activity history

Scans are recorded so you can see what happened:
- **In the app**: open **Stock** and tap **Recent scans** to see what was scanned, when, by whom, the change, and whether it came from the app or Home Assistant.
- **On the website**: every stock change, from a scan or not, shows on the household **Activity** page, which everyone can see.

---

**Next:** [Phone Notifications](Phone-Notifications) · Back to [Home](Home)
