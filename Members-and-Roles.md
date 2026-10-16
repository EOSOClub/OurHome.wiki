# 👥 Members & Roles

The **Household members** page is the control room for your household. The Head of House and Managers use it to add people, change roles and reset passwords. The Head of House also uses it to rename the household and set what each role (or person) can do on every page.

---

### ⚡ At a glance

| Feature | How it works |
| --- | --- |
| **Six household roles** | Clear roles tailored for families: Head, Manager, Adult, Teen, Child, and Guest. |
| **One Head of House** | Exactly one primary admin at all times. Leadership can be transferred cleanly. |
| **Easy onboarding** | Create accounts with a temporary password; people must choose their own the first time they sign in. |
| **Supervision** | Choose which adults look after each child and teen. They can ring that child's phone, require their location, see their app usage, and are told if their phone goes quiet. |
| **Detailed permissions** | Choose what each role, or one particular person, can add, edit and delete on every page. |

---

## The Members screen

![The Members page: the household name, the Add a member card, everyone's role, and the Supervision card](images/members-overview.png)

Open your account menu (your emoji or initials, top right) and choose **Household members**.

> [!NOTE]
> Only the **Head of House** and **Managers** see this page. Everyone else can see who's in the household on their [Profile page](Profile-and-Account).

The page title is your household's name. The Head of House can tap the **pencil** next to it to rename the household (1 to 80 characters).

Below that is the **Add a member** card, then everyone in the household. Each person shows their username, a role badge, a crown if they're the Head of House, and a **Temp password** badge if they still need to choose their own password. The Head of House also sees the [Supervision](#supervision) and [Permissions](#granular-permissions-grid) cards below the list.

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

![The Add a member form: name, username, email, role and a temporary password](images/members-add-card.png)

### Adding a new member
1. On the **Add a member** card, tap **New member**.
2. Enter their **Name** (e.g. *Jordan*).
3. Enter a **Username** (at least 3 characters). This is what they sign in with.
4. Optionally enter their **Email**. It's only used for password resets (and reminder emails, if your server sends them); they can add it later themselves.
5. Pick their **Role**. A Manager can only pick roles below Manager.
6. Type a **Temporary password** (at least 8 characters), or tap **Generate** for a random one. Tap **Copy** to copy it.
7. Tap **Add member**.

### Giving them their details
1. Tell them the OurHome address, their **username** and the **temporary password**. Copy the password before you leave the form; it isn't shown again.
2. **Forced password change:** The first time they sign in, OurHome makes them choose their own password before they can do anything else. Until then, they show a **Temp password** badge.

---

## Managing existing members

Tap the **gear** (Manage) button next to a person to open their controls. What you see depends on who you are: the Head of House can manage everyone; a Manager can only manage Adults, Teens, Children and Guests.

- **Edit details**: Change their **Name**, **Username** and **Email**, then tap **Save profile**. On your own row the email is greyed out: change your own email on your [Profile](Profile-and-Account), which asks for your password first.
- **Change role**: Pick a new **Role** and confirm. Managers can only give roles below Manager, so only the Head of House can make someone a Manager. You can't change your own role.
- **Reset password**: Type a new temporary password (or tap **Generate**), **Copy** it, and tap **Set password**. They're signed out everywhere straight away, and must choose their own password the next time they sign in. Give them the new password yourself; it isn't emailed.
- **Make Head of House**: Only the Head of House sees this. After you confirm, that person becomes Head of House and **you become a Manager**.
- **Remove**: Deletes their account after you confirm. Tasks assigned to them become unassigned. The Head of House can't be removed; hand over the role first.

Nobody can remove themselves or reset their own password here; use your [Profile](Profile-and-Account) for your own password.

If the **Head of House** is locked out, the person who runs the server can reset their password from the **Server** page.

---

## On the Android app

The Head of House and Managers can do all of the above from the [Android app](Android-App) too. Only the Supervision and Permissions cards (below) are still website-only.

<!-- IMAGE PLACEHOLDER: android-household-screen.png -->
> 📷 **Image Placeholder: `android-household-screen.png`**  
> *The Household screen in the Android app: the household name with its pencil, the Add a member button, and the list of members with their roles.*

1. Tap **⋮** (top right), then **Household**.
2. At the top is your household's name. The Head of House can tap the **pencil** to rename it.
3. Below that is everyone in the household, with their username, their role, and **Temp password** if they still need to choose their own. Pull down to refresh the list.

**Adding someone:** tap **Add a member** and fill in the same details as on the website: name, username, email (optional), role and a temporary password (**Generate** and **Copy** are there too). Tap **Add** at the top right. A box then shows the username they sign in with; tap **Done** to hide it.

**Changing someone:** tap their name. You can only open people you manage, and yourself.

<!-- IMAGE PLACEHOLDER: android-household-member.png -->
> 📷 **Image Placeholder: `android-household-member.png`**  
> *A member opened in the Android app: name, username and email fields, the Role picker, Reset password, Make Head of House and Remove from household.*

- **Name, username and email**: change them and tap **Save** at the top right. Your own email isn't shown here; change it on your Profile.
- **Role**: pick a new one and confirm.
- **Reset password**: type a new temporary password (or tap **Generate**), **Copy** it, and tap **Set password**.
- **Make Head of House**: Head of House only. After you confirm, you become a Manager.
- **Remove from household**: at the bottom. Confirm to remove them.

The same rules apply as on the website: a Manager only manages people below Manager, and nobody can change their own role, reset their own password or remove themselves.

---

## Supervision

Only the **Head of House** sees the **Supervision** card, just below the list of members. It says which adults look after each child and teen.

![The Supervision card: each child and teen with a tick box for every adult who may look after them](images/members-supervision.png)

1. Find the child or teen. Everyone with the **Child** or **Teen** role has a row.
2. Tick each adult who looks after them. Adults, Managers and the Head of House can be ticked; a child can have several. It saves as soon as you tick or untick.

A row with nobody ticked says **Nobody supervises them yet**.

**Why it's a list and not a role:** being an Adult or a Manager doesn't make someone a parent. A roommate or a grandparent may be an Adult in your household without looking after the children. Only the Head of House can change the list, so nobody can add themselves.

**What it's for:** the adults ticked here can [ring that child's phone](Location-and-Map#ringing-their-phone), loudly, even on silent, and [make their location sharing required](Location-and-Map#requiring-their-location). They're also the ones [told if that child's phone goes quiet, and why](Location-and-Map#when-their-phone-goes-quiet), and the only ones who can [see their app usage](Location-and-Map#their-app-usage). While anyone looks after a child, that child's phone [stays connected](Location-and-Map#keeping-ourhome-running-on-their-phone) so these adults can always reach it. More parental controls are being built, and they'll use the same list: only these adults will be able to change a child's phone rules and get alerts about their phone.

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
