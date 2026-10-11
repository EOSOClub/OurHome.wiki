# 🧾 Paperless Bill Import

OurHome can import bills and payment receipts from [Paperless-ngx](Paperless-ngx), so they show up on the [Bills](Bills-and-Payments) page without anyone typing them in. Bills can reach Paperless by email (for example a Proton Mail folder, through the [Proton Mail Bridge](Proton-Mail-Bridge)) or as phone photos and uploads.

> [!TIP]
> **The easy way:** run `./deploy.sh -s` and answer yes to Paperless and to "Set up Paperless for you?" (see [section 7](#7-connecting-ourhome-to-paperless)). It does most of this page for you. The sections below explain what it sets up, and how to do it by hand.

---

### ⚡ At a glance

| Attribute | Details |
| --- | --- |
| **Data source** | Paperless-ngx documents tagged `bill` or `bill-payment`. |
| **Sync frequency** | Every 15 minutes (with the automated reminder sweep) and on demand via **Check now**. |
| **Data flow** | Read-only import; OurHomeWeb never modifies or deletes documents in Paperless. |
| **Required custom field** | `Amount` (Monetary data type). |
| **Optional custom fields** | `Due date` (Date), `Account number` (Text), `Invoice number` (Text). |
| **Payment matching** | By invoice number, then account number, then sender and amount (allowing for a card fee). |
| **Who connects it** | The Head of House, in **Settings → Paperless bill import**. Each household on a server uses its own Paperless. |

---

## The complete pipeline architecture

<!-- IMAGE PLACEHOLDER: paperless-import-pipeline-diagram.png -->
> 📷 **Image Placeholder: `paperless-import-pipeline-diagram.png`**  
> *End-to-end flowchart showing email delivery into Proton Mail, Bridge decryption, Paperless OCR processing, and OurHomeWeb synchronization.*

```mermaid
flowchart TD
    subgraph EmailIntake["1. Email Delivery"]
        Utility["⚡ Utility / Biller Email"] --> Proton["📮 Proton Mail Inbox"]
        Proton -->|Filter Rule| BillsFolder["📁 Folders/Bills"]
    end

    subgraph BridgeDecryption["2. Local Decryption"]
        BillsFolder <-->|Encrypted TLS| Bridge["📬 Proton Mail Bridge"]
        Bridge -->|Decrypted IMAP :143| Paperless["🧾 Paperless-ngx"]
    end

    subgraph PaperlessProcessing["3. Document Processing"]
        Paperless --> Gotenberg["Gotenberg: Convert HTML to PDF"]
        Paperless --> OCR["Tika & OCR: Extract Text"]
        OCR --> Tags["Tag: bill or bill-payment"]
        Tags --> Fields["You or a workflow fill in: Amount, Due date"]
    end

    subgraph OurHomeSync["4. OurHome Synchronization"]
        Fields -->|Every 15 min, read-only| Sweep["⚡ OurHome's 15-minute check"]
        Sweep --> Ledger[("💸 Bills & Payments Ledger")]
    end
```

---

## 1. Proton Mail setup: Folders & filters

<!-- IMAGE PLACEHOLDER: paperless-proton-filter-rules.png -->
> 📷 **Image Placeholder: `paperless-proton-filter-rules.png`**  
> *Proton Mail web settings showing the creation of the Bills folder and automated sender filter rules.*

Paperless reads bills from one mail folder, so first get your bill emails into a folder of their own. (Not using Proton? Do the same with your provider's folders and filters, and skip section 2.)

### Step 1: Create the Bills folder
In Proton Mail (web or mobile):
1. Navigate to **Folders / Labels** in settings.
2. Click **Add folder** and name it `Bills` (or `Bills & Statements`).
3. Optionally, create a separate folder named `Payments` if you prefer separating bills from receipts at the email level.

### Step 2: Configure automated routing filters
Create an automated filter in Proton Mail to route billing statements directly into your folder:
1. Go to **Settings → Filters → Add filter**.
2. Name the filter: `Auto-route Bills`.
3. Set the conditions using senders or keywords, for example:

```text
Conditions (Match ANY):
- Sender contains "billing@"
- Sender contains "ebill@"
- Sender contains "invoicing@"
- Sender matches "utility.com" OR "electric.com" OR "water.gov"
- Subject contains "bill is ready" OR "statement available" OR "invoice"
```

4. Set the filter action:
   * **Move to folder**: `Bills`
   * **Mark as read**: (Optional, keeps your unread inbox counter clean)

---

## 2. Proton Mail Bridge connection

Proton Mail Bridge decrypts your mailbox locally and exposes it over standard IMAP inside the Docker network.

In Paperless-ngx, navigate to **Mail → Mail accounts → Add**:

| Field | Value | Rationale |
| --- | --- | --- |
| **Name** | `Proton Mail Bills` | Identifiable account name. |
| **IMAP server** | `protonmail-bridge` | Container name on the shared `ourhome_net` Docker network. |
| **IMAP port** | `143` | Internal IMAP listening port. |
| **IMAP security** | **None** | Traffic is isolated within Docker; self-signed certificate is issued for 127.0.0.1. |
| **Username** | The username from the Bridge's `info` command | Usually your Proton address. |
| **Password** | The password from the Bridge's `info` command | Not your Proton account password. |

Click **Test** to confirm the connection succeeds.

---

## 3. Paperless-ngx mail rules

Configure two automated intake rules in Paperless under **Mail → Mail rules → Add**:

### Rule A: PDF bill attachments
Catches utility statements and bills delivered as PDF files:
* **Name**: `Proton: PDF bills`
* **Account**: `Proton Mail Bills`
* **Folder**: `Folders/Bills` (Proton presents user folders with the prefix `Folders/`)
* **Consumption scope**: *Attachments only*
* **Attachment type**: *Attachments only*
* **Action**: *Mark as read*
* **Assign tag**: `bill`

### Rule B: HTML statement bodies
Catches paperless bills delivered purely as formatted HTML email bodies (e.g., cellular statements or receipt summaries without attachments):
* **Name**: `Proton: HTML statements`
* **Account**: `Proton Mail Bills`
* **Folder**: `Folders/Bills`
* **Consumption scope**: *Only process the email body (as .eml)*
* **Action**: *Mark as read*
* **Assign tag**: `bill`
* Gotenberg (part of the Paperless stack) turns the email into a PDF.

Paperless checks mail every 10 minutes; *Mail → Process mail* checks straight away.

---

## 4. Tagging strategies & regex content matching

When bills and payment confirmations arrive from the same utility provider into the same folder, use one of the following tagging strategies:

### Strategy 1: Separate Proton folders (Simplest)
Create two folders in Proton: `Bills` and `Payments`. Configure one mail rule to tag `Folders/Bills` with `bill`, and a second mail rule to tag `Folders/Payments` with `bill-payment`.

A document tagged **both** `bill` and `bill-payment` is skipped. The deploy script's setup adds a Paperless workflow (**Our Home: payments are not bills**) that removes `bill` from anything tagged `bill-payment`, to prevent that.

### Strategy 2: Regular expression content matching
If all emails land in a single folder, edit the `bill` and `bill-payment` tags in Paperless. Change their matching algorithm from *None* to **Regular expression (case-insensitive)**.

<!-- IMAGE PLACEHOLDER: paperless-custom-fields-mapping.png -->
> 📷 **Image Placeholder: `paperless-custom-fields-mapping.png`**  
> *Paperless tag settings dialog showing the regular expression matching pattern for bill-payment.*

Paperless limits a pattern to **256 characters**, so keep your list of billers short. Replace `electric|water|telecom|insurance` below with your own billers' names. (If you list billers in the deploy script's Paperless setup, it builds these patterns for you.)

#### The `bill-payment` tag pattern
Matches documents containing your biller names alongside payment confirmation phrases:
```regex
(?s)\A(?=.*\b(electric|water|telecom|insurance)\b).*(payment (was |has been )?(\w+ )?(processed|posted|confirm|received)|thank you for your payment)
```

#### The `bill` tag pattern
Matches documents containing your biller names and bill keywords, while explicitly excluding payment confirmations:
```regex
(?s)\A(?=.*\b(electric|water|telecom|insurance)\b)(?!.*(payment (was |has been )?(\w+ )?(processed|posted|confirm|received)|thank you for your payment)).*(due|statement|invoice|bill)
```

> [!TIP]
> **Regex breakdown**:
> * `(?s)`: Single-line mode; allows `.` to match newlines across multi-page documents.
> * `(?=.*\b(biller1|biller2)\b)`: Positive lookahead ensuring at least one of your designated billers is mentioned.
> * `(?!.*payment...)`: Negative lookahead ensuring payment receipts are never accidentally tagged as unpaid bills.
>
> Matching only runs when Paperless first takes in a document, so it won't re-tag documents you already have. Reminders and second notices still read as bills; remove the `bill` tag if one duplicates a bill you already have.

---

## 5. Custom fields & metadata extraction

Paperless reads the text of each document, but OurHome doesn't search that text for amounts. It only reads these **custom fields**, which you fill in on each document in Paperless (by hand, with a Paperless workflow, or with a helper tool such as paperless-gpt). If a value is wrong, fix it once in Paperless and the bill updates on the next check.

| Custom Field Name | Data Type | Role in OurHome |
| --- | --- | --- |
| **Amount** (Required) | Monetary | The amount due on a bill, or the amount paid on a receipt. Documents without it wait and aren't imported. |
| **Due date** | Date | The bill's due date. OurHome also puts an all-day event on the [Calendar](Calendar) on this date. |
| **Account number** | Text | Used to match incoming payments to their bills. |
| **Invoice number** | Text | The strongest way to match a payment to its bill, and shown on the bill. |

If your fields have other names, set them in `settings.yml` under `paperless.field` (see [Configuration](Configuration#5-paperless-ngx-bill-integration-paperless)).

> [!WARNING]
> **Owner permissions**: Tags, custom fields, and correspondents created in the Paperless UI are private by default. In Paperless, edit each custom field and tag, go to **Permissions**, and set **Owner: None**. If left owned, they remain invisible to the read-only API token.

---

## 6. How OurHome matches payments to bills

When a document tagged `bill-payment` is imported, OurHome attempts to link it to an existing unpaid bill using a 3-tier matching priority:

1. **Invoice Number Match**: Highest priority. If the payment document contains the exact `Invoice number` as an unpaid bill, they are linked instantly.
2. **Account Number Match**: If invoice numbers are absent, OurHome matches the payment by `Account number`.
3. **Correspondent & Amount Match**: Otherwise, a bill from the same **correspondent** (who sent it, in Paperless) whose amount equals the payment, or is only a card fee less.

Payments are only matched to **unpaid** bills. If nothing matches, the payment isn't turned into a bill; it's listed under **Skipped recently** in Settings.

### Credit card processing fees & surcharges
Utilities frequently add small surcharges (e.g., a $1.50 convenience fee for credit card payments). If an electric bill is $50.00 and the matching payment is $51.50, OurHome automatically records the $50.00 payment toward the bill and records the extra $1.50 as a processing fee.

---

## 7. Connecting OurHome to Paperless

### Automated setup via deploy script
From OurHome's `docker/` folder, run:
```bash
./deploy.sh -s
```
Answer **yes** to Paperless and to **"Set up Paperless for you?"**, and give a Paperless admin login (used for that run only, never saved). Optionally list your billers and a bills mailbox. Once OurHome is up, the script:
* Creates the `bill` and `bill-payment` tags, visible to everyone.
* Creates the `Amount`, `Due date`, `Account number` and `Invoice number` custom fields.
* Creates a group **Our Home (read-only)** and a user **ourhome** with view-only rights, and that user's API token, which it puts in `.env`.
* Adds workflows (share new documents with that group, add the empty fields when a document is tagged, take `bill` off payments) and two dashboard views (all bills & payments, and those still waiting for an Amount).
* If you listed billers: a correspondent for each, and content matching on the two tags.
* If you gave a mailbox: a mail account on your bills folder and the two mail rules above.
* Restarts OurHome so the connection is used.

It's safe to run again: it finds what exists by name and only adds what's missing.

### Connecting in OurHome (any household)
The Head of House opens **Settings → Paperless bill import**, enters the **Paperless address** as the server reaches it (e.g. `http://paperless:8000`), optionally the **Address you open it at**, and the read-only user's **API token**, then taps **Connect**. OurHome checks the connection first and stores the token encrypted. A household's Paperless must be on a public address unless the server admin allows a local one; see [Paperless-ngx](Paperless-ngx#2-connect-ourhome).

### Manual connection (server admin's household)
Instead, the server admin's household can use the server's files:
1. In OurHome's `settings.yml`:
   ```yaml
   paperless:
     url: http://paperless:8000
     public_url: http://localhost:8200
   ```
2. In OurHomeWeb's `.env`:
   ```env
   PAPERLESS_TOKEN=your-read-only-api-token
   ```
3. Restart the container:
   ```bash
   ./deploy.sh --no-build
   ```

### Dry-run preview verification
Verify what OurHome will import before applying changes to your live household database:

<!-- IMAGE PLACEHOLDER: paperless-preview-terminal-output.png -->
> 📷 **Image Placeholder: `paperless-preview-terminal-output.png`**  
> *Terminal output from the paperless:preview script displaying detected tags, document amounts, and import actions.*

```bash
docker compose exec web npm run paperless:preview
```

It reads Paperless and shows what *would* happen, looking at the last 30 days (`npm run paperless:preview -- 90` for 90 days). It changes nothing. Example output:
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

Then open **Settings → Paperless bill import** in OurHome. It shows whether it's connected, when it last checked, what it imported, and anything it skipped and why. **Check now** runs a check straight away.

---

## Safety rules & troubleshooting

* **Read-only**: the import never changes anything in Paperless. (Only the one-time setup above writes to Paperless, with the admin login you give it.)
* **Starts fresh**: the first check only notes the time. Documents already in Paperless before you connected are not imported; only ones added or changed afterwards.
* **Waits until a document is finished**: a document is imported once it's been unchanged for 10 minutes, has an **Amount**, and isn't tagged `paperless-gpt` (waiting for review).
* **Bills follow Paperless**: editing a bill's document in Paperless updates the bill on the next check. Payments are imported once; correct them on the bill's page in OurHome.
* **Skipped document reasons** (shown under **Skipped recently** in Settings):
  * `no Amount yet`: The document lacks the `Amount` custom field value. Fill it in Paperless; the next 15-minute sweep will pick it up.
  * `no matching unpaid bill`: The payment document could not find a corresponding open bill. Create the bill in OurHome, then make a minor edit in Paperless to trigger re-evaluation.
  * `tagged as both bill and bill payment`: The document carries both tags; remove one tag to resolve the ambiguity.

---

**Next:** [Home Assistant](Home-Assistant) · Back to [Home](Home)
