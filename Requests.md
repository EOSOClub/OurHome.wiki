# 📬 Requests

The **Requests** page is the household request desk. Anyone in the family can ask for something, whether it's asking a family member to fix something around the house (**Maintenance**) or asking to download or acquire a movie or TV show (**Media**).

---

### ⚡ At a glance

| Request Type | How it works | Who handles it |
| --- | --- | --- |
| **🛠️ Maintenance** | Jobs and repairs around the house (*"Fix the squeaky door"*, *"Clean the gutters"*). | The person you ask accepts it with a done-by date, then marks it done. |
| **🎬 Media** | Movies and TV shows you'd like added to the household's collection (*"Dune (2021)"*, *"Severance, season 2"*). | Anyone with the **Approve** permission (Head of House and Managers by default) marks it added. |

---

## The Requests screen

<!-- IMAGE PLACEHOLDER: requests-overview.png -->
> 📷 **Image Placeholder: `requests-overview.png`**  
> *The Requests dashboard showing the New Request card at the top, followed by Maintenance grouped by status, and Media grouped by Movies and TV Shows.*

Every request is visible to the entire household. It keeps asks transparent and avoids duplicate requests.

The page has the **New request** form at the top (if you're allowed to make requests), then:
- **Maintenance**, split into **Waiting for acceptance**, **In progress** (soonest done-by date first) and **Done**.
- **Media**, split into **Movies** and **TV shows**, each marked **Waiting** or **Added**.

Requests waiting on **you** are lightly highlighted. The **Requests** menu item also shows a red number when something is waiting on you.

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

1. **Waiting for acceptance**: When submitted, the request goes to one other household member (you can't ask yourself). It waits here until they accept it.
2. **In progress**: The person asked taps **Accept** and answers **"When will you have it done?"** with a date (today or later). That date becomes the deadline.
   - The request shows it, e.g. *Done by Nov 18, 2026*.
   - If the date passes, the badge turns red and says *Overdue*.
   - They can tap **Change date** if plans change.
3. **Done**: Once it's finished, they tap **Mark done**. It's crossed out and shows the date it was done.

Only the person asked can accept it, change the date or mark it done.

---

## Media requests ("Please get this movie/show")

Media requests let household members ask for a movie or show to be added to the household's collection, for example a home media server like Plex or Jellyfin. OurHome only keeps the list: it doesn't download or add anything itself.

<!-- IMAGE PLACEHOLDER: request-media-list.png -->
> 📷 **Image Placeholder: `request-media-list.png`**  
> *Media requests section displaying movie and TV show cards with release years, season tags, requester avatars, and the checkmark "Mark added" button.*

### 1. Movie requests
- Enter the **Name** and **Release year** (e.g. *Inception*, *2010*).
- The year tells remakes and originals apart.

### 2. TV show requests
- Enter the show's **Name**.
- Optionally enter a **Season** (e.g. *3*), or leave it blank to request the whole show.
- Enter the year: the **year of the first season** for a whole show, or the **year that season came out** if you picked one.

### Completing media requests
Anyone in the household with the **Approve** permission (the Head of House and Managers by default) can complete media requests. Once it's in your collection, click **Mark as added**. That's the only step.

---

## Submitting and editing requests

<!-- IMAGE PLACEHOLDER: request-create-form.png -->
> 📷 **Image Placeholder: `request-create-form.png`**  
> *The New Request form card showing the category toggle (Media vs Maintenance), title input, assignee selector, and season fields.*

### Making a request
*If you have permission to make requests:*
1. In the **New request** form at the top of the page, answer **What would you like to request?** with **Media** or **Maintenance**. The rest of the form appears step by step.
2. For Media: pick **Type of media** (**Movie** or **TV show**), then enter the name, year, and optional season.
3. For Maintenance: fill in **What needs doing?**, optional **Details**, and **Who should do it?**
4. Tap **Request**.

### Changing or withdrawing your request
- **Edit**: Tap the **pencil** to change the name, year, season, details, or who should do it. You can't switch a request between Media and Maintenance.
- **Reassigning**: If you give a maintenance request to someone else, it goes back to **Waiting for acceptance** (even if it was done), so the new person can choose their own date.
- **Withdraw**: Tap the **bin** to remove your request. It's removed for everyone.

> [!IMPORTANT]
> **Ownership:** Only the person who made a request can edit or withdraw it, whatever their role. Not even the Head of House can delete someone else's request.

---

## How you're told about requests

Requests don't appear under the 🔔 bell. Instead, a request that's waiting on you shows up:
- on your [Home screen](Getting-Started#3-your-home-screen) under **Needs you**, with **Accept**, **Mark added**, **Due today** or **Overdue**;
- as a red number on the **Requests** menu item;
- on your phone, if you use the [Android app](Android-App): a *"Requests are waiting for you"* alert, repeated about once an hour until you've dealt with them. With [instant alerts](Phone-Notifications) set up, it arrives straight away.

"Waiting on you" means: a maintenance request you need to accept, one you accepted that's due today or overdue, or (if you have **Approve**) any media request not yet added.

For a maintenance request you've accepted, the app also reminds you when it's due tomorrow, due today, and once a day while it's overdue.

The person who *made* the request isn't alerted when it's accepted or done; they can check the Requests page. Their phone does alert them once if the request goes overdue. Other people's screens update the next time their page refreshes.

---

## Who can do what

These are the default permissions. The Head of House can customize them in **Household members → Permissions**, where Requests has two switches: **Add** (submit requests) and **Approve** (mark media added). Editing your own requests and handling maintenance given to you aren't switches; they always work.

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
