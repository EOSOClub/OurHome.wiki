# 🧾 Paperless Bill Import

OurHome can import bills and payment receipts from [Paperless-ngx](Paperless-ngx), so they show up on the [Bills](Bills-and-Payments) page without anyone typing them in. Bills can reach Paperless by email (for example a Proton Mail folder, through the [Proton Mail Bridge](Proton-Mail-Bridge)) or as phone photos and uploads.

This page covers everything between Paperless and OurHome. Running Paperless itself is on the [Paperless-ngx](Paperless-ngx) page.

> [!TIP]
> **The easy way:** run `./deploy.sh -s` (or `./deploy.sh -o paperless` for just this part) and answer **yes** to **Import bills from Paperless?** It does most of this page for you; see [What the deploy script sets up](#what-the-deploy-script-sets-up). The rest of the page explains what it set up, and how to do it by hand.

---

### ⚡ At a glance

| | |
| --- | --- |
| **What's imported** | Paperless documents tagged `bill` (a bill to pay) or `bill-payment` (a receipt for one). |
| **How often** | Every 15 minutes, or straight away with **Check now**. |
| **Changes to Paperless** | None. The import only reads. |
| **What OurHome reads** | The **Amount** field (required), plus **Due date**, **Account number** and **Invoice number** if you use them. |
| **Who connects it** | The Head of House, in **Settings → Paperless bill import**. Managers can see it and use **Check now**. Each household on a server uses its own Paperless. |
| **When it's hidden** | The card only shows while your household uses Bills. |

**On this page:** [How it works](#how-it-works) · [Getting bills into Paperless](#getting-bills-into-paperless) · [Telling bills and payments apart](#telling-bills-and-payments-apart) · [The fields OurHome reads](#the-fields-ourhome-reads) · [How payments are matched to bills](#how-payments-are-matched-to-bills) · [Connecting OurHome](#connecting-ourhome) · [What the deploy script sets up](#what-the-deploy-script-sets-up) · [Checking what's imported](#checking-whats-imported) · [Rules and troubleshooting](#rules-and-troubleshooting)

---

## How it works

<!-- IMAGE PLACEHOLDER: paperless-import-pipeline-diagram.png -->
> 📷 **Image Placeholder: `paperless-import-pipeline-diagram.png`**  
> *End-to-end flowchart showing email delivery into Proton Mail, Bridge decryption, Paperless OCR processing, and OurHomeWeb synchronization.*

```mermaid
flowchart TD
    Biller["⚡ A bill arrives<br/>(email, photo or upload)"] --> Paperless["🧾 Paperless files it<br/>and reads the text"]
    Paperless --> Tag["Tagged bill or bill-payment"]
    Tag --> Fields["Amount (and Due date) filled in<br/>by you or a workflow"]
    Fields -->|"Every 15 min, read-only"| OurHome["⚡ OurHome imports it"]
    OurHome --> Bills[("💸 Bills page")]
```

1. A bill reaches Paperless (by email, phone photo, upload, or a folder on the server).
2. Paperless reads its text and tags it `bill` or `bill-payment`.
3. Someone (or a Paperless workflow, or a helper tool) fills in its **Amount**.
4. OurHome's 15-minute check imports it. A bill becomes a bill on the Bills page; a payment is matched to its bill and marks it paid.

---

## Getting bills into Paperless

Paperless reads emailed bills from **one mail folder**, so first get your bill emails into a folder of their own: make a folder named `Bills` in your mailbox and a filter that moves your billers' emails into it.

Then, in Paperless, add a **mail account** for that mailbox (*Mail → Mail accounts*) and two **mail rules** on the folder (*Mail → Mail rules*), both assigning the `bill` tag:
- **Bill attachments**, for bills that come as a PDF: consume *attachments only*.
- **Bill emails**, for bills that are just an HTML email: process the email body. Paperless turns it into a PDF.

The exact settings for a Proton mailbox, including the folder name `Folders/Bills`, are on the [Proton Mail Bridge](Proton-Mail-Bridge#configuring-paperless-ngx) page. For other providers (Gmail, Fastmail…), Paperless connects to their IMAP server, usually with an app password.

Paperless checks mail every 10 minutes. *Mail → Process mail* checks straight away.

Paper bills: photograph or upload them in Paperless; see [Document intake channels](Paperless-ngx#document-intake-channels).

---

## Telling bills and payments apart

Payment confirmations need the `bill-payment` tag instead of `bill`. A document tagged **both** is skipped. Pick one way:

### Option 1: Two folders (simplest)
Make a second folder, `Payments`, with its own filter, and a second mail rule that tags that folder `bill-payment`. You set this up by hand; the deploy script only sets up one folder.

### Option 2: Match the document text
If everything lands in one folder, let Paperless decide from the text. Edit the `bill` and `bill-payment` tags in Paperless, set their matching algorithm to **Regular expression**, and tick **case insensitive**. (If you list your billers during the deploy script's Paperless setup, it builds these patterns for you.)

<!-- IMAGE PLACEHOLDER: paperless-custom-fields-mapping.png -->
> 📷 **Image Placeholder: `paperless-custom-fields-mapping.png`**  
> *Paperless tag settings dialog showing the regular expression matching pattern for bill-payment.*

Paperless limits a pattern to **256 characters**, so keep your list of billers short. Replace `electric|water|telecom|insurance` below with your own billers' names.

**`bill-payment`**: mentions one of your billers *and* a payment phrase.
```regex
(?s)\A(?=.*\b(electric|water|telecom|insurance)\b).*(payment (was |has been )?(\w+ )?(processed|posted|confirm|received)|thank you for your payment)
```

**`bill`**: mentions one of your billers and a bill word, but *no* payment phrase.
```regex
(?s)\A(?=.*\b(electric|water|telecom|insurance)\b)(?!.*(payment (was |has been )?(\w+ )?(processed|posted|confirm|received)|thank you for your payment)).*(due|statement|invoice|bill)
```

<details>
<summary>What the patterns mean</summary>

- `(?s)` lets the pattern look across lines, so it works on multi-page documents.
- `(?=.*\b(biller1|biller2)\b)` requires at least one of your billers to be mentioned.
- `(?!.*payment...)` makes sure a payment receipt is never tagged as an unpaid bill.

</details>

Matching only runs when Paperless first takes in a document, so it won't re-tag documents you already have. Reminders and second notices still read as bills; remove the `bill` tag if one duplicates a bill you already have.

---

## The fields OurHome reads

OurHome doesn't search a document's text for amounts. It only reads these **custom fields**, filled in on each document in Paperless (by hand, by a Paperless workflow, or by a helper tool such as paperless-gpt). If a value is wrong, fix it once in Paperless and the bill updates on the next check.

| Field | Type | What OurHome does with it |
| --- | --- | --- |
| **Amount** (required) | Monetary | The amount due on a bill, or paid on a receipt. Documents without it wait and aren't imported. |
| **Due date** | Date | The bill's due date. It also puts an all-day event on the [Calendar](Calendar). |
| **Account number** | Text | Helps match a payment to its bill. |
| **Invoice number** | Text | The surest way to match a payment to its bill, and shown on the bill. |

If your fields have other names, set them in `settings.yml` under `paperless.field` (see [Configuration](Configuration#5-paperless-ngx-bill-integration-paperless)).

> [!WARNING]
> **Make tags visible to OurHome.** Tags you create in the Paperless website belong to you by default, and OurHome's read-only user can't see them. Edit each tag, open **Permissions**, and set **Owner** to none. If OurHome still can't see a custom field, check its permissions the same way.

---

## How payments are matched to bills

When a `bill-payment` document is imported, OurHome looks for its bill in this order and stops at the first match:

1. **Same invoice number.** Any bill with that **Invoice number**, even one already marked paid.
2. **Same account number.** The newest *unpaid* bill with that **Account number**. The amounts don't have to match, so part-payments work.
3. **Same sender and amount.** Among the 10 newest *unpaid* bills from the same sender ("correspondent" in Paperless): one where the payment equals the bill, or is a little more because of a card fee (up to $6 or 4% more, whichever is bigger). A payment with no sender in Paperless can't be matched this way.

If nothing matches, no bill is created from the payment. It's listed under **Skipped recently** in Settings, so you can create the bill and try again.

**Card fees:** if an electric bill is $50.00 and the payment is $51.50, OurHome records $50.00 against the bill and the extra $1.50 as a processing fee.

---

## Connecting OurHome

### 1. Create a read-only user in Paperless
The deploy script does this for you. By hand:
1. In Paperless, go to **Users & Groups → Add user** and create a user such as `ourhome`.
2. Give it only **view** permissions for **Document**, **Tag**, **Correspondent** and **Custom field**.
3. If your documents have owners, it also needs view access to the documents themselves (for example with a workflow that shares new documents with it).
4. Sign in as that user, open **My Profile → API Auth Token**, and generate a token.

### 2. Connect in OurHome (any household)
The Head of House opens **Settings → Paperless bill import** and fills in **Connect your Paperless**:
- **Paperless address**: how the OurHome server reaches it, e.g. `http://paperless:8000` on the shared Docker network.
- **Address you open it at (optional)**: the address people use in their browser, for the **Open in Paperless** links.
- **API token**: the read-only user's token.

Then click **Connect**. OurHome tests the connection first and stores the token encrypted. See also [Household Settings](Household-Settings#2-paperless-bill-import).

> [!NOTE]
> A household's Paperless address must be a **public internet address**, so one household can't make the server reach into its own network. The **server admin's household** may use a local address like `http://paperless:8000`, and the server admin can allow local addresses for other households on the **Server** page (**Paperless: allow local**).

### Or: connect through the server's files
Instead of the Settings card, the server admin can put the connection in the server's files. It's used by the server admin's household, or by the household whose id is in `PAPERLESS_HOUSEHOLD_ID`.

In OurHome's `settings.yml`:
```yaml
paperless:
  url: http://paperless:8000
  public_url: http://localhost:8200   # the address you open Paperless at, for links
```

In OurHome's `.env`:
```env
PAPERLESS_TOKEN=your-read-only-paperless-api-token
```

Then restart OurHome (`./deploy.sh --no-build` from the `docker/` folder).

---

## What the deploy script sets up

From OurHome's `docker/` folder, run `./deploy.sh -s` and answer **yes** to **Import bills from Paperless?** Then:
- **No** to **Already have Paperless-ngx running?**: the script runs Paperless for you (see [Paperless-ngx](Paperless-ngx)) and uses the admin login from its `.env`.
- **Yes**: it asks for your Paperless address, then **Set up Paperless for you?** If you say yes, it asks for an admin login, which it uses for that run only and never saves.

It can also ask for your **Billers** and **Where do your bills arrive?** (with the **Mail folder with your bills**). Once OurHome is up, it:
- Creates the `bill` and `bill-payment` tags, visible to everyone.
- Creates the **Amount**, **Due date**, **Account number** and **Invoice number** fields.
- Creates a group **Our Home (read-only)** and a view-only user **ourhome**, and puts that user's token in `.env`.
- Adds workflows: **Our Home: share new documents**, **Our Home: bill fields**, **Our Home: payment fields** (these add the empty fields when a document is tagged), and **Our Home: payments are not bills** (takes `bill` off anything tagged `bill-payment`).
- Adds two saved views: **Our Home: bills & payments** and **Our Home: waiting for an Amount**.
- If you listed billers: a correspondent for each, and text matching on the two tags.
- If you gave a mailbox: a mail account **Our Home: bills** and two rules, **Our Home: bill attachments** and **Our Home: bill emails**, which take emails up to 30 days old and use the email subject as the title.
- Restarts OurHome so the connection is used.

It's safe to run again: it finds what exists by name and only adds what's missing. If it fails partway, fix the problem and run `./deploy.sh -s --no-build`.

---

## Checking what's imported

Open **Settings → Paperless bill import**. It shows **Connected** (or **Last check failed**), when it last checked, what it imported, and anything it skipped and why, under **Skipped recently**. **Check now** runs a check straight away.

<!-- IMAGE PLACEHOLDER: paperless-preview-terminal-output.png -->
> 📷 **Image Placeholder: `paperless-preview-terminal-output.png`**  
> *Terminal output from the paperless:preview script displaying detected tags, document amounts, and import actions.*

If the connection is in the server's files, you can also preview what *would* be imported, without changing anything:

```bash
docker exec ourhome_web npm run paperless:preview
```

It looks at the last 30 days (add `-- 90` for 90 days). Example output:
```text
[preview] setup in Paperless:
  tag "bill"                           id 14
  tag "bill-payment"                   id 15
  field "Amount"                       id 2 (monetary)
  field "Due date"                     id 3
  ...
[preview] 3 tagged document(s):
  #512   City Water - October                             BILL     USD57.39  due 2026-10-20  City Water
  #518   Electric payment                                 PAID     USD91.10  paid 2026-10-05  Electric Co
  #520   Phone bill                                       WAIT  no Amount yet
```

The preview only reads the server's files. For a household connected through the Settings card, it stops with *Set PAPERLESS_URL and PAPERLESS_TOKEN first.*; use the Settings card instead.

---

## Rules and troubleshooting

- **Read-only:** the import never changes anything in Paperless. Only the one-time setup above writes to Paperless.
- **Starts fresh:** the first check only notes the time. Documents already in Paperless before you connected aren't imported, only ones added or changed afterwards.
- **Waits until a document is finished:** a document is imported once it's been unchanged for 10 minutes, has an **Amount**, and isn't waiting for review (tagged `paperless-gpt`).
- **Bills follow Paperless:** editing a bill's document in Paperless updates the bill on the next check. Payments are imported once; correct them on the bill's page in OurHome.

**Reasons under Skipped recently:**

| Reason | What to do |
| --- | --- |
| `no Amount yet` | Fill in **Amount** in Paperless. The next check picks it up. |
| `negative Amount` | Enter the amount as a positive number. |
| `waiting for review in Paperless` | Finish the review (remove the `paperless-gpt` tag). |
| `no matching unpaid bill` | Create the bill in OurHome (or fix its invoice or account number), then make a small edit to the payment in Paperless so it's checked again. |
| `tagged as both bill and bill payment` | Remove one of the two tags. |

---

**Next:** [Home Assistant](Home-Assistant) · Back to [Home](Home)
