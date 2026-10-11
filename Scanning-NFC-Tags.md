# 🏷️ Scanning NFC Tags

OurHome integrates physical NFC tags with your Android phone to make pantry tracking, stock management, and room navigation as effortless as tapping a sticker.

---

### ⚡ At a glance

| Feature | Details |
| --- | --- |
| **Supported tag types** | Standard NTAG213, NTAG215, or NTAG216 adhesive stickers and key fobs. |
| **Tag representations** | **Consumable** (bound to an inventory item) or **Location** (bound to a room). |
| **Scan actions** | **Open the app** (full bottom sheet) or **Quick notification** (heads-up action card). |
| **Tag URI format** | `ourhome://tag/<id>` bundled with an Android Application Record (AAR). |
| **Home Assistant support** | Adopts existing `https://www.home-assistant.io/tag/<id>` tags seamlessly. |
| **Lock-screen security** | Actions require device authentication (PIN or biometric unlock); private data is hidden when locked. |

---

## Why use NFC tags?

<!-- IMAGE PLACEHOLDER: nfc-tag-pantry-door.png -->
> 📷 **Image Placeholder: `nfc-tag-pantry-door.png`**  
> *Adhesive NFC tags placed on a kitchen pantry shelf near cereal boxes and on a laundry room doorframe.*

Instead of unlocking your phone, opening an app, and typing to search for an item, NFC tags let you interact with your physical home directly:
- **Pantry shelves & fridge doors**: Tap a tag under the coffee bean jar or milk carton to log consumption, restock items, or push low items straight to the grocery list.
- **Room entrances**: Tap a tag on a bedroom or laundry room doorway to jump straight to that room's chore checklist and supply inventory.
- **Toolboxes & storage bins**: Tap a tag on a storage tote in the attic or garage to view its recorded contents before opening it.

---

## Tag types & behaviors

When you scan a tag, OurHome evaluates its registered role and triggers the corresponding action:

| Tag type | Target | What happens on scan |
| --- | --- | --- |
| **Consumable tag** | Single inventory item | Shows item details and current stock count. Lets you deduct used amounts, restock, or add to a shopping list. |
| **Location tag** | Household room | Opens the mobile app directly to that room, displaying active chores and localized inventory supplies. |

---

## Scan actions: App vs. Quick notification

For consumable tags, you can configure how the Android app responds when you scan the tag while your phone is on the home screen or inside another app:

<!-- IMAGE PLACEHOLDER: nfc-scan-bottom-sheet.png -->
> 📷 **Image Placeholder: `nfc-scan-bottom-sheet.png`**  
> *The Scan Sheet bottom modal displaying item stock steppers, custom amount input, and scan action configuration.*

### 1. Open the app (`open`)
Tapping the tag brings up the **Scan Sheet** bottom modal inside OurHome:
- **Quick steppers**: One-tap buttons for `−1 Use one` and `+1 Add one`.
- **Custom quantity**: Text field to enter fractional or bulk amounts (e.g., `0.5` or `3`).
- **Stock feedback**: Displays current quantity, measurement unit, and running low status warnings.
- **Shopping list shortcut**: Quickly route depleted items to your preferred shopping list.

### 2. Quick notification (`notify`)
Scanning the tag triggers a high-priority heads-up notification without opening the app:
- **Instant buttons**: Tap `−1` to log a consumed unit in the background.
- **Typed amount**: Tap `Amount…` to type custom counts (e.g., `-2` used or `5` restocked).
- **Add to list**: Tap `Add to list` to place the item onto your primary grocery list.
- **Self-dismissing confirmation**: After an action runs, the notification quietly updates with the new quantity on hand and auto-dismisses after 15 seconds.

<!-- IMAGE PLACEHOLDER: nfc-quick-notification-actions.png -->
> 📷 **Image Placeholder: `nfc-quick-notification-actions.png`**  
> *Android heads-up quick notification showing the item title, stock level, -1 button, typed amount field, and Add to list button.*

---

## Setting up and programming tags

You can configure blank tags using the Android app or map existing hardware IDs through the web interface.

### Method A: Writing tags using the Android app (Recommended)
1. Hold a blank or unwritten NFC tag against the back of your phone.
2. The OurHome app catches the tap and opens the **New tag** setup sheet.
3. Choose your tag configuration:
   - **New item**: Enter the item name, unit, initial quantity, low threshold, and assigned room.
   - **Existing item**: Select an existing inventory item from your household database.
   - **Room**: Choose an existing room to turn the sticker into a location tag.
4. Tap **Link tag** (or **Create item & link tag**).
5. If the card displays **Write tag for Our Home**, tap the button and hold the tag to your phone again. The app writes the `ourhome://tag/<id>` URI and an Android Application Record (AAR), ensuring future scans open OurHome immediately without an Android app chooser dialog.

### Method B: Registering tags via the Web dashboard
1. Go to **Settings → NFC tags** in your web browser.
2. Enter the **Tag ID** (such as a custom slug or hardware UID hex string).
3. Enter a friendly **Label** (e.g., `Coffee Shelf` or `Pantry Pasta`).
4. Select whether the tag represents a **Consumable** or a **Location**.
5. Pick the corresponding inventory item or room, then click **Register tag**.

> [!TIP]
> **Adopting Home Assistant tags:** If you already wrote tags using Home Assistant (`https://www.home-assistant.io/tag/<uuid>`), OurHome recognizes them automatically! You can either leave them as-is or tap **Write tag for Our Home** in the Android app to convert them while retaining the exact same tag identifier.

---

## Lock-screen privacy & security

OurHome enforces strict lock-screen protections to safeguard your household data:

- **No lock bypass**: The app never displays full interactive sheets or sensitive item counts over a locked device keyguard.
- **Authentication required**: Every interactive notification action (`−1`, custom amount, or shopping list addition) uses Android device authentication (`setAuthenticationRequired(true)`). Tapping any button prompts for your fingerprint, face unlock, or PIN before applying the change.
- **Private notifications**: On secure lock screens, notification content displays generic text like `Tag scanned` and `Unlock to see details`.

---

## Recommended tag hardware & placement tips

- **Tag standard**: Choose **NTAG213** (144 bytes) or **NTAG215** (504 bytes) NFC tags. They are affordable, widely available, and fully compatible with all modern Android phones.
- **Metal surfaces**: If placing tags on stainless steel refrigerators, canned goods racks, or metal shelving, purchase **anti-metal (ferrite shielded)** NFC stickers. Standard tags will not scan when affixed directly to bare metal.
- **Convenient placement**: Place stickers underneath cabinet shelves, inside pantry doors next to shelf labels, or directly on laundry hampers and detergent dispensers.

---

## Scan activity history

Every scan and configuration event is recorded in the household audit log:
- **Mobile scan history**: Open the Android app to view recent scans, showing who scanned the tag, quantity deltas (e.g., `Coffee Beans −1 → 3`), and whether the action came from the app or an external integration.
- **Web activity log**: Household managers and heads can audit all tag registrations, deletions, and inventory adjustments under household activity.

---

**Next:** [Phone Notifications](Phone-Notifications) · Back to [Home](Home)
