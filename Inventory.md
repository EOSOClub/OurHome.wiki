# 📦 Inventory

The **Inventory** page tracks everyday household essentials, from pantry staples and freezer goods to cleaning supplies and toiletries. It helps everyone in the house know what’s in stock, alerts you when things run low, and lets you add items straight onto the shopping list with a single tap.

---

### ⚡ At a glance

| What you can do | How it works |
| --- | --- |
| **Instant stock counts** | Tap **+** or **−** on any item to update quantities in seconds. |
| **Low stock alerts** | Set a **Low at** number; items get an orange **Low** badge and a notification goes out when they run low. |
| **One-tap reordering** | Tap the **cart icon** on low items to send them directly to a shopping list. |
| **Smart depletion forecast** | Enter restock frequencies to predict when items will run out before they do. |
| **Room or Category grouping** | Group by where it's kept (*Kitchen*, *Garage*) or by type (*Pantry*, *Cleaning*). |
| **NFC sticker support** | Tap NFC stickers with the [Android app](Android-App) to use up or restock items on the spot. |

**On this page:** [The Inventory screen](#the-inventory-screen) · [Adjusting stock levels](#adjusting-stock-levels) · [Adding and managing items](#adding-and-managing-items) · [Categories](#categories) · [Running low & One-tap reordering](#running-low--one-tap-reordering) · [Smart restock forecasting](#smart-restock-forecasting) · [Mobile app & NFC tags](#mobile-app--nfc-tags) · [Home Assistant integration](#home-assistant-integration) · [Who can do what](#who-can-do-what)

---

## The Inventory screen

<!-- IMAGE PLACEHOLDER: inventory-overview.png -->
> 📷 **Image Placeholder: `inventory-overview.png`**  
> *Overview of the Inventory dashboard showing item rows, category pills, stock steppers, low-stock warning badges, and the search/filter bar.*

At the top of the page you'll find a quick summary (for example **24 items · 3 low**), quick-add tools, and filtering options:

- **Search items…**: Live search by item name.
- **Low only**: Show only the items that are running low. The button shows how many, for example **Low only (3)**. Tap it again to show everything.
- **Grouping selector**: Switch between **By category** and **By room** (only shown when your household has set up [rooms and floors](Rooms-and-Floors)).

**By category** lists categories from A to Z, with **Uncategorized** last. **By room** groups items under each floor and then each room, in your household's order. Rooms without a floor are under **Other rooms**, and items with no place set are under **No room set**. Within each group, low items come first, then the rest from A to Z.

Each item shows its count and unit (for example *4 rolls*), its **Low at** level, and where it's kept.

---

## Adjusting stock levels

Updating stock is designed to be frictionless for everyone in the household.

<!-- IMAGE PLACEHOLDER: inventory-adjusters.png -->
> 📷 **Image Placeholder: `inventory-adjusters.png`**  
> *Close-up of an inventory row highlighting the quick ± steppers, custom amount input box, and low-stock badge.*

### 1. Quick steppers (±1)
Tap the round **−** and **+** buttons on the left of any item to adjust its count by 1.
- Counts never drop below zero. The **−** button is greyed out at 0.
- Changes save straight away. Other people see them next time their page refreshes.

### 2. Bulk adjustments (amount box)
Used when putting away groceries or using multiple units:
1. Type a number in the small box next to the item (e.g. `6`). Fractions like `0.5` are fine.
2. Tap **+** to restock that amount, or **−** to deduct it.
3. The box clears once applied.

On a phone, this box sits on its own line under the item.

> [!TIP]
> **Who can update stock?** Using things up and restocking isn't counted as editing, so anyone with *any* Inventory permission can tap **+** or **−** on every item, including Teens. By default, Children and Guests can't change counts; they don't see the buttons at all.

---

## Adding and managing items

*If you have permission to add items:* Use the **Add an item…** bar at the top of the page.

<!-- IMAGE PLACEHOLDER: inventory-add-item.png -->
> 📷 **Image Placeholder: `inventory-add-item.png`**  
> *The Quick Add bar expanded with "More options", displaying fields for units, thresholds, categories, and room locations.*

### Quick add
Type the item name, enter the starting count (it starts at 0), and tap **+** (or press Enter).

### Detailed options
Tap **More options** to configure tracking details:

| Field | Purpose | Example |
| --- | --- | --- |
| **Name** | What the item is called *(required)* | *Paper Towels* |
| **Starting quantity** | How many you currently have | `8` |
| **Unit** | Measurement label shown next to the number | `rolls`, `cans`, `bottles`, `oz` |
| **Low at** | The count at which the item counts as running low. Leave it at `0` to never flag it | `2` *(low when there are 2 or fewer)* |
| **Restock every (days)** | Roughly how often you buy more | `14` *(used to predict when you'll run out)* |
| **Category** | Coloured tag grouping items together | *Pantry*, *Bathroom*, *Cleaning* |
| **Kept in** | The room or floor where it's stored (only shown if your household uses [rooms and floors](Rooms-and-Floors)) | *Kitchen*, *Garage* |

The **Kept in** choice stays filled in after you add an item, so you can add a whole cupboard's worth in a row.

To change an item later, tap its **pencil**, change the details and tap the **tick** to save. You change the *count* with the **+** and **−** buttons, not here. To remove an item, tap the **bin** and confirm. Removing an item also deletes its history of adjustments.

---

## Categories

Categories organize items into distinct groups with customizable color dots.

- Tap **Manage categories** at the top of the page to see them all.
- Type a name under **New category**, pick a **Color**, and tap **+** to add it.
- Tap the **✕** on any category to delete it. You'll be asked to confirm, and told how many items use it.

> [!NOTE]
> **Safe category removal:** Deleting a category **never deletes its items**. The items simply become *Uncategorized* and keep their stock counts, locations, and history intact.

---

## Running low & One-tap reordering

When an item's count drops to or below its **Low at** number (and that number is more than 0):
1. It gets an orange **Low** badge.
2. It moves to the top of its group.
3. A **Low stock** notification goes to whoever added the item and to everyone allowed to edit everyone's stock (by default the Head of House, Managers and Members). OurHome checks every 15 minutes. If email is set up, they're emailed the first time too.
4. A **shopping cart button** appears on the item (if you're allowed to add shopping items).

The notification goes away by itself once the item is restocked above its **Low at** number.

<!-- IMAGE PLACEHOLDER: inventory-shopping-handoff.png -->
> 📷 **Image Placeholder: `inventory-shopping-handoff.png`**  
> *Low-stock item showing the shopping cart button, and the dialog choosing which shopping list to send it to.*

### Adding to a shopping list
Tap the **cart icon** next to any low item:
- **One shopping list:** The item is added to it straight away, with a quantity of 1.
- **Multiple lists:** A box opens showing your lists (e.g. *Groceries*, *Costco*, *Hardware*) and how many things are open on each. Tap the list you want.
- **No lists yet:** You'll be asked to create one on the Shopping page first.
- A green tick confirms the item was added. The cart button stays a tick until you leave or refresh the page, so you don't add it twice by accident.

> [!IMPORTANT]
> **Stock does not update automatically when purchased.** Ticking an item off on the [Shopping List](Shopping-Lists) does not automatically increase your inventory count. Update the count in Inventory when you unpack your groceries.

---

## Smart restock forecasting

OurHome can predict when you will run out of an item before it happens.

<details>
<summary><b>🔍 How depletion forecasting works</b></summary>

When you fill in **Restock every (days)**:
1. OurHome notes the date you last restocked the item (any time its count went **up**). If it's never been restocked, it counts from the day you set the number.
2. It predicts you'll run out that many days later. For example, restocked on the 1st with *Restock every 14 days* means it expects you to run out around the 15th.
3. Every time you restock, the prediction starts again from that day.
4. When the predicted day is **3 days or less** away, a *"Predicted to run out soon"* reminder goes to the same people as low stock alerts. Items already marked **Low** get the low stock alert instead.

</details>

---

## Mobile app & NFC tags

If you use the [Our Home Android app](Android-App), you can update inventory right at the pantry or fridge using NFC stickers.

<!-- IMAGE PLACEHOLDER: inventory-mobile-nfc.png -->
> 📷 **Image Placeholder: `inventory-mobile-nfc.png`**  
> *Android companion app showing the inventory tab, NFC scan prompt, and quick adjustment bottom sheet.*

### How NFC inventory tags work
1. **Stick a tag:** Place an inexpensive NFC sticker on a shelf, container, or appliance (e.g., inside the pantry door next to the coffee beans).
2. **Set up the tag:** Tap the tag with your phone using the Our Home app and link it to the inventory item. (It can also be set up on the website in **Settings → NFC tags**.)
3. **Daily use:** Tap your phone to the tag to:
   - Use up or restock some of the item.
   - Add the item to your shopping list.

The app also keeps a history of your recent scans. Every change to a count, from a scan or from the website, also shows on the household **Activity** page, so you can see who restocked or used what. More detail: [Scanning NFC Tags](Scanning-NFC-Tags).

---

## Home Assistant integration

OurHome can share your stock levels with Home Assistant, so you can show them on a smart home dashboard (for example a wall tablet showing what's running low). Home Assistant can only *read* them this way.

- Whoever looks after settings creates a connection token in **Settings → Home Assistant connection**.
- Home Assistant then reads every item's count, unit and whether it's low, plus how many items are low.
- Step-by-step setup: [Home Assistant](Home-Assistant).

---

## Who can do what

These are the default permissions. The Head of House can customize them in **Household members → Permissions**.

| Role | Adjust counts (±) | Add items | Edit & remove items | Add categories | Delete categories |
| --- | :-: | :-: | :-: | :-: | :-: |
| **Head of House** | ✅ | ✅ | ✅ Anyone's | ✅ | ✅ |
| **Manager** | ✅ | ✅ | ✅ Anyone's | ✅ | ✅ |
| **Member** | ✅ | ✅ | ✅ Anyone's | ✅ | ✅ |
| **Teen** | ✅ | ✅ | Only their own | ✅ | ❌ |
| **Child** | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Guest** | ❌ | ❌ | ❌ | ❌ | ❌ |

Adding a category goes with the **Add** switch, and deleting one with **Delete others'**. The cart button also needs permission to add **Shopping items**.

For full permission matrix details, see [Members & Roles](Members-and-Roles).

---

**Next:** [Rooms & Floors](Rooms-and-Floors) · Back to [Home](Home)
