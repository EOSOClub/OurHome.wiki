# 👥 Members & Roles

The **Household members** page is the control room for your household. The Head of House and Managers use it to add people, change roles and reset passwords. The Head of House also uses it to rename the household and set what each role (or person) can do on every page.

---

### ⚡ At a glance

| Feature | How it works |
| --- | --- |
| **Six household roles** | Clear roles tailored for families: Head, Manager, Member, Teen, Child, and Guest. |
| **One Head of House** | Exactly one primary admin at all times. Leadership can be transferred cleanly. |
| **Easy onboarding** | Create accounts with a temporary password; people must choose their own the first time they sign in. |
| **Detailed permissions** | Choose what each role, or one particular person, can add, edit and delete on every page. |

---

## The Members screen

<!-- IMAGE PLACEHOLDER: members-overview.png -->
> 📷 **Image Placeholder: `members-overview.png`**  
> *The Household Members page showing the household title, member roster cards with role badges, action buttons, and the Add Member card.*

Open your account menu (your emoji or initials, top right) and choose **Household members**.

> [!NOTE]
> Only the **Head of House** and **Managers** see this page. Everyone else can see who's in the household on their [Profile page](Profile-and-Account).

The page title is your household's name. The Head of House can tap the **pencil** next to it to rename the household (1 to 80 characters).

Below that is the **Add a member** card, then everyone in the household. Each person shows their username, a role badge, a crown if they're the Head of House, and a **Temp password** badge if they still need to choose their own password.

---

## The six household roles

OurHome provides six distinct roles designed around real household dynamics:

```mermaid
flowchart TD
    Head["👑 Head of House<br/>(Full ownership & settings)"]
    Manager["🛡️ Manager<br/>(Admin & member management)"]
    Member["👤 Member<br/>(Everyday adult access)"]
    Teen["🎒 Teen<br/>(Own items & calendar)"]
    Child["🧸 Child<br/>(Chores & shopping list add)"]
    Guest["🤝 Guest<br/>(Assigned chores only)"]

    Head --> Manager
    Manager --> Member
    Member --> Teen
    Teen --> Child
    Child --> Guest
```

| Role | Intended for | Default abilities |
| --- | --- | --- |
| 👑 **Head of House** | The primary household owner *(exactly one)* | Everything, always: every page, Settings, permissions, renaming the household, and getting bug reports. Can't be limited. |
| 🛡️ **Manager** | Co-parents or household co-leads | Adds and manages members below Manager, looks after **Settings**, has full access to Calendar, Shopping, Inventory and Bills, and marks movie/TV requests added. |
| 👤 **Member** | Standard adult household members | Full access to Calendar, Shopping, Inventory and Bills. Can't manage members or Settings. |
| 🎒 **Teen** | Older kids & teenagers | Adds to Calendar, Shopping and Inventory, and edits or deletes only their **own** entries there. Can update stock counts. |
| 🧸 **Child** | Younger children | Adds things to the shopping list and ticks off the list. |
| 🤝 **Guest** | Visitors, sitters, cleaners | Nothing beyond the basics below; ticks off only tasks assigned to them. |

**Everyone**, whatever their role, can: see every page your household uses, tick off tasks (Guests only their own), make [requests](Requests), report bugs, and manage their own profile.

**Tasks are the exception:** out of the box, only the Head of House can create, edit or delete tasks. Give other roles task permissions in the grid below if you want them to.

> [!IMPORTANT]
> Roles only control what people can **change**. Everyone, Guests included, can **see** every page, including Bills. If that's a problem, ask whoever runs your server to turn the feature off.

---

## Adding members & Temporary passwords

<!-- IMAGE PLACEHOLDER: members-add-card.png -->
> 📷 **Image Placeholder: `members-add-card.png`**  
> *The Add a member card showing name, username, email, role, temporary password with Generate and Copy buttons.*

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

Tap the **gear** (Manage) button next to a person to open their controls. What you see depends on who you are: the Head of House can manage everyone; a Manager can only manage Members, Teens, Children and Guests.

- **Edit details**: Change their **Name**, **Username** and **Email**, then tap **Save profile**.
- **Change role**: Pick a new **Role** and confirm. Managers can only give roles below Manager, so only the Head of House can make someone a Manager. You can't change your own role.
- **Reset password**: Type a new temporary password (or tap **Generate**), **Copy** it, and tap **Set password**. They're signed out everywhere straight away, and must choose their own password the next time they sign in. Give them the new password yourself; it isn't emailed.
- **Make Head of House**: Only the Head of House sees this. After you confirm, that person becomes Head of House and **you become a Manager**.
- **Remove**: Deletes their account after you confirm. Tasks assigned to them become unassigned. The Head of House can't be removed; hand over the role first.

Nobody can remove themselves or reset their own password here; use your [Profile](Profile-and-Account) for your own password.

If the **Head of House** is locked out, the person who runs the server can reset their password from the **Server** page.

---

## Granular permissions grid

Only the **Head of House** sees the **Permissions** card. It sets what each role, or one particular person, can do on each page.

<!-- IMAGE PLACEHOLDER: members-permissions-grid.png -->
> 📷 **Image Placeholder: `members-permissions-grid.png`**  
> *The Permissions editor card showing the target selector dropdown and the interactive matrix of pages and actions.*

### How permissions work
1. Scroll down to the **Permissions** card.
2. Under **Editing**, pick a **role default** (e.g. *All Members (default)*) or an **individual member** (e.g. *Sam (Teen) · custom*). A role default applies to everyone with that role who doesn't have custom permissions.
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
