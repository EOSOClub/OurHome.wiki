# 💳 Bills & Payments

The **Bills & Expenses** page keeps your household finances clear and predictable. Track recurring monthly utilities, one-off household expenses, subscription renewals, and shared costs. OurHome handles partial payments, auto-advances recurring bills, and integrates with email and Paperless-ngx so statements and receipts file themselves.

---

### ⚡ At a glance

| What you can do | How it works |
| --- | --- |
| **Financial health stats** | Top counters show total **Outstanding**, **Overdue**, **Due this week**, and **Paid this month**. |
| **Recurring utility cycles** | Pay a recurring bill and it automatically rolls forward to its next cycle. |
| **Partial payment tracking** | Record installments; the bill stays unpaid until the full balance is covered. |
| **Card fee separation** | Log card convenience fees without distorting the bill's principal balance. |
| **AutoPay tracking** | Mark bills set to auto-debit so you know what requires manual payment. |
| **Automated bill ingestion** | Connect email or Paperless-ngx to import statements and matching payment receipts. |

---

## The Bills screen

<!-- IMAGE PLACEHOLDER: bills-overview.png -->
> 📷 **Image Placeholder: `bills-overview.png`**  
> *The Bills overview dashboard showing the 4 stat cards, search and category filters, Overdue alert section, and upcoming bill list.*

### Summary stat cards
Four stat cards at the top give an instant financial snapshot for the home:
- **Outstanding**: Total balance remaining across all unpaid bills.
- **Overdue**: High-priority alert banner showing the total past-due amount in red.
- **Due this week**: Total amount coming due within the next 7 days in amber.
- **Paid this month**: Green counter showing all payments recorded during the current calendar month.

### Organization & sections
Bills are arranged into three clean sections:
1. **Overdue**: Appears at the very top whenever any bill is past its due date.
2. **Upcoming**: Active unpaid bills sorted with the soonest-due first.
3. **Paid**: A collapsible drawer at the bottom containing settled bills. Tap **Paid (N)** to expand recent payments, or click **Show all** to inspect your payment history.

---

## Adding a bill

*If you have permission to add bills:* Tap **+ New bill** at the top right of the page.

<!-- IMAGE PLACEHOLDER: bill-create-modal.png -->
> 📷 **Image Placeholder: `bill-create-modal.png`**  
> *The New Bill modal showing fields for title, amount, due date, category, assignee, AutoPay toggle, and recurrence rules.*

| Field | Description | Example |
| --- | --- | --- |
| **Name** | What the bill is for *(required)* | *Electric Utility*, *Internet*, *Rent* |
| **Amount** | Total statement balance owed | `$145.50` |
| **Due date** | When the bill must be paid by | `2026-11-15` |
| **Category** | Grouping label for budgeting | *Utilities*, *Housing*, *Subscriptions* |
| **Assignee** | Person responsible for paying it | *Sam*, or *Unassigned* |
| **AutoPay** | Indicates if this bill debits automatically | Toggle on/off |
| **Notes** | Account info, payment portal URL, etc. | *Portal: pge.com / Acct #4829* |
| **Repeats** | Recurrence schedule for repeating bills | *Monthly*, *Weekly*, or *Every N days* |

> [!TIP]
> **Duplicate a bill in one click:** Need to add a bill similar to an existing one? Open the bill and tap **Duplicate** to pre-fill its title, category, recurrence, and assignee.

---

## Recording payments

When a bill is paid, tap **Record payment** (or open the bill and tap **Mark paid**).

<!-- IMAGE PLACEHOLDER: bill-payment-modal.png -->
> 📷 **Image Placeholder: `bill-payment-modal.png`**  
> *The Record Payment dialog showing amount input, fee field, paid-by user picker, date selector, and notes.*

### 1. Paying in full
By default, the payment amount pre-fills with the remaining balance. Pick who paid it, adjust the date if paid earlier, and tap **Save**.

### 2. Partial payments & installments
If you pay part of a bill (e.g., paying `$50` toward a `$150` power bill):
- Enter the partial amount in the payment dialog.
- The bill remains **unpaid** and displays the remaining balance (e.g. *Owes $100.00*).
- Once additional payments cover the remaining balance, the bill automatically flips to **paid**.

### 3. Card & convenience fees
Many utility portals charge a processing surcharge (e.g. `$2.50` card fee).
- Enter the surcharge into the optional **Fee** field.
- The surcharge is recorded in the household payment history, but **does not count toward the bill balance**, ensuring your statement reconciles accurately.

---

## Repeating & Recurring bills

Bills that repeat, such as rent, streaming services, or monthly utilities, use recurrence schedules.

When you record a payment on a recurring bill:
1. The payment is recorded in the household ledger.
2. The bill's due date **automatically advances to the next cycle** (e.g. next month).
3. The bill status resets to **unpaid** for the new billing cycle.
4. Any linked due-date event on the household [Calendar](Calendar) moves forward in lockstep.

> [!NOTE]
> Recurring bills keep a rolling history of every payment ever made across cycles. Open the bill detail to see every statement paid over the lifetime of the bill.

---

## Bill details & Document linking

Clicking on any bill opens its complete ledger and metadata.

<!-- IMAGE PLACEHOLDER: bill-detail-page.png -->
> 📷 **Image Placeholder: `bill-detail-page.png`**  
> *The Bill Detail view displaying account numbers, invoice reference, payment history ledger, and external document links.*

The detail page shows:
- **Account & Invoice numbers**: Stored identifiers from your billing provider.
- **Payment history ledger**: Every payment, date, who paid it, and any card fees.
- **Open in Paperless**: For bills ingested from Paperless-ngx, a direct button opens the scanned PDF statement.

---

## Automated bill ingestion

OurHome supports hands-free ingestion of incoming bills and payment receipts without manual data entry.

<details>
<summary><b>🤖 How email and Paperless-ngx ingestion work</b></summary>

### 1. Scanned documents via Paperless-ngx
- When a document is tagged as an invoice in [Paperless-ngx](Paperless-ngx), OurHome automatically extracts the biller, amount, and due date.
- A new bill is created with `source: paperless` and a direct link to view the document in Paperless.

### 2. Automated email bills & receipts
- Connect your bill notifications using [Proton Mail Bridge](Proton-Mail-Bridge) or IMAP forwarders.
- Ingested bill emails create a new bill and schedule a linked due-date entry on the [Calendar](Calendar).
- When a subsequent receipt or payment confirmation email arrives, OurHome matches the invoice number or biller and automatically records the payment.

</details>

---

## Who can do what

These are the default permissions. The Head of House can customize them in **Members → Permissions**.

| Role | View bills | Record payments | Add new bills | Edit & remove bills |
| --- | :-: | :-: | :-: | :-: |
| **Head of House** | ✅ | ✅ | ✅ | ✅ Anyone's |
| **Manager** | ✅ | ✅ | ✅ | ✅ Anyone's |
| **Member** | ✅ | ✅ | ✅ | ✅ Anyone's |
| **Teen** | ✅ | ❌ | ❌ | ❌ |
| **Child** | ❌ | ❌ | ❌ | ❌ |
| **Guest** | ❌ | ❌ | ❌ | ❌ |

For more details on household roles and permission overrides, see [Members & Roles](Members-and-Roles).

---

**Next:** [Calendar](Calendar) · Back to [Home](Home)
