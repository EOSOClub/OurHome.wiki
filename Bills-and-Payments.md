# 💳 Bills & Payments

The **Bills** page (titled **Bills & expenses**) keeps your household finances clear and predictable. Track recurring monthly utilities, one-off household expenses, subscription renewals, and shared costs. OurHome handles partial payments, moves recurring bills on to their next due date, and can import bills and receipts from Paperless-ngx, including ones that arrive by email.

---

### ⚡ At a glance

| What you can do | How it works |
| --- | --- |
| **Financial health stats** | Top counters show total **Outstanding**, **Overdue**, **Due this week**, and **Paid this month**. |
| **Recurring utility cycles** | Pay a recurring bill and it automatically rolls forward to its next cycle. |
| **Partial payment tracking** | Record installments on a one-off bill; it stays unpaid until the full amount is covered. |
| **Card fee separation** | Log card fees without counting them toward what the bill costs. |
| **Auto-pay tracking** | Mark bills that are paid automatically, so you know which ones need someone to pay them. |
| **Automatic bill import** | Bills and receipts filed in Paperless-ngx (scanned, or received by email) show up here on their own. |

**On this page:** [The Bills screen](#the-bills-screen) · [Adding a bill](#adding-a-bill) · [Recording payments](#recording-payments) · [Repeating & Recurring bills](#repeating--recurring-bills) · [Bill details & Document linking](#bill-details--document-linking) · [Automated bill ingestion](#automated-bill-ingestion) · [Who can do what](#who-can-do-what)

---

## The Bills screen

<!-- IMAGE PLACEHOLDER: bills-overview.png -->
> 📷 **Image Placeholder: `bills-overview.png`**  
> *The Bills overview dashboard showing the 4 stat cards, search and category filters, Overdue alert section, and upcoming bill list.*

### Summary stat cards
Under the title you'll see how many bills are unpaid and the total outstanding. Four cards then give an instant snapshot for the home:
- **Outstanding**: What's still owed across all unpaid bills.
- **Overdue**: What's owed on bills past their due date. Turns red when there are any.
- **Due this week**: What's owed on bills due in the next 7 days. Turns amber when there are any.
- **Paid this month**: The total of payments dated this calendar month (card fees not included).

These cards always count every bill, even while you're searching or filtering.

### Search and filter

Use **Search bills…** to find a bill by name, and the **All categories** box to show one category only.

### Organization & sections
Bills are arranged into three clean sections:
1. **Overdue**: Appears at the very top whenever any unpaid bill is past its due date.
2. **Upcoming**: The other unpaid bills.
3. **Paid**: A folded-away section at the bottom with settled bills. Tap **Paid (N)** to open it. It shows 12 at first; tap **Show all** for the rest.

Each bill shows its name, due date, category, who's responsible, the amount and a status badge: **Unpaid**, **Partial**, **Overdue** or **Paid**. A repeat icon marks recurring bills, and badges show **Auto-pay** and bills imported from **Paperless**. A part-paid bill also shows something like *Paid $50.00 of $150.00 · 33%*. Tap a bill to open its details.

---

## Adding a bill

*If you have permission to add bills:* Tap **+ New bill** at the top right of the page, fill in the form and tap **Save**. Only **Name** and **Amount** are required.

<!-- IMAGE PLACEHOLDER: bill-create-modal.png -->
> 📷 **Image Placeholder: `bill-create-modal.png`**  
> *The New Bill modal showing fields for title, amount, due date, category, assignee, AutoPay toggle, and recurrence rules.*

| Field | Description | Example |
| --- | --- | --- |
| **Name** | What the bill is for *(required)* | *Electric*, *Internet*, *Rent* |
| **Amount** | What the bill is for, in total *(required)* | `145.50` |
| **Due date** | When the bill must be paid by | `2026-11-15` |
| **Category** | Any label you like; type it in. The category filter lists every category you've used | *Utilities*, *Housing*, *Subscriptions* |
| **Responsible** | Person responsible for paying it | *Sam*, or *Unassigned* |
| **Repeats** | **Does not repeat**, **Daily**, **Weekly**, **Monthly** or **Every N days**, plus how often (e.g. every 3 months), optional days, and an optional **Ends on** date | *Monthly* |
| **Auto-pay enabled** | Tick if this bill is paid automatically | On/off |
| **Notes** | Account info, payment website, etc. | *Portal: pge.com / Acct #4829* |

> [!TIP]
> **Duplicate a bill in one click:** Need a bill like one you already have? Tap the **copy** button on the bill (or **Duplicate** on its details page). A new bill called *"… (copy)"* is created straight away with the same amount, category, responsible person, auto-pay, notes and repeat schedule, but no payments. Then open it and change what's different.

---

## Recording payments

When a bill is paid, tap **Mark paid** on the bill in the list, or open the bill and tap **Record payment**. Recording a payment needs permission to **add** bills.

<!-- IMAGE PLACEHOLDER: bill-payment-modal.png -->
> 📷 **Image Placeholder: `bill-payment-modal.png`**  
> *The Record Payment dialog showing amount paid, card fee, date and note.*

### 1. Paying in full
The **Amount paid** box is filled in with what's left to pay. Change the **Date** if it was paid earlier, add a **Note** if you like, and tap **Save**.

The payment is recorded as paid by **you**, the person entering it. The box underneath shows the bill's amount and what will be left.

### 2. Partial payments & installments
If you pay part of a **one-off** bill (e.g., paying `$50` toward a `$150` power bill):
- Enter the partial amount in the payment dialog.
- The bill stays **unpaid**, with a **Partial** badge and *Paid $50.00 of $150.00*.
- Once more payments cover the rest, the bill turns **paid** by itself.

This only applies to one-off bills. On a recurring bill, **any** payment counts as paying that cycle (see below).

### 3. Card & convenience fees
Many utility portals charge a processing surcharge (e.g. `$2.50` card fee).
- Enter the surcharge into the optional **Card fee** field.
- The fee is recorded with the payment (shown as *+ $2.50 fee*), but **doesn't count toward the bill's amount**. So a $100 bill paid with a $2.50 fee is fully paid by a $100 payment.

---

## Repeating & Recurring bills

Bills that repeat, such as rent, streaming services, or monthly utilities, use recurrence schedules.

When you record a payment on a recurring bill, whatever the amount:
1. The payment is added to the bill's payment history.
2. The bill's due date **moves to the next one on its schedule** (e.g. next month).
3. The bill stays **unpaid**, ready for the new cycle.
4. If the bill has a linked due-date event on the [Calendar](Calendar) (bills imported from Paperless get one), it moves forward too.

Once a recurring bill passes its **Ends on** date, the next payment works like a one-off bill's and can mark it **paid**.

> [!TIP]
> On a recurring bill that's already been paid before, the **Amount paid** box may start empty. Just type this cycle's amount.

> [!NOTE]
> Recurring bills keep every payment ever made, across all cycles. Open the bill to see the full list.

---

## Bill details & Document linking

Clicking on any bill opens its complete ledger and metadata.

<!-- IMAGE PLACEHOLDER: bill-detail-page.png -->
> 📷 **Image Placeholder: `bill-detail-page.png`**  
> *The Bill Detail view displaying account numbers, invoice reference, payment history ledger, and external document links.*

The detail page shows:
- **The amount and status**, with a progress bar: *Paid $X of $Y*, any fees, and what's remaining (or **Settled**).
- **Buttons** (depending on your permissions): **Record payment**, **Edit**, **Duplicate**, **Add to calendar** (adds an all-day event on the due date) and **Delete**.
- **Details**: category, who's responsible, currency, where it came from (**Manual**, or **Paperless (auto)** for imported bills), and the account, invoice, confirmation and reference numbers when known.
- **Open in Paperless**: For bills imported from Paperless-ngx, a link to the original document.
- **Payments**: Every payment with its date, who recorded it, any fee and note, and whether it was entered by hand (**Manual**) or imported (**Auto**). You can edit or remove a payment with its pencil or bin; the bill's status is worked out again afterwards.

Deleting a bill can't be undone.

---

## Automated bill ingestion

If your household has connected [Paperless-ngx](Paperless-ngx) (a separate program that files your documents), bills and payment receipts can arrive without anyone typing them in.

<details>
<summary><b>🤖 How the Paperless import works</b></summary>

- Paperless collects your documents: photos or scans you upload, and bill emails it picks up from an inbox (for a Proton Mail inbox, through [Proton Mail Bridge](Proton-Mail-Bridge)).
- In Paperless, documents are tagged **`bill`** or **`bill-payment`**, and their amount, due date and account number are filled in (by you, or automatically).
- Every 15 minutes, OurHome checks Paperless for new or changed ones. You can also tap **Check now** in **Settings → Paperless bill import**.
- A **`bill`** becomes an unpaid bill here, with an event on the [Calendar](Calendar) for its due date and a link back to the document.
- A **`bill-payment`** is recorded as a payment on the matching bill, matched by invoice number, then account number, then sender and amount.

Full setup and details: [Paperless Bill Import](Paperless-Import).

</details>

---

## Who can do what

These are the default permissions. The Head of House can customize them in **Household members → Permissions**.

| Role | View bills | Record payments & duplicate | Add new bills | Edit & remove bills and payments |
| --- | :-: | :-: | :-: | :-: |
| **Head of House** | ✅ | ✅ | ✅ | ✅ Anyone's |
| **Manager** | ✅ | ✅ | ✅ | ✅ Anyone's |
| **Member** | ✅ | ✅ | ✅ | ✅ Anyone's |
| **Teen** | ✅ | ❌ | ❌ | ❌ |
| **Child** | ✅ | ❌ | ❌ | ❌ |
| **Guest** | ✅ | ❌ | ❌ | ❌ |

> [!IMPORTANT]
> **Everyone in the household can see the Bills page**, including Children and Guests. Permissions only control who can change things. If that's not right for your household, ask whoever runs your server to turn Bills off.

Imported bills have no creator, so they count as "someone else's": editing or deleting them needs **Edit others'** / **Delete others'**.

For more details on household roles and permission overrides, see [Members & Roles](Members-and-Roles).

---

**Next:** [Calendar](Calendar) · Back to [Home](Home)
