# ⚙️ Household Settings

The **Settings** page is where the Head of House and Managers set up the household: the time zone and points rate, rooms and floors, categories, the Paperless bill import, Home Assistant, NFC tags, and downloading a copy of everything.

Turning whole features on or off (Bills, Requests and so on) isn't done here: that's up to whoever runs the server, on the **Server** page (see [below](#the-server-page-server-admin-only)). Renaming the household and setting permissions are on [Household members](Members-and-Roles).

---

### ⚡ At a glance

| Feature | How it works | Managed by |
| --- | --- | --- |
| **Task points** | Minutes per point, the household time zone, and the day weeks start. | Head of House |
| **Rooms & floors** | Set up the layout of your home. | Head & Managers |
| **Categories** | Create and colour-code categories for tasks, shopping and inventory. | Head & Managers |
| **Paperless bill import** | Connect your document archive so bills import themselves. | Head connects; Managers can check status |
| **Home Assistant connection** | Create tokens so Home Assistant can read stock or send scans. | Head & Managers |
| **NFC tags** | Link NFC tags to inventory items or rooms. | Head & Managers |
| **Export household data** | Download a copy of all your household's data. | Head of House |

---

## The Settings screen

<!-- IMAGE PLACEHOLDER: settings-overview.png -->
> 📷 **Image Placeholder: `settings-overview.png`**  
> *The Settings dashboard displaying the Points & Timezone card, Categories card, Paperless card, Home Assistant card, and NFC card.*

Open your account menu (your emoji or initials, top right) and choose **Settings**.

> [!NOTE]
> Only the **Head of House** and **Managers** can use Settings. This comes with the role and can't be changed in the permissions grid. Everyone else sees a short note saying so.

Some cards only appear when they're useful: **Rooms & floors** while your household uses Tasks or Inventory, **Paperless bill import** while it uses Bills, and **NFC tags** while it uses Inventory.

---

## Timezone, Points & Week start

The **Task points** card (Head of House only) sets the rhythm of your household. Change the values and tap **Save**.

<!-- IMAGE PLACEHOLDER: settings-points-timezone.png -->
> 📷 **Image Placeholder: `settings-points-timezone.png`**  
> *The Task points card showing minutes per point, time zone and week start.*

### 1. Minutes per point
How many minutes of work earn one point.
- Default: **10** (so a 45-minute task is worth 4.5 points; the card shows this example as you type).
- New tasks work out their points from their time to complete. People can still type their own points on a task.
- Changing it only affects points worked out from now on. Existing tasks keep their points.

### 2. Time zone
Your household's time zone, typed as a name like `Europe/London` or `America/Chicago` (the default).
- Days, weeks and task cycles start at midnight in this time zone.
- Everyone sees the same dates and times for tasks, events and bills, whatever their own device is set to.

### 3. Weeks start on
The day your weekly points (and the leaderboard on the Home screen) start again. Pick any day; the default is **Sunday**.

---

## Categories & Colors

<!-- IMAGE PLACEHOLDER: settings-categories-card.png -->
> 📷 **Image Placeholder: `settings-categories-card.png`**  
> *The Categories card showing category pills with color swatches, item counts, and the creation form.*

Categories help you organize tasks, inventory, and shopping items into coloured groups (such as *Pantry*, *Cleaning*, *Automotive*, or *Yard Work*). They're listed under **Tasks**, **Shopping**, **Inventory** and **General**.

- **Create a category**: Tap **New**, then fill in the **Name**, what it's **Used for** (Tasks, Shopping, Inventory or General), an optional **Icon / emoji**, and a **Color**. Tap **Save**.
- **Edit**: Tap the **pencil** next to a category.
- **Delete**: Tap the **bin** and confirm.
- **Safe deletion**: Removing a category never deletes anything that uses it. Those tasks and items simply become *Uncategorized* and keep everything else.

Inventory categories can also be added from the Inventory page itself (**Manage categories**). Bills don't use these categories; on a bill you just type a category name.

---

## Integrations

Connect OurHome to your existing home automation and self-hosted tools.

<!-- IMAGE PLACEHOLDER: settings-integrations-nfc.png -->
> 📷 **Image Placeholder: `settings-integrations-nfc.png`**  
> *The Home Assistant card with token generator and the registered NFC Tags list table.*

### 1. Home Assistant connection
- Type a name (e.g. *Home Assistant (LAN)*) and tap **Create token**.
- **Copy the token straight away**: it's only shown once.
- Home Assistant can use the token to **read** your stock levels for a dashboard, or to **send NFC scans** to OurHome (the card shows the address to send them to, with a **Copy** button).
- Tap the **bin** next to a token to revoke it. Anything using that token stops working.
- Full setup: [Home Assistant](Home-Assistant).

### 2. Paperless bill import
- The **Head of House** connects the household's own Paperless: its **Paperless address**, optionally the **Address you open it at** (for links), and the **API token** of a read-only Paperless user. Saving checks the connection first, and the token is stored encrypted.
- Once connected, the card shows whether the last check worked, when it ran, what it imported, and any documents it **skipped** and why. **Check now** runs a check straight away; otherwise it runs every 15 minutes.
- Managers can see the status and use **Check now**, but can't change the connection.
- Full setup: [Paperless Bill Import](Paperless-Import).

### 3. NFC tags
- Lists every tag you've set up, showing its label, tag id and what it's linked to.
- To add one by hand: enter the **Tag id** (as Home Assistant or the app reports it) and a **Label**, choose what it **Represents**, then pick the **Inventory item** (or, for a **Location** tag, the room it **Opens**), and tap **Map tag**.
- Tap the **bin** to remove a tag; scans of it are then ignored.
- Most people set tags up in the [Android app](Scanning-NFC-Tags) instead, by just tapping them. What a scan *does* (open the app, or show a quick notification) is also chosen in the app, not here.

---

## Household data export & Backup

The Head of House can download a copy of everything the household has stored, at any time.

- Scroll to the **Export household data** card.
- Click **Download export**.
- You get one file (JSON, a plain-text data format) with your members, tasks and points, bills, shopping, stock, requests, calendar and activity. **Passwords and connection tokens are never included.**

The person who runs the server can load this file back in as a household (**Restore from export** on the Server page). For full server backups, see [MongoDB backups](MongoDB#backups--restoration).

---

## Who can do what

| Setting section | Head of House | Manager | Other roles |
| --- | :-: | :-: | :-: |
| **Task points** | ✅ | ❌ | ❌ |
| **Rooms & floors** | ✅ | ✅ | ❌ |
| **Categories** | ✅ | ✅ | ❌ |
| **Paperless bill import** | ✅ | Status & Check now only | ❌ |
| **Home Assistant connection** | ✅ | ✅ | ❌ |
| **NFC tags** | ✅ | ✅ | ❌ |
| **Export household data** | ✅ | ❌ | ❌ |

## The Server page (server admin only)

Whoever runs the OurHome server (usually the person who set it up, and often also a Head of House) has an extra **Server** item in their account menu. It covers every household on the server:

- **Households**: add a household (with its Head of House), choose which **features** it has (Tasks, Points, Calendar, Shopping, Inventory, Bills, Requests), turn a household off or on, reset its Head of House's password, delete it, **restore** one from an export file, and allow a household's Paperless to be on the server's own network.
- **Security**: whether people can sign in over the home network (plain `http://`) or only at your secure `https://` address.
- **Contact messages**: messages sent through the contact form on the sign-in page.

For full permission details, see [Members & Roles](Members-and-Roles).

---

**Next:** [Android App](Android-App) · Back to [Home](Home)
