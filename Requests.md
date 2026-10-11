# 📬 Requests

The **Requests** page is the household request desk. Anyone in the family can ask for something, whether it's asking a family member to fix something around the house (**Maintenance**) or asking to download or acquire a movie or TV show (**Media**).

---

### ⚡ At a glance

| Request Type | How it works | Who handles it |
| --- | --- | --- |
| **🛠️ Maintenance** | Honey-do jobs and household repairs (*"Fix the squeaky door"*, *"Clean the gutters"*). | The designated assignee accepts with a target deadline date and marks it finished. |
| **🎬 Media** | Movie and TV show download requests (*"Dune 2"*, *"Stranger Things Season 5"*). | Anyone with Approve permission (Head & Managers) marks it added once obtained. |

---

## The Requests screen

<!-- IMAGE PLACEHOLDER: requests-overview.png -->
> 📷 **Image Placeholder: `requests-overview.png`**  
> *The Requests dashboard showing the New Request card at the top, followed by Maintenance grouped by status, and Media grouped by Movies and TV Shows.*

Every request is visible to the entire household. It keeps asks transparent and eliminates duplicate requests.

---

## Maintenance requests ("Please fix this")

Maintenance requests allow you to delegate household tasks or repairs to a specific person in the home.

<!-- IMAGE PLACEHOLDER: request-maintenance-accept.png -->
> 📷 **Image Placeholder: `request-maintenance-accept.png`**  
> *A maintenance request card showing the title, details, requester name, and the "Accept" dialog where the assignee commits to a completion date.*

### The Maintenance lifecycle

```mermaid
flowchart LR
    A["🟡 Pending<br/>(Awaiting assignee)"] -->|Assignee accepts| B["🔵 Accepted<br/>(Has target deadline)"]
    B -->|Assignee finishes| C["🟢 Completed<br/>(Done)"]
```

1. **Pending**: When submitted, the request is assigned to a specific household member (you cannot assign a request to yourself). It sits in **Pending** until they review it.
2. **Accepted**: The assignee clicks **Accept** and selects a **done-by date** (their committed deadline).
   - The request displays the committed deadline (e.g. *Due by Nov 18*).
   - If the deadline passes, it turns red and triggers an **overdue** reminder.
   - The assignee can reschedule the date if plans change.
3. **Completed**: Once the repair or task is finished, the assignee clicks **Mark done**.

---

## Media requests ("Please get this movie/show")

Media requests let household members ask for entertainment to be added to the shared home media server (such as Plex or Jellyfin).

<!-- IMAGE PLACEHOLDER: request-media-list.png -->
> 📷 **Image Placeholder: `request-media-list.png`**  
> *Media requests section displaying movie and TV show cards with release years, season tags, requester avatars, and the checkmark "Mark added" button.*

### 1. Movie requests
- Enter the title and release year (e.g. *Inception (2010)*).
- Distinguishes between remakes and originals.

### 2. TV Show requests
- Enter the show title and release year.
- Optionally specify a **Season number** (e.g. *Season 3*), or leave blank to request the entire series.

### Completing media requests
Anyone in the household with **Approve** permissions (the Head of House and Managers by default) can fulfill media requests. Once the file is downloaded or added to your library, click the **✓ Mark added** button.

---

## Submitting and editing requests

<!-- IMAGE PLACEHOLDER: request-create-form.png -->
> 📷 **Image Placeholder: `request-create-form.png`**  
> *The New Request form card showing the category toggle (Media vs Maintenance), title input, assignee selector, and season fields.*

### Making a request
*If you have permission to make requests:*
1. Fill in the **New request** form at the top of the page.
2. Choose **Media** or **Maintenance**.
3. For Media: pick Movie or TV, enter the title, year, and optional season.
4. For Maintenance: enter a title, optional extra details, and select who in the house should handle it.
5. Tap **Request**.

### Changing or withdrawing your request
- **Edit**: Tap the **pencil** icon to update the title, season, details, or assignee.
- **Reassigning**: If you reassign a maintenance request to someone else, its status **resets to Pending**, allowing the new assignee to choose their own deadline.
- **Delete / Withdraw**: Tap the **trash bin** icon to withdraw your request.

> [!IMPORTANT]
> **Privacy & ownership:** Only the member who submitted a request may edit or withdraw it. Other family members cannot delete your requests.

---

## Mobile alerts & Instant sync

When requests are submitted, updated, or accepted:
- Instant push notifications wake the assignee's Android phone.
- When an assignee commits to a date or finishes the job, the requester gets notified.
- Changes update live across all household screens without needing to refresh the page.

---

## Who can do what

These are the default permissions. The Head of House can customize them in **Members → Permissions**.

| Role | Submit requests | Edit & withdraw own | Accept & finish maintenance | Mark media added |
| --- | :-: | :-: | :-: | :-: |
| **Head of House** | ✅ | ✅ | ✅ *(if assigned to them)* | ✅ |
| **Manager** | ✅ | ✅ | ✅ *(if assigned to them)* | ✅ |
| **Member** | ✅ | ✅ | ✅ *(if assigned to them)* | ❌ |
| **Teen** | ✅ | ✅ | ✅ *(if assigned to them)* | ❌ |
| **Child** | ✅ | ✅ | ✅ *(if assigned to them)* | ❌ |
| **Guest** | ✅ | ✅ | ✅ *(if assigned to them)* | ❌ |

For more details on role permissions, see [Members & Roles](Members-and-Roles).

---

**Next:** [Notifications](Notifications-and-Reminders) · Back to [Home](Home)
