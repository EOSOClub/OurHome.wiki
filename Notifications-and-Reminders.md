# 🔔 Notifications & Reminders

**Notifications & Reminders** keep your household running smoothly without requiring anyone to micromanage. OurHome automatically monitors chore deadlines, stock levels, and upcoming bills, alerting the right people at the right time across the web dashboard, Android app, and email.

---

### ⚡ At a glance

| Feature | How it works |
| --- | --- |
| **Smart state engine** | Automatically generates alerts when chores are overdue, stock is low, or bills are due. |
| **Per-person read states** | Marking an alert read clears it for you without wiping it from other family members' feeds. |
| **One-tap deep linking** | Click any notification to jump directly to the relevant task, bill, item, or request. |
| **Multi-channel delivery** | In-app notification bell, instant Android push alerts, and automated email notices. |
| **Audience scoping** | Reminders go only to the people responsible (the assignee, creator, and household managers). |

---

## The Notifications screen

<!-- IMAGE PLACEHOLDER: notifications-page-view.png -->
> 📷 **Image Placeholder: `notifications-page-view.png`**  
> *The Notifications page showing the Unread / Read / All filter pills, "Mark all read" button, and color-coded notification cards with relative timestamps.*

Access your notifications by tapping the **🔔 Bell** icon in the top header, or by opening `/notifications`.

### Controls & filters
- **Unread**: Default view showing active items requiring attention.
- **Read**: Archive view keeping your recent notification history.
- **All**: Complete chronological stream.
- **Mark all read**: Click the double checkmark icon (**✓✓**) to clear all unread badges in one tap.

---

## Notification types & Visual badges

Notifications are color-coded by urgency so you can spot critical items immediately:

| Badge | Type | What triggers it | Urgency |
| --- | --- | --- | --- |
| 🚨 **Overdue** | `overdue` | A task or maintenance request is past its due date. | High (Red) |
| 📦 **Low Stock** | `low_inventory` | An inventory item has dropped to or below its low threshold. | Medium (Amber) |
| ⏰ **Reminder** | `reminder` | An inventory item is predicted to run out within 3 days. | Normal (Blue) |
| 🧾 **Bill Due** | `bill_due` | An unpaid bill is due within 3 days or is past its due date. | Medium (Amber) |
| 📋 **Task Ready** | `task_ready` | A prerequisite task was finished, unblocking the next step. | Normal (Blue) |
| 🐛 **Bug Report** | `bug_report` | A household member reported an issue (sent to Head of House). | High (Red) |
| ℹ️ **System** | `system` | Companion app APK updates or household system notices. | Low (Gray) |

---

## One-tap deep linking

Notifications in OurHome are actionable. Clicking any notification card navigates you directly to where you need to take action:

- **Tasks**: Opens the task drawer with checklist steps and the complete button.
- **Bills**: Opens the bill details page with payment recording tools and invoice links.
- **Inventory**: Opens the inventory view highlighting the low-stock item and reorder button.
- **Requests**: Opens the requests page to review or accept the request.
- **App Releases**: Opens your profile page with the download button for the new APK.

When you click a notification, it is automatically marked as read.

---

## Per-person read states

In a shared household, everyone needs their own inbox.

- When **you** read a notification or click **Mark all read**, it clears your unread badge.
- It **remains unread** for other family members or managers until they review it themselves.
- You never have to worry about accidentally clearing someone else's reminders.

---

## How the reminder engine works

<details>
<summary><b>⚙️ Under the hood: Automated sweeps and deduplication</b></summary>

### 1. Lazy-on-read reconciliation
Whenever any household member opens their notifications or visits the dashboard, OurHome inspects the household's current state and reconciles active reminders. No external cron scheduler is required for the system to stay completely up to date.

### 2. Scheduled background sweeps
A background sweep job runs periodically to dispatch push notifications and email digests even when nobody is actively browsing the web app.

### 3. Deduplication keys
Every generated reminder uses a unique deduplication key (for example `overdue:task:<id>` or `bill_due:bill:<id>`). If a bill stays unpaid across several days, its notification body updates in place rather than cluttering your inbox with duplicate rows.

### 4. Audience scoping
Notifications are strictly scoped:
- **Assignee & Creator**: The people directly tied to the task, bill, or request.
- **Page Managers**: Members who have permission to manage that section of the household.
- Family members without relevant permissions never receive noise for tasks they cannot touch.

</details>

---

## Delivery channels

OurHome reaches you wherever you are:

<!-- IMAGE PLACEHOLDER: notifications-mobile-push.png -->
> 📷 **Image Placeholder: `notifications-mobile-push.png`**  
> *Android notification shade displaying grouped OurHome alerts with task titles and quick-action buttons.*

### 1. In-app Bell
A persistent bell icon in the top navigation bar displays a live unread counter badge.

### 2. Android Push Notifications
With the [Android companion app](Android-App), your phone receives instant push alerts powered by Firebase Cloud Messaging (FCM). Tapping a notification opens OurHomeApp straight to the task or item.

### 3. Email alerts
For urgent or overdue items, OurHome can send email summaries using your configured SMTP mail service.

---

**Next:** [Profile & Account](Profile-and-Account) · Back to [Home](Home)
