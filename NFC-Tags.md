# 🏷️ NFC Tags Integration

OurHome connects NFC stickers, cards and key fobs to your household inventory and rooms. Put cheap NFC tags on shelves and doorways, and household members can use up or restock items, add them to the shopping list, or open a room's tasks with a tap of an Android phone. This page is the technical reference; for everyday use see [Scanning NFC Tags](Scanning-NFC-Tags).

---

### ⚡ At a glance

| Attribute | Details |
| --- | --- |
| **Supported chip standards** | NXP NTAG213 (144 bytes), NTAG215 (504 bytes), and NTAG216 (888 bytes). ISO/IEC 14443 Type A. |
| **Data payload format** | NDEF Record 1: URI (`ourhome://tag/<id>`) + NDEF Record 2: Android Application Record (AAR). |
| **Tag kinds** | `location` (opens a room) or an item tag. `consumable`, `action`, `maintenance_point` and `process` are labels; all of them behave as item tags. |
| **Scan interaction modes** | `open` (interactive bottom sheet modal) or `notify` (background action notification with instant buttons). |
| **Home Assistant compatibility** | Seamlessly adopts existing `https://www.home-assistant.io/tag/<uuid>` tags without re-stickering. |
| **Hardware requirements** | Standard adhesive paper or PVC tags; ferrite-shielded anti-metal tags for metallic surfaces. |
| **Server storage** | Persisted in MongoDB `NfcTag` collection with unique household compound index `[householdId, tagId]`. |

---

## Hardware specifications & buying guide

Not all NFC tags are identical. For reliable daily household use, choose tags meeting the following specifications:

<!-- IMAGE PLACEHOLDER: nfc-tag-hardware-types.png -->
> 📷 **Image Placeholder: `nfc-tag-hardware-types.png`**  
> *Overview of NFC tag form factors: 25mm adhesive stickers, anti-metal ferrite tags, water-resistant key fobs, and durable plastic cards.*

### Chip comparison

| Chip Type | Usable Memory | Best Used For | Household Recommendation |
| --- | :---: | --- | --- |
| **NTAG213** | 144 bytes | Pantry items, spices, medicine bottles, room doorframes. | **Recommended for general use**: Low cost, fast read speed, and more than enough memory for OurHome URI and AAR records (~90 bytes total). |
| **NTAG215** | 504 bytes | Storage totes, toolboxes, shared backup cards. | Excellent choice if you also use tags for gaming or multi-platform automations. |
| **NTAG216** | 888 bytes | High-capacity tags requiring custom external NDEF records. | Supported, but unnecessary extra capacity for standard household tracking. |
| **Mifare Classic 1K** | 716 bytes (proprietary) | Older access control systems. | **Do not purchase**: Incompatible with many modern Android smartphones and non-standard NDEF formatting. |

### Surface placement & anti-metal shielding

* **Non-metallic surfaces (Wood, drywall, plastic, glass)**: Standard adhesive NTAG213 paper or PVC stickers work reliably. Place them underneath cabinet shelves, inside pantry doors, or on plastic food storage containers.
* **Metallic surfaces (Refrigerators, metal shelving, canned goods, metal canisters)**: Metal absorbs and reflects the 13.56 MHz radio frequency, preventing phone antennas from reading standard tags. You must purchase **anti-metal (ferrite shielded)** NFC stickers. These tags feature a specialized ferrite barrier layer on the adhesive side that isolates the antenna from the metal surface.

---

## Data structure & NDEF payload architecture

When OurHome programs an NFC tag, it writes two standardized NDEF (NFC Data Exchange Format) records to the tag's memory:

```mermaid
flowchart TD
    subgraph NFCTag["Physical NFC Tag (NTAG213/215/216)"]
        subgraph Record1["NDEF Record 1: Custom URI"]
            URI["ourhome://tag/&lt;tagId&gt;"]
        end
        subgraph Record2["NDEF Record 2: Android Application Record (AAR)"]
            AAR["android.com:pkg<br/>com.yourfamily.ourhome"]
        end
    end

    subgraph PhoneHandling["Android System Handling"]
        Tap["Phone taps tag"] --> Detect["Detects NDEF Message"]
        Detect --> MatchAAR{"AAR matches installed package?"}
        MatchAAR -->|Yes| LaunchDirect["Launch OurHome Directly<br/>(Bypasses Android app chooser)"]
        MatchAAR -->|No| OpenPlayStore["Android opens the Play Store,<br/>where the app isn't listed"]
        LaunchDirect --> DeepLink["Resolve URI: ourhome://tag/&lt;tagId&gt;"]
    end

    Record1 -.-> DeepLink
    Record2 -.-> MatchAAR
```

### Why the Android Application Record (AAR) matters
Without an AAR, tapping a custom URI can cause Android to display an "Open with..." dialog if multiple apps handle web links or custom schemes. Writing an AAR directly into the tag ensures:
1. Android delivers the tag straight to the Our Home app without asking which app to use.
2. If the app is already open, it takes every scan.
3. If the app is closed, the tag's scan action runs: `open` (the scan screen) or `notify` (a quick notification).

Android only reads NFC tags while the phone is **unlocked** (screen on). If the app isn't installed, Android sends you to the Play Store, where Our Home isn't listed; install it from your OurHome site's Profile page instead.

### Legacy Home Assistant tag format
OurHome also natively recognizes legacy Home Assistant NDEF tags formatted as:
```text
https://www.home-assistant.io/tag/<uuid>
```
When scanned in the Our Home app, the app uses the `<uuid>` part as the tag id, so existing Home Assistant tags and their links keep working without rewriting. Open the Our Home app first, though, or Home Assistant's app may grab the scan. To make them always open Our Home, tap **Write tag for Our Home** in the app: it replaces the Home Assistant address with `ourhome://tag/<uuid>` and the AAR, keeping the same id (Home Assistant then no longer sees the tag). Tags with no readable address are identified by their chip id (`uid:<hex>`).

---

## Tag roles & database representation

Tags are modeled in the database with flexible roles to support both consumables and rooms:

<!-- IMAGE PLACEHOLDER: nfc-web-admin-tag-registry.png -->
> 📷 **Image Placeholder: `nfc-web-admin-tag-registry.png`**  
> *Web administration interface under Settings showing registered NFC tags, assigned labels, bound inventory items, and action modes.*

### Supported tag roles

| Role (`represents`) | Target Resource | Description |
| --- | --- | --- |
| `location` | A room (`roomId`) | Has no item. Tapping it in the app opens the **Tasks** tab on that room (or the room's stock if the household doesn't use Tasks). The Home Assistant webhook refuses these, since they change no stock. |
| `consumable` | An inventory item | Tapping shows the item and lets you use up, restock or add it to a shopping list. What app setup creates. |
| `action`, `maintenance_point`, `process` | An inventory item | Only labels, kept for your own organisation. They behave exactly like `consumable`. |

Tags without a `represents` value default to `action` in the database (an item tag).

### Database schema

In the MongoDB database, tags are stored in the `NfcTag` collection (simplified from `prisma/schema/models.prisma`):

```prisma
model NfcTag {
  id          String   @id @default(cuid()) @map("_id")
  householdId String
  tagId       String   // Hardware UID or custom slug, e.g., "coffee_beans_pantry"
  label       String   // Friendly name, e.g., "Coffee Shelf Tag"
  represents  String   @default("action")
  roomId      String?  // Associated room ID for location tags
  config      String?  // JSON text storing itemId, scanAction, and shoppingListId
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  @@unique([householdId, tagId])
}
```

The `config` field stores JSON text. For item tags it holds the bound item and the app's per-tag settings:
```json
{
  "itemId": "cm7a01b2c3d4e5f6",
  "scanAction": "notify",
  "shoppingListId": "cm7a98z7y6x5w4v3"
}
```

---

## Programming & provisioning workflows

You can provision tags using three different methods depending on your workflow:

```mermaid
flowchart LR
    subgraph MobileApp["Method A: Android Phone (Recommended)"]
        ScanBlank["Scan blank tag"] --> SetupSheet["Choose Item or Room"]
        SetupSheet --> WriteNDEF["Tap 'Write tag for Our Home'<br/>Writes URI + AAR"]
    end

    subgraph WebAdmin["Method B: Web Dashboard"]
        EnterUID["Settings → NFC tags"] --> Form["Enter Tag ID, Label, and Item"]
        Form --> SaveDB["Saved in MongoDB registry"]
    end

    subgraph HAImport["Method C: Home Assistant Migration"]
        ScanHA["Scan HA Tag"] --> AdoptID["Auto-detects HA UUID"]
        AdoptID --> LinkOurHome["Bind to OurHome item"]
    end
```

### Method A: Writing tags using the OurHome Android app (Recommended)
1. Hold a blank or unwritten NFC tag against the back of your phone.
2. The setup bottom sheet opens automatically:
   * **New item**: Enter the item name, unit, starting quantity, and low threshold.
   * **Existing item**: Select an existing item from your pantry inventory.
   * **Room**: Select a room to make it a location tag.
3. For item tags, choose **When scanned with the app closed**:
   * **Open the app**: the scan screen, with **−1 Use one**, **+1 Add one** and an **Other amount** box.
   * **Quick notification**: a notification with **−1**, **Amount…** and **Add to list** (plus which shopping list **Add to list** uses), without opening the app.
4. Tap **Create item & link tag**, **Link tag** or **Link tag to room**, then tap **Write tag for Our Home** and hold the tag to the phone again to write the NDEF records.

Setting up tags in the app needs any Inventory permission (creating a new item needs permission to add items).

### Method B: Registering tags via the Web Dashboard
If you already know your tag identifiers (for example, hexadecimal hardware UIDs like `04:2a:b1:9c:88:51` or pre-assigned custom slugs like `pantry_rice`):
1. Go to **Settings → NFC tags** on the website (Head of House and Managers only).
2. Fill in the form:
   * **Tag id**: The hardware identifier or slug.
   * **Label**: A human-friendly description (e.g., `Rice bin`).
   * **Represents**: `Location` for a room, or `Consumable` (or another label) for an item.
   * **Inventory item**, or for a location tag **Opens room**: the target.
3. Click **Map tag**. Mapping an existing tag id again updates it.

The web form has no scan action: such tags open the app until someone changes them in the app.

### Method C: Migrating from Home Assistant
If you already placed NFC tags around your house configured for Home Assistant:
1. Open the OurHome Android app.
2. Scan the physical tag. The app reads the Home Assistant URI and extracts the tag UUID.
3. If the tag isn't linked yet, choose what it's for (new item, existing item, or room). If it is (for example you mapped it earlier for Home Assistant), it already works.
4. If you want the tag to trigger OurHome directly, tap **Write tag for Our Home**. If you prefer to keep scanning through Home Assistant, leave the tag as-is and configure the Home Assistant webhook.

---

## API & webhook specifications

OurHome provides dedicated REST endpoints for reading, registering, and adjusting tags:

### 1. Tag lookup endpoint
Used by the Android app when an NFC tag is detected:
* **Endpoint**: `GET /api/nfc/lookup?tagId=<tagId>`
* **Authentication**: Signed-in session (the app's cookie).
* **Response**:
  ```json
  {
    "ok": true,
    "data": {
      "tagId": "04:2a:b1:9c:88:51",
      "tag": {
        "id": "cm7tag01...",
        "tagId": "04:2a:b1:9c:88:51",
        "label": "Paper Towels",
        "represents": "consumable",
        "scanAction": "notify",
        "item": {
          "id": "cm7item01...",
          "name": "Paper Towels"
        }
      },
      "item": {
        "id": "cm7item01...",
        "name": "Paper Towels",
        "unit": "rolls",
        "quantity": 4,
        "lowThreshold": 2,
        "isLow": false
      }
    }
  }
  ```

### 2. Tag setup endpoint
Used by the Android app to configure and bind a tag in one step:
* **Endpoint**: `POST /api/nfc/setup`
* **Authentication**: Session cookie.
* **Payload**: the `tagId`, an optional `label`, and **one** of `itemId` (existing item), `newItem` (name, unit, quantity, low threshold, place) or `roomId` (location tag). For example:
  ```json
  {
    "tagId": "04:2a:b1:9c:88:51",
    "label": "Paper Towels",
    "itemId": "cm7item01..."
  }
  ```
* The scan action and **Add to list** shopping list are saved separately, with `POST /api/nfc/tags/settings` (`tagId`, `scanAction`, `shoppingListId`, `roomId`).
* Scans from the app go to `POST /api/nfc/scans`; `GET /api/nfc/scans` is the scan history.

### 3. External webhook endpoint
Used by Home Assistant, physical Raspberry Pi scanners, or third-party webhooks:
* **Endpoint**: `POST /api/webhooks/nfc`
* **Authentication**: Bearer token (`Authorization: Bearer <token>`).
* **Payload**:
  ```json
  {
    "tagId": "04:2a:b1:9c:88:51",
    "amount": -1,
    "actor": "alex",
    "name": "Paper Towels"
  }
  ```
* **Auto-creation behavior**: If `tagId` is unknown and `name` is supplied, OurHome registers the tag, creates an inventory item with that name, and sets its starting quantity to `amount`. An unknown tag without `name` gets `404`. Full setup: [Home Assistant](Home-Assistant).

---

## Security & lock-screen privacy

Interacting with physical tags placed in shared household areas requires careful privacy protections:

* **Authentication required for mutations**: Tapping interactive action buttons on a notification (such as `-1` stock deduction or adding to a shopping list) requires device unlocking (`setAuthenticationRequired(true)`). Android prompts for fingerprint, face unlock, or PIN before the request is executed.
* **Lock-screen privacy**: When the phone is locked, the notification only says *Tag scanned* and *Unlock to see details*, not item names or counts.
* **Audit trail**: Every scan, from the app or the webhook, is recorded in the household `EventLog`, shows on the **Activity** page (credited to the person, or "System" for an unknown webhook `actor`), and appears in the app's **Recent scans**.

---

**Next:** [Instant Phone Alerts](Push-Notifications) · Back to [Home](Home)
