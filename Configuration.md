# ⚙️ Configuration

OurHome cleanly separates its configuration into two gitignored files: public settings in `settings.yml`, and secrets in `.env`. Both files are read when the application starts, and neither file is ever baked into Docker images.

---

### ⚡ At a glance

| File | Purpose | Storage & Security | Where edited |
| --- | --- | --- | --- |
| **`settings.yml`** | Public application behavior, port bindings, URLs, and feature settings. | Gitignored; mounted read-only into Docker. | Directly or via `./deploy.sh -s` |
| **`.env`** | High-security secrets: database password, session signing keys, API tokens. | Gitignored; passed as environment variables. | Directly or via `./deploy.sh -s` |

---

## File layout & separation of concerns

<!-- IMAGE PLACEHOLDER: config-settings-file-layout.png -->
> 📷 **Image Placeholder: `config-settings-file-layout.png`**  
> *Diagram displaying the file system layout with settings.yml holding non-sensitive options and .env holding encrypted secrets and passwords.*

By keeping secrets strictly inside `.env` and public behavior in `settings.yml`:
- You can safely inspect, share, or version-control your non-sensitive settings templates.
- Local development (`npm run dev`) and production Docker deploys share the exact same configuration files.
- Updating a setting never requires rebuilding Docker image layers; a simple container restart (`./deploy.sh --no-build`) applies changes immediately.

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
| `smtp.host` | String | `""` | Outbound SMTP server hostname. Leave empty to disable outbound email (messages will be logged to the console instead). |
| `smtp.port` | Integer | `587` | Outbound SMTP submission port (e.g., `587` for STARTTLS, `465` for SSL). |
| `smtp.user` | String | `""` | SMTP username or account email. |
| `smtp.from` | String | `""` | The "From" email header (e.g., `"Our Home <home@example.com>"`). |
| `contact.forward_to` | String | `""` | Recipient email address for messages submitted through the public contact form. |
| `bug_report.email` | String | `""` | Destination email for user-submitted bug reports. |

> [!NOTE]
> The SMTP password or API token is kept strictly in `.env` as `SMTP_PASS`.

### 4. Contact form CAPTCHA (`turnstile`)
| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `turnstile.site_key` | String | `""` | The public Cloudflare Turnstile site key for contact form spam protection. The matching secret key is stored in `.env` as `TURNSTILE_SECRET_KEY`. |

### 5. Paperless-ngx bill integration (`paperless`)
| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `paperless.url` | String (URL) | `""` | The internal Docker URL used by the web container to communicate with Paperless (e.g., `http://paperless:8000`). |
| `paperless.public_url` | String (URL) | `""` | The browser address you use to access Paperless, used for "Open in Paperless" buttons in the UI. |
| `paperless.bill_tag` | String | `"bill"` | The Paperless tag indicating an incoming bill document. |
| `paperless.payment_tag` | String | `"bill-payment"` | The Paperless tag indicating a payment confirmation or receipt. |
| `paperless.pending_tags` | Array | `["paperless-gpt"]` | Tags indicating a document is still undergoing automated processing. |
| `paperless.field.*` | Object | Standard | Custom field names for Amount, Due date, Account number, and Invoice number. |

### 6. Firebase instant push alerts (`firebase`)
| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `firebase.android_app_id` | String | `""` | The Android package identifier registered in Firebase (e.g., `com.yourfamily.ourhome`). Stored for reference so mobile builds stay in sync. |

### 7. Managed services & stacks (`services`)
These keys instruct `./deploy.sh` how to orchestrate background stacks from [OurHomeServices](https://github.com/EOSOClub/OurHomeServices):
| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `services.path` | String | `"../OurHomeServices"` | Local path to the OurHomeServices repository. |
| `services.mongo` | String | `"managed"` | Set to `"managed"` to run the included replica set stack, or `"own"` if hosting an external cluster. |
| `services.paperless` | String | `"off"` | `"managed"` to run Paperless-ngx locally, `"own"`, or `"off"`. |
| `services.mail` | String | `"off"` | Set to `"bridge"` for headless Proton Mail Bridge, `"imap"` for external mail, or `"off"`. |
| `services.mail_folder` | String | `""` | The IMAP folder monitored for bill emails. |

### 8. Android APK compilation (`android`)
| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `android.build` | Boolean | `false` | When true, every deploy automatically compiles a signed Android APK with your server address built in. |
| `android.repo` | String | Official repo | Git repository URL for OurHomeApp. |
| `android.branch` | String | `"main"` | Branch to check out and compile. |

### 9. Docker deployment settings (`docker`)
| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `docker.project` | String | `"ourhome"` | Docker Compose project name. |
| `docker.container` | String | `"ourhome_web"` | Name of the web container. |
| `docker.network` | String | `"ourhome_net"` | Shared Docker bridge network. |
| `docker.port` | Integer | `3000` | Host port on which the web dashboard is exposed. |
| `docker.bind` | String | `"0.0.0.0"` | Host IP binding. `"0.0.0.0"` allows all home network devices; `"127.0.0.1"` restricts access strictly to the local host machine. |
| `docker.repo` | String | Official repo | GitHub repository URL used during Docker image build. |
| `docker.branch` | String | `"main"` | Git branch pulled during image build. |

---

## Complete reference: `.env` (Secrets)

Create this file by copying `.env.example` to `.env` in the project root:

| Variable | Required | Description | Generation / Example |
| --- | --- | --- | --- |
| `BETTER_AUTH_SECRET` | **Yes** | 32-byte cryptographic secret used for signing user session cookies. | `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"` |
| `DATABASE_URL` | **Yes** | Connection string for the MongoDB replica set as reached by the Docker container. | `mongodb://household:<password>@mongo:27017/household?replicaSet=rs0&authSource=admin` |
| `DEV_DATABASE_URL` | Local Dev | MongoDB connection string as reached from your host PC. | `mongodb://household:<password>@localhost:27018/household?directConnection=true&authSource=admin` |
| `CRON_SECRET` | Optional | Bearer token for triggering manual reminder sweeps via `POST /api/cron/reminders`. | `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"` |
| `SMTP_PASS` | Optional | Password or API application token for your SMTP provider. | Provider password or app token. |
| `TURNSTILE_SECRET_KEY` | Optional | Cloudflare Turnstile secret key for contact form verification. | Secret key from Cloudflare dashboard. |
| `FIREBASE_SERVICE_ACCOUNT` | Optional | Base64-encoded Google Service Account JSON for instant phone notifications. | `base64 -w0 service-account.json` |
| `PAPERLESS_TOKEN` | Optional | API token for a read-only Paperless user to import bills. | Generated in Paperless Admin panel. |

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
This restarts the container with your updated settings within a few seconds without re-compiling code.

### Migrating older installations
If you are upgrading from an older version of OurHome that kept all configuration inside a monolithic `.env` file, split your settings using the migration utility:
```bash
npm run settings:migrate
```
This script reads your existing `.env`, extracts non-sensitive values into a structured `settings.yml`, keeps sensitive secrets in `.env`, and saves a backup as `.env.old`.

---

**Next:** [Architecture](Architecture) · Back to [Home](Home)
