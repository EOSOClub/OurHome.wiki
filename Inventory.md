# 📦 Inventory

The **Inventory** page tracks everyday household essentials, from pantry staples and freezer goods to cleaning supplies and toiletries. It helps everyone in the house know what’s in stock, alerts you when things run low, and lets you add items straight onto the shopping list with a single tap.

---

### ⚡ At a glance

| What you can do | How it works |
| --- | --- |
| **Instant stock counts** | Tap **+** or **−** on any item to update quantities in seconds. |
| **Low stock alerts** | Set a threshold; items turn orange and trigger household notifications when running low. |
| **One-tap reordering** | Tap the **cart icon** on low items to send them directly to a shopping list. |
| **Smart depletion forecast** | Enter restock frequencies to predict when items will run out before they do. |
| **Room or Category grouping** | Group by storage area (*Kitchen*, *Garage Freezer*) or type (*Pantry*, *Cleaning*). |
| **NFC sticker support** | Tap physical NFC tags with the [Android app](Android-App) to consume stock on the spot. |

---

## The Inventory screen

<!-- IMAGE PLACEHOLDER: inventory-overview.png -->
> 📷 **Image Placeholder: `inventory-overview.png`**  
> *Overview of the Inventory dashboard showing item rows, category pills, stock steppers, low-stock warning badges, and the search/filter bar.*

At the top of the page you'll find a quick summary (for example **24 items · 3 low**), quick-add tools, and filtering options:

- **Search items…**: Live search by item name.
- **Low only**: Filter down instantly to only items that have reached or dropped below their low threshold.
- **Grouping selector**: Switch between **By category** and **By room** (when [rooms and floors](Rooms-and-Floors) are configured).

---

## Adjusting stock levels

Updating stock is designed to be frictionless for everyone in the household.

<!-- IMAGE PLACEHOLDER: inventory-adjusters.png -->
> 📷 **Image Placeholder: `inventory-adjusters.png`**  
> *Close-up of an inventory row highlighting the quick ± steppers, custom amount input box, and low-stock badge.*

### 1. Quick steppers (±1)
Tap the round **−** and **+** buttons on the left of any item to adjust its count by 1.
- Counts never drop below zero.
- Changes save instantly and sync across household devices.

### 2. Bulk adjustments (amount box)
Used when putting away groceries or using multiple units:
1. Type a number in the quantity box next to the item (e.g. `6`).
2. Tap **+** to restock that amount, or **−** to deduct it.
3. The input clears automatically once applied.

> [!TIP]
> **Who can update stock?** Anyone with access to the household inventory can tap **+** or **−** to adjust counts, including Teens. You do not need manager permissions to log consumed or restocked items.

---

## Adding and managing items

*If you have permission to add items:* Use the **Add an item…** bar at the top of the page.

<!-- IMAGE PLACEHOLDER: inventory-add-item.png -->
> 📷 **Image Placeholder: `inventory-add-item.png`**  
> *The Quick Add bar expanded with "More options", displaying fields for units, thresholds, categories, and room locations.*

### Quick add
Type the item name, enter the starting count, and tap **+** (or press Enter).

### Detailed options
Tap **More options** to configure tracking details:

| Field | Purpose | Example |
| --- | --- | --- |
| **Name** | What the item is called *(required)* | *Paper Towels* |
| **Starting quantity** | How many you currently have | `8` |
| **Unit** | Measurement label shown next to the number | `rolls`, `cans`, `bottles`, `oz` |
| **Low at** | Threshold that flags the item as running low | `2` *(flags when count is ≤ 2)* |
| **Restock every (days)** | Average days between replenishments | `14` *(used for depletion prediction)* |
| **Category** | Coloured tag grouping items together | *Pantry*, *Bathroom*, *Cleaning* |
| **Kept in** | Specific room or floor where it is stored | *Kitchen*, *Garage Freezer* |

---

## Categories

Categories organize items into distinct groups with customizable color dots.

- Tap **Manage categories** at the top of the list to view all categories.
- Type a name, pick a color with the color picker, and tap **+** to add a new category.
- Tap the **✕** icon on any category to delete it.

> [!NOTE]
> **Safe category removal:** Deleting a category **never deletes its items**. The items simply become *Uncategorized* and keep their stock counts, locations, and history intact.

---

## Running low & One-tap reordering

When an item's quantity reaches or drops below its **Low at** threshold:
1. It is highlighted with an orange **Low** badge.
2. It moves to the top of the list (when viewing by category).
3. A **low_inventory** alert is triggered.
4. A **shopping cart icon** appears on the item row.

<!-- IMAGE PLACEHOLDER: inventory-shopping-handoff.png -->
> 📷 **Image Placeholder: `inventory-shopping-handoff.png`**  
> *Low-stock item showing the shopping cart button, and the dialog choosing which shopping list to send it to.*

### Adding to a shopping list
Tap the **cart icon** next to any low item:
- **One shopping list:** The item is instantly added to your household shopping list.
- **Multiple lists:** A modal opens showing your lists (e.g. *Groceries*, *Costco*, *Hardware*). Tap the list you want.
- A green checkmark confirms the item has been queued for shopping.

> [!IMPORTANT]
> **Stock does not update automatically when purchased.** Ticking an item off on the [Shopping List](Shopping-Lists) does not automatically increase your inventory count. Update the count in Inventory when you unpack your groceries.

---

## Smart restock forecasting

OurHome can predict when you will run out of an item before it happens.

<details>
<summary><b>🔍 How depletion forecasting works</b></summary>

When you fill in **Restock every (days)**:
1. OurHome notes the date of your last restock (any positive adjustment).
2. It projects your depletion date: `lastRestockedAt + reorderIntervalDays`.
3. Every time you restock the item, the forecast automatically resets to a full cycle from that day.
4. The background reminder engine inspects items approaching their predicted depletion date and surfaces reminders before you run out.

</details>

---

## Mobile app & NFC tags

If you use the [OurHome Companion App for Android](Android-App), you can update inventory directly from your physical pantry or fridge using adhesive NFC stickers.

<!-- IMAGE PLACEHOLDER: inventory-mobile-nfc.png -->
> 📷 **Image Placeholder: `inventory-mobile-nfc.png`**  
> *Android companion app showing the inventory tab, NFC scan prompt, and quick adjustment bottom sheet.*

### How NFC inventory tags work
1. **Stick a tag:** Place an inexpensive NFC sticker on a shelf, container, or appliance (e.g., inside the pantry door next to the coffee beans).
2. **Program the tag:** Tap the tag with your phone using the OurHome app and bind it to the inventory item.
3. **Daily use:** Tap your phone to the tag:
   - Instantly deduct or restock units.
   - Send the item directly to your shopping list.
   - View recent scan history.

Every scan is recorded in the household **Activity Feed** so you can see when items were restocked or consumed.

---

## Home Assistant integration

OurHome exposes a secure, read-only REST feed of your household stock for home automation dashboards.

- Found under **Settings → Home Assistant**.
- Feeds live counts, low counts, and item slugs to Home Assistant sensors.
- Perfect for displaying low-stock reminders on wall-mounted smart home tablets.

---

## Who can do what

These are the default permissions. The Head of House can customize them in **Members → Permissions**.

| Role | Adjust counts (±) | Add items | Edit & remove items | Manage categories |
| --- | :-: | :-: | :-: | :-: |
| **Head of House** | ✅ | ✅ | ✅ Anyone's | ✅ |
| **Manager** | ✅ | ✅ | ✅ Anyone's | ✅ |
| **Member** | ✅ | ✅ | ✅ Anyone's | ✅ |
| **Teen** | ✅ | ✅ | Only their own | ❌ |
| **Child** | ❌ | ❌ | ❌ | ❌ |
| **Guest** | ❌ | ❌ | ❌ | ❌ |

For full permission matrix details, see [Members & Roles](Members-and-Roles).

---

**Next:** [Rooms & Floors](Rooms-and-Floors) · Back to [Home](Home)
