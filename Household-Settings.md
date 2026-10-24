# ⚙️ Household Settings

The **Settings** page is where the Head of House and Managers set up the household: the time zone and points rate, rooms and floors, map places and live location checks, categories, request types, the Paperless bill import, Home Assistant, NFC tags, and downloading a copy of everything.

Turning whole features on or off (Bills, Requests and so on) isn't done here: that's up to whoever runs the server, on the **Server** page (see [below](#the-server-page-server-admin-only)). Renaming the household and setting permissions are on [Household members](Members-and-Roles).

---

### ⚡ At a glance

| Feature | How it works | Managed by |
| --- | --- | --- |
| **Time zone and week** | The household time zone, and the day weeks start. | Head of House |
| **Task points** | Minutes of work per point. | Head of House |
| **Rooms & floors** | Set up the layout of your home. | Head & Managers |
| **Map places** | Home, stores and other spots, for who's where and store reminders. | Head & Managers |
| **Live location checks** | How long a check may run and how often it may update. | Head of House |
| **Categories** | Create and colour-code categories for tasks, shopping and inventory. | Head & Managers |
| **Request types** | Which kinds of request the household can make, and how each one works. | Head of House |
| **Paperless bill import** | Connect your document archive so bills import themselves. | Head connects; Managers can check status |
| **Home Assistant connection** | Create tokens so Home Assistant can read stock or send scans. | Head & Managers |
| **NFC tags** | Link NFC tags to inventory items or rooms. | Head & Managers |
| **Export household data** | Download a copy of all your household's data. | Head of House |

---

## The Settings screen

![The top of the Settings page on a computer: the Time zone and week and Task points cards, then two columns of closed cards, Rooms & floors (with its Floor and Room buttons) and Map places on the left, Paperless bill import, Home Assistant connection and NFC tags on the right](images/settings-overview.png)

On a computer, or a phone or tablet turned sideways, the cards sit in two columns, so the page needs less scrolling; on a phone held upright they're one list. The Android app does the same.

Open your account menu (your emoji or initials, top right) and choose **Settings**.

> [!NOTE]
> Only the **Head of House** and **Managers** can use Settings. This comes with the role and can't be changed in the permissions grid. Everyone else sees a short note saying so.

Some cards only appear when they're useful: **Rooms & floors** while your household uses Tasks or Inventory, **Map places** and **Live location checks** while it uses Location, **Request types** while it uses Requests, **Paperless bill import** while it uses Bills, and **NFC tags** while it uses Inventory.

The longer cards (**Rooms & floors**, **Map places**, **Categories**, **Request types**, **Paperless bill import**, **Home Assistant connection** and **NFC tags**) start closed, so the page stays short. Tap a card's title to open or close it. Their add buttons (**Room**, **Place**, **New**) work while closed and open the card. **Map places** opens by itself when you arrive from the Map page's **Edit**, and **Paperless bill import** opens by itself when its last check failed. The Android app's Settings folds the same cards.

---

## Time zone, week start and points

Two cards at the top of Settings, both for the Head of House only, set the rhythm of your household. On a wide screen, or a phone turned sideways, they sit side by side. Change the values and tap **Save** on that card.

![Side by side: the Time zone and week card (time zone and the day weeks start on), and the Task points card (minutes per point, with "45 min of work = 9 pts" as the example)](images/settings-points-timezone.png)

### Time zone and week

**Time zone:** your household's time zone, typed as a name like `Europe/London` or `America/Chicago` (the default).
- Days, weeks and task cycles start at midnight in this time zone.
- Everyone sees the same dates and times for tasks, events and bills, whatever their own device is set to.

**Weeks start on:** the day your weekly points (and the leaderboard on the Home screen) start again. Pick any day; the default is **Sunday**.

### Task points

**Minutes per point:** how many minutes of work earn one point.
- Default: **10** (so a 45-minute task is worth 4.5 points; the card's **For example** box works this out as you type).
- New tasks work out their points from their time to complete. People can still type their own points on a task.
- Changing it only affects points worked out from now on. Existing tasks keep their points.

---

## Map places

Map places are the spots the Android app watches for people who share their location: your **home**, the **stores** you shop at, and **other** places such as a school or work. They drive the Home screen's **Who's where** card, the **Map**, and store reminders. How it all looks to the household is on [Location & Map](Location-and-Map).

![The Map places card in Settings: Home, a store that reminds about Groceries, and a school, each with how close counts as there](images/location-map-places-card.png)

1. Tap **+ Place**.
2. Give it a **Name** and choose its **Kind**: Home, Store or Other. A household has one home.
3. Put the pin where it is, in any of three ways:
   - type into **Find an address** and tap **Search**, then pick a match;
   - tap **Use my location** if you're there right now;
   - or just tap the map.
4. Choose how close **Counts as there within**: 150 m, 250 m, 500 m, 1 km or 2 km. Phones can't tell much closer than 150 m; use more for a big store or its parking lot. The circle on the map shows it.
5. For a store, tick the shopping lists to **Remind about these lists on arrival**.
6. Tap **Save**.

![The Edit map place window: name, kind, address search, a map with the pin and its circle, how close counts as there, and the lists to remind about](images/location-map-place-dialog.png)

- Tap the **pencil** to change a place, or the **bin** to remove it. Phones stop watching a removed place, and anyone there shows as away.
- Changes reach phones straight away with [instant phone alerts](Push-Notifications), otherwise within the hour.
- **Address search** sends what you type to OpenStreetMap from your server. The map pictures come from OpenStreetMap too.
- Map places don't make anyone share: each person turns sharing on for themselves on their Profile.

---

## Live location checks

The **Live location checks** card (Head of House only) sets the limits for [live checks](Location-and-Map#live-location-checks), where an adult sees where someone is right now for a few minutes. Whoever starts a check picks within these limits.

![The Live location checks card in Settings: the longest a check may run and how often it may update](images/location-live-check-limits.png)

- **Longest check**: from 5 minutes up to 2 hours. Default **30 minutes**.
- **Most often**: from every 15 seconds up to every 2 minutes. Default **every 15 seconds**. More often uses more of their phone's battery.

Live checks only work when your server has [instant phone alerts](Push-Notifications) set up, because that's how the other person's phone is told to start.

---

## Categories & Colors

![The Categories card, with categories for tasks, shopping and inventory](images/settings-categories-card.png)

Categories help you organize tasks, inventory, and shopping items into coloured groups (such as *Pantry*, *Cleaning*, *Automotive*, or *Yard Work*). They're listed under **Tasks**, **Shopping**, **Inventory** and **General**.

- **Create a category**: Tap **New**, then fill in the **Name**, what it's **Used for** (Tasks, Shopping, Inventory or General), an optional **Icon / emoji**, and a **Color**. Tap **Save**.
- **Edit**: Tap the **pencil** next to a category.
- **Delete**: Tap the **bin** and confirm.
- **Safe deletion**: Removing a category never deletes anything that uses it. Those tasks and items simply become *Uncategorized* and keep everything else.

Inventory categories can also be added from the Inventory page itself (**Manage categories**). Bills don't use these categories; on a bill you just type a category name.

---

## Request types

![The Request types card opened: Media unfolded, with its On box, name, note, who can ask, what can be asked for and who marks them added; Maintenance, Purchase and Permission folded, each with a green On label](images/settings-request-types.png)

The **Request types** card (Head of House only) decides what people can ask for on the [Requests](Requests) page. There are four types: **Media**, **Maintenance**, **Purchase** and **Permission**. Out of the box Media and Maintenance are on and work as described on the Requests page; Purchase and Permission are off until you tick **On**. Nothing changes until you change something here.

On a computer the card is in the right-hand column. Each type starts folded; tap its name to open or close it. The label beside the name shows whether it's **On** or **Off** while folded. If something in a type needs fixing before you can save (for example, **Only the people I pick** with nobody ticked), the label reads **Needs fixing** and the type opens by itself.

For each type you can set:
- **On**: untick it and the type disappears from the Requests page, the Home screen and the app. Its requests aren't deleted: tick it again and they come back as they were.
- **Name**: what the Requests page calls it, for example *Movies & TV* instead of *Media*. Leave it empty for the usual name.
- **Note on the form**: a line people see when they pick this type, for example *We add new movies on weekends*.
- **Who can ask**: tick the roles that may ask for this type. They also need the Requests **Add** switch in [Household members → Permissions](Members-and-Roles).

**Media** also has:
- **What can be asked for**: **Movies**, **TV shows**, or both.
- **Who marks them added**: everyone with the Requests **Approve** switch (you and Managers, out of the box), or **Only the people I pick**. If everyone you picked later leaves the household, it goes back to the Approve switch, so requests never sit with nobody.
- **They can decline a request, with a reason**: adds a **Decline** button next to **Mark as added**.

**Maintenance** also has:
- **Who can be asked**: anyone in the household, or **Only the people I pick**.
- **Picked to start with**: someone already chosen on the form when a person picks Maintenance. They can still change it.
- **Accepting needs a done-by date**: on by default. Untick it and people can accept a job without a date (then it has no deadline).
- **The person asked can decline, with a reason**: off by default. Tick it and the person asked gets a **Decline** button, before or after accepting.

**Purchase** and **Permission** (a yes or no: whoever decides can always approve or decline, with a reason) also have:
- **The asker's supervisors decide, when they have any**: on by default. A child's or teen's request goes only to the adults who supervise them (set on the [Members page](Members-and-Roles)), not to you or Managers unless you're one of them. Untick it and every request of that type goes to the people below.
- **Who decides** (with supervisors on: **for everyone else**): everyone with the Requests **Approve** switch (you and Managers, out of the box), or **Only the people I pick**. This covers anyone nobody supervises, such as adults.
- **Who can ask**: everyone for Purchase, only **Teens** and **Children** for Permission, out of the box.

Approving a purchase can put it on a shopping list; see [Requests](Requests#approving-and-declining).

Tap **Save** at the bottom of the card to keep your changes. A request someone already made keeps its type of media and its person, even if you stop offering them later.

The Android app's Settings has the same card, with the same choices and the same folding types; a change made in either shows in both.

![The Request types card in the Android app's Settings: Media opened, with an On label beside its name, its On box, name, note and who can ask](images/android-settings-request-types.png)

![Purchase opened in the Android app's Request types card: an On label beside its name, then On, name, note, who can ask, the asker's supervisors decide, and who decides for everyone else](images/android-settings-purchase.png)

---

## Integrations

Connect OurHome to your existing home automation and self-hosted tools.

![The Home Assistant connection card with one token, and the NFC tags card with three mapped tags](images/settings-integrations-nfc.png)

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
- You get one file (JSON, a plain-text data format) with your members, tasks and points, bills, shopping, stock, requests, calendar and activity, plus household settings such as the time zone, live location check limits and request types. **Passwords and connection tokens are never included.** Neither is anyone's location or location sharing choice: after a restore, everyone turns sharing back on themselves.

The person who runs the server can load this file back in as a household (**Restore from export** on the Server page). For full server backups, see [MongoDB backups](MongoDB#backups--restoration).

---

## Who can do what

| Setting section | Head of House | Manager | Other roles |
| --- | :-: | :-: | :-: |
| **Time zone and week** | ✅ | ❌ | ❌ |
| **Task points** | ✅ | ❌ | ❌ |
| **Rooms & floors** | ✅ | ✅ | ❌ |
| **Map places** | ✅ | ✅ | ❌ |
| **Live location checks** | ✅ | ❌ | ❌ |
| **Categories** | ✅ | ✅ | ❌ |
| **Request types** | ✅ | ❌ | ❌ |
| **Paperless bill import** | ✅ | Status & Check now only | ❌ |
| **Home Assistant connection** | ✅ | ✅ | ❌ |
| **NFC tags** | ✅ | ✅ | ❌ |
| **Export household data** | ✅ | ❌ | ❌ |

## The Server page (server admin only)

Whoever runs the OurHome server (usually the person who set it up, and often also a Head of House) has an extra **Server** item in their account menu. It covers every household on the server:

- **Households**: add a household (with its Head of House), choose which **features** it has (Tasks, Points, Calendar, Shopping, Inventory, Bills, Requests, Location), turn a household off or on, reset its Head of House's password, delete it, **restore** one from an export file, and allow a household's Paperless to be on the server's own network.
- **Security**: whether people can sign in over the home network (plain `http://`) or only at your secure `https://` address.
- **Contact messages**: messages sent through the contact form on the sign-in page.

For full permission details, see [Members & Roles](Members-and-Roles).

---

**Next:** [Android App](Android-App) · Back to [Home](Home)
