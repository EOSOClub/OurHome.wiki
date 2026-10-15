# 📍 Location & Map

See who's home, get reminded about the shopping list when you walk into a store, and, when it matters, check where someone is right now. Everything here is **off until each person turns it on for themselves**. The one exception is a child or teen whose sharing an adult who looks after them has made [required](#requiring-their-location).

**On this page:**
- [At a glance](#-at-a-glance)
- [Sharing your location](#sharing-your-location)
- [Setting up your phone](#setting-up-your-phone)
- [Who's where and the Map](#whos-where-and-the-map)
- [Store reminders](#store-reminders)
- [Home reminders](#home-reminders)
- [Live location checks](#live-location-checks)
- [People you look after](#people-you-look-after)
- [What's stored and who sees it](#whats-stored-and-who-sees-it)
- [Questions](#questions)

---

### ⚡ At a glance

| Feature | How it works |
| --- | --- |
| **Your choice** | Nothing about where you are is shared until you turn it on in your Profile. You can turn it off any time. |
| **Who's where** | Home, at a store or other saved place, or away, and since when, with each phone's battery. |
| **Map** | The household's places on a map, with who is at each, and anyone away at the last spot their phone saw. |
| **Store reminders** | Walk into a store and your phone shows what's still on that store's shopping lists. |
| **Home reminders** | Get home and your phone tells you how many of your chores are due today. |
| **Live checks** | If you allow it, an adult can see where you are right now for a few minutes. Your phone shows it the whole time. |
| **People you look after** | An adult who looks after a child or teen can ring their phone loudly, even on silent, make their location sharing required, see their app usage, and is told if their phone goes quiet. |
| **No history** | Only your latest spot is kept, never a trail of where you've been. |

You need the [Android app](Android-App) for your location to be shared. Without it, you can still see the Map and who's where on the website.

> [!NOTE]
> The **map places** (home, stores and other spots) are set up by the Head of House or a Manager in **Settings → Map places**. See [Household Settings](Household-Settings#map-places). If you don't see **Map** in your menu at all, whoever runs your server has turned Location off for your household.

---

## Sharing your location

Open your **Profile** (your emoji or initials in the top-right corner, then your name) and find the **Location** card.

![The Location card on a teen's Profile: a live check running with a Stop button, the two switches, and the list of live checks on them](images/location-profile-card.png)

- **Share my location with the household**: your phone tells the household when you get to or leave one of the household's map places, and where you were at that moment.
- **Allow live checks** (shows once sharing is on): lets an adult in the household see where you are for a few minutes. See [Live location checks](#live-location-checks).

Turning sharing **off** deletes where you were straight away, and your phone stops watching. Turning live checks off ends a check that's running on you.

If an adult who looks after you has made your sharing **required**, the card says so and the sharing switch is greyed out. See [Requiring their location](#requiring-their-location).

---

## Setting up your phone

Sharing needs two permissions from Android, because the phone has to notice arriving and leaving even while the app is closed. The app walks you through them in **Profile → Location**:

1. Turn on **Share my location with the household**.
2. **Step 1 of 2:** tap **Allow location** and choose **Precise**. (Approximate location can't tell whether you're at home or next door.)
3. **Step 2 of 2:** tap **Allow all the time**. Android opens its settings page; choose **Allow all the time** there.
   - If Android doesn't show that page, tap **Open app settings instead**, then **Permissions → Location → Allow all the time**.
4. The card then says **All set. This phone is watching N map places.**

<!-- IMAGE PLACEHOLDER: android-location-setup.png -->
> 📷 **Image Placeholder: `android-location-setup.png`**  
> *The Location card in the Android app's Profile: the sharing switch on, "Step 2 of 2" with the Allow all the time button, and the Allow live checks switch.*

**How arriving and leaving work:**
- You count as **arrived** after about **2 minutes** inside a place, so driving past a store doesn't count.
- You count as **left** as soon as you're outside it.
- Your phone only reports arriving and leaving. In between, the only thing it sends is its **battery level**, about once an hour (never where you are).

> [!TIP]
> **Battery:** Android does the watching itself, the same way it does for reminders in other apps, so it uses very little battery.

---

## Who's where and the Map

Once someone shares and their phone has reported in, the **Who's where** card appears on everyone's Home screen: each person who shares, where they are, since when, and their phone's battery. **Map** at the top of the card opens the Map.

![The Who's where card on the Home screen: each person who shares, their phone's battery, where they are and since when](images/location-whos-where.png)

**Phone battery:** the level their phone last sent, like **64%**. It shows **charging** while the phone is plugged in, turns **red** at 20% or below (unless it's charging), and says how old it is when the phone hasn't sent one for over 2 hours (**41%, 3 h ago**), which usually means the phone is off, flat or out of signal. Phones send it about once an hour and whenever they arrive at or leave a place.

The **Map** page is in your account menu (top-right) on a computer, under **More** on a phone, and in the **⋮** menu of the Android app.

![The Map page: the household's places on a map with who is at each, someone away at the spot they were last seen, and lists of who's where and the places](images/location-map-page.png)

- Each **place** is a circle: **green** for home, **blue** for stores, **grey** for other places. Its label lists who's there.
- Someone **away** is an orange dot where their phone was when they left a place, labelled **Left 20m ago**. If a live check saw them more recently, it's where the check last saw them: **Seen 5m ago**.
- Tap a person or a place in the lists to zoom the map to them.
- The page updates itself about once a minute.

People who don't share, and people whose phone hasn't reported yet, aren't shown at all. Someone at a place is shown at the place, never at their exact spot inside it.

<!-- IMAGE PLACEHOLDER: android-map.png -->
> 📷 **Image Placeholder: `android-map.png`**  
> *The Map screen in the Android app: the map on top with place circles and name labels, and the Live check, Who's where and Places lists below.*

---

## Store reminders

When the Head of House or a Manager sets up a store, they can pick shopping lists for it. Then, when you arrive at that store and those lists still have something on them, your phone shows a reminder:

> **At Prairie Market**  
> Groceries: 6 to buy

Tap it to open **Shopping**.

<!-- IMAGE PLACEHOLDER: android-store-reminder.png -->
> 📷 **Image Placeholder: `android-store-reminder.png`**  
> *An Android notification "At Prairie Market: Groceries: 6 to buy" in the notification shade.*

- It only comes when you **arrive**, not again while you're still in the store.
- If your phone was offline and reports the arrival more than 15 minutes late, there's no reminder (you've probably left by then).
- Nothing on the lists, no reminder.
- On a locked phone it just says **Shopping reminder**; the store and the lists show once you unlock.
- Store reminders don't need instant alerts: they work on any OurHome server.

---

## Home reminders

When you get home and some of **your** tasks are due today or overdue, your phone tells you:

> **You're home: 3 chores due**  
> Mow the lawn, Tidy your room and Do the dishes

Tap it to open **Tasks**.

<!-- IMAGE PLACEHOLDER: android-home-reminder.png -->
> 📷 **Image Placeholder: `android-home-reminder.png`**  
> *An Android notification "You're home: 3 chores due" listing the chores, in the notification shade.*

- It counts the same tasks as **Needs you** on your Home screen: tasks assigned to you, not done yet, due by the end of today.
- It comes **at most once every 4 hours**, so popping out for a few minutes doesn't bring it again.
- Nothing due, no reminder. It also needs your household to use Tasks.
- As with store reminders, a late report (more than 15 minutes) brings no reminder, and a locked phone only shows **Chores reminder**.
- Don't want it? Turn off **Home reminders** in Android **Settings → Apps → Our Home → Notifications**. Store reminders and everything else keep working.
- Like store reminders, it works on any OurHome server, with or without instant alerts.

---

## Live location checks

Sometimes "away, left 2 hours ago" isn't enough: someone is late home and not answering. A **live check** lets an adult see where that person is right now, updated every so often, for a few minutes.

### Who can check whom

- **Adults, Managers and the Head of House** can start a check.
- They can only check someone who **shares their location and has turned on Allow live checks**.
- The exception: someone whose sharing is [required](#requiring-their-location) can be checked by the adults who look after them, even with Allow live checks off.
- Nobody can check themselves, and only one person can check someone at a time.
- The person being checked needs the Android app, with **Allow all the time** location. Your server also needs [instant phone alerts](Push-Notifications) set up, because that's how their phone is told to start.

### Starting a check

1. Open the **Map**. The **Live check** card lists the people you can check.
2. Tap **Check location** next to their name.
3. Choose how long (**For**) and how often (**Update**), then tap **Start**. The choices stay within the limits the Head of House set.

![The Check location window: how long to check for and how often to update](images/location-start-check.png)

While it runs, the Map zooms to their **live dot**, labelled with how long ago it updated. The card shows the check's end time and what's happening:

| Status | What it means |
| --- | --- |
| **waiting for their phone** | Just started; their phone hasn't answered yet. |
| **updated 20s ago** | It's working. |
| **their phone hasn't answered** | No answer after a minute: the phone may be off, out of signal, or missing the location permission. |

![The Map page during a live check: the person's live dot labelled with how long ago it updated, and the running check with a Stop button](images/location-live-check.png)

Tap **Stop** to end it early. When it ends, their last spot from the check becomes where they were **last seen** on the Map (if they're away from the household's places).

If their phone can't be reached at all, you're told straight away and nothing starts.

### When someone checks on you

- Your phone shows a notification for the **whole** check: *"Alex Morgan is checking where you are"*, until when, and how often your location is sent. Android requires it: the check can't run without it.
- Tap **Stop** on the notification to end it. Android asks you to unlock first. If your sharing is required, a check by an adult who looks after you has no **Stop**.
- On a locked phone the notification just says **Location check running**.
- Your **Profile → Location** card shows the running check (with **Stop**) and a list of every check on you in the last 30 days: who checked, how long it ran, whether you stopped it, and whether your phone answered.

<!-- IMAGE PLACEHOLDER: android-live-check-notification.png -->
> 📷 **Image Placeholder: `android-live-check-notification.png`**  
> *The Android notification "Alex Morgan is checking where you are: Until 3:15 PM. Your location is sent every 30 seconds." with a Stop button.*

---

## People you look after

Who looks after which child or teen is the Head of House's choice, on the Members page (see [Supervision](Members-and-Roles#supervision)). If you look after anyone, you get a **People you look after** page with each of them, their phone's status, a **Ring** button, and the **Location required** and **Share app usage** switches. On the website it's in your account menu (tap your picture) and, on a phone, under **More**. In the app, it's in the **⋮** menu at the top. It only shows up for people who look after someone, and children can't use it on anyone.

![The People you look after page: each child with their phone's status, a Ring button, and the Location required and Share app usage switches](images/location-look-after.png)

### Ringing their phone

Can't get through to them? Tap **Ring** next to their name to make their phone ring loudly for up to **30 seconds**, even when it's on silent.

Their phone plays its alarm sound at full volume and vibrates, even on silent, until they tap **Stop** on the notification or 30 seconds pass. **Stop** works straight from the lock screen. Once their phone is unlocked, the notification says who rang. Afterwards the phone's alarm volume goes back to what it was.

- It needs the [Android app](Android-App) signed in on their phone and instant phone alerts set up on your server. Without them the page says so, or you're told their phone couldn't be reached.
- Each ring shows in the household's **Activity**, like "Alex rang Mia's phone".
- It doesn't need location sharing: it works whether or not they share where they are.

<!-- IMAGE PLACEHOLDER: android-ring-notification.png -->
> 📷 **Image Placeholder: `android-ring-notification.png`**  
> *The ring notification on a child's Android phone: "Alex Morgan is ringing your phone" with a Stop button.*

### Requiring their location

Normally sharing is each person's own choice. For a child or teen you look after, you can tick **Location required**:

- Their location sharing turns **on**, and they **can't turn it off**. Their Profile says it's required, and why.
- The adults who look after them can start a [live check](#live-location-checks) on them **without** them allowing live checks, and they can't stop those checks.
- Nothing is hidden: their phone still shows a notification for the whole of every check, and every check is in their list on their Profile. Each change to the switch shows in **Activity**.
- Their phone still needs the app with location allowed **all the time** (see [Setting up your phone](#setting-up-your-phone)). Requiring it can't grant that permission, so check that they appear on the Map.

Untick it to stop requiring it: their sharing stays on, and they can turn it off themselves again. It also stops by itself if nobody looks after them any more (the Head of House changes the list, or they become an Adult).

### Their phone

Every phone with the OurHome app checks in about once an hour. Under each name the page shows when their phone last checked in, like **Phone checked in 20m ago**, or **Their phone hasn't checked in yet** if it never has (no app, or an older one).

You get an alert in your bell, and on your phone, if:

- **their phone hasn't checked in for over 8 hours.** It may be off, flat or out of signal, or OurHome may have been signed out or uninstalled there. An app can't announce its own removal, so silence is how that shows.
- **their location is required, but their phone no longer lets OurHome use location all the time.**

Only the adults who look after them get these alerts. Tapping one opens People you look after. Each one goes away by itself once the problem is fixed, and the page shows the problem in red until then.

A check-in sends only a random id for that install, the app version, the phone's model, and whether location, notifications and Usage access are allowed. Never where the phone is.

### Their app usage

Tick **Share app usage** to see how long they spend in each app. Under their name the page then shows the latest day their phone sent, like **Today: 2 h 14 min · YouTube 1 h 2 min, Block Builder 38 min, Messages 21 min**. If their phone hasn't sent anything today yet, it says **Yesterday** instead.

- Only the adults who look after them see it. Their Profile tells them it's shared, and only you (or another adult who looks after them) can turn it off.
- Their phone sends today and yesterday about once an hour. Only the last **14 days** are kept. Unticking it deletes what was kept.
- Nothing is blocked or limited. It only shows the time.
- Their phone needs the latest app and **Usage access**, a special Android permission. Their Profile in the app has an **Allow usage access** button that opens the right Android page. On Android 15, an app installed outside Google Play may first need **Settings → Apps → Our Home → ⋮ → Allow restricted settings**.
- If Usage access is turned off on their phone while their usage is shared, you get an alert, like the ones above.
- It stops by itself if nobody looks after them any more.

---

## What's stored and who sees it

- **Only your latest spot** is kept: where you last arrived or left, or a live check's last fix. Each new one replaces the old one. There is no history of where you've been.
- **Only your latest battery level** is kept too, and only while you share your location.
- During a live check, only its latest fix is kept, and it's cleared when the check ends.
- **Turning sharing off deletes** where you were.
- Everyone in your household who can open the Map can see who's where. Live check fixes are only for the person who started the check (and you).
- The live check **log** (who checked you, when) is only for you, and is kept for 30 days.
- Locations aren't part of the household export.
- **Map tiles** come from **OpenStreetMap**: your browser or phone loads the map pictures from openstreetmap.org, which sees which area you're looking at. The **address search** in Settings asks OpenStreetMap too, from your server. See the [FAQ](FAQ#who-runs-it-is-my-information-sent-to-a-company).

---

## Questions

### Why does it say I'm away when I'm home?
Your phone reports arriving after about 2 minutes inside the circle. Check that **Profile → Location** in the app says **All set**, that location is on, and that the home place's circle covers your home (the Head of House can make it bigger in Settings).

### My phone stopped reporting
Android forgets the watched places when location is switched off, and the app picks them up again within an hour. Open the app to make it check straight away.

### Can someone track me without me knowing?
No. Sharing is your choice, each check shows a notification for the whole time, and every check is listed on your Profile.

---

**Next:** [Notifications](Notifications-and-Reminders) · Back to [Home](Home)
