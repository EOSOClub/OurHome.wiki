# ❓ Frequently Asked Questions

Quick answers to common questions. Something not working? See [Troubleshooting](Troubleshooting) instead.

---

## About OurHome

### What is OurHome?

A shared place for running your home. Your household uses it to keep track of chores, the shopping list, what's in the cupboards, bills, a shared calendar and requests, all in one place everyone can see.

### Who runs it? Is my information sent to a company?

No. OurHome is **self-hosted**: someone in or close to your household runs it on their own computer or server. Your household's information is stored there, not by an outside company.

A few **optional** extras do involve outside services, depending on how your household set things up:

| Extra | Outside service | What it sees |
| --- | --- | --- |
| **Instant phone alerts** (Android app) | Google (Firebase) | Only a "something changed, check for updates" signal (or, for a live location check, "start" or "stop" with a code number). No task names, bills, places or other details. Your phone then fetches those directly from your own server. |
| **Maps** ([Location & Map](Location-and-Map)) | OpenStreetMap | The map pictures for the area you're looking at, loaded by your browser or phone. Not who is where. |
| **Address search** for map places (Settings) | OpenStreetMap | The address you type, sent from your server |
| **Reaching OurHome from outside the house** | Often Cloudflare, or another tunnel or proxy service | Your OurHome traffic passes through their network on its way to you |
| **Emails** (password resets, reminders, copies of bug reports, the sign-in page contact form) | The email service your server is set up to send through | The emails it sends |
| **Contact form spam check** | Cloudflare (Turnstile) | That someone is filling in the form |
| **Fetch details** on a shopping link | The shop's website (for example Amazon) | A normal visit to that product page from your server |

If you're not sure which of these your household uses, ask whoever set it up.

### Who can see my information?

- **Inside OurHome**, it depends on your role. See [Who can see my things?](#who-can-see-my-things)
- **Whoever runs the server** can, technically, look at the database directly, because it's on their computer. That includes everything stored in OurHome. Your password is stored scrambled, so it can't simply be read. Only use OurHome with a server run by someone you trust.

### Should my OurHome password be the same as my other passwords?

**No. Use a password you don't use anywhere else.** OurHome is run by a person, not a big company with a security team. If your OurHome password ever leaked, a unique password means nothing else of yours is at risk. A password manager makes this easy.

### Do I need to install anything?

No. OurHome works in any web browser on a phone, tablet or computer. Just open the address you were given.

If you have an **Android** phone, you can also install the [Android app](Android-App). It adds tapping NFC tags to update stock, and instant alerts on your phone.

### Is there an iPhone app?

Not at the moment. iPhone users can use OurHome in their web browser (for example Safari). Everything except NFC tag scanning and instant phone alerts works there.

### Can I use it when I'm away from home?

It depends on how your household set it up. Some households can only reach OurHome on the home Wi-Fi, and others can reach it from anywhere. Ask whoever set it up.

---

## Your account

### How do I get an account?

Your **Head of House** creates it and gives you a username and temporary password. See [Getting Started](Getting-Started).

### How do I change my password, name or emoji?

Tap your emoji or initials in the top-right corner, then open your **Profile**.

### Why should I add my email address?

So you can reset your password yourself if you forget it.

If whoever runs your server has set up email, you'll also get an email the **first time** a reminder for you appears: a task of yours goes overdue, something you look after runs low, or a bill is due soon. Repeats of the same reminder don't send more emails. If the problem is fixed and later comes back (the milk runs low again next week), that's a new reminder and a new email.

If you don't add one, your account still works. You'll still see every reminder under the bell, and you'll need your Head of House to reset your password if you forget it.

---

## Roles and permissions

### Why can't I do something someone else can?

Everyone has a **role** (Head of House, Manager, Adult, Teen, Child or Guest), and each role can do different things. The Head of House can also give or take away permissions for one person. See [Members & Roles](Members-and-Roles).

### Who can see my things?

Everyone in your household can see everything on the shared pages: tasks, the shopping list, inventory, the calendar, bills and requests. That's the point: it's one shared view of the house. There are no private items.

This includes **Guests**. A Guest can't change anything, apart from ticking off tasks given to them, but they can see every page your household uses, Bills included. Bear that in mind before giving an account to someone from outside the house.

*Changing* things depends on each person's role.

### What's the difference between the Head of House and the server admin?

- The **Head of House** runs your household inside OurHome: members, roles and settings.
- The **server admin** runs the computer OurHome lives on. One server can host more than one household. From the **Server** page, the server admin can add households, turn features on or off for a household, switch a whole household off, and reset a Head of House's password if they're locked out. Being server admin doesn't give them access to your household's pages *in OurHome*. But because the server is theirs, they can technically see the stored data directly. See [Who can see my information?](#who-can-see-my-information)

Often both are the same person.

---

## Using OurHome

### What are points?

Tasks are worth **points**, based on how long they're expected to take (the Head of House sets how many minutes of work make one point). Do the task and you earn its points. Your weekly total and how you rank in the house show on your Home screen, with more detail on the **Points** page. It's a friendly way to see who's pitching in.

### Can the household see where I am?

Only if you turn it on. Location sharing is off for everyone until each person turns it on for themselves in their Profile, and it needs the Android app. When it's on, the household sees whether you're home, at one of the household's saved places, or away (and where your phone last saw you), never a history. Live checks, where an adult sees where you are right now for a few minutes, need a second switch, show a notification on your phone the whole time, and are listed on your Profile. See [Location & Map](Location-and-Map).

### Why don't I see Bills, Inventory or another page?

The person who runs your OurHome server may have turned that feature off for your household. Roles don't hide these pages. See [Troubleshooting](Troubleshooting#a-page-is-missing-from-my-menu).

### Something's wrong. Who do I tell?

Use **Report a bug** in your account menu. It goes to your Head of House. [More on reporting bugs](Getting-Started#something-not-working).

---

**See also:** [Troubleshooting](Troubleshooting) · [Getting Started](Getting-Started) · Back to [Home](Home)
