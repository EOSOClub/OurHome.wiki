# 🏠 Home Assistant Integration

Connect OurHome to your [Home Assistant](https://www.home-assistant.io/) smart home system. You can display live inventory counts and low-stock alerts on your wall dashboards, or route physical NFC scanner events through Home Assistant into OurHome.

Home Assistant can talk to OurHome directly over your home network, so no cloud account or port forwarding is needed. Ready-made config files live in the OurHome repository's [`HomeAssistant/`](https://github.com/EOSOClub/OurHome/tree/main/HomeAssistant) folder (`display.yaml` and `automation.yml`).

---

### ⚡ At a glance

| Attribute | Details |
| --- | --- |
| **Recommended architecture** | **Display-only mode**: Scan tags via the OurHome Android app; let Home Assistant poll the feed to show stock levels. |
| **Alternative mode** | **Direct webhook scanning**: Scan tags through Home Assistant and POST signed quantity changes to OurHome. |
| **Authentication** | Bearer token (`Authorization: Bearer <token>`) created in OurHome Settings. |
| **Read feed endpoint** | `GET /api/integrations/inventory` (JSON payload with low counts, item list, and item slugs). |
| **Webhook endpoint** | `POST /api/webhooks/nfc` (signed deltas: negative removes stock, positive adds). |
| **Network scope** | Direct LAN communication (e.g., `http://192.168.1.50:3000` or local container host). |
| **Default poll interval** | 300 seconds (5 minutes) for dashboard REST sensors. |

**On this page:** [Architecture & data flow](#architecture--data-flow) · [Integration modes: Which should you use?](#integration-modes-which-should-you-use) · [1. Create an integration token](#1-create-an-integration-token) · [2. Display-only mode (Recommended)](#2-display-only-mode-recommended) · [3. Direct webhook scanning mode (Legacy)](#3-direct-webhook-scanning-mode-legacy) · [4. Verification & testing](#4-verification--testing) · [Troubleshooting](#troubleshooting)

---

## Architecture & data flow

<!-- IMAGE PLACEHOLDER: ha-inventory-dashboard-card.png -->
> 📷 **Image Placeholder: `ha-inventory-dashboard-card.png`**  
> *Lovelace dashboard showing the OurHome low-stock alert summary and itemized inventory status card.*

```mermaid
flowchart TD
    subgraph OurHome["⚡ OurHome Server (LAN)"]
        DB[("🍃 MongoDB Database")]
        API["REST Endpoint<br/>GET /api/integrations/inventory"]
        Webhook["Webhook Endpoint<br/>POST /api/webhooks/nfc"]
        DB <--> API
        Webhook --> DB
    end

    subgraph DisplayMode["Recommended: Display-Only Mode"]
        HARest["Home Assistant REST Sensor<br/>(300s polling)"] -->|Bearer Token| API
        HARest --> Lovelace["Lovelace Dashboard<br/>• Low items badge<br/>• Inventory list card<br/>• Per-item entity gauges"]
    end

    subgraph WebhookMode["Alternative: HA Tag Scanners"]
        NFC["Physical NFC Tag / Reader"] -->|Scan Event| HAAuto["Home Assistant Automation"]
        HAAuto -->|Actionable Notification| Phone["Companion App Prompt<br/>'Enter amount'"]
        Phone -->|Signed Delta| HARestCmd["rest_command.inventory_scan"]
        HARestCmd -->|JSON Payload| Webhook
    end
```

---

## Integration modes: Which should you use?

| Feature | Display-Only Mode (Recommended) | Direct Webhook Scanning (Legacy) |
| --- | --- | --- |
| **Primary purpose** | Present inventory levels on dashboards, touch panels, and e-ink displays. | Use Home Assistant tags and automations to adjust inventory quantities. |
| **How scans happen** | Scanned directly inside the [OurHome Android App](Scanning-NFC-Tags). | Scanned via Home Assistant companion app or hardware tag readers. |
| **Configuration complexity** | Simple: one REST sensor block in Home Assistant `configuration.yaml`. | Advanced: requires `rest_command`, custom automations, and device mapping. |
| **New item setup** | Bind tags directly inside the OurHome app or web interface. | Requires editing tag triggers and template dictionaries in Home Assistant. |
| **Stock editing** | Read-only. Never modifies database records. | Read-write. Adjusts inventory quantities via API calls. |

---

## 1. Create an integration token

Before configuring Home Assistant, generate a dedicated API bearer token in OurHome:

1. Sign in to OurHome as the Head of House or a Manager.
2. Go to **Settings** and tap **Home Assistant connection** to open it. The address to send scans to is at the top, with **Copy**.
3. Type a **Connection name** (e.g. *Home Assistant (LAN)*) and click **Create token**.
4. Copy the token straight away with **Copy token**, then click **Done**.

One token works for both modes below, and only reaches your own household's stock. With it, Home Assistant can read your stock and, in webhook mode, change it (and create new items for new tags). To cut Home Assistant off, click the token's **bin** button and confirm **Revoke**. Every automation using that token stops working at once.

Good to know:
- Tokens keep working if your household turns the Inventory feature off, and the **Where people can sign in from** setting doesn't apply to them.
- If a server admin disables your household, the token stops working within about 30 seconds.

> [!WARNING]
> **Token security**: The token is shown only once. OurHome stores only a scrambled form of it (a SHA-256 hash), so it can't be shown again. If you lose it, revoke it and create a new one.

---

## 2. Display-only mode (Recommended)

In display-only mode, Home Assistant queries OurHome every 5 minutes (`scan_interval: 300`) to retrieve inventory levels, low-stock alerts, and individual item quantities.

### Step 1: Store the token in secrets

Open your Home Assistant `secrets.yaml` file and add your bearer token:

```yaml
# secrets.yaml
ourhome_inventory_token: "Bearer YOUR_ACTUAL_COPIED_TOKEN_HERE"
```

### Step 2: Configure the REST sensor

Add the following REST sensor definition to your Home Assistant `configuration.yaml`. Replace `http://192.168.1.50:3000` with the local LAN address or hostname of your OurHome instance:

```yaml
# configuration.yaml
rest:
  - resource: http://192.168.1.50:3000/api/integrations/inventory
    headers:
      Authorization: !secret ourhome_inventory_token
    scan_interval: 300 # Poll every 5 minutes
    sensor:
      # Aggregated sensor: low stock count with full inventory in attributes
      - name: "Inventory Low Items"
        unique_id: ourhome_inventory_low_items
        icon: mdi:package-variant
        value_template: "{{ value_json.data.lowCount }}"
        json_attributes_path: "$.data"
        json_attributes:
          - items
          - count
          - lowCount

      # Optional: Individual dedicated sensors for critical household staples
      # The key is the item name lowercased, with every run of spaces or
      # punctuation turned into one underscore ("Paper Towels" -> paper_towels,
      # "Kid's Shampoo" -> kid_s_shampoo)
      - name: "Paper Towels Stock"
        unique_id: ourhome_inventory_paper_towels
        icon: mdi:paper-roll
        unit_of_measurement: "rolls"
        value_template: "{{ value_json.data.items_by_slug.paper_towels.quantity | default(0) }}"

      - name: "Coffee Beans Stock"
        unique_id: ourhome_inventory_coffee_beans
        icon: mdi:coffee
        unit_of_measurement: "bags"
        value_template: "{{ value_json.data.items_by_slug.coffee_beans.quantity | default(0) }}"
```

Restart Home Assistant or go to **Developer Tools → YAML → Rest Entities** and click **Reload**.

> [!NOTE]
> The ready-made [`HomeAssistant/display.yaml`](https://github.com/EOSOClub/OurHome/tree/main/HomeAssistant) names its secret `ourhome_auth` instead of `ourhome_inventory_token`. Either works, as long as `secrets.yaml` uses the same name.

> [!NOTE]
> If two items' names give the same key (for example *Paper towels* and *paper-towels*), only one of them appears under `items_by_slug`. The `items` list always has every item. If you rename an item in OurHome, its key changes too, so update that sensor.

### Step 3: Add Lovelace dashboard cards

Once the sensor is populated, you can display your inventory using standard Lovelace cards without needing to update Home Assistant when new items are added to OurHome.

#### Card A: Dynamic inventory status list (Markdown card)
This card loops over all inventory items dynamically, highlighting items that have reached their low-stock threshold:

```yaml
type: markdown
title: Household Inventory
content: >-
  {% set items = state_attr('sensor.inventory_low_items', 'items') or [] %}
  {% if items | length == 0 %}
    No inventory items found.
  {% else %}
    | Status | Item | Quantity |
    | :---: | :--- | :---: |
    {% for i in items %}
    | {{ '⚠️' if i.is_low else '✅' }} | **{{ i.name }}** | {{ i.quantity }} {{ i.unit or '' }} |
    {% endfor %}
  {% endif %}
```

#### Card B: Glance badge for low-stock items
Add a visual summary card to your main dashboard view:

```yaml
type: glance
title: Stock Alerts
entities:
  - entity: sensor.inventory_low_items
    name: Items Needing Restock
  - entity: sensor.paper_towels_stock
    name: Paper Towels
  - entity: sensor.coffee_beans_stock
    name: Coffee Beans
```

---

## 3. Direct webhook scanning mode (Legacy)

<!-- IMAGE PLACEHOLDER: ha-actionable-notification-scan.png -->
> 📷 **Image Placeholder: `ha-actionable-notification-scan.png`**  
> *Home Assistant companion app notification prompt requesting the scan quantity delta.*

If you have dedicated NFC wall scanners or prefer scanning tags with the Home Assistant mobile companion app, Home Assistant can send stock changes to OurHome. This still works, but the [Our Home Android app](Scanning-NFC-Tags) is now the recommended way to scan: it needs no per-tag setup in Home Assistant.

Each tag must be linked to one inventory item in OurHome (**Settings → NFC tags**, using the tag id Home Assistant reports), unless you let OurHome register it on the first scan (see [below](#auto-registration-of-unknown-tags)).

### How quantity deltas work

When an NFC tag is scanned, Home Assistant prompts for a **signed delta**:
* **Negative numbers** (e.g., `-1`, `-2.5`): Deduct stock when taking items.
* **Positive numbers** (e.g., `2`, `6`): Add stock when replenishing items.
* **Zero or missing amount**: Rejected by validation (HTTP 422).
* Quantities in OurHome are clamped at `0` and never become negative.

### Step 1: Configure the REST command

Add the REST command to Home Assistant `configuration.yaml`:

```yaml
# configuration.yaml
rest_command:
  inventory_scan:
    url: "http://192.168.1.50:3000/api/webhooks/nfc"
    method: POST
    headers:
      Authorization: !secret ourhome_inventory_token
      Content-Type: "application/json"
    payload: >-
      {
        "tagId": "{{ tag_id }}",
        "amount": {{ amount }},
        "actor": "{{ actor }}",
        "name": "{{ name }}"
      }
```

### Step 2: Configure the actionable notification automation

Create a single automation in Home Assistant to handle all tag scans. When a tag is scanned, the user's phone receives an actionable notification with a text reply box for entering the quantity:

```yaml
# automations.yaml
alias: "OurHome: Inventory NFC Tag Scan"
description: "Prompt for inventory adjustment when a tag is scanned"
mode: parallel
max: 10
trigger:
  - platform: event
    event_type: tag_scanned
variables:
  # Map tag IDs to friendly item names for the notification prompt
  name_by_tag:
    "04:2a:b1:9c:88:51": "Paper Towels"
    "04:3c:d2:4e:90:52": "Coffee Beans"
  item_name: "{{ name_by_tag.get(trigger.event.data.tag_id, 'Inventory Item') }}"

  # Map phone device IDs to notification services and OurHome usernames
  notify_by_device:
    "a1b2c3d4e5f6": "notify.mobile_app_phone_alex"
    "f6e5d4c3b2a1": "notify.mobile_app_phone_sam"
  actor_by_device:
    "a1b2c3d4e5f6": "alex"
    "f6e5d4c3b2a1": "sam"

  target_notify: "{{ notify_by_device.get(trigger.event.data.device_id, 'notify.notify') }}"
  actor_username: "{{ actor_by_device.get(trigger.event.data.device_id, 'System') }}"

action:
  # Send an actionable notification requesting the adjustment amount
  - service: "{{ target_notify }}"
    data:
      title: "{{ item_name }}"
      message: "Enter quantity adjustment (use negative numbers to remove stock):"
      data:
        actions:
          - action: "INV_REPLY"
            title: "Enter amount"
            behavior: "textInput"
            textInputButtonTitle: "Apply"
            textInputPlaceholder: "-1, 2, 0.5"

  # Wait up to 2 minutes for the user's reply
  - wait_for_trigger:
      - platform: event
        event_type: mobile_app_notification_action
        event_data:
          action: "INV_REPLY"
    timeout: "00:02:00"
    continue_on_timeout: false

  # Dispatch the signed delta to OurHome
  - service: rest_command.inventory_scan
    data:
      tag_id: "{{ trigger.event.data.tag_id }}"
      amount: "{{ wait.trigger.event.data.reply_text | float }}"
      actor: "{{ actor_username }}"
      name: "{{ item_name }}"
```

### Auto-registration of unknown tags

The `name` field in the webhook payload allows zero-config registration for new physical tags:
* **First scan**: When OurHome receives a scan for a `tagId` that does not exist in the database, it checks whether `name` was supplied. If present, OurHome automatically creates a new inventory item with that name and binds the tag. The item starts at the scanned amount (or `0` if the amount was negative), with no unit and a low-stock level of `0`; set those on the [Inventory](Inventory) page.
* **Subsequent scans**: Once the tag is bound to an item, the `name` field is ignored and updates apply directly to the bound item.
* **Missing name on unknown tag**: If an unknown tag is scanned without a `name` parameter, the endpoint returns HTTP 404 to prevent rogue or misread tags from populating junk records.

---

## 4. Verification & testing

You can verify both endpoints directly from your LAN terminal using `curl`.

### Testing the read-only inventory feed

```bash
curl -X GET http://192.168.1.50:3000/api/integrations/inventory \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

Example response:
```json
{
  "ok": true,
  "data": {
    "count": 12,
    "lowCount": 2,
    "items_by_slug": {
      "paper_towels": {
        "id": "cm7a01...",
        "name": "Paper Towels",
        "unit": "rolls",
        "quantity": 1,
        "low_threshold": 2,
        "is_low": true,
        "updated_at": "2026-10-10T18:00:00.000Z"
      }
    },
    "items": [
      {
        "id": "cm7a01...",
        "name": "Paper Towels",
        "unit": "rolls",
        "quantity": 1,
        "low_threshold": 2,
        "is_low": true,
        "updated_at": "2026-10-10T18:00:00.000Z"
      }
    ]
  }
}
```

### Testing the webhook endpoint

```bash
curl -X POST http://192.168.1.50:3000/api/webhooks/nfc \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{"tagId": "04:2a:b1:9c:88:51", "amount": -1, "actor": "alex"}'
```

Successful responses return `{ "ok": true, "data": { ... } }` containing the updated inventory item. The change appears on the household **Activity** page and in the Android app's **Recent scans**, marked as coming from Home Assistant. It's credited to the member whose username matches `actor` (capitals don't matter), or to "System" if no one matches or `actor` is left out. Don't send an *empty* `actor` or `name` (`""`): OurHome rejects it with a 422. Leave the field out instead.

<details>
<summary>More webhook details (for developers)</summary>

- The token can also be sent as an `x-ha-token: <token>` header instead of `Authorization: Bearer <token>`.
- An optional `note` field (up to 500 characters) is saved with the change.
- Errors come back as `{ "ok": false, "error": { "message": "…", "details": … } }`.
- The webhook answers with the item's fields in camelCase (`lowThreshold`, `isLow`…), while the inventory feed uses snake_case (`low_threshold`, `is_low`…).
- There is no rate limit or caching on either endpoint.

</details>

### API response status codes

| HTTP Status | Meaning | Solution |
| :---: | --- | --- |
| **200 OK** | Adjustment applied successfully. Body contains updated item. | Expected successful outcome. |
| **401 Unauthorized** | "Missing token" or "Invalid token": no token was sent, it was revoked, or the household is disabled. | Verify the token in `secrets.yaml` matches the token generated in OurHome Settings. |
| **404 Not Found** | The tag is unknown and no `name` was sent, or it's a room (location) tag, which opens a room in the app and doesn't change stock. | Send a `name` to auto-register it, or link the tag to an item under **Settings → NFC tags**. |
| **422 Unprocessable** | Request validation failed (e.g. missing `amount`, an amount of `0`, an empty `actor`, or a body that isn't valid JSON). | Ensure the entered reply is a valid non-zero number. |
| **500 Server error** | Rare: several scans changed the same item at the same moment. | Scan again. |

---

## Troubleshooting

### Sensor reports "Unavailable" in Home Assistant
1. Check OurHome answers from the machine running Home Assistant, using the same address and token:
   ```bash
   curl http://192.168.1.50:3000/api/integrations/inventory -H "Authorization: Bearer YOUR_TOKEN_HERE"
   ```
   You should get JSON starting with `{"ok":true`. A `401` means the token is wrong or revoked; no answer at all means the address, port or a firewall is the problem.
2. Confirm the token header format in Home Assistant `secrets.yaml` includes the word `Bearer` followed by a single space and your token:
   ```yaml
   ourhome_inventory_token: "Bearer e9b2..."
   ```
3. Check Home Assistant logs under **Settings → System → Logs** for HTTP connection timeout errors.

### Notification reply does not apply changes
1. In Home Assistant **Developer Tools → Events**, listen for `mobile_app_notification_action` while responding to the notification.
2. Verify the action name in the listener matches `INV_REPLY`.
3. Check that the reply text parses cleanly to a floating-point number. Non-numeric replies cause the automation template filter `| float` to evaluate to `0.0`, resulting in an HTTP 422 error from OurHome.

---

**Next:** [NFC Tags](NFC-Tags) · Back to [Home](Home)
