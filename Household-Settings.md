# ⚙️ Household Settings

The **Settings** page is where the Head of House and Managers configure the core parameters of the home: the household timezone, points calculations, shared categories, Home Assistant automation links, NFC tag mappings, and data backups.

---

### ⚡ At a glance

| Feature | How it works | Managed by |
| --- | --- | --- |
| **Timezone & Points rate** | Anchors schedules, reminder sweeps, and chore point values per hour. | Head of House |
| **Rooms & Floors** | Set up the physical structure of your home. | Head & Managers |
| **Category labels** | Create and color-code categories across tasks, shopping, and inventory. | Head & Managers |
| **Paperless-ngx** | Connect your document archive for hands-free bill importing. | Head & Managers |
| **Home Assistant** | Generate tokens for dashboard REST sensors and webhooks. | Head & Managers |
| **NFC tag mapping** | Register and manage physical NFC tags for stock and rooms. | Head & Managers |
| **Data export backup** | Download a complete JSON snapshot of your household data. | Head of House |

---

## The Settings screen

<!-- IMAGE PLACEHOLDER: settings-overview.png -->
> 📷 **Image Placeholder: `settings-overview.png`**  
> *The Settings dashboard displaying the Points & Timezone card, Categories card, Paperless card, Home Assistant card, and NFC card.*

Access household settings by opening your account menu in the top-right corner and clicking **Settings**, or by navigating to `/settings`.

> [!NOTE]
> Access to Settings requires the `settings:manage` permission. By default, only the **Head of House** and **Managers** can view and adjust settings.

---

## Timezone, Points & Week start

The **Points & Timezone** card sets the rhythm of your household.

<!-- IMAGE PLACEHOLDER: settings-points-timezone.png -->
> 📷 **Image Placeholder: `settings-points-timezone.png`**  
> *The Points & Timezone settings card showing the timezone dropdown, week start selector, and points rate input.*

### 1. Household timezone
Sets the official local timezone for the household.
- Ensures chore deadlines, calendar events, and bill due dates display consistently on all devices, even when family members travel across time zones.
- Anchors background reminder sweeps so notifications arrive at appropriate daytime hours.

### 2. Points per hour rate
Determines how chores earn points based on completion time.
- Default: **6 points per hour** (1 point for every 10 minutes of effort).
- Tasks automatically calculate points from their estimated time, or you can override individual points on specific tasks.

### 3. Week starts on
Choose whether your chore points leaderboard resets on **Sunday** or **Monday**.

---

## Categories & Colors

<!-- IMAGE PLACEHOLDER: settings-categories-card.png -->
> 📷 **Image Placeholder: `settings-categories-card.png`**  
> *The Categories card showing category pills with color swatches, item counts, and the creation form.*

Categories help you organize tasks, inventory, and shopping items into colored groups (such as *Pantry*, *Cleaning*, *Automotive*, or *Yard Work*).

- **Create a category**: Type a name, pick an accent color, and click **Add**.
- **Edit or delete**: Click the trash bin on a category to remove it.
- **Safe deletion**: Removing a category never deletes its items. Items simply become *Uncategorized* while keeping all other details intact.

---

## Integrations

Connect OurHome to your existing home automation and self-hosted tools.

<!-- IMAGE PLACEHOLDER: settings-integrations-nfc.png -->
> 📷 **Image Placeholder: `settings-integrations-nfc.png`**  
> *The Home Assistant card with token generator and the registered NFC Tags list table.*

### 1. Home Assistant
- **Integration tokens**: Generate secure access tokens for Home Assistant.
- **REST sensor feed**: Feed live stock counts and low-inventory warnings directly into Home Assistant dashboards (`/api/integrations/inventory`).
- **Webhooks**: Forward NFC tag scan events into Home Assistant automations.

### 2. Paperless-ngx
- Enter your Paperless-ngx server URL and API token.
- Automatically scans incoming invoices and creates linked bills in OurHome.

### 3. NFC Tags
- View all registered physical NFC tags.
- Bind tags to specific inventory supplies (for stock adjustment) or room doorways (as location shortcuts).
- Choose the scan action: open item, display notification, or adjust count.

---

## Household data export & Backup

The Head of House can download a complete backup of the household at any time.

- Scroll to the **Export household data** card.
- Click **Download export**.
- Generates a complete JSON backup containing all household members, tasks, checklist histories, shopping lists, inventory counts, bills, payments, and rooms.

---

## Who can do what

| Setting section | Head of House | Manager | Other roles |
| --- | :-: | :-: | :-: |
| **Points & Timezone** | ✅ | ❌ | ❌ |
| **Rooms & Floors** | ✅ | ✅ | ❌ |
| **Categories** | ✅ | ✅ | ❌ |
| **Paperless-ngx** | ✅ | ✅ | ❌ |
| **Home Assistant** | ✅ | ✅ | ❌ |
| **NFC Tag mappings** | ✅ | ✅ | ❌ |
| **Data export backup** | ✅ | ❌ | ❌ |

For full permission details, see [Members & Roles](Members-and-Roles).

---

**Next:** [Android App](Android-App) · Back to [Home](Home)
