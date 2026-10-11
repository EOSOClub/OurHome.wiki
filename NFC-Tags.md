# 🏷️ NFC Tags

NFC tags are cheap stickers, cards or key fobs that a phone can read when you hold it close. OurHome links each tag to an inventory item or a room, so household members can use up or restock an item, add it to the shopping list, or open a room's tasks with a tap.

This page is for whoever sets tags up: which tags to buy, registering tags without scanning them, and tags from Home Assistant. For everyday scanning, and setting up a tag in the app, see [Scanning NFC Tags](Scanning-NFC-Tags).

---

### ⚡ At a glance

| | |
| --- | --- |
| **Which tags** | NTAG213, NTAG215 or NTAG216 stickers, cards or fobs. Anti-metal tags for metal surfaces. |
| **Easiest setup** | Scan the tag with the Android app. See [Setting up a tag](Scanning-NFC-Tags#setting-up-a-tag). |
| **Without scanning** | **Settings → NFC tags**, on the website or in the app (Head of House and Managers). |
| **What's written on a tag** | An address, `ourhome://tag/<id>`, plus a marker so Android always opens Our Home. |
| **Home Assistant tags** | Tags you already set up in Home Assistant keep working. |
| **Needs** | The Inventory feature turned on for your household. |

**On this page:** [Buying tags](#buying-tags) · [Registering a tag without scanning it](#registering-a-tag-without-scanning-it) · [Tags from Home Assistant](#tags-from-home-assistant) · [What's written on a tag](#whats-written-on-a-tag) · [For developers](#for-developers)

---

## Buying tags

<!-- IMAGE PLACEHOLDER: nfc-tag-hardware-types.png -->
> 📷 **Image Placeholder: `nfc-tag-hardware-types.png`**  
> *Overview of NFC tag form factors: 25mm adhesive stickers, anti-metal ferrite tags, water-resistant key fobs, and durable plastic cards.*

| Tag | Memory | Good for |
| --- | :---: | --- |
| **NTAG213** | 144 bytes | **Recommended.** Cheap, and plenty for OurHome: a tag written by the app needs about 75–95 bytes. |
| **NTAG215** | 504 bytes | Fine too. More room than OurHome needs. |
| **NTAG216** | 888 bytes | Works, but you're paying for space you won't use. |
| **MIFARE Classic** | | **Avoid.** Many Android phones can't read them. |

The app only runs out of room on an NTAG213 if a tag's id is very long (about 85 characters or more). It then says *This tag is too small*.

**Where to put them:**
- **Wood, plastic, glass, walls**: ordinary stickers work. Try under shelves, inside cupboard doors, or on storage boxes.
- **Metal** (fridges, metal shelving, tins): metal blocks ordinary tags. Buy **anti-metal** tags, which have a shielding layer on the sticky side.

---

## Registering a tag without scanning it

If you know a tag's id, you can link it without the phone, under **Settings → NFC tags**. That card is on the website and in the app (**⋮ → Settings → NFC tags**), for the Head of House and Managers, while Inventory is on.

<!-- IMAGE PLACEHOLDER: nfc-web-admin-tag-registry.png -->
> 📷 **Image Placeholder: `nfc-web-admin-tag-registry.png`**  
> *Web administration interface under Settings showing registered NFC tags, assigned labels, bound inventory items, and action modes.*

1. **Tag id**: the tag's id, for example the id Home Assistant reports, or one you choose like `pantry_coffee`.
2. **Label**: a friendly name, e.g. `Coffee shelf`.
3. **Inventory item**, or for a room tag, the room under **Opens room**.
4. **Represents**: **Location** for a room tag, or **Consumable** (the default) for an item. *Action*, *Maintenance point* and *Process* are also offered: they're only labels for your own use, and behave exactly like item tags.
5. Click **Map tag**. Mapping an id that already exists updates it.

Tags added this way have no scan action yet: they open the app until someone changes them in the app.

> [!WARNING]
> **Ids must match exactly.** A tag the app hasn't written yet is known by its chip id, written as `uid:` and the chip's serial number with no colons, e.g. `uid:042ab19c88510f`. An id typed as `04:2a:b1:9c:88:51` will never match a scan from the app. When in doubt, scan the tag with the app instead.

---

## Tags from Home Assistant

If you already have tags set up for Home Assistant, Our Home recognises them and keeps their links:

1. **Open the Our Home app first** (otherwise Home Assistant's app may grab the scan), then scan the tag.
2. If the tag isn't linked yet, choose what it's for, as for any [new tag](Scanning-NFC-Tags#setting-up-a-tag). If it's already linked (for example you mapped it for Home Assistant's webhook), it already works.
3. To make the tag always open Our Home, tap **Write tag for Our Home**. The app says *This tag still opens Home Assistant.* until you do. It keeps the same id, so its item stays linked.

After rewriting, the tag opens Our Home instead of Home Assistant. If you'd rather keep scanning through Home Assistant, leave the tag as it is and use the [Home Assistant webhook](Home-Assistant#3-direct-webhook-scanning-mode-legacy).

---

## What's written on a tag

When you tap **Write tag for Our Home**, the app writes two things to the tag:

1. **An address**: `ourhome://tag/<id>`, which tells the app which tag this is.
2. **An app marker** (an "Android Application Record") with your app's id, `com.eosoclub.ourhome` unless your server [uses its own](Push-Notifications#1-choose-your-app-id). This makes Android open Our Home directly, without asking which app to use.

```mermaid
flowchart TD
    Tap["📱 Phone taps tag"] --> Open{"Our Home app<br/>already open?"}
    Open -->|Yes| Sheet["The app takes the scan<br/>and shows the scan screen"]
    Open -->|No| Marker{"Our Home installed?"}
    Marker -->|Yes| Action["Our Home opens and runs the tag's scan action<br/>(scan screen or quick notification)"]
    Marker -->|No| Store["Android looks for the app in the Play Store,<br/>where it isn't listed"]
```

- A tag from **Home Assistant** holds `https://www.home-assistant.io/tag/<uuid>`. The app uses the `<uuid>` part as the tag's id.
- A tag with **nothing readable on it** is known by its chip id, `uid:<hex>`.
- If Our Home isn't installed, install it from your OurHome site's **Profile** page, not the Play Store.

---

## For developers

<details>
<summary>Tag roles, storage and API endpoints</summary>

### Tag roles (`represents`)

| Role | Linked to | Behaviour |
| --- | --- | --- |
| `location` | A room (`roomId`) | Opens the room in the app. The Home Assistant webhook refuses these (404), since they change no stock. |
| `consumable` | An inventory item | Use up, restock, or add to a shopping list. What the app's setup and webhook auto-registration create. |
| `action`, `maintenance_point`, `process` | An inventory item | Labels only; they behave like `consumable`. A tag with no `represents` value is stored as `action`. |

### Storage
Tags live in the `NfcTag` collection (`prisma/schema/models.prisma`), unique per household and `tagId`. Per-tag settings are JSON text in `config`:

```json
{ "itemId": "cm7a01b2c3d4e5f6", "scanAction": "notify", "shoppingListId": "cm7a98z7y6x5w4v3" }
```

`scanAction` is `open` (scan screen) or `notify` (quick notification).

### Endpoints used by the app (signed-in session)
- `GET /api/nfc/lookup?tagId=<tagId>`: the tag, its settings and its item (name, unit, quantity, low threshold, `isLow`).
- `POST /api/nfc/setup` (201): `tagId`, optional `label`, `scanAction` and `shoppingListId`, and **one** of `itemId` (existing item), `newItem` (name, unit, quantity, low threshold, place) or `roomId` (room tag).
- `POST /api/nfc/tags/settings`: later changes to `scanAction`, `shoppingListId` or a room tag's `roomId`.
- `POST /api/nfc/scans` records a scan; `GET /api/nfc/scans` is the scan history.

All `/api/nfc/*` endpoints are blocked while the household's Inventory feature is off. Adding to a list also needs the Shopping **Add** permission.

### Webhook (Home Assistant and other scanners)
`POST /api/webhooks/nfc`, with an integration token as `Authorization: Bearer <token>` or `x-ha-token: <token>`:

```json
{ "tagId": "uid:042ab19c88510f", "amount": -1, "actor": "alex", "name": "Paper Towels" }
```

If `tagId` is unknown and `name` is given, OurHome registers the tag as `consumable` and creates an item with that name, starting at `amount` (or `0` if `amount` is negative). An unknown tag without `name` gets a 404. An optional `note` is saved with the change. Full details: [Home Assistant](Home-Assistant).

### Audit trail
Every scan, from the app or the webhook, is recorded in the household's event log. It shows on the **Activity** page (credited to the person, or "System" when the webhook's `actor` matches no one) and in the app's **Recent scans**.

</details>

---

**Next:** [Instant Phone Alerts](Push-Notifications) · Back to [Home](Home)
