# 🛒 Shopping Lists

The **Shopping** page is the household's shared shopping list. Anyone can add what's needed, and whoever goes to the shop ticks things off as they go.

---

## Your lists

Your household can have **more than one list**, for example *Weekly groceries*, *Hardware store* and *Amazon*. They appear as buttons along the top of the page. Each shows how many things are still to buy. Tap one to open it. The list you picked is remembered in the page address, so a refresh or a bookmark keeps you on it.

![The Shopping page: list buttons, the summary, the add box, items grouped by category and the In cart section](images/shopping-overview.png)

At the top you'll also see a quick summary for the open list, like **3 to buy · 2 in cart · Est. total $24.50 + 1 unpriced**. The estimated total adds up the **Est. price × quantity** of everything still to buy; "unpriced" counts the items with no price yet. Once everything is bought, it just says how many are in the cart.

### Making a list

*If you're allowed to:* tap **+ New list**, give it a name, pick a **Type** (Grocery, Supplies, Hardware, Amazon or General), and tap **Create**. The type is just a label; every list works the same way.

Next to the open list you'll find a **pencil** to rename it and a **bin** to delete it (if you're allowed to).

> [!WARNING]
> **Deleting a list deletes everything on it**, whoever added it. You'll be asked to confirm, and told how many items will go.

---

## Adding something

Type what you need in the **Add an item…** box, change the quantity if you need more than one (up to 999), and tap **+** (or press Enter). It's added to the list that's open.

Tick **Recurring** for things you buy every time, like milk or bread. See [Things you always buy](#things-you-always-buy).

Tap **More options** to add extra details (**Hide options** folds them away again):

![The add box with More options open: priority, category, est. price, notes and a link with Fetch details](images/shopping-add-options.png)

| Field | What it's for |
| --- | --- |
| **Priority** | Low, Medium (the default) or High |
| **Category** | A coloured label to group items, like *Dairy* or *Cleaning*. Your household sets these up in **Settings → Categories** |
| **Est. price** | Roughly what **one** costs, used for the estimated total |
| **Notes** | Any details: brand, size, "the blue one" |
| **Link** | A web address for the exact product |

> [!TIP]
> **Paste a product link and tap Fetch details.** OurHome visits the page and tries to find the name, price and a picture. It only fills in the name and price if you've left them empty, but a picture it finds replaces any picture already there. Most shop sites work, Amazon and grocery stores included. A few block it, or only show the price inside a web browser, so the price or picture can be missing and you fill it in yourself. If nothing comes back, you'll see *Couldn't read that link - fill the details in manually.* The link is still saved. If you save an item with a link but no picture, OurHome tries once more to find a picture for it.

### In the Android app

The [Android app](Android-App)'s **Shop** tab has the same add box. Type a name and tap **+** to add it straight away, or tap **More options** under the box to open **New item** with every field above: quantity, priority, category, est. price, link (with **Fetch details** and the picture it finds), notes and **Recurring**. Whatever you typed in the box is already filled in as the name. Tap **Add** at the top to put it on the open list.

![The app's New item form: name, quantity, priority, category, est. price, link with Fetch details, notes and Recurring](images/android-shopping-new-item.png)

The app's list shows the same details as the website. Under each name, one line holds the price of **one**, *Recurring* and *High priority* if they apply, and then the notes. Notes too long for the line end in *...*: tap the line to read the rest. Tapping anywhere else on the item still ticks it off. Below that come the picture the link had and the link itself (*View on Amazon* and the product number, or the shop's address). Tap the link to open the product page in your browser.

![The Hardware store list in the app: each item with its price and notes on one line under the name, like "$7.48 · For Riley's new shelves", and Shelf brackets with a View on Amazon link](images/android-shopping-rows.png)

---

## At the shop

Items still to buy are grouped by **category** (in A to Z order, with **Uncategorized** last), so things that go together are listed together. If nothing on the list has a category, there are no headings. Within a group, items are in the order they were added; priority doesn't change the order.

Each item shows its notes, the price of **one**, and a picture if the link had one. It also shows its quantity if it's more than one (for example *×2*), and its priority while it's still to buy. On a phone, the item's name gets the whole width of the row, so a long name from **Fetch details** shows as much as fits. The link goes under it, and the price, the notes, the priority and the buttons share the bottom line. Notes too long for that line end in *...*: tap them to read the rest, and tap again to fold them away.

![Shopping rows on a phone: a long item name across the whole row with ×20 beside it, the link under it, and the price, priority and buttons on the bottom line](images/shopping-phone-rows.png)

- **Tap the round button** next to an item when it's in your basket. It moves down to **In cart**.
- Tapped the wrong one? Tap it again to put it back.
- Items with a **link** show *View on Amazon*, or for other shops the website's address (for example *target.com*). Tap it to open the product page.

### When you're done: Clear bought

Tap **Clear bought** in the **In cart** section to tidy up. You'll be asked to confirm.

- **One-off items** are removed from the list for good.
- **Recurring items** stay on the list and are simply un-ticked, ready for next time.

You only see **Clear bought** if you're allowed to remove items, and it only removes the one-off items you're allowed to remove (for a Teen, the ones they added). Anything else stays in the cart, and the confirmation says how many will stay.

---

## Things you always buy

Items marked **Recurring** (shown with a repeat icon, two arrows in a loop) never disappear when you clear the list. They go back to "to buy" automatically. This is handy for the weekly basics, so nobody has to add them again every week.

---

## Changing or removing an item

- Tap the **pencil** to change an item's name, quantity, price, notes, link, category (or **None**) and whether it's **Recurring**, then tap **Save**. In the app, the pencil opens **Edit item** with the same fields, plus **Delete item**.
- Tap the **bin** to remove it. It disappears straight away, but an **Undo** button pops up for about 5 seconds in case you didn't mean it.

---

## Adding from Inventory

If your household uses [Inventory](Inventory), items that are running low show a **cart button** (if you're allowed to add shopping items). Tap it to add that item to a shopping list, by name, with a quantity of 1. If you have more than one list, you'll be asked which; with only one, it goes straight on. The button turns into a tick once it's added (until you reload the page). If there are no lists yet, create one on the Shopping page first.

With the [Android app](Android-App), an NFC tag on the shelf can do the same with one tap: its quick notification has an **Add to list** button. It skips the item if it's already on the list and not yet bought. See [Scanning NFC Tags](Scanning-NFC-Tags#2-quick-notification).

> [!NOTE]
> - Running low **doesn't** add things to the list automatically. Someone needs to tap the cart button.
> - Ticking something off as bought **doesn't** update the stock count in Inventory. Update it there when you put things away.

---

## Who can do what

These are the defaults. The Head of House can change them for everyone, or for one person, in **Household members → Permissions**. Items on the lists (**Shopping items**) and the lists themselves (**Shopping lists**) have separate switches.

| | Tick things off | Add items | Edit and remove items | Create, rename and delete lists |
| --- | :-: | :-: | :-: | :-: |
| **Head of House, Manager, Adult** | ✅ | ✅ | ✅ Anyone's | ✅ |
| **Teen** | ✅ | ✅ | Only their own | ❌ |
| **Child** | ✅ | ✅ | ❌ | ❌ |
| **Guest** | ❌ | ❌ | ❌ | ❌ |

More detail: [Members & Roles](Members-and-Roles).

---

**Next:** [Inventory](Inventory) · Back to [Home](Home)
