# 👥 Members & Roles

The **Household members** page is the control room for your household. The Head of House and Managers use it to add people, change roles and reset passwords. The Head of House also uses it to rename the household and set what each role (or person) can do on every page.

---

### ⚡ At a glance

| Feature | How it works |
| --- | --- |
| **Six household roles** | Clear roles tailored for families: Head, Manager, Adult, Teen, Child, and Guest. |
| **One Head of House** | Exactly one primary admin at all times. Leadership can be transferred cleanly. |
| **Easy onboarding** | Create accounts with a temporary password; people must choose their own the first time they sign in. |
| **Supervision** | Choose which adults look after each child and teen, right when you add them. They can ring that child's phone, require their location, see their app usage, choose their phone's protections, and are told if their phone goes quiet. |
| **Detailed permissions** | Choose what each role, or one particular person, can add, edit and delete on every page. |

---

## The Members screen

![The Members page: the household name, the Add a member card, and everyone's role, with who supervises each child and teen](images/members-overview.png)

Open your account menu (your emoji or initials, top right) and choose **Household members**.

> [!NOTE]
> Only the **Head of House** and **Managers** see this page. Everyone else can see who's in the household on their [Profile page](Profile-and-Account).

The page title is your household's name. The Head of House can tap the **pencil** next to it to rename the household (1 to 80 characters).

Below that is the **Add a member** card, then everyone in the household. Each person shows their username, a role badge, a crown if they're the Head of House, and a **Temp password** badge if they still need to choose their own password. The Head of House also sees who supervises each child and teen, like **Supervised by Alex Morgan, Sam Morgan** (see [Supervision](#supervision)), and the [Permissions](#granular-permissions-grid) card below the list.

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

For a child or teen, setting up their phone comes next. Do it with their phone in your hand:

1. Add them as above, with the adults who supervise them ticked.
2. Install the [Android app](Android-App#installing-the-apk) on their phone and sign in with their username and temporary password. They choose their own password straight away.
3. The app opens **Set up this phone**: a checklist of what the adults who look after them asked for on this phone, like allowing notifications, unrestricted battery and **Prevent uninstall**. Work through it in order; a parent does some steps, like choosing the parent PIN. See [Set up this phone](Location-and-Map#set-up-this-phone) for each step.

Which steps they get depends on the [phone protections](Location-and-Map#choosing-their-phone-protections) you choose on **People you look after**. All of them are on unless you turn them off.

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

![The Household screen in the Android app: the household name with its pencil, the Add a member button, and everyone with their role, and who supervises each child and teen](images/android-household-screen.png)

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

---

## Supervision

Only the **Head of House** chooses which adults look after each child and teen. There are two places to do it:

- **When you add them**: tick the adults under **Who supervises them** on the Add a member form (see [Adding a new member](#adding-a-new-member)).
- **Any time after**: open the child's or teen's row with the **gear** (Manage) button, and tick or untick adults under **Who supervises them**. It saves as soon as you tick.

![Riley's row opened on the Members page: a tick box for every adult who may supervise them](images/members-supervision.png)

Adults, Managers and the Head of House can be ticked; a child can have several. Under each child's and teen's name, the list says who supervises them, or **Nobody supervises them yet**. The Android app's **Household** screen has the same tick boxes (see [On the Android app](#on-the-android-app)).

**Why it's a list and not a role:** being an Adult or a Manager doesn't make someone a parent. A roommate or a grandparent may be an Adult in your household without looking after the children. Only the Head of House can change the list, so nobody can add themselves.

**What it's for:** the adults ticked here can [ring that child's phone](Location-and-Map#ringing-their-phone), loudly, even on silent, and [make their location sharing required](Location-and-Map#requiring-their-location). They're also the ones [told if that child's phone goes quiet, and why](Location-and-Map#when-their-phone-goes-quiet), and the only ones who can [see their app usage](Location-and-Map#their-app-usage). They choose [which protections the child's phone needs](Location-and-Map#choosing-their-phone-protections), which become the steps of [Set up this phone](Location-and-Map#set-up-this-phone) in the app on that phone. While anyone looks after a child, that child's phone [stays connected](Location-and-Map#keeping-ourhome-running-on-their-phone) so these adults can always reach it.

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
