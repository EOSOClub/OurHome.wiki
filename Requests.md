# 📬 Requests

The **Requests** page is the household request desk. Anyone in the family can ask for something, whether it's asking a family member to fix something around the house (**Maintenance**), asking to download or acquire a movie or TV show (**Media**), asking for something to be bought (**Purchase**), or a child asking to do something (**Permission**).

The Head of House chooses which types of request your household has and how each one works, in [Settings → Request types](Household-Settings#request-types). Maintenance and Media are on out of the box; Purchase and Permission start off until the Head of House turns them on. This page describes how they work out of the box; your household may have renamed a type, turned one off, or changed who handles it.

---

### ⚡ At a glance

| Request Type | How it works | Who handles it |
| --- | --- | --- |
| **🛠️ Maintenance** | Jobs and repairs around the house (*"Fix the squeaky door"*, *"Clean the gutters"*). | The person you ask accepts it with a done-by date, then marks it done. If the Head of House allows it, they can decline it instead. |
| **🎬 Media** | Movies and TV shows you'd like added to the household's collection (*"Dune (2021)"*, *"Severance, season 2"*), or a problem with one you already have (*"Bluey, season 2, episode 5: stops playing halfway through"*). | Anyone with the **Approve** permission (Head of House and Managers by default), or the people the Head of House picked, marks it added (or fixed, for a problem). If the Head of House allows it, they can also decline it. |
| **✋ Permission** | A child or teen asking to do something (*"Sleepover at Ava's, Friday 6 PM until Saturday 11 AM"*, *"Can I download Minecraft?"*). Off until the Head of House turns it on. | The child's supervisors (the adults who look after them) say **Approve** or **Decline**. For someone nobody supervises, anyone with **Approve**. |
| **🛒 Purchase** | Something you'd like bought (*"LEGO Bonsai Tree, $39.98"*), with a link, price and how many. Off until the Head of House turns it on. | The same as Permission. Approving can put it straight on a shopping list. |

---

## The Requests screen

![The Requests page: the New request card, then permission requests waiting for a decision](images/requests-overview.png)

Every request is visible to the entire household. It keeps asks transparent and avoids duplicate requests.

The page has the **New request** form at the top (if you're allowed to make requests), then:
- **Permission** and **Purchase**, each split into **Waiting for a decision**, **Approved** and **Declined**.
- **Maintenance**, split into **Waiting for acceptance**, **In progress** (soonest done-by date first), **Done** and **Declined**.
- **Media**, split into **Problems** (only when someone has reported one), **Movies** and **TV shows**. Each is marked **Waiting**, **Added** (**Fixed** for a problem) or **Declined**.

A type the Head of House has turned off doesn't show at all. If no type is on, the page says so.

Requests waiting on **you** are lightly highlighted. The **Requests** menu item also shows a red number when something is waiting on you.

---

## Permission and Purchase requests ("Can I...?", "Can we buy...?")

These two are a simple yes or no. Someone asks, and whoever decides taps **Approve** or **Decline**.

![Permission and Purchase requests: a sleepover and a LEGO set waiting with Decline and Approve, an approved purchase added to Groceries, and a declined one showing who declined it and why](images/request-decisions.png)

### Who decides

Out of the box, **a child's or teen's request goes to the adults who supervise them**: the people ticked under *Supervised by* on their row of the [Members page](Members-and-Roles), the same people who see them on [People you look after](Location-and-Map). Only they see **Approve** and **Decline** on it; the Head of House and Managers don't, unless they're one of the child's supervisors.

A request from someone nobody supervises (an adult, or a child with no supervisors yet) goes to everyone with the Requests **Approve** permission (the Head of House and Managers by default), or to the people the Head of House picked in [Request types](Household-Settings#request-types). The Head of House can also untick *The asker's supervisors decide* so every request of that type goes to those people.

### Asking permission

![The New request form asking permission: what for, from and until (a date and time each), and details](images/request-permission-form.png)

Pick **Permission** and say **What would you like to do?** (*"Sleepover at Ava's"*). If it happens at a time, fill in **From**, and **Until** if it ends later (*Friday 6 PM until Saturday 11 AM*). Leave both empty for something with no time, like a new app. Add **Details** if they help: where, who with, how you'll get there.

Out of the box only **Teens** and **Children** can ask permission; the Head of House can change that.

### Asking to buy something

![The New request form for a purchase: the name, an Amazon link with Fetch details and the picture it found, the price of one, how many, and why](images/request-purchase-form.png)

Pick **Purchase** and say **What would you like?** Paste a **Link** to the product and tap **Fetch details**: as on the [Shopping](Shopping-Lists) page, it fills in the name, the picture and the price when the shop allows it (Amazon does; some shops don't). Change the name to something short if the shop's is long. Then the **Est. price** (for one), **How many**, and **Why**, if you like.

### Approving and declining

Tap **Approve** and it moves to **Approved**, showing who approved it.

![The Approve purchase window: which shopping list to add it to, or don't add it](images/request-approve-purchase.png)

Approving a **purchase** asks **Add it to a shopping list**: pick a list and it's added there straight away, with its link, picture, price, how many, and a note saying who asked for it, so whoever does the shopping has it. Pick **Don't add it to a list** to just say yes. The list is only offered to people who can add to Shopping.

Tap **Decline** to say no, with a reason if you like (*"Not on a school night"*, *"Let's wait for your birthday"*). Declining is always possible for these two types; the Head of House can't turn it off. Everyone sees who declined it and why.

Once decided, a request can't be edited: ask again if something changed. The person who asked can still remove it with the **bin**.

### In the Android app

The app's Requests tab shows the same sections and buttons, and its form has the same fields. **From** and **Until** are a date and a time each (no time picked means noon).

![Permission requests in the Android app: two waiting, each with its times and details, Decline and Approve](images/android-request-decisions.png)

![The New request form in the Android app asking permission: Movie night with Jake, Saturday 7:00 PM until 10:00 PM, and details](images/android-request-permission-form.png)

![The Approve purchase window in the Android app, with Groceries picked as the shopping list](images/android-request-approve-purchase.png)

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
1. In the **New request** form at the top of the page, answer **What would you like to request?** with **Media**, **Maintenance**, **Purchase** or **Permission** (or the names your household gave them). The rest of the form appears step by step. Only the types you're allowed to ask for are listed; if there's just one, it's already picked. A note from the Head of House may appear under it.
2. For Media: answer **What do you need?** (**Something new added**, already picked, or **A problem fixed with something we have**, see [above](#3-reporting-a-problem-with-something-you-have)), pick **Type of media** (**Movie** or **TV show**), then enter the name, year, and optional season.
3. For Maintenance: fill in **What needs doing?**, optional **Details**, and **Who should do it?** Someone may already be picked for you; you can change it.
4. For Purchase or Permission: see [Asking to buy something](#asking-to-buy-something) and [Asking permission](#asking-permission).
5. Tap **Request**.

### Changing or withdrawing your request
- **Edit**: Tap the **pencil** to change the name, year, season, episode, what's wrong, details, link, price, how many, the times, or who should do it. You can't switch a request to another type, or a media request between something new and a problem.
- **Reassigning**: If you give a maintenance request to someone else, it goes back to **Waiting for acceptance** (even if it was done), so the new person can choose their own date.
- **Withdraw**: Tap the **bin** to remove your request. It's removed for everyone.
- A **declined** request can only be removed, not edited. So can an **approved** purchase or permission.

> [!IMPORTANT]
> **Ownership:** Only the person who made a request can edit or withdraw it, whatever their role. Not even the Head of House can delete someone else's request.

---

## How you're told about requests

A request that's waiting on you doesn't appear under the 🔔 bell. Instead, it shows up:
- on your [Home screen](Getting-Started#3-your-home-screen) under **Needs you**, with **Accept**, **Mark added**, **Fix it** (a media problem), **Decide** (a purchase or permission), **Due today** or **Overdue**;
- as a red number on the **Requests** menu item;
- on your phone, if you use the [Android app](Android-App): a *"Requests are waiting for you"* alert, repeated about once an hour until you've dealt with them. With [instant alerts](Phone-Notifications) set up, it arrives straight away.

"Waiting on you" means: a maintenance request you need to accept, one you accepted that's due today or overdue, (if you're one of the people who mark media added) any media request or problem not yet added, fixed or declined, or a purchase or permission you decide that hasn't been decided yet.

For a maintenance request you've accepted, the app also reminds you when it's due tomorrow, due today, and once a day while it's overdue.

### When your request is answered

When someone else answers a request you made, you're told under the 🔔 bell, and on your phone if you use the [Android app](Android-App):
- **Approved:** a purchase or permission got a yes. For a purchase, it also says which shopping list it went on.
- **Declined:** with their reason, if they gave one.
- **Accepted:** someone agreed to do your maintenance request, with the date they'll have it done by. If they move the date later, the same notice is quietly updated instead of alerting you again.
- **Done**, **Added** or **Fixed:** a maintenance job is finished, a movie or show was added, or a problem with one was fixed.

![Riley's notifications page with two answers: Declined: Sketchbook, with Alex's reason, and Approved: Go to the park with Ava](images/request-answer-bell.png)

On your phone, the answer arrives with your other household reminders. With [instant alerts](Phone-Notifications) it comes within seconds; otherwise at the next hourly check.

![An Android notification from Our Home listing 5 household reminders: Declined: Sketchbook, Approved: Go to the park with Ava, and three overdue chores](images/android-request-answer.png)

Each request keeps only its latest answer, and withdrawing the request removes it. Nobody is told about their own answers, for example when the Head of House approves their own purchase. Your phone also alerts you once if a maintenance request you made goes overdue. Other people's screens update the next time their page refreshes.

---

## Who can do what

These are the default permissions. The Head of House can customize them in **Household members → Permissions**, where Requests has two switches: **Add** (submit requests) and **Approve** (mark media added, and decide purchases and permissions for people nobody supervises). Editing your own requests and handling maintenance given to you aren't switches; they always work.

[Settings → Request types](Household-Settings#request-types) narrows this further for each type: which roles may ask for it, who may be asked for maintenance, and who marks media added or decides purchases and permissions (picked people instead of everyone with Approve).

| Role | Submit requests | Edit & withdraw own | Accept & finish maintenance | Mark media added | Decide purchases & permissions |
| --- | :-: | :-: | :-: | :-: | :-: |
| **Head of House** | ✅ | ✅ | ✅ *(if assigned to them)* | ✅ | ✅ *(a supervised child's: only if they supervise them)* |
| **Manager** | ✅ | ✅ | ✅ *(if assigned to them)* | ✅ | ✅ *(a supervised child's: only if they supervise them)* |
| **Adult** | ✅ | ✅ | ✅ *(if assigned to them)* | ❌ | ✅ *(only for children they supervise)* |
| **Teen** | ✅ | ✅ | ✅ *(if assigned to them)* | ❌ | ❌ |
| **Child** | ✅ | ✅ | ✅ *(if assigned to them)* | ❌ | ❌ |
| **Guest** | ✅ | ✅ | ✅ *(if assigned to them)* | ❌ | ❌ |

Permission requests can only be made by Teens and Children out of the box.

For more details on role permissions, see [Members & Roles](Members-and-Roles).

---

**Next:** [Location & Map](Location-and-Map) · Back to [Home](Home)
