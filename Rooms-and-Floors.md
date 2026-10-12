# 🏠 Rooms & Floors

**Rooms & Floors** represent the physical layout of your home. They tie together your household's daily activities: giving tasks a specific place, organizing where inventory items are kept, and enabling one-tap NFC room scanning from the Android app.

---

### ⚡ At a glance

| Feature | How it works |
| --- | --- |
| **Optional floors** | Single-storey homes or flats only need rooms. Multi-level homes can organize rooms by floor. |
| **Custom ordering** | Position floors and rooms in whatever order makes sense; that order applies everywhere across OurHome. |
| **Location-based tasks** | Group [Tasks & Chores](Tasks-and-Chores) by room to focus on one area of the house at a time. |
| **Stock by room** | Group [Inventory](Inventory) by room to quickly see what's kept in the kitchen vs. the garage. |
| **Safe deletion** | Deleting a room or floor **never loses your data**; tasks and inventory items simply move up a level. |
| **NFC room tags** | Stick a tag on a doorway; tapping it with the Android app opens that room's tasks. |

---

## Setting up your home

Rooms and floors are managed under **Settings → Rooms & floors** by the Head of House or a Manager. This card only shows while your household uses Tasks or Inventory (or both).

Until you add at least one room or floor, the **Location** and **Kept in** boxes and the **By room** views don't appear anywhere.

![The Rooms & floors card: two floors with their rooms, and buttons to reorder, edit or remove them](images/rooms-settings-card.png)

### 1. Floors (optional)
If your home has multiple storeys, levels, or distinct areas (like *Upstairs*, *Downstairs*, *Basement*, or *Outdoors*):
1. Click the **Floor** button.
2. Type a name (e.g. *Ground Floor*, up to 60 characters) and click **Save**.
3. New floors appear at the bottom of the list.

### 2. Rooms
Add every space where chores happen or items are stored (e.g. *Kitchen*, *Living Room*, *Master Bath*, *Garage*):
1. Click **+ Room** (or click **+** directly on a floor, to add the room to that floor).
2. Enter the room's name.
3. If you have floors, choose which one it's on, or pick **Not on a floor**. (**+ Room** suggests your first floor.) With no floors, there's nothing to choose.
4. Click **Save**. New rooms go to the end of their floor.

Rooms that aren't on a floor are listed together under **Not on a floor**.

![The Edit room window: the room's name and its floor](images/room-edit-modal.png)

---

## Moving and reordering

The order you set in Settings is the order used everywhere else in OurHome: the **By room** views on Tasks and Inventory, the room pickers, and the Android app.

- **Reorder floors:** Use the **up** and **down arrow** buttons next to a floor.
- **Reorder rooms:** Use the **up** and **down arrows** next to a room to change its order within its floor.
- **Rename:** Click the **pencil** next to a floor or room.
- **Move to another floor:** Click the **pencil** next to a room, pick a new floor, and click **Save**. The room moves to the end of that floor, and its tasks and items go with it.

---

## Safe deletion: Nothing gets lost

You can reorganize or remove rooms and floors at any time without fear of deleting tasks, history, or stock.

| What you delete | What happens to its contents |
| --- | --- |
| **A Room** | • Its tasks and inventory items automatically move to its **floor** (or to the whole house if it had no floor).<br>• A task that was also in other places keeps those, and only goes to the whole house if none are left.<br>• Any NFC location tags assigned to this room are cleared.<br>• **No tasks, items, or checklists are deleted.** |
| **A Floor** | • Its rooms stay intact and become **Not on a floor** (loose rooms).<br>• Any whole-floor tasks or items move to the **whole house** (a task that was also in other places keeps those instead).<br>• **No rooms, tasks, or items are deleted.** |

> [!NOTE]
> You're always asked to confirm, with a short summary of what will happen, before a room or floor is removed. Removing one also shows up on the **Activity** page.

---

## How Rooms & Floors work across OurHome

Setting up your rooms unlocks organized views across the entire platform.

![Tasks sorted By room, grouped under floor and room headings](images/rooms-grouped-view.png)

### 1. In Tasks & Chores
- **Set task location:** When creating or editing a task, tap every room or whole floor it's done in under **Location**. A task can be in as many places as you like, or none for the whole house.
- **Group by room:** On the [Tasks & Chores](Tasks-and-Chores) page, open the **Sort** dropdown and select **By room**. Tasks are grouped by floor, then room, and a task in several places shows under each one. Tasks with no place are under *Whole house*. If you're allowed to edit everyone's tasks, you can also put the tasks in each room in the order you do them. A task in several rooms keeps one spot in the order, so moving it up in one room moves it up in the others too.
- **Perfect for cleaning days:** Walk room-by-room and check off everything in that space before moving to the next.

### 2. In Inventory
- **Set storage location:** When tracking an item in [Inventory](Inventory), specify where it is kept under **Kept in**.
- **Group by room:** Switch the grouping dropdown from *By category* to **By room**. You'll see your supplies organized by where they live (e.g. *Coffee* under *Kitchen*, *Spare filters* under *Basement*). Items with no place set are under *No room set*.

---

## NFC location tags & Mobile app

With the [Android app](Android-App), you can put NFC tags on door frames or light switches, so tapping one takes you straight to that room. NFC tags belong to the Inventory feature, so this only works while your household uses Inventory.

<!-- IMAGE PLACEHOLDER: rooms-nfc-location-tag.png -->
> 📷 **Image Placeholder: `rooms-nfc-location-tag.png`**  
> *Phone tapping an NFC tag on a room doorframe, instantly opening that room's chores and supplies in the Android app.*

### Creating a location tag
1. Stick an NFC tag near the entrance of a room (e.g., on the doorframe of the *Laundry Room*).
2. Tap the tag with your phone. For a new tag, the app asks **"New tag - what is it for?"**
3. Choose **Room**, then pick the room.
4. Tap **Link tag to room**.

You can also do this on the website, in **Settings → NFC tags**: set **Represents** to **Location** and pick the room under **Opens room**. Setting up tags needs Inventory permission.

### Scanning on the go
Whenever someone taps their phone to the tag, the app opens on the **Tasks** tab, showing that room's tasks. (If your household doesn't use Tasks, it opens the room's stock instead.) A message says *Opened Laundry Room*; if you're allowed to change tags, it has a **Change room** button too.

If a room is deleted, any tags that opened it stop pointing anywhere until you link them to another room.

---

## Who can do what

Adding, editing and deleting rooms and floors is part of looking after **Settings**, which only the Head of House and Managers can do. Picking a room for a task or an item just follows what you're allowed to do on Tasks and Inventory. With the default permissions:

| Role | See rooms & "By room" views | Pick a room for tasks | Pick a room for inventory items | Add, edit & delete rooms/floors |
| --- | :-: | :-: | :-: | :-: |
| **Head of House** | ✅ | ✅ | ✅ | ✅ |
| **Manager** | ✅ | ❌ | ✅ | ✅ |
| **Adult** | ✅ | ❌ | ✅ | ❌ |
| **Teen** | ✅ | ❌ | ✅ *(their own items)* | ❌ |
| **Child** | ✅ | ❌ | ❌ | ❌ |
| **Guest** | ✅ | ❌ | ❌ | ❌ |

(Out of the box only the Head of House creates and edits tasks. If they give someone task permissions, that person can pick rooms for tasks too.)

For more details on role permissions and customization, see [Members & Roles](Members-and-Roles).

---

**Next:** [Bills & Payments](Bills-and-Payments) · Back to [Home](Home)
