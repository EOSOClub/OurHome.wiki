# ⚙️ Configuration

OurHome keeps its settings in two files in the main OurHome folder: everything that isn't secret in `settings.yml`, and passwords, keys and tokens in `.env`. Both are ignored by git, both are read when OurHome starts, and neither is built into the Docker image.

> [!TIP]
> **You rarely need to edit these by hand.** The deploy script's walkthrough (`./deploy.sh -s`) fills them in, explains each setting, and keeps your current values as the defaults. This page is the reference for what each setting does.

---

### ⚡ At a glance

| File | Purpose | Storage & Security | Where edited |
| --- | --- | --- | --- |
| **`settings.yml`** | Public application behavior, port bindings, URLs, and feature settings. | Gitignored; mounted read-only into Docker. | Directly or via `./deploy.sh -s` |
| **`.env`** | High-security secrets: database password, session signing keys, API tokens. | Gitignored; passed as environment variables. | Directly or via `./deploy.sh -s` |

**On this page:** [File layout & separation of concerns](#file-layout--separation-of-concerns) · [Complete reference: settings.yml](#complete-reference-settingsyml) · [Complete reference: .env (Secrets)](#complete-reference-env-secrets) · [Modifying settings & applying changes](#modifying-settings--applying-changes)

---

## File layout & separation of concerns

<!-- IMAGE PLACEHOLDER: config-settings-file-layout.png -->
> 📷 **Image Placeholder: `config-settings-file-layout.png`**  
> *Diagram displaying the file layout: settings.yml holding non-sensitive options and .env holding secrets and passwords.*

By keeping secrets only in `.env` and everything else in `settings.yml`:
- You can show someone your `settings.yml` when asking for help without giving away any passwords. (`.env` is plain text, not encrypted, so keep it private: on Linux it can stay readable only by you, `chmod 600`.)
- Local development (`npm run dev`) and the Docker deploy use the same two files. The `dev:` section of `settings.yml` and the `DEV_` entries in `.env` only apply to `npm run dev`.
- Changing a setting never needs a rebuild: a restart (`./deploy.sh --no-build`) applies it. (Android app settings are different: the next deploy rebuilds the app.)

The container runs as user 1000, so `settings.yml` must be readable by it (e.g. `chmod 644`).

---

## Complete reference: `settings.yml`

Create this file by copying `settings.example.yml` to `settings.yml` in the project root:

### 1. General application (`app`)
| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `app.name` | String | `"Our Home"` | The name displayed in the browser tab, sign-in header, and outbound notification emails. |

### 2. Authentication & External Access (`better_auth`)
| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `better_auth.url` | String (URL) | `""` | The public `https://` address where the site is reached from outside (such as a Cloudflare Tunnel or reverse proxy). Used for generating links in emails. Leave empty if using home-network HTTP only. |
| `better_auth.trusted_origins` | Array | `[]` | Extra origins allowed to sign in. Typically empty because `better_auth.url` and your local LAN IP/hostname are permitted automatically. |

### 3. Outbound email (`smtp`, `contact`, `bug_report`)
| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `smtp.host` | String | `""` | Your email provider's SMTP server (e.g. `smtp.protonmail.ch`, `smtp.gmail.com`). Empty = email off: messages are written to the log instead of sent. |
| `smtp.port` | Integer | `587` | Outbound SMTP submission port (e.g., `587` for STARTTLS, `465` for SSL). |
| `smtp.user` | String | `""` | SMTP username or account email. |
| `smtp.from` | String | `""` | The "From" email header (e.g., `"Our Home <home@example.com>"`). |
| `contact.forward_to` | String | `""` | Where messages from the sign-in page's contact form are forwarded. Empty = kept on the server admin's **Server** page only. |
| `bug_report.email` | String | `""` | Where bug reports are emailed. Empty = the Head of House still gets them in the app. |

With email on, OurHome sends password-reset links, an email the first time each reminder appears (to the people it's about, if they have a real email address), contact-form messages and bug reports.

> [!NOTE]
> The SMTP password or API token is kept strictly in `.env` as `SMTP_PASS`.

### 4. Contact form CAPTCHA (`turnstile`)
| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `turnstile.site_key` | String | `""` | The public Cloudflare Turnstile site key for contact form spam protection. The matching secret key is stored in `.env` as `TURNSTILE_SECRET_KEY`. |

### 5. Paperless-ngx bill integration (`paperless`)
| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `paperless.url` | String (URL) | `""` | How the web container reaches Paperless, e.g. `http://paperless:8000` on the shared Docker network. Needs `PAPERLESS_TOKEN` in `.env` too. This server-wide connection is used by the **server admin's household** (or the household whose id is in `paperless.household_id`); other households connect their own Paperless in **Settings → Paperless bill import**, which also replaces this one for that household. |
| `paperless.public_url` | String (URL) | `""` | The address you open Paperless at in a browser, for "Open in Paperless" links. |
| `paperless.bill_tag` | String | `"bill"` | The Paperless tag indicating an incoming bill document. |
| `paperless.payment_tag` | String | `"bill-payment"` | The Paperless tag indicating a payment confirmation or receipt. |
| `paperless.pending_tags` | Array | `["paperless-gpt"]` | Documents with any of these tags are still being worked on and aren't imported yet. |
| `paperless.field.*` | Object | `Amount`, `Due date`, `Account number`, `Invoice number` | Only if your Paperless custom fields have other names (`field.amount`, `field.due_date`, `field.account`, `field.invoice`). |

### 6. Firebase instant push alerts (`firebase`)
| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `firebase.android_app_id` | String | `""` | The Android app id registered in Firebase (e.g. `com.yourfamily.ourhome`). The server doesn't use it; it's kept so the setup (and the Android build) know which id to use. The actual key is `FIREBASE_SERVICE_ACCOUNT` in `.env`. |

### 6b. Security header (`csp`)
| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `csp.report_only` | Boolean | `false` | `true` only reports Content-Security-Policy problems instead of blocking them. For debugging only; leave it `false`. |

### 7. Managed services & stacks (`services`)
These tell `./deploy.sh` which [OurHomeServices](https://github.com/EOSOClub/OurHomeServices) stacks to run for you. The walkthrough sets them; OurHome itself ignores them:
| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `services.path` | String | `"../OurHomeServices"` | Where the stacks are downloaded to (relative = from the OurHome folder). Each stack keeps its data and generated passwords there. |
| `services.mongo` | String | empty (asked on first run) | `"managed"` = run the MongoDB stack here, `"own"` = you run MongoDB yourself and `DATABASE_URL` points at it. |
| `services.paperless` | String | `"off"` | `"managed"` to run Paperless-ngx locally, `"own"`, or `"off"`. |
| `services.mail` | String | `"off"` | Where bills arrive by email for Paperless: `"bridge"` (Proton Mail Bridge run here), `"imap"` (any other mail server), or `"off"`. |
| `services.mail_folder` | String | `""` | The mail folder Paperless reads bills from. |

### 8. Android APK compilation (`android`)
| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `android.build` | Boolean | `false` | `true` = each deploy builds the Android app (only when its code or these settings changed), signs it with this install's key, and offers it on everyone's Profile page. |
| `android.repo` | String | Official repo | The OurHomeApp repository on GitHub, or the path of a local copy. |
| `android.branch` | String | `"main"` | Branch to build. |

### 9. Docker deployment settings (`docker`)
| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `docker.project` | String | `"ourhome"` | Docker Compose project name. |
| `docker.container` | String | `"ourhome_web"` | Name of the web container. |
| `docker.network` | String | `"ourhome_net"` | Shared Docker bridge network. |
| `docker.port` | Integer | `3000` | Host port on which the web dashboard is exposed. |
| `docker.bind` | String | `"0.0.0.0"` | Host IP binding. `"0.0.0.0"` allows all home network devices; `"127.0.0.1"` restricts access strictly to the local host machine. |
| `docker.repo` | String | Official repo | The GitHub repository OurHome is built from. Leave it alone unless you run your own fork (unsupported). |
| `docker.branch` | String | `"main"` | Branch to build. `./deploy.sh -b NAME` builds another branch once. |

### 10. Local development (`dev`)
Values under `dev:` replace the ones above when running `npm run dev` (not on the server). By default it sets `better_auth.url` to `http://localhost:3000` and turns email, the CAPTCHA and the Paperless import off. See [Web App Development](Web-App-Development).

---

## Complete reference: `.env` (Secrets)

Create this file by copying `.env.example` to `.env` in the project root:

| Variable | Required | Description | Generation / Example |
| --- | --- | --- | --- |
| `BETTER_AUTH_SECRET` | **Yes** | 32-byte cryptographic secret used for signing user session cookies. | `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"` |
| `DATABASE_URL` | **Yes** | Connection string for the MongoDB replica set as reached by the Docker container. | `mongodb://household:<password>@mongo:27017/household?replicaSet=rs0&authSource=admin` |
| `DEV_DATABASE_URL` | Local Dev | MongoDB connection string as reached from your host PC. | `mongodb://household:<password>@localhost:27018/household?directConnection=true&authSource=admin` |
| `CRON_SECRET` | Optional | Lets you trigger the reminder check by hand: `curl -X POST -H "Authorization: Bearer $CRON_SECRET" http://localhost:3000/api/cron/reminders`. The server runs the check every 15 minutes anyway. | The walkthrough makes it for you. |
| `SMTP_PASS` | Optional | Password or API application token for your SMTP provider. | Provider password or app token. |
| `TURNSTILE_SECRET_KEY` | Optional | Cloudflare Turnstile secret key for contact form verification. | Secret key from Cloudflare dashboard. |
| `FIREBASE_SERVICE_ACCOUNT` | Optional | Base64-encoded Google Service Account JSON for instant phone notifications. | `base64 -w0 service-account.json` |
| `PAPERLESS_TOKEN` | Optional | API token of a read-only Paperless user, for the server-wide Paperless connection. | In Paperless, signed in as that user: **My Profile → API Auth Token**. |

**`DEV_` entries**: `DEV_DATABASE_URL`, `DEV_TURNSTILE_SECRET_KEY`, `DEV_FIREBASE_SERVICE_ACCOUNT` and `DEV_PAPERLESS_TOKEN` replace the entry of the same name for `npm run dev` only. Leave one empty to keep that feature off while developing.

Secrets are easiest as hex, which never needs special characters escaped: `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"` or `openssl rand -hex 32`.

> [!WARNING]
> Changing `BETTER_AUTH_SECRET` signs everyone out, and also means every household's saved **Paperless token** has to be entered again (it's encrypted with a key made from this secret).

---

## Modifying settings & applying changes

### Updating settings interactively
To change configuration settings at any time without hand-editing YAML, use the built-in walkthrough wizard:
```bash
./deploy.sh -s
```
You can also target an individual section directly:
```bash
./deploy.sh -o email         # Update only SMTP settings
./deploy.sh -o paperless     # Update only Paperless settings
```

### Applying changes without rebuilding
Because configuration files are read dynamically on container boot:
```bash
./deploy.sh --no-build
```
This restarts the container with your updated settings within a few seconds, without rebuilding anything. (The walkthrough does this for you when it saves.)

### Migrating older installations
Older installs kept everything in one `.env` file. To split it once, run this from the OurHome folder (it needs Node.js; no Node on the server? run it on your PC with a copy of the server's `.env`, then copy both files back):
```bash
npm install
npm run settings:migrate
```
It writes `settings.yml` (everything that isn't secret) and a new secrets-only `.env`, keeps the old file as `.env.old`, and prints only the names it moved. Delete `.env.old` once OurHome runs. If you had changed `docker/docker-compose.yml` (project or container name, network, port), move those values into the `docker:` section of `settings.yml`, then refresh `docker/` from `docker.example/`.

---

**Next:** [Paperless Bill Import](Paperless-Import) · Back to [Home](Home)
