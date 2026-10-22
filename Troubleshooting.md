# 🛠️ Troubleshooting

Something not behaving? Start here. These are the common fixes that solve most problems.

> [!TIP]
> **The quick fix:** refresh the page. If that doesn't help, sign out and sign back in. This sorts out a surprising number of problems.

---

## Signing in

### "Invalid username or password"

- Check you're using your **username**, not your email address or display name.
- Passwords are case-sensitive. Check Caps Lock.
- Still stuck? Use **Forgot password?** on the sign-in page, or ask your **Head of House** to reset your password.

### Too many tries

After a few wrong passwords in quick succession, OurHome stops accepting sign-ins from your device for a short while (about 3 tries per 10 seconds). Wait a minute, then try again carefully.

### "HTTPS only"

Your household's server only allows signing in over a secure connection. If the page shows **Open the secure address**, tap it. Otherwise ask whoever runs the server for the secure (`https://`) address. They can change this setting under **Server → Security**.

### "Forgot password?" didn't send me an email

Password reset emails only work if:

- your account has a real **email address** saved in your Profile, **and**
- whoever runs your OurHome server has **set up email** for it.

The reset link in the email only works for **1 hour**. Using it signs you out everywhere else, so you'll need to sign in again on your other devices.

If either is missing, ask your Head of House to reset your password for you. Once you're back in, add your email in your Profile so you can reset it yourself next time.

Also check your spam or junk folder.

### "No household yet"

Your account isn't part of a household yet. Ask your Head of House to add you from the **Members** page.

### "Household turned off"

The person who runs the OurHome server has switched your household off. Switching it off deletes nothing. Ask them (or your Head of House) to turn it back on.

---

## Getting to OurHome

### The page won't load at all

- **Check the address.** Make sure you're using the exact address you were given.
- **Are you away from home?** Some households can only reach OurHome when connected to the home Wi-Fi. Try again at home, or ask whoever set it up whether it can be reached from outside.
- **Is it down?** If nobody in the house can open it, the computer or server running OurHome may be switched off or restarting. Let whoever set it up know.

---

## Pages and buttons

### A page is missing from my menu

This is usually on purpose. Either:

- the person who runs your OurHome server has turned that **feature off** for your household (Points can be turned off on its own, and also disappears when Tasks is off), or
- it's an admin page: **Household members** only shows for the Head of House and Managers, and **Server** only for the person who runs the server.

Your role never hides Tasks, Calendar, Shopping, Inventory, Bills or Requests; it only limits what you can change on them.

On a phone, also check under **More** in the bottom bar. On a computer, **Points**, **Map** and **Activity** are in your account menu (tap your emoji or initials).

### I can see something but can't add, change or delete it

What you can do on each page depends on your **role**. For example, you may be able to edit things *you* added but not things someone else added. Out of the box, only the Head of House can create or edit **tasks**. If you need to do more, ask your Head of House. They can change what you're allowed to do. See [Members & Roles](Members-and-Roles).

### I ticked off a task by mistake

You can **undo** a completed task yourself for **10 minutes** afterwards. After that, ask your Head of House, who can undo it later, as long as nothing else has happened to the task since. If something has, they can void the points on the **Points** page instead. See [Ticking off a task](Tasks-and-Chores#ticking-off-a-task).

### Something I or someone else changed isn't showing

Refresh the page. If it still doesn't appear, check you're looking at the right list or the right day.

### Dates or times look wrong

OurHome shows all dates and times in your **household's time zone**, not your device's. If they're off for everyone, your Head of House can fix it in **Settings → Time zone and week** (for example `Europe/London` or `America/Chicago`). Days, weeks and repeating tasks all start at midnight in that time zone.

### Settings only shows a short message

The Settings page is only for the **Head of House** and **Managers**. Everyone else sees a note saying so. Your own name, password and so on are in your **Profile** instead.

---

## Notifications

### I'm not getting notifications

- Notifications appear under the **bell** 🔔 at the top of the page. Check there first.
- You're told about things that involve **you**: tasks assigned to you, bills you're responsible for, and so on. You're also told about things you look after: if your role lets you edit everyone's bills or stock (by default the Head of House, Managers and Adults), you hear about every bill coming due and everything running low.
- Getting **too many**? Ask your Head of House: what you're allowed to edit on each page decides which reminders reach you.
- For alerts **on your phone**, you need the [Android app](Android-App). Without extra setup it checks for new notifications about once an hour; for **instant** alerts, whoever runs your server needs to turn on push alerts. See [Phone Notifications](Phone-Notifications).
- A feature your household doesn't use (for example Bills) sends no notifications, and its old ones disappear from the bell.

---

## Location

### I'm not on the Map, or it says I'm away when I'm home

- Sharing needs the **Android app**: open **⋮ → Profile → Phone and sharing → Location** in the app. It should say **All set**. If it asks for a step, follow it; location must be **Precise** and **Allow all the time**.
- Arriving counts after about **2 minutes** inside the place's circle. If your home's circle is too small or in the wrong spot, the Head of House or a Manager can fix it in **Settings → Map places**.
- If location was switched off on the phone, open the app once so it starts watching again.

### A live check says "their phone hasn't answered"

Their phone needs the Android app, signed in, with **Allow all the time** location and live checks allowed on their Profile. It also has to be on and online. Some phones (Samsung, Xiaomi, OnePlus and others) hold back apps to save battery: on their phone, set the app's **Battery** setting to **Unrestricted**.

### "Live checks need instant phone alerts"

Live checks only work when whoever runs your server has set up [instant phone alerts](Push-Notifications). Everything else on the Map works without them.

---

## Still stuck?

Use **Report a bug** in your account menu. It goes to your Head of House, who can look into it and, if it's a problem with OurHome itself, report it on [GitHub Issues](https://github.com/EOSOClub/OurHome/issues). [More on reporting bugs](Getting-Started#something-not-working).

---

**See also:** [FAQ](FAQ) · [Getting Started](Getting-Started) · Back to [Home](Home)
