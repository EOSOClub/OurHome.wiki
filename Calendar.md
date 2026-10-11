# 📅 Calendar

The **Calendar** is the household's shared schedule. Keep everyone on the same page with appointments, family events, school activities, and birthdays. Bills imported from Paperless put their due dates on it automatically, and you can add any other bill's due date with one tap from [Bills & Payments](Bills-and-Payments).

This week's events also show under **Coming up** on your [Home screen](Getting-Started#3-your-home-screen). OurHome doesn't send reminders for calendar events.

---

### ⚡ At a glance

| Feature | How it works |
| --- | --- |
| **Three viewing modes** | Switch seamlessly between **Month**, **Week**, and **Agenda** views. |
| **Attendees** | Tag household members on events so everyone knows who is involved. |
| **Repeating events** | Repeat daily, weekly (on chosen days), or monthly (on chosen dates), every 1 or more days/weeks/months. |
| **Bill due dates** | Bills imported from Paperless appear on the calendar automatically. |
| **Household time zone** | Everyone sees the same dates and times, whatever time zone their device is set to. |
| **Bookmarkable views** | The month, week and view you're on are kept in the page address, so you can bookmark or share them. |

---

## The Calendar screen

<!-- IMAGE PLACEHOLDER: calendar-month-view.png -->
> 📷 **Image Placeholder: `calendar-month-view.png`**  
> *The Calendar month view showing date cells, today highlight, event chips with start times, recurring event indicators, and the "+X more" popover button.*

### View selector & navigation
At the top of the calendar, you can navigate across time and toggle views:
- **Month / Week / Agenda**: Switch how your schedule is displayed.
- **Today**: Jump straight back to the current month (or week).
- **← / → arrows**: Step backward or forward by one month, or by one week in Week view.
- **Create on any day**: If you're allowed to add events, click an empty part of a day in Month view (or a day's heading in Week view) to start a new event on that day.
- **Open an event**: Click an event to see its details. If you're allowed to change it, you can edit it there; otherwise it's read-only.

Today's date is highlighted.

---

## Calendar views

<!-- IMAGE PLACEHOLDER: calendar-week-agenda-views.png -->
> 📷 **Image Placeholder: `calendar-week-agenda-views.png`**  
> *Side-by-side comparison of the responsive 7-column Week view and the chronological grouped Agenda view.*

### 1. Month view
The classic view of the whole month, starting each week on Sunday. Each day shows up to three events, with their start time (all-day events have no time). If a day has more, a **+X more** button opens a list of all that day's events.

### 2. Week view
Seven columns, Sunday to Saturday, showing every event of one week with its start time. On a phone, the days are stacked one under another instead.

### 3. Agenda view
A day-by-day list of every event in the month you're viewing, in time order. Handy on phones: each event shows its time (or *All day*), a repeat icon if it repeats, and its location. Today is marked *Today*.

---

## Adding and editing events

*If you have permission to add events:* Tap **New event** in the header (it starts on today), or click a day in Month or Week view. Fill in the form and tap **Save**. Only the **Title** and start date are required.

<!-- IMAGE PLACEHOLDER: calendar-event-modal.png -->
> 📷 **Image Placeholder: `calendar-event-modal.png`**  
> *The Event creation dialog displaying fields for title, all-day toggle, start/end dates and times, location, attendees checklist, and recurrence selector.*

| Field | Purpose | Example |
| --- | --- | --- |
| **Title** | What the event is called *(required)* | *Dentist appointment*, *Soccer practice* |
| **All day** | Tick for birthdays, holidays, or day-long plans | Hides the time boxes |
| **Starts** / **Start time** | When it begins. The time starts at 09:00 | `2026-11-14`, `14:00` |
| **Ends (optional)** / **End time** | When it ends. The end time box appears once you pick an end date. The end can't be before the start | `2026-11-14`, `15:30` |
| **Location** | Where the event takes place | *Dr. Smith Clinic*, *Community Park* |
| **Repeats** | How it repeats (see below) | *Weekly on Tu and Th* |
| **Attendees** | Tap household members' names to tag them | *Sam*, *Taylor* |
| **Notes** | What to bring, meeting links, anything else | *Bring insurance card and form* |

To delete an event, open it and tap **Delete**, then confirm.

---

## Repeating events (Recurrence)

Pick **Daily**, **Weekly** or **Monthly** under **Repeats**, then:

- **Every**: how many days, weeks or months between repeats (for example every **2** weeks).
- **Weekly**: optionally tap the days (**Su**, **Mo**, **Tu**, **We**, **Th**, **Fr**, **Sa**).
- **Monthly**: optionally tap the dates (1 to 31). Leave them empty to repeat on the same date as the start.
- **Ends on (optional)**: the date it should stop repeating (e.g., end of the sports season).

Repeating events show a small **↻** repeat icon in every view.

> [!WARNING]
> **Changes to a repeating event apply to the whole series**, past and future. You can't change or delete just one date. Deleting a repeating event removes every occurrence. To change only future dates, set **Ends on** on the old event and create a new one.

---

## Synced bill due dates

- **Imported bills**: When a bill is imported from [Paperless](Paperless-Import) with a due date, an all-day event with the bill's name is added on that date. If that bill repeats and someone pays it, the event moves to the next due date.
- **Bills you add yourself** don't appear automatically. Open the bill and tap **Add to calendar** to add an all-day event on its due date. This is a normal event: it doesn't move if the bill's due date changes later.
- Bill events are plain calendar events. To pay a bill, go to the **Bills** page.

---

## Household timezone

Events are shown on the right day and time for your **household's time zone**, which the Head of House sets in **Settings → Task points → Time zone**.

- Everyone sees the same day for an event, even if someone's phone or computer is set to a different time zone (for example while travelling).

---

## Who can do what

These are the default permissions. The Head of House can customize them in **Household members → Permissions**. Imported bill events have no creator, so changing them needs **Edit others'** / **Delete others'**.

| Role | View calendar | Add events | Edit & remove events |
| --- | :-: | :-: | :-: |
| **Head of House** | ✅ | ✅ | ✅ Anyone's |
| **Manager** | ✅ | ✅ | ✅ Anyone's |
| **Member** | ✅ | ✅ | ✅ Anyone's |
| **Teen** | ✅ | ✅ | Only their own |
| **Child** | ✅ | ❌ | ❌ |
| **Guest** | ✅ | ❌ | ❌ |

For more details on role permissions and individual overrides, see [Members & Roles](Members-and-Roles).

---

**Next:** [Requests](Requests) · Back to [Home](Home)
