# 🔔 Notifications & Reminders

**Notifications & Reminders** keep your household running smoothly without requiring anyone to micromanage. OurHome automatically monitors chore deadlines, stock levels, and upcoming bills, alerting the right people at the right time across the web dashboard, Android app, and email.

---

### ⚡ At a glance

| Feature | How it works |
| --- | --- |
| **Automatic reminders** | Alerts appear by themselves when tasks are overdue, stock is low or running out, or bills are due. |
| **Your own read state** | Marking a notification read clears it for you only, not for anyone else. |
| **Tap to go there** | Click a notification to jump to the task, bill or page it's about. |
| **Bell, phone and email** | The 🔔 bell, the [Android app](Android-App), and an email the first time a reminder appears (if your server has email set up). |
| **Only the right people** | Reminders go to the people tied to the thing (who it's assigned to, who created it) plus whoever can edit everyone's entries on that page. |

---

## The Notifications screen

<!-- IMAGE PLACEHOLDER: notifications-page-view.png -->
> 📷 **Image Placeholder: `notifications-page-view.png`**  
> *The Notifications page showing the Unread / Read / All filter pills, "Mark all read" button, and color-coded notification cards with relative timestamps.*

Tap the **🔔 bell** next to your emoji in the top corner. A red number on it shows how many unread notifications you have; it checks for new ones every minute.

The page works like a to-do list: open a notification to go to it, and it clears from your unread list.

### Controls & filters
- **Unread** (the default): what still needs your attention, with a count.
- **Read**: ones you've already opened or marked read.
- **All**: everything, newest first.
- **Mark read**: next to each unread notification, to clear it without opening it.
- **Mark all read** (with the **✓✓** icon): clears all your unread notifications in one tap.
- **Load more**: at the bottom, to see older notifications.

Notifications about a feature your household doesn't use (for example Bills, if it's turned off) are hidden.

---

## Notification types & Visual badges

Each notification has a coloured label so you can spot urgent ones quickly:

| Label | What triggers it | Who gets it | Colour |
| --- | --- | --- | --- |
| 🚨 **Overdue** | A task is past its due date. | Whoever it's assigned to, whoever created it, and anyone who can edit everyone's tasks (by default the Head of House) | Red |
| 📦 **Low stock** | An inventory item dropped to or below its **Low at** number. | Whoever added the item, and anyone who can edit everyone's stock (by default Head of House, Managers, Members) | Amber |
| ⏰ **Reminder** | An inventory item is predicted to run out within 3 days. | Same as Low stock | Blue |
| 🧾 **Bill due** | An unpaid bill is due within 3 days, or is past its due date. | Whoever is responsible for it, whoever added it, and anyone who can edit everyone's bills (by default Head of House, Managers, Members) | Amber |
| 📋 **Your turn** | A task became yours to do: someone assigned it to you, it's your turn in a rotation, or a repeating task came back round. | Just you | Blue |
| 🐛 **Bug report** | Someone used **Report a bug**. | The Head of House | Red |
| ℹ️ **System** | For example, a new version of the Android app is available. | Everyone | Grey |

Requests don't use the bell; see [Requests](Requests#how-youre-told-about-requests) for how you're told about them.

---

## One-tap deep linking

Notifications in OurHome are actionable. Clicking any notification card navigates you directly to where you need to take action:

- **Tasks**: Opens the Tasks page with that task highlighted and opened, so you can tick it off.
- **Bills**: Opens the bill's details page, where you can record a payment.
- **Inventory**: Opens the Inventory page, where the item has its **Low** badge and cart button.
- **New app version**: Opens your Profile, where you can download it.

When you click a notification, it's marked as read for you. Notifications with nowhere to go (such as bug reports) are simply marked read when you tap them.

---

## Per-person read states

In a shared household, everyone needs their own inbox.

- When **you** read a notification or click **Mark all read**, it's cleared for you only.
- It **stays unread** for everyone else who gets it, until they read it themselves.
- You never have to worry about clearing someone else's reminders.

---

## How the reminder engine works

<details>
<summary><b>⚙️ Under the hood: Automated sweeps and deduplication</b></summary>

### 1. Checked whenever someone looks
Whenever someone opens the Notifications page, or their bell checks for new ones (every minute while OurHome is open), OurHome looks at the household's tasks, stock and bills and brings the reminders up to date.

### 2. Checked every 15 minutes anyway
The server also does this every 15 minutes on its own, so phone alerts and reminder emails go out even when nobody has OurHome open.

### 3. One notification per thing
Each task, item or bill has at most one reminder of each kind. If a bill stays unpaid for days, its one notification just updates (for example from *"due soon"* to *"past its due date"*) instead of piling up new ones. If you've already read it, it stays read.

### 4. They clear themselves
When the problem goes away (the task is done, the item is restocked, the bill is paid), the reminder disappears by itself. If it comes back later, it's a new notification.

### 5. Only the right people
- **Tied to it**: the person it's assigned to (or responsible for a bill) and the person who created it.
- **Page managers**: anyone allowed to edit everyone's entries on that page.
- Nobody else hears about it.

</details>

---

## Delivery channels

OurHome reaches you wherever you are:

<!-- IMAGE PLACEHOLDER: notifications-mobile-push.png -->
> 📷 **Image Placeholder: `notifications-mobile-push.png`**  
> *Android notification shade displaying grouped OurHome alerts with task titles and quick-action buttons.*

### 1. The bell
The 🔔 in the top corner, with a red count of your unread notifications. It checks for new ones every minute.

### 2. Your phone
With the [Android app](Android-App), the same notifications show on your phone. By default the app checks about once an hour. If whoever runs your server has turned on [instant alerts](Phone-Notifications), they arrive straight away. Either way, the alert's details come from your own server, not from Google.

### 3. Email
If whoever runs your server has set up email, each person also gets an email the **first time** a reminder about them appears (overdue task, low or running-out stock, bill due). Updates to the same reminder don't send more emails. You need a real email address in your [Profile](Profile-and-Account).

---

**Next:** [Profile & Account](Profile-and-Account) · Back to [Home](Home)
