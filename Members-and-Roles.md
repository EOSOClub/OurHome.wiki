# 👥 Members & Roles

The **Household members** page is the control room for your household. The Head of House and Managers use it to add people, change roles and reset passwords. The Head of House also uses it to rename the household and set what each role (or person) can do on every page.

---

### ⚡ At a glance

| Feature | How it works |
| --- | --- |
| **Six household roles** | Clear roles tailored for families: Head, Manager, Adult, Teen, Child, and Guest. |
| **One Head of House** | Exactly one primary admin at all times. Leadership can be transferred cleanly. |
| **Easy onboarding** | Create accounts with a temporary password; people must choose their own the first time they sign in. |
| **Supervision** | Choose which adults look after each child and teen, right when you add them. They can ring that child's phone, require their location, see their app usage, block apps, give them daily limits, set schedules and let them buy time with points, filter the websites their phone opens, choose their phone's protections, and are told if their phone goes quiet. |
| **Set up a child** | One page, on the website or in the app, that walks the Head of House through adding a child or teen, choosing who looks after them, setting up the app on their phone, and watching their phone get set up. |
| **Detailed permissions** | Choose what each role, or one particular person, can add, edit and delete on every page. |

---

## The Members screen

![The Members page: the household name, the Add a member card with its Set up a child and New member buttons, and everyone's role, with who supervises each child and teen](images/members-overview.png)

Open your account menu (your emoji or initials, top right) and choose **Household members**.

> [!NOTE]
> Only the **Head of House** and **Managers** see this page. Everyone else can see who's in the household on their [Profile page](Profile-and-Account).

The page title is your household's name. The Head of House can tap the **pencil** next to it to rename the household (1 to 80 characters).

Below that is the **Add a member** card, with its **New member** button and, for the Head of House, a [Set up a child](#setting-up-a-childs-or-teens-phone) button next to it. Then comes everyone in the household. Each person shows their username, a role badge, a crown if they're the Head of House, and a **Temp password** badge if they still need to choose their own password. The Head of House also sees who supervises each child and teen, like **Supervised by Alex Morgan, Sam Morgan** (see [Supervision](#supervision)), and the [Permissions](#granular-permissions-grid) card below the list.

---

## The six household roles

OurHome provides six distinct roles designed around real household dynamics:

```mermaid
flowchart TD
    Head["👑 Head of House<br/>(Full ownership & settings)"]
    Manager["🛡️ Manager<br/>(Admin & member management)"]
    Adult["👤 Adult<br/>(Everyday adult access)"]
    Teen["🎒 Teen<br/>(Own items & calendar)"]
    Child["🧸 Child<br/>(Chores & shopping list add)"]
    Guest["🤝 Guest<br/>(Assigned chores only)"]

    Head --> Manager
    Manager --> Adult
    Adult --> Teen
    Teen --> Child
    Child --> Guest
```

| Role | Intended for | Default abilities |
| --- | --- | --- |
| 👑 **Head of House** | The primary household owner *(exactly one)* | Everything, always: every page, Settings, permissions, renaming the household, and getting bug reports. Can't be limited. |
| 🛡️ **Manager** | Co-parents or household co-leads | Adds and manages members below Manager, looks after **Settings**, has full access to Calendar, Shopping, Inventory and Bills, and marks movie/TV requests added. |
| 👤 **Adult** | Standard adult household members | Full access to Calendar, Shopping, Inventory and Bills. Can't manage members or Settings. |
| 🎒 **Teen** | Older kids & teenagers | Adds to Calendar, Shopping and Inventory, and edits or deletes only their **own** entries there. Can update stock counts. |
| 🧸 **Child** | Younger children | Adds things to the shopping list and ticks off the list. |
| 🤝 **Guest** | Visitors, sitters, cleaners | Nothing beyond the basics below; ticks off only tasks assigned to them. |

**Everyone**, whatever their role, can: see every page your household uses, tick off tasks (Guests only their own), make [requests](Requests), report bugs, and manage their own profile.

**Tasks are the exception:** out of the box, only the Head of House can create, edit or delete tasks. Give other roles task permissions in the grid below if you want them to.

**Location is each person's own choice.** No role can turn on someone else's location sharing. **Adults and above** (Adult, Manager, Head of House) can start a [live location check](Location-and-Map#live-location-checks), but only on someone who has allowed it themselves; Teens, Children and Guests can't start one. The one exception comes from [Supervision](#supervision), not from a role: an adult who looks after a child or teen can make their sharing required. **Map places** are set up by the Head of House and Managers, like the rest of Settings.

> [!IMPORTANT]
> Roles only control what people can **change**. Everyone, Guests included, can **see** every page, including Bills. If that's a problem, ask whoever runs your server to turn the feature off.

---

## Adding members & Temporary passwords

![The Add a member form: name, username, email, role and a temporary password; for a child or teen, who supervises them](images/members-add-card.png)

### Adding a new member
1. On the **Add a member** card, tap **New member**.
2. Enter their **Name** (e.g. *Jordan*).
3. Enter a **Username**: 3 to 30 letters, numbers or `.` `_` `-`, with no spaces. This is what they sign in with.
4. Optionally enter their **Email**. It's only used for password resets (and reminder emails, if your server sends them); they can add it later themselves.
5. Pick their **Role**. A Manager can only pick roles below Manager.
6. **For a Teen or Child:** **Who supervises them** appears. Tick each adult who looks after them (see [Supervision](#supervision)). Only the Head of House gets this choice; when a Manager adds a child or teen, the Head of House chooses later, in that person's row.
7. Type a **Temporary password** (at least 8 characters), or tap **Generate** for a random one. Tap **Copy** to copy it.
8. Tap **Add member**.

If something you typed isn't allowed, that field turns red and the reason shows under it, for example *Use only letters, numbers and . _ - (no spaces).* for a username with a space. Fix it and the red goes away. Everything you typed stays in the form.

### Giving them their details
1. Tell them the OurHome address, their **username** and the **temporary password**. Copy the password before you leave the form; it isn't shown again.
2. **Forced password change:** The first time they sign in, OurHome makes them choose their own password before they can do anything else. Until then, they show a **Temp password** badge.

### Setting up a child's or teen's phone

The easiest way is **Set up a child**. On the **Add a member** card, tap the **Set up a child** button next to **New member** (only the Head of House sees it, because only the Head of House chooses who supervises a child). It's in the Android app too, under **Add a member** on the **Household** screen (see [Set up a child in the app](#set-up-a-child-in-the-app)). It takes you through five steps, and nothing is added until the end of step 3, so you can go **Back** and change anything before then.

1. **Account**: their **Name**, **Username**, optional **Email**, **Child** or **Teen**, and a **Temporary password** (tap **Generate** for one). Fields turn red with the reason if something isn't allowed, as in Add a member.
2. **Supervisors**: tick the adults who look after them. You're ticked to start with. At least one is needed: their phone only gets set up for the adults who look after them.
3. **Their phone**: what their phone must do. Notifications are always needed. Then tick **Location required** and **Share app usage** if you want them, and choose the three [phone protections](Location-and-Map#choosing-their-phone-protections) (all ticked to start with). Tap **Add** and their name to add them.

   ![Set up a child, step 3: what Noah's phone must do, with Location required, Share app usage and the three Require boxes ticked, and the Add Noah button](images/members-add-child-choices.png)

   These are the choice of the adults who look after them, so this step only has tick boxes if you ticked yourself in step 2. If you didn't, it tells you what their phone will need until the adults you ticked change it on **People you look after**: notifications, unrestricted battery, Prevent uninstall and Keep Our Home running, with their location left as their own choice and their app usage not shared.
4. **Install**: a **QR code** for their phone (see [The setup link](#the-setup-link) below). Scan it with their phone's camera, or send them the link under it. The page it opens downloads the app without signing in; after installing, **Open Our Home** on that page opens the app with their username filled in. They sign in with the temporary password (it's here to **Copy**) and choose their own straight away. **Set up this phone** then opens by itself on their phone. Do it together: for **Prevent uninstall**, you choose the parent PIN.

   ![Set up a child, step 4: a QR code and setup link for their phone, then the steps to download the app, open it with their username filled in, and sign in](images/members-add-child-install.png)

   If your server hasn't built the Android app, there's no QR code: step 4 says to sign in on the OurHome website on their phone instead, and to ask whoever runs your server for the app.

5. **Progress** (only if you look after them): a list that ticks itself off as their phone does each step: their own password, the app signed in, then every step of [Set up this phone](Location-and-Map#set-up-this-phone). Their phone checks in a few seconds after each step. When everything is ticked, it says their phone is set up.

   ![Set up a child, step 5: Riley's phone with every step ticked, from their own password to Keep Our Home running, and "Riley Morgan's phone is set up"](images/members-add-child-progress.png)

You can leave the page at any point after step 3: the same list is on their page in [People you look after](Location-and-Map#people-you-look-after) (their card shows how many steps are done). Reloading the page brings you back to step 4 for them, with a new QR code, but the temporary password isn't shown again; if it's lost, set a new one on their row (see below). **Set up another child** starts again from step 1.

#### The setup link

The QR code in step 4 is a link to a page made for their phone. It needs no account, so a phone that has nothing on it yet can use it.

![The page a setup link opens on a child's phone: Our Home for Riley Morgan, with Download for Android and Open Our Home buttons and what to do in between](images/members-setup-link-page.png)

1. **Download for Android** downloads the app your server built.
2. They open the downloaded file to install it. Android asks once to allow installs from the browser.
3. Back on the page, **Open Our Home** opens the app with their username already typed in.
4. They type the temporary password and sign in. The app asks them to choose their own password, then **Set up this phone** opens.

![The app's sign-in screen opened from a setup link: the username ella filled in, and "Your username is filled in. Sign in with the temporary password from the adult setting up your phone, then choose your own."](images/android-setup-link-signin.png)

How long it works, and what it can do:

- It works for **24 hours**, until you make a new one (**Make a new link**, or opening step 4 again), or until they choose their own password, whichever comes first. After that the page says the link has ended.
- It **only downloads the app** and shows their name and username. It can't sign anyone in: their account still needs the password. Anyone with the link could download the app, so send it only to them.
- **Open Our Home** fills in the server only when the app doesn't have one yet. It never changes one that's already set: if the app has a different server, the sign-in screen says so and leaves it alone.
- Each new link shows in **Activity**, like "Alex made a setup link for Riley's phone".

**Without the guide:** add them with **New member** as above, with the adults who supervise them ticked, then:

1. Install the [Android app](Android-App#installing-the-apk) on their phone and sign in with their username and temporary password. They choose their own password straight away.
2. The app opens **Set up this phone**: a checklist of what the adults who look after them asked for on this phone, like allowing notifications, unrestricted battery and **Prevent uninstall**. Work through it in order; a parent does some steps, like choosing the parent PIN. See [Set up this phone](Location-and-Map#set-up-this-phone) for each step.

Which steps they get depends on the [phone protections](Location-and-Map#choosing-their-phone-protections) chosen on **People you look after**. All of them are on unless an adult who looks after them turns them off.

---

## Managing existing members

Tap the **gear** (Manage) button next to a person to open their controls. What you see depends on who you are: the Head of House can manage everyone; a Manager can only manage Adults, Teens, Children and Guests.

- **Edit details**: Change their **Name**, **Username** and **Email**, then tap **Save profile**. On your own row the email is greyed out: change your own email on your [Profile](Profile-and-Account), which asks for your password first.
- **Change role**: Pick a new **Role** and confirm. Managers can only give roles below Manager, so only the Head of House can make someone a Manager. You can't change your own role.
- **Who supervises them**: for a Teen or Child, the Head of House ticks or unticks the adults who look after them. It saves as soon as you tick. See [Supervision](#supervision).
- **Reset password**: Type a new temporary password (or tap **Generate**), **Copy** it, and tap **Set password**. They're signed out everywhere straight away, and must choose their own password the next time they sign in. Give them the new password yourself; it isn't emailed.
- **Make Head of House**: Only the Head of House sees this. After you confirm, that person becomes Head of House and **you become a Manager**.
- **Remove**: Deletes their account after you confirm. Tasks assigned to them become unassigned. The Head of House can't be removed; hand over the role first.

Nobody can remove themselves or reset their own password here; use your [Profile](Profile-and-Account) for your own password.

If the **Head of House** is locked out, the person who runs the server can reset their password from the **Server** page.

---

## On the Android app

The Head of House and Managers can do all of the above from the [Android app](Android-App) too, including choosing who supervises each child and teen. Only the Permissions card (below) is still website-only.

![The Household screen in the Android app: the household name with its pencil, the Add a member and Set up a child buttons, and everyone with their role, and who supervises each child and teen](images/android-household-screen.png)

1. Tap **⋮** (top right), then **Household**.
2. At the top is your household's name. The Head of House can tap the **pencil** to rename it.
3. Below that is everyone in the household, with their username, their role, **Temp password** if they still need to choose their own. The Head of House also sees **Supervised by** and who, under each child and teen. Pull down to refresh the list.

**Adding someone:** tap **Add a member** and fill in the same details as on the website: name, username, email (optional), role and a temporary password (**Generate** and **Copy** are there too). For a Teen or Child, the Head of House also ticks **Who supervises them**. Tap **Add** at the top right. A box then shows the username they sign in with; tap **Done** to hide it.

![Add a member in the Android app, for a teen: name, username, email, role, the Who supervises them tick boxes, and the temporary password](images/android-add-member.png)

If something you typed isn't allowed, the reason shows at the top of the form and under that field, which turns red. Nothing is lost: fix it and tap **Add** again.

**Changing someone:** tap their name. You can only open people you manage, and yourself.

![A teen opened in the Android app: name, username and email, the Role picker, the Who supervises them tick boxes and Reset password](images/android-household-member.png)

- **Name, username and email**: change them and tap **Save** at the top right. Your own email isn't shown here; change it on your Profile.
- **Role**: pick a new one and confirm.
- **Who supervises them**: for a Teen or Child, the Head of House ticks the adults who look after them. Each tick saves straight away; you don't need **Save**. Managers don't see this part.
- **Reset password**: type a new temporary password (or tap **Generate**), **Copy** it, and tap **Set password**.
- **Make Head of House**: Head of House only. After you confirm, you become a Manager.
- **Remove from household**: at the bottom. Confirm to remove them.

The same rules apply as on the website: a Manager only manages people below Manager, and nobody can change their own role, reset their own password or remove themselves.

### Set up a child in the app

The Head of House sees **Set up a child** under **Add a member**. It's the same five steps as [on the website](#setting-up-a-childs-or-teens-phone), one under the other, with **Step 1 of 5** and so on at the top: their account, who supervises them, what their phone must do, then **Add** and their name. Turn on the choices you want with the switches; as on the website, they're only there if you ticked yourself in step 2.

![Set up a child in the Android app, step 3: what Noah's phone must do, with Location required, Share app usage and the three Require switches on, and the Add Noah button](images/android-add-child-phone.png)

Step 4 shows the same [setup link](#the-setup-link) as a QR code to scan with their phone, with **Copy** for the link and the temporary password, then what to do on their phone.

![Set up a child in the Android app, step 4: the QR code for Ella's phone, the setup link with Copy, how long it works, and Make a new link](images/android-add-child-install.png)

If you look after them, **Next: watch their phone** shows the list that ticks itself off as their phone does each step. It looks again every few seconds while it's open.

![Set up a child in the Android app, step 5: Noah's phone with their password, the app, notifications and location ticked, and the rest still to do](images/android-add-child-progress.png)

Leaving the screen keeps your place, temporary password included, for as long as the app stays open, so you can go to their phone and come back. **Done**, or **Set up another child**, starts again from step 1. If the app was closed in between, the progress is still on their page in [People you look after](Location-and-Map#how-far-their-phone-setup-got), and a lost temporary password can be set again from their row on the Household screen.

---

## Supervision

Only the **Head of House** chooses which adults look after each child and teen. There are two places to do it:

- **When you add them**: tick the adults under **Who supervises them** on the Add a member form (see [Adding a new member](#adding-a-new-member)), or in step 2 of [Set up a child](#setting-up-a-childs-or-teens-phone).
- **Any time after**: open the child's or teen's row with the **gear** (Manage) button, and tick or untick adults under **Who supervises them**. It saves as soon as you tick.

![Riley's row opened on the Members page: a tick box for every adult who may supervise them](images/members-supervision.png)

Adults, Managers and the Head of House can be ticked; a child can have several. Under each child's and teen's name, the list says who supervises them, or **Nobody supervises them yet**. The Android app's **Household** screen has the same tick boxes (see [On the Android app](#on-the-android-app)).

**Why it's a list and not a role:** being an Adult or a Manager doesn't make someone a parent. A roommate or a grandparent may be an Adult in your household without looking after the children. Only the Head of House can change the list, so nobody can add themselves.

**What it's for:** the adults ticked here can [ring that child's phone](Location-and-Map#ringing-their-phone), loudly, even on silent, and see whether it rang, and [make their location sharing required](Location-and-Map#requiring-their-location). They're also the ones [told if that child's phone goes quiet, and why](Location-and-Map#when-their-phone-goes-quiet), and the only adults who can [see their app usage](Location-and-Map#their-app-usage) (the child sees their own on their Profile). They choose [which protections the child's phone needs](Location-and-Map#choosing-their-phone-protections), which become the steps of [Set up this phone](Location-and-Map#set-up-this-phone) in the app on that phone. While anyone looks after a child, that child's phone [stays connected](Location-and-Map#keeping-ourhome-running-on-their-phone) so these adults can always reach it.

**When roles change:** if a child or teen becomes an Adult, or an adult becomes a Teen, Child or Guest, they leave the list. Changing the role back doesn't put them back; tick them again.

---

## Granular permissions grid

Only the **Head of House** sees the **Permissions** card. It sets what each role, or one particular person, can do on each page.

![The Permissions card: a grid of pages and what each role may add, edit, delete or approve](images/members-permissions-grid.png)

### How permissions work
1. Scroll down to the **Permissions** card.
2. Under **Editing**, pick a **role default** (e.g. *All Adults (default)*) or an **individual member** (e.g. *Sam (Teen) · custom*). A role default applies to everyone with that role who doesn't have custom permissions.
3. Tick or untick the boxes. The rows are the pages: **Tasks**, **Calendar**, **Shopping items**, **Shopping lists** (creating, renaming and deleting the lists themselves), **Inventory**, **Bills** and **Requests**. Pages for features your household doesn't use aren't shown.
4. Tap **Save** (or **Discard changes**).

The columns are:

| Action switch | What it controls |
| --- | --- |
| **Add** | Ability to create new entries on that page. |
| **Edit own** | Ability to modify entries they created themselves. |
| **Delete own** | Ability to remove entries they created themselves. |
| **Edit others'** | Ability to edit records created by other household members. |
| **Delete others'** | Ability to delete records created by other household members. |
| **Approve** | On Requests only: marking movie/TV requests as added. |

On **Requests**, **Add** means making a new request. People can always edit or withdraw their own requests, whatever the boxes say.

"Own" means something that person created. Things nobody created, like bills imported from Paperless, always count as someone else's.

Some things aren't in the grid at all: anyone can tick off tasks (Guests only their own), and managing members and Settings comes with the Head of House and Manager roles.

> [!TIP]
> **Custom permissions for one person:** When you change boxes for one member, the boxes that differ from their role's default are highlighted, and they show *· custom* in the list. To undo it, pick them and tap **Reset to (role) default**. If you later change the role default, their untouched boxes follow it.

---

**Next:** [Household Settings](Household-Settings) · Back to [Home](Home)
