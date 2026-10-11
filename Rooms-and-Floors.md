# 🏠 Rooms & Floors

**Rooms & Floors** represent the physical layout of your home. They tie together your household's daily activities: giving tasks a specific place, organizing where inventory items are kept, and enabling one-tap NFC room scanning from the Android app.

---

### ⚡ At a glance

| Feature | How it works |
| --- | --- |
| **Optional floors** | Single-storey homes or flats only need rooms. Multi-level homes can organize rooms by floor. |
| **Custom ordering** | Position floors and rooms in whatever order makes sense; that order applies everywhere across OurHome. |
| **Location-based tasks** | Filter or group [Tasks & Chores](Tasks-and-Chores) by room to focus on one area of the house at a time. |
| **Stock by room** | Group [Inventory](Inventory) by room to quickly see what belongs in the pantry vs. garage freezer. |
| **Safe deletion** | Deleting a room or floor **never loses your data**; tasks and inventory items simply move up. |
| **NFC room tags** | Stick a tag on a doorway; tapping it with your phone opens that room's chores and supplies. |

---

## Setting up your home

Rooms and floors are managed under **Settings → Rooms & floors** by the Head of House or a Manager.

<!-- IMAGE PLACEHOLDER: rooms-settings-card.png -->
> 📷 **Image Placeholder: `rooms-settings-card.png`**  
> *Settings card displaying configured floors, nested rooms, up/down reorder buttons, and action buttons.*

### 1. Floors (optional)
If your home has multiple storeys, levels, or distinct areas (like *Upstairs*, *Downstairs*, *Basement*, or *Outdoors*):
1. Click **+ Floor**.
2. Type a name (e.g. *Ground Floor*) and click **Save**.
3. New floors appear at the bottom of the list.

### 2. Rooms
Add every space where chores happen or items are stored (e.g. *Kitchen*, *Living Room*, *Master Bath*, *Garage*):
1. Click **+ Room** (or click **+** directly on a floor card).
2. Enter the room's name.
3. Choose which floor it belongs to, or leave it as **Not on a floor** for single-level layouts.
4. Click **Save**.

<!-- IMAGE PLACEHOLDER: room-edit-modal.png -->
> 📷 **Image Placeholder: `room-edit-modal.png`**  
> *The room creation and edit dialog, displaying the name field and the floor selector dropdown.*

---

## Moving and reordering

The order you set in Settings is the **exact order** used everywhere else in OurHome (in task filters, inventory lists, dropdown pickers, and the mobile app).

- **Reorder floors:** Use the **▲** (move up) and **▼** (move down) arrow buttons next to a floor.
- **Reorder rooms:** Use the **▲** and **▼** arrows next to a room to change its order within its floor.
- **Move to another floor:** Click the **pencil** icon to edit a room, select a new floor from the dropdown, and click **Save**. The room moves to the end of that floor.

---

## Safe deletion: Nothing gets lost

You can reorganize or remove rooms and floors at any time without fear of deleting tasks, history, or stock.

| What you delete | What happens to its contents |
| --- | --- |
| **A Room** | • Its tasks and inventory items automatically move to its **floor** (or to the whole house if it had no floor).<br>• Any NFC location tags assigned to this room are cleared.<br>• **No tasks, items, or checklists are deleted.** |
| **A Floor** | • Its rooms stay intact and become **Not on a floor** (loose rooms).<br>• Any whole-floor tasks or items move to the **whole house**.<br>• **No rooms, tasks, or items are deleted.** |

> [!NOTE]
> A confirmation prompt will always summarize what will happen before a room or floor is removed.

---

## How Rooms & Floors work across OurHome

Setting up your rooms unlocks organized views across the entire platform.

<!-- IMAGE PLACEHOLDER: rooms-grouped-view.png -->
> 📷 **Image Placeholder: `rooms-grouped-view.png`**  
> *Side-by-side or tabbed view showing Tasks and Inventory grouped "By room", indented under floor headers.*

### 1. In Tasks & Chores
- **Set task location:** When creating or editing a task, pick a room or whole floor in the **Location** field.
- **Group by room:** On the [Tasks & Chores](Tasks-and-Chores) page, open the **Sort** dropdown and select **By room**. Tasks are grouped by Floor → Room, with unassigned tasks in *No room set*.
- **Perfect for cleaning days:** Walk room-by-room and check off everything in that space before moving to the next.

### 2. In Inventory
- **Set storage location:** When tracking an item in [Inventory](Inventory), specify where it is kept under **Kept in**.
- **Group by room:** Switch the grouping dropdown from *By category* to **By room**. You’ll see your supplies organized by where they live (e.g. *Pantry items* under *Kitchen*, *Spare filters* under *Basement*).

---

## NFC location tags & Mobile app

With the [Android companion app](Android-App), you can place physical NFC tags on door frames or light switches to make chores and inventory contextual.

<!-- IMAGE PLACEHOLDER: rooms-nfc-location-tag.png -->
> 📷 **Image Placeholder: `rooms-nfc-location-tag.png`**  
> *Phone tapping an NFC tag on a room doorframe, instantly opening that room's chores and supplies in the Android app.*

### Creating a location tag
1. Stick an NFC tag near the entrance of a room (e.g., on the doorframe of the *Laundry Room*).
2. Tap the tag with your Android phone and select **Set up tag**.
3. Choose **Location Tag** and select the room.
4. Name the tag and save.

### Scanning on the go
Whenever someone walks into that room, tapping their phone to the tag:
- Automatically opens OurHomeApp to that specific room.
- Shows tasks due in that room today.
- Lists supplies stored there so you can check stock counts on the spot.

---

## Who can do what

Managing your home's layout requires household settings permissions (`settings:manage`).

| Role | View rooms & group views | Assign rooms to tasks & items | Add, edit & delete rooms/floors |
| --- | :-: | :-: | :-: |
| **Head of House** | ✅ | ✅ | ✅ |
| **Manager** | ✅ | ✅ | ✅ |
| **Member** | ✅ | ✅ | ❌ |
| **Teen** | ✅ | ✅ *(their own items)* | ❌ |
| **Child** | ✅ | ❌ | ❌ |
| **Guest** | ✅ | ❌ | ❌ |

For more details on role permissions and customization, see [Members & Roles](Members-and-Roles).

---

**Next:** [Bills & Payments](Bills-and-Payments) · Back to [Home](Home)
