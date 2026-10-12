# 🏡 OurHome Wiki

**OurHome is a self-hosted, mobile-first command center for running a household:** chores, shopping, inventory, bills, a shared calendar and household requests, with roles for every member of the home.

This wiki is the one place for documentation on all three OurHome projects: the web app, the Android app, and the services they run on.

---

## 🧭 The OurHome family

| Project | What it is | Docs | Code |
| --- | --- | --- | --- |
| ⚡ **OurHome** (web) | The website everyone in the house uses, on any phone, tablet or computer | [Web app](#-using-ourhome) | [Repo](https://github.com/EOSOClub/OurHome) |
| 📱 **OurHomeApp** | The Android phone app: tap NFC tags to update stock, and get alerts instantly | [Android app](#-android-app) | [Repo](https://github.com/EOSOClub/OurHomeApp) |
| 🧰 **OurHomeServices** | The behind-the-scenes programs OurHome needs: its database, and optional bill collection | [Services](#-services) | [Repo](https://github.com/EOSOClub/OurHomeServices) |

> [!TIP]
> **Just using OurHome?** You only need the [Getting Started](Getting-Started) guide and the pages under [Using OurHome](#-using-ourhome). Everything from [Self-hosting](#-self-hosting) down is for whoever sets it up.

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
- [Location & Map](Location-and-Map): who's home, store reminders and live location checks (each person chooses)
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

Running OurHome on your own computer or home server. Set things up in this order: the services first, then the web app.

- [Self-hosting Overview](Self-hosting-Overview): what runs where, and in what order
- [Requirements](Requirements): what you need before you start, and what's optional

### 🧰 Services

- [MongoDB](MongoDB): the database where OurHome keeps everything (**required**)
- [Paperless-ngx](Paperless-ngx): collects and files your bills (optional)
- [Proton Mail Bridge](Proton-Mail-Bridge): lets Paperless read bills from a Proton Mail inbox (optional)

### ⚡ Web app

- [Installation](Installation): getting OurHome up and running
- [Configuration](Configuration): every setting explained
- [Remote Access & HTTPS](Installation#reaching-ourhome-from-outside-the-house): reaching OurHome safely when you're away from home
- [Updating](Installation#updating-ourhome): run the deploy script again
- [Backups & Restore](MongoDB#backups--restoration): everything lives in the database, so backing it up backs up OurHome

## 🔌 Integrations

- [Paperless Bill Import](Paperless-Import): bills you scan or receive by email show up in OurHome automatically
- [Home Assistant](Home-Assistant): show your stock levels on a Home Assistant dashboard
- [NFC Tags](NFC-Tags): stickers you tap with your phone to update stock
- [Instant Phone Alerts](Push-Notifications): turning on instant alerts for the Android app
- [Email](Email): password-reset emails, reminder emails, bug report copies and the contact form

---

## 💻 Development

For people changing OurHome's code.

- [Architecture](Architecture): how the pieces fit together
- [Contributing](Contributing): how to suggest changes, and how to write wiki pages
- [Web App Development](Web-App-Development): local setup and scripts
- [Android App Development](Android-App-Development): building and signing the phone app

## 🆘 Help

- [Troubleshooting](Troubleshooting) and [FAQ](FAQ)
- **Found a bug?** Use **Report a bug** in your account menu. It goes to your Head of House, who can pass it on to [GitHub Issues](https://github.com/EOSOClub/OurHome/issues). [More on reporting bugs](Getting-Started#something-not-working).

---

<div align="center">
<sub>🏡 Built for one household, shared for yours.</sub>
</div>
