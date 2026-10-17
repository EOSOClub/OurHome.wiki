# ✉️ Email (SMTP Integration)

OurHome can send email through any email account that allows sending by SMTP: password reset links, an email for each new reminder, copies of bug reports, and messages from the sign-in page's contact form.

> [!TIP]
> The deploy script's walkthrough sets all of this up: `./deploy.sh -o email` (step 5).

Email is completely optional. If SMTP credentials are not configured, OurHome gracefully logs all outgoing messages to standard container output without interrupting household workflows.

---

### ⚡ At a glance

| Attribute | Details |
| --- | --- |
| **Protocol** | Standard SMTP via Nodemailer with STARTTLS (port 587) or implicit TLS (port 465). |
| **Providers** | Any SMTP provider: Proton Mail SMTP submission (`smtp.protonmail.ch`), Gmail, Fastmail, your internet provider, or a transactional service (Postmark, SendGrid, Amazon SES, Brevo). |
| **Configuration files** | Server, port, login and sender in `settings.yml` (`smtp:`); the password in `.env` (`SMTP_PASS`). |
| **Links in emails** | Built from `better_auth.url` in `settings.yml`. If it's empty, links use whatever address the request came in on. |
| **Fallback behavior** | When unconfigured, messages are written to container console logs (`[email] SMTP not configured...`) and database records are preserved. |
| **No repeats** | A reminder is emailed once, when it first appears; updates to it aren't emailed again. |

**On this page:** [Where OurHome uses email](#where-ourhome-uses-email) · [Configuration](#configuration) · [Provider setup guides](#provider-setup-guides) · [Verifying & testing email delivery](#verifying--testing-email-delivery) · [Troubleshooting](#troubleshooting)

---

## Where OurHome uses email

OurHome sends emails for four distinct household workflows:

Password reset and reminder emails are short plain text, so they look the same in every mail app. Here are both as they arrive, from the demo household (the address in the links is your OurHome address):

```text
From: Our Home <ourhome@maplehouse.example>
Subject: Reset your Our Home password

Hi Alex Morgan,

Someone requested a password reset for your Our Home account. Use the link
below to set a new password. It expires in 1 hour.

https://home.example.com/api/auth/reset-password/...?callbackURL=%2Freset-password

If you didn't request this, you can safely ignore this email.
```

```text
From: Our Home <ourhome@maplehouse.example>
Subject: Reminder: Cat food

Cat food

Predicted to run out soon - consider restocking.

View in the app: https://home.example.com/inventory

- Our Home
```

Each reminder is its own email, sent once when it first appears; there's no daily summary.

```mermaid
flowchart TD
    subgraph TriggerSources["Email Trigger Sources"]
        Auth["1. Better Auth Engine<br/>Password reset requests"]
        Sweep["2. 15-Minute Sweep Engine<br/>Overdue tasks, low stock, bills due"]
        Bugs["3. Bug Report Service<br/>Member submits bug in account menu"]
        Contact["4. Public Contact Form<br/>Inquiry from sign-in/landing page"]
    end

    subgraph MailerCore["Core Mailer: src/server/email/mailer.ts"]
        CheckConfig{"SMTP configured in<br/>settings.yml and .env?"}
        ConsoleLog["Log message to container stdout<br/><code>[email] SMTP not configured...</code>"]
        NodeMailer["Nodemailer Transporter<br/>(STARTTLS or TLS)"]
    end

    subgraph Outbound["External Delivery"]
        Gateway["SMTP Server / Gateway<br/>(e.g., smtp.protonmail.ch:587)"]
        Recipient["Recipient Mailbox"]
    end

    Auth --> MailerCore
    Sweep --> MailerCore
    Bugs --> MailerCore
    Contact --> MailerCore

    MailerCore --> CheckConfig
    CheckConfig -->|No| ConsoleLog
    CheckConfig -->|Yes| NodeMailer
    NodeMailer --> Gateway
    Gateway --> Recipient
```

### 1. Password reset requests
When a member requests a password reset from the sign-in screen, OurHome generates a secure, one-time token valid for 1 hour (`resetPasswordTokenExpiresIn: 3600`). The email includes a direct link built using your configured `better_auth.url`.

### 2. 15-minute sweep reminders
The server checks the household every 15 minutes (and whenever someone opens their notifications). When a **new** reminder appears (an overdue task, low or running-out stock, or a bill due within 3 days), OurHome sends one short plain-text email per reminder to each person who gets that reminder in the bell, for example *"Overdue task: Take out recycling"*, with a link to it. Reminders that already existed aren't emailed again. People whose account has no real email address (a `…@household.local` placeholder) simply don't receive them.

### 3. Administrator bug reports
When a household member submits a bug report via the account menu, the report is saved to MongoDB and an in-app alert is generated for the Head of House. If `bug_report.email` is configured, a copy containing device metadata and description is emailed to that address, with the reporter set as the `Reply-To`.

### 4. Public contact form submissions
When visitors submit the public contact form:
* The message is saved, and shows on the server admin's **Server** page.
* A confirmation email is sent to the visitor.
* If `contact.forward_to` is set, the message (with the visitor's IP address and browser details) is forwarded there, with the visitor's address as the `Reply-To` so you can reply directly.

---

## Configuration

Email settings are divided between public server settings in `settings.yml` and private credentials in `.env`.

### Step 1: Configure `settings.yml`
Open `settings.yml` and define your SMTP server parameters:

```yaml
# settings.yml

# Public URL used to generate links in password resets and reminder emails
better_auth:
  url: "https://home.example.com"

# SMTP server configuration
smtp:
  host: "smtp.protonmail.ch"
  port: 587
  user: "household@yourdomain.com"
  from: "Our Home <household@yourdomain.com>"

# Where public contact form messages are forwarded
contact:
  forward_to: "admin@yourdomain.com"

# Where member bug reports are delivered
bug_report:
  email: "admin@yourdomain.com"
```

### Step 2: Configure secret password in `.env`
Store the SMTP password or token in `.env`:

```env
# .env
SMTP_PASS=your-generated-smtp-password-or-token
```

Restart the web container to apply the configuration:
```bash
./deploy.sh --no-build
```

---

## Provider setup guides

<!-- IMAGE PLACEHOLDER: email-proton-smtp-token.png -->
> 📷 **Image Placeholder: `email-proton-smtp-token.png`**  
> *Proton Mail Settings showing SMTP token generation for custom domains and SMTP submission.*

### 1. Proton Mail SMTP submission (Recommended for Proton users)
Proton Mail supports direct outbound SMTP submission for custom domain addresses without needing a local bridge:
* **Host**: `smtp.protonmail.ch`
* **Port**: `587` (STARTTLS)
* **User**: Your Proton Mail address (must be a custom domain on your account).
* **Password**: An **SMTP token**, made in Proton Mail's settings under **IMAP/SMTP → SMTP tokens**. (Never use your account password.) SMTP submission needs a paid plan with a custom domain.
* **From**: The exact custom domain address configured for the token.

### 2. The Proton Mail Bridge (not supported)
The OurHomeServices Bridge is there so **Paperless can read** bill emails. OurHome doesn't send email through it by default, and it isn't a tested setup: the Bridge's certificate is only valid for `127.0.0.1`, which OurHome's mailer is likely to reject. If you use Proton Mail, use SMTP submission (above) instead.

### 3. Transactional email services (Postmark, SendGrid, Amazon SES, Brevo)
For highest deliverability and custom domain setups:

| Setting | Postmark | SendGrid | Amazon SES (US-East) | Brevo |
| --- | --- | --- | --- | --- |
| **Host** | `smtp.postmarkapp.com` | `smtp.sendgrid.net` | `email-smtp.us-east-1.amazonaws.com` | `smtp-relay.brevo.com` |
| **Port** | `587` | `587` | `587` | `587` |
| **User** | API Token | `apikey` | SES SMTP Username | Brevo login email |
| **Password** | API Token | SendGrid API Key | SES SMTP Password | Brevo SMTP Master Key |
| **From** | Verified Sender Signature | Verified Sender Identity | Verified Domain / Identity | Verified Sender Address |

### 4. Gmail (App Passwords)
If using a personal or family Gmail account:
* **Host**: `smtp.gmail.com`
* **Port**: `587`
* **User**: `yourfamily@gmail.com`
* **Password**: A dedicated 16-character **Google App Password** generated at [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords). Requires 2-Step Verification enabled.
* **From**: `yourfamily@gmail.com`

---

## Verifying & testing email delivery

### 1. Test via password reset
The easiest way to verify outbound email:
1. Open your browser in an incognito window and navigate to the sign-in screen.
2. Click **Forgot password?**.
3. Enter your account's email address and submit.
4. Check your inbox (and spam folder) for the reset link. The link works for 1 hour.

### 2. Inspect container mail logs
View live container logs while triggering an email:
```bash
docker compose logs -f web | grep email
```

#### Expected log outputs:
* **When SMTP is working**: Nodemailer silently transfers the message via TLS. No warnings appear.
* **When SMTP is off (development or not set up)**: the whole message is written to the log instead, starting with:
  ```text
  [email] SMTP not configured; skipping send to member@example.com.
  Subject: Overdue task: Take out recycling
  ```
* **When a reminder email fails** (wrong login, blocked port…):
  ```text
  [reminders] failed to email member@example.com for overdue:task:<id>: Error: Invalid login: 535 ...
  ```
  Bug report and contact-form failures are logged with `[bug-report]` and `[contact]` instead.

---

## Troubleshooting

### Emails arrive with localhost or 127.0.0.1 links
* **Cause**: `better_auth.url` in `settings.yml` is empty (so links use the address the request came in on, e.g. when you tested from the server itself) or is set to localhost.
* **Fix**: Set `better_auth.url` to the exact public HTTPS URL of your instance (e.g., `https://home.example.com`).

### Connection timed out (ETIMEDOUT) on port 587 or 465
* **Cause**: Many residential internet service providers (ISPs) block outbound port 25 and sometimes throttle port 587.
* **Fix**:
  1. Test the connection from inside the container (it has Node.js but no `nc`):
     ```bash
     docker compose exec web node -e "require('net').connect(587,'smtp.protonmail.ch').on('connect',()=>{console.log('ok');process.exit()}).on('error',e=>{console.log(e.message);process.exit(1)})"
     ```
  2. If port 587 is blocked by your ISP, try port 465 (TLS) or port 2525 if supported by your provider. When switching to port 465, Nodemailer automatically enables implicit TLS (`secure: true`).

### Authentication failed (535 Authentication credentials invalid)
* **Proton Mail**: Confirm you copied the **SMTP token**, not your Proton account login password or 2FA code.
* **Gmail**: Confirm you generated a 16-letter **App Password** without extra spaces. Your standard Google account password will be rejected.

---

**Next:** [Architecture](Architecture) · Back to [Home](Home)
