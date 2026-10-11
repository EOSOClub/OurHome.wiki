# 📅 Calendar

The **Calendar** is the household’s shared schedule. Keep everyone on the same page with appointments, family events, school activities, and birthdays. It also links automatically with [Bills & Payments](Bills-and-Payments), so upcoming statement due dates appear right on your family calendar.

---

### ⚡ At a glance

| Feature | How it works |
| --- | --- |
| **Three viewing modes** | Switch seamlessly between **Month**, **Week**, and **Agenda** views. |
| **Member attendee tagging** | Tag household members on events so everyone knows who is involved. |
| **Flexible recurrence** | Set events to repeat daily, on specific days of the week, monthly, or by interval. |
| **Automatic bill due dates** | Ingested bills and statement deadlines appear on the calendar automatically. |
| **Household timezone lock** | Dates and times stay consistent across everyone’s devices without DST drift. |
| **Shareable URLs** | Bookmark or share specific months and weeks using URL query parameters. |

---

## The Calendar screen

<!-- IMAGE PLACEHOLDER: calendar-month-view.png -->
> 📷 **Image Placeholder: `calendar-month-view.png`**  
> *The Calendar month view showing date cells, today highlight, event chips with start times, recurring event indicators, and the "+X more" popover button.*

### View selector & navigation
At the top of the calendar, you can navigate across time and toggle views:
- **Month / Week / Agenda**: Switch how your schedule is displayed.
- **Today**: Jump straight back to the current day.
- **← / → arrows**: Step backward or forward by one month or one week.
- **Create on any day**: Click directly on any date cell in the grid to open a new event pre-filled for that day.

---

## Calendar views

<!-- IMAGE PLACEHOLDER: calendar-week-agenda-views.png -->
> 📷 **Image Placeholder: `calendar-week-agenda-views.png`**  
> *Side-by-side comparison of the responsive 7-column Week view and the chronological grouped Agenda view.*

### 1. Month view
The classic high-level view. Each day displays up to three event chips. If a day has more, a **+X more** button opens a clean modal listing all events for that date.

### 2. Week view
A 7-column breakdown (Sunday to Saturday) focused on the current week. It gives more room to read event titles, locations, and exact start times.

### 3. Agenda view
A chronological, day-by-day feed of upcoming events for the month. Ideal for mobile screens, it lists event times, location pins, and recurring repeat icons in an easy-to-read list.

---

## Adding and editing events

*If you have permission to add events:* Tap **+ New event** in the header, or click any day in Month or Week view.

<!-- IMAGE PLACEHOLDER: calendar-event-modal.png -->
> 📷 **Image Placeholder: `calendar-event-modal.png`**  
> *The Event creation dialog displaying fields for title, all-day toggle, start/end dates and times, location, attendees checklist, and recurrence selector.*

| Field | Purpose | Example |
| --- | --- | --- |
| **Title** | What the event is called *(required)* | *Dentist Appointment*, *Soccer Practice* |
| **All-day event** | Check for birthdays, holidays, or day-long plans | Removes the time picker |
| **Start & End** | Date and time the event begins and ends | `2026-11-14 14:00` to `15:30` |
| **Location** | Where the event takes place | *Dr. Smith Clinic*, *Community Park* |
| **Description** | Notes, what to bring, or meeting links | *Bring insurance card and form* |
| **Attendees** | Checkboxes to tag household members | *Sam*, *Taylor* |
| **Repeats** | Set recurrence rules for recurring events | *Weekly on Tuesdays & Thursdays* |

---

## Repeating events (Recurrence)

Events can repeat on customizable schedules:

- **Daily**: Repeats every day or every *N* days.
- **Weekly**: Select the specific days of the week using pills (**Su**, **Mo**, **Tu**, **We**, **Th**, **Fr**, **Sa**).
- **Monthly**: Repeats on the same day of each month.
- **Until (End date)**: Set an optional date when the event should stop repeating (e.g., end of the sports season).

Repeating events display a subtle **↻** repeat icon on their event chips across all views.

---

## Synced bill due dates

Your calendar and household finances work together automatically.

- **Automatic entries**: When a bill is added or ingested from email/Paperless with a due date, a linked entry is created on the calendar.
- **Moving due dates**: When a recurring bill is paid and advances to its next billing cycle, its calendar entry automatically updates to the new due date.
- **Direct links**: Clicking a bill due date event lets you jump directly to the [Bills & Payments](Bills-and-Payments) page to inspect or pay it.

---

## Household timezone

All calendar times and dates are anchored to the **Household Timezone** configured in **Settings → Household**.

- Prevents events from jumping days or shifting hours when family members travel across time zones.
- Ensures automated reminders fire at the exact local time intended.
- Standardizes daylight saving time adjustments across all browsers and phones.

---

## Who can do what

These are the default permissions. The Head of House can customize them in **Members → Permissions**.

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
