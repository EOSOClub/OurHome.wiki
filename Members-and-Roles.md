# 👥 Members & Roles

**Members & Roles** is the control room for your household. The Head of House and Managers use this page to add family members, set what people can do, reset passwords, and customize feature permissions across the entire platform.

---

### ⚡ At a glance

| Feature | How it works |
| --- | --- |
| **Six household roles** | Clear roles tailored for families: Head, Manager, Member, Teen, Child, and Guest. |
| **One Head of House** | Exactly one primary admin at all times. Leadership can be transferred cleanly. |
| **Frictionless onboarding** | Create members with generated temporary passwords that require a password change on first sign-in. |
| **Granular permissions** | Customize exactly what each role or individual member can add, edit, or delete on every page. |

---

## The Members screen

<!-- IMAGE PLACEHOLDER: members-overview.png -->
> 📷 **Image Placeholder: `members-overview.png`**  
> *The Household Members page showing the household title, member roster cards with role badges, action buttons, and the Add Member card.*

To access member management, open the user menu in the top right and select **Members**, or navigate to `/members`.

> [!NOTE]
> Member management is restricted to the **Head of House** and **Managers**. Other roles see their household directory on their [Profile page](Profile-and-Account).

---

## The six household roles

OurHome provides six distinct roles designed around real household dynamics:

```mermaid
flowchart TD
    Head["👑 Head of House<br/>(Full ownership & settings)"]
    Manager["🛡️ Manager<br/>(Admin & member management)"]
    Member["👤 Member<br/>(Everyday adult access)"]
    Teen["🎒 Teen<br/>(Own chores, items & calendar)"]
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
| 👑 **Head of House** | The primary household owner *(exactly one)* | Full access to every feature, settings, integrations, and permission rules. |
| 🛡️ **Manager** | Co-parents or household co-leads | Can add and manage members (below Manager rank), edit settings, and manage all pages. |
| 👤 **Member** | Standard adult household members | Full access to daily features (tasks, shopping, inventory, bills, calendar). Cannot manage members or household settings. |
| 🎒 **Teen** | Older kids & teenagers | Can tick off chores, adjust stock, and add/edit/delete their **own** shopping, inventory, and calendar items. |
| 🧸 **Child** | Younger children | Can check off chores they complete and add items they want to the shopping list. |
| 🤝 **Guest** | Visitors or short-term guests | Can view public schedules and check off tasks specifically assigned to them. |

---

## Adding members & Temporary passwords

<!-- IMAGE PLACEHOLDER: members-add-card.png -->
> 📷 **Image Placeholder: `members-add-card.png`**  
> *The Add Member card showing fields for full name, username/email, role selector, generated temporary password, and Copy button.*

### Adding a new member
1. Scroll to the **Add member** card.
2. Enter their **Full name** (e.g. *Alex Taylor*).
3. Enter their **Username** or **Email address** (used to sign in).
4. Select their **Role**.
5. Click **Add member**.

### Frictionless temporary passwords
When you add a member, OurHome automatically generates an easy-to-read temporary password:
1. Click **Copy** to copy their temporary login credentials.
2. Share the username and password with your family member.
3. **Forced password change:** When they sign in for the first time, OurHome automatically redirects them to choose their own private password before they can access the household.

---

## Managing existing members

Next to each person in the roster, managers have quick controls:

- **Change role**: Select a new role from the dropdown. Managers can only assign roles lower than their own rank; only the Head can promote someone to Manager.
- **Reset password**: Tap the **key icon** to generate a fresh temporary password. This immediately invalidates their old password and forces them to choose a new password on their next login.
- **Transfer Head of House**: The Head of House can click the **crown icon** on any member to transfer headship to them. To maintain the single-head invariant, the previous Head automatically steps down to Manager.
- **Remove member**: Click the **trash bin** to remove a member from the household. You will be asked to confirm.

---

## Granular permissions grid

The Head of House can customize exactly what each role or specific family member is allowed to do.

<!-- IMAGE PLACEHOLDER: members-permissions-grid.png -->
> 📷 **Image Placeholder: `members-permissions-grid.png`**  
> *The Permissions editor card showing the target selector dropdown and the interactive matrix of pages and actions.*

### How permissions work
1. Scroll down to the **Permissions** card.
2. Select whether you are editing a **Role default** (e.g. *All Members*) or an **Individual member** (e.g. *Sam Taylor · custom*).
3. Toggle checkmarks across each feature page and action:

| Action switch | What it controls |
| --- | --- |
| **Add** | Ability to create new entries on that page. |
| **Edit own** | Ability to modify entries they created themselves. |
| **Delete own** | Ability to remove entries they created themselves. |
| **Edit others'** | Ability to edit records created by other household members. |
| **Delete others'** | Ability to delete records created by other household members. |
| **Approve** | On Requests, marks media requests added to the home library. |

> [!TIP]
> **Custom member overrides:** When you customize permissions for a specific member, their customized cells are highlighted. You can reset them back to their role's default at any time by clicking **Reset to default**.

---

**Next:** [Household Settings](Household-Settings) · Back to [Home](Home)
