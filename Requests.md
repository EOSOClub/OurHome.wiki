# 📬 Requests

The **Requests** page is the household request desk. Anyone in the family can ask for something, whether it's asking a family member to fix something around the house (**Maintenance**) or asking to download or acquire a movie or TV show (**Media**).

The Head of House chooses which types of request your household has and how each one works, in [Settings → Request types](Household-Settings#request-types). This page describes how they work out of the box; your household may have renamed a type, turned one off, or changed who handles it.

---

### ⚡ At a glance

| Request Type | How it works | Who handles it |
| --- | --- | --- |
| **🛠️ Maintenance** | Jobs and repairs around the house (*"Fix the squeaky door"*, *"Clean the gutters"*). | The person you ask accepts it with a done-by date, then marks it done. If the Head of House allows it, they can decline it instead. |
| **🎬 Media** | Movies and TV shows you'd like added to the household's collection (*"Dune (2021)"*, *"Severance, season 2"*), or a problem with one you already have (*"Bluey, season 2, episode 5: stops playing halfway through"*). | Anyone with the **Approve** permission (Head of House and Managers by default), or the people the Head of House picked, marks it added (or fixed, for a problem). If the Head of House allows it, they can also decline it. |

---

## The Requests screen

![The Requests page: the New request card, then maintenance requests by status](images/requests-overview.png)

Every request is visible to the entire household. It keeps asks transparent and avoids duplicate requests.

The page has the **New request** form at the top (if you're allowed to make requests), then:
- **Maintenance**, split into **Waiting for acceptance**, **In progress** (soonest done-by date first), **Done** and **Declined**.
- **Media**, split into **Problems** (only when someone has reported one), **Movies** and **TV shows**. Each is marked **Waiting**, **Added** (**Fixed** for a problem) or **Declined**.

A type the Head of House has turned off doesn't show at all. If no type is on, the page says so.

Requests waiting on **you** are lightly highlighted. The **Requests** menu item also shows a red number when something is waiting on you.

---

## Maintenance requests ("Please fix this")

Maintenance requests allow you to delegate household tasks or repairs to a specific person in the home.

![The Accept request window, asking when you'll have it done](images/request-maintenance-accept.png)

### The Maintenance lifecycle

```mermaid
flowchart LR
    A["🟡 Pending<br/>(Awaiting assignee)"] -->|Assignee accepts| B["🔵 Accepted<br/>(Has target deadline)"]
    B -->|Assignee finishes| C["🟢 Completed<br/>(Done)"]
    A -.->|Assignee declines| D["🔴 Declined"]
    B -.->|Assignee declines| D
```

1. **Waiting for acceptance**: When submitted, the request goes to one other household member (you can't ask yourself). It waits here until they accept it. The Head of House can limit who may be asked.
2. **In progress**: The person asked taps **Accept** and answers **"When will you have it done?"** with a date (today or later). That date becomes the deadline.
   - The request shows it, e.g. *Done by Nov 18, 2026*.
   - If the date passes, the badge turns red and says *Overdue*.
   - They can tap **Change date** if plans change.
   - If the Head of House made the date optional, they can accept without one (in the app: **No date**). The request then has no deadline, and **Set a date** adds one later.
3. **Done**: Once it's finished, they tap **Mark done**. It's crossed out and shows the date it was done.

Only the person asked can accept it, change the date, mark it done or decline it.

### Declining maintenance requests

![Maintenance requests asked of you, each with Decline next to Accept or Mark done, and a declined one showing who declined it and why](images/request-maintenance-decline.png)

If the Head of House allows it, the person asked also sees **Decline**, both while the request waits for them and after they've accepted it. Tap it, add a reason if you like (*"I'm away this week, ask someone else"*), and tap **Decline**. The request moves to **Declined**, with who declined it and the reason underneath, for everyone to see.

A declined request can't be edited, accepted or marked done. The person who asked can remove it with the **bin**, and ask again, or ask someone else.

---

## Media requests ("Please get this movie/show")

Media requests let household members ask for a movie or show to be added to the household's collection, for example a home media server like Plex or Jellyfin, or report a problem with one that's already there. OurHome only keeps the list: it doesn't download, add or fix anything itself.

![Media requests: Problems first (one fixed, one waiting with Decline and Mark fixed), then movies and TV shows with Decline and Mark as added, and one declined request showing who declined it and why](images/request-media-list.png)

### 1. Movie requests
- Enter the **Name** and **Release year** (e.g. *Inception*, *2010*).
- The year tells remakes and originals apart.

### 2. TV show requests
- Enter the show's **Name**.
- Optionally enter a **Season** (e.g. *3*), or leave it blank to request the whole show.
- Enter the year: the **year of the first season** for a whole show, or the **year that season came out** if you picked one.

The Head of House may offer only movies or only TV shows.

### 3. Reporting a problem with something you have

![The New request form reporting a problem: a TV show, season 2, episode 5, and what's wrong](images/request-problem-form.png)

Something already in the collection doesn't play, has the wrong language, or its subtitles are out of sync? Set **What do you need?** to **A problem fixed with something we have** instead of **Something new added**.
- Enter the **Name** and year, as for a new request.
- For a TV show, tick **It's the whole show, not one season** if the problem is everywhere. Otherwise enter the **Season**, and the **Episode** if it's just one (leave it blank for the whole season).
- Say **What's wrong?** This is required: it's what the person fixing it goes on.

Problems are listed together under **Problems**, above Movies and TV shows, with the season and episode and what's wrong.

### Completing media requests
Anyone in the household with the **Approve** permission (the Head of House and Managers by default) can complete media requests, unless the Head of House picked particular people for this in [Request types](Household-Settings#request-types). Once it's in your collection, click **Mark as added**. For a problem, click **Mark fixed** once it's sorted. That's the only step.

### Declining media requests

![The Decline request window, with an optional reason that everyone in the household sees](images/request-decline.png)

If the Head of House allows it, the people who mark media added also see **Decline**, on problems too. Tap it, add a reason if you like (*"We already have it on another service"*, or for a problem *"That's the only copy there is"*), and tap **Decline**. The request is marked **Declined**, with who declined it and the reason underneath, for everyone to see.

A declined request can't be edited or added later. The person who asked can remove it with the **bin**, and ask again if something changed.

---

## Submitting and editing requests

![The New request form for a TV show: What do you need? set to Something new added, then the name, an optional season and the year](images/request-create-form.png)

### Making a request
*If you have permission to make requests:*
1. In the **New request** form at the top of the page, answer **What would you like to request?** with **Media** or **Maintenance** (or the names your household gave them). The rest of the form appears step by step. Only the types you're allowed to ask for are listed; if there's just one, it's already picked. A note from the Head of House may appear under it.
2. For Media: answer **What do you need?** (**Something new added**, already picked, or **A problem fixed with something we have**, see [above](#3-reporting-a-problem-with-something-you-have)), pick **Type of media** (**Movie** or **TV show**), then enter the name, year, and optional season.
3. For Maintenance: fill in **What needs doing?**, optional **Details**, and **Who should do it?** Someone may already be picked for you; you can change it.
4. Tap **Request**.

### Changing or withdrawing your request
- **Edit**: Tap the **pencil** to change the name, year, season, episode, what's wrong, details, or who should do it. You can't switch a request between Media and Maintenance, or a media request between something new and a problem.
- **Reassigning**: If you give a maintenance request to someone else, it goes back to **Waiting for acceptance** (even if it was done), so the new person can choose their own date.
- **Withdraw**: Tap the **bin** to remove your request. It's removed for everyone.
- A **declined** request can only be removed, not edited.

> [!IMPORTANT]
> **Ownership:** Only the person who made a request can edit or withdraw it, whatever their role. Not even the Head of House can delete someone else's request.

---

## How you're told about requests

Requests don't appear under the 🔔 bell. Instead, a request that's waiting on you shows up:
- on your [Home screen](Getting-Started#3-your-home-screen) under **Needs you**, with **Accept**, **Mark added**, **Fix it** (a media problem), **Due today** or **Overdue**;
- as a red number on the **Requests** menu item;
- on your phone, if you use the [Android app](Android-App): a *"Requests are waiting for you"* alert, repeated about once an hour until you've dealt with them. With [instant alerts](Phone-Notifications) set up, it arrives straight away.

"Waiting on you" means: a maintenance request you need to accept, one you accepted that's due today or overdue, or (if you're one of the people who mark media added) any media request or problem not yet added, fixed or declined.

For a maintenance request you've accepted, the app also reminds you when it's due tomorrow, due today, and once a day while it's overdue.

The person who *made* the request isn't alerted when it's accepted or done; they can check the Requests page. Their phone does alert them once if the request goes overdue. Other people's screens update the next time their page refreshes.

---

## Who can do what

These are the default permissions. The Head of House can customize them in **Household members → Permissions**, where Requests has two switches: **Add** (submit requests) and **Approve** (mark media added). Editing your own requests and handling maintenance given to you aren't switches; they always work.

[Settings → Request types](Household-Settings#request-types) narrows this further for each type: which roles may ask for it, who may be asked for maintenance, and who marks media added (picked people instead of everyone with Approve).

| Role | Submit requests | Edit & withdraw own | Accept & finish maintenance | Mark media added |
| --- | :-: | :-: | :-: | :-: |
| **Head of House** | ✅ | ✅ | ✅ *(if assigned to them)* | ✅ |
| **Manager** | ✅ | ✅ | ✅ *(if assigned to them)* | ✅ |
| **Adult** | ✅ | ✅ | ✅ *(if assigned to them)* | ❌ |
| **Teen** | ✅ | ✅ | ✅ *(if assigned to them)* | ❌ |
| **Child** | ✅ | ✅ | ✅ *(if assigned to them)* | ❌ |
| **Guest** | ✅ | ✅ | ✅ *(if assigned to them)* | ❌ |

For more details on role permissions, see [Members & Roles](Members-and-Roles).

---

**Next:** [Location & Map](Location-and-Map) · Back to [Home](Home)
