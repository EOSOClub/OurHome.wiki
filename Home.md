# 🏡 OurHome Wiki

**OurHome is a self-hosted, mobile-first command center for running a household:** chores, shopping, inventory, bills, a shared calendar and household requests, with roles for every member of the home.

This wiki is the one place for documentation on all three OurHome projects: the web app, the Android app, and the services they run on.

---

## 🧭 The OurHome family

| Project | What it is | Docs | Code |
| --- | --- | --- | --- |
| ⚡ **OurHome** (web) | The app everyone uses in the browser, and the API the phone app talks to | [Web app](#-using-ourhome) | [Repo](https://github.com/EOSOClub/OurHome) |
| 📱 **OurHomeApp** | Android companion: NFC tag scanning and instant phone alerts | [Android app](#-android-app) | [Repo](https://github.com/EOSOClub/OurHomeApp) |
| 🧰 **OurHomeServices** | What OurHome runs on: MongoDB, Paperless-ngx, Proton Mail Bridge | [Services](#-services) | [Repo](https://github.com/EOSOClub/OurHomeServices) |

```mermaid
flowchart LR
    Browser["🌐 Browser"] --> Web
    Android["📱 OurHomeApp"] --> Web
    HA["🏠 Home Assistant"] -. read-only feed .-> Web
    Web["⚡ OurHome<br/>web app"] --> DB[("🍃 MongoDB")]
    Proton["✉️ Proton Mail Bridge"] -. bill emails .-> Paperless
    Paperless["📄 Paperless-ngx"] -. bills .-> Web
```

---

## 🚦 Start here

| I want to… | Go to |
| --- | --- |
| **Use** OurHome in my household | [Getting Started](Getting-Started) |
| **Host** OurHome for my household | [Self-hosting Overview](Self-hosting-Overview) |
| **Put it on my phone** | [Android App](Android-App) |
| **Connect** other tools (Paperless, Home Assistant, phone alerts) | [Integrations](#-integrations) |
| **Work on** the code | [Development](#-development) |
| **Fix** something that isn't working | [Troubleshooting](Troubleshooting) |

---

## 📖 Using OurHome

Everyday guides for household members.

- [Tasks & Chores](Tasks-and-Chores): recurring chores, one-off tasks and checklists
- [Shopping Lists](Shopping-Lists): the shared list everyone adds to
- [Inventory](Inventory): what's in the house and when it runs out
- [Rooms & Floors](Rooms-and-Floors): organising the house so tasks and items have a place
- [Bills & Payments](Bills-and-Payments): upcoming bills and what's been paid
- [Calendar](Calendar): everything with a date on it
- [Requests](Requests): movie/TV and maintenance requests
- [Notifications & Reminders](Notifications-and-Reminders)
- [Your Profile & Account](Profile-and-Account)

## 🛡️ Running a household

For admins and anyone managing members.

- [Members & Roles](Members-and-Roles): who can do what
- [Household Settings](Household-Settings): name, places, and turning features on or off

## 📱 Android app

- [Android App](Android-App): installing and signing in
- [Scanning NFC Tags](Scanning-NFC-Tags): one-tap inventory updates
- [Phone Notifications](Phone-Notifications): instant alerts on your phone

---

## 🐳 Self-hosting

Order matters: the services come first, then the web app.

- [Self-hosting Overview](Self-hosting-Overview): what runs where, and in what order
- [Requirements](Requirements): hardware, Docker, and what's optional

### 🧰 Services

- [MongoDB](MongoDB): the replica set OurHome needs (**required**)
- [Paperless-ngx](Paperless-ngx): collecting and archiving bills (optional)
- [Proton Mail Bridge](Proton-Mail-Bridge): bills by email if you use Proton (optional)

### ⚡ Web app

- [Installation](Installation): deploying with Docker
- [Configuration](Configuration): every setting in `settings.yml` and `.env`
- [Remote Access & HTTPS](Remote-Access): tunnels and reverse proxies
- [Updating](Updating)
- [Backups & Restore](Backups-and-Restore)

## 🔌 Integrations

- [Paperless Bill Import](Paperless-Import): turning tagged documents into bills and payments
- [Home Assistant](Home-Assistant): inventory on your dashboard
- [NFC Tags](NFC-Tags): setting up tags for inventory items
- [Instant Phone Alerts](Push-Notifications): Firebase setup for the Android app
- [Email](Email): SMTP, password resets, contact form

---

## 💻 Development

- [Web App Development](Web-App-Development): local setup and scripts
- [Android App Development](Android-App-Development)
- [Architecture](Architecture): how the pieces fit together
- [Contributing](Contributing)

## 🆘 Help

- [Troubleshooting](Troubleshooting) and [FAQ](FAQ)
- Found a bug? Use **Report a bug** in the app's user menu, or open an issue on the right repo: [web](https://github.com/EOSOClub/OurHome/issues) · [Android](https://github.com/EOSOClub/OurHomeApp/issues) · [services](https://github.com/EOSOClub/OurHomeServices/issues)

---

<div align="center">
<sub>🏡 Built for one household, shared for yours.</sub>
</div>
