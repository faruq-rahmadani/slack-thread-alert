# Scalyr

[← Back to README](../README.md)

Send Scalyr (DataSet) alert notifications to `POST /webhook/scalyr`. The trigger and the resolve of an alert share
one Slack thread, keyed by the Scalyr alert ID (`#id#`). The trigger reply includes the last matching log lines.

- [Setup](#1-add-the-webhooks-to-the-alert)
- [Channel routing](#channel-routing)
- [Alert lifecycle](#alert-lifecycle)
- [Field mapping](#field-mapping)
- [Test it](#test-it)
- [Troubleshooting](#troubleshooting)

## 1. Add the webhooks to the alert

Scalyr needs a `webhook-trigger` **and** a `webhook-resolve` entry. Put both in the alert's notification
(email) field, one per line, replacing `<your-host>` and the `channel_id` (see [Channel routing](#channel-routing)):

```
webhook-trigger:POST https://<your-host>/webhook/scalyr&content-type=application/json&body={"status":"triggered","channel_id":"C0123ABCDEF","alert_id":"#id#","alert_name":"#title#","alert_description":"#description#","link_to_alert":"#link#","alert_trigger":"#trigger#","last_log_lines":"#lastLogLines#"}
webhook-resolve:POST https://<your-host>/webhook/scalyr&content-type=application/json&body={"status":"resolved","channel_id":"C0123ABCDEF","alert_id":"#id#","alert_name":"#title#","alert_description":"#description#","link_to_alert":"#link#","alert_trigger":"#trigger#"}
```

| Variable         | Meaning                                   | Payload field       |
|------------------|-------------------------------------------|---------------------|
| `#id#`           | Scalyr alert identifier                   | `alert_id`          |
| `#title#`        | first line of the alert description       | `alert_name`        |
| `#description#`  | full alert description                    | `alert_description` |
| `#link#`         | link to the alert in Scalyr               | `link_to_alert`     |
| `#trigger#`      | the alert trigger query                   | `alert_trigger`     |
| `#lastLogLines#` | last matching log lines, **trigger only** | `last_log_lines`    |

Notes:

- `alert_id` must be the same in trigger and resolve, otherwise the resolve opens a new thread.
- `&content-type=application/json` is optional: without it Scalyr sends `application/x-www-form-urlencoded`, the body
  is still decoded as JSON.
- `status` is optional. Without it, an event with log lines is treated as triggered, without log lines as resolved.
- Scalyr HTML-escapes the values (`&quot;`, `&gt;`, `<br>`), the service unescapes them before posting.

## 2. Write a useful description

The first line becomes the Slack title, the rest is shown in the detail reply. A team prefix and a hint for the
on-call engineer work well:

```
[payments] checkout-api HTTP 5xx per 1 min
checkout-api returns 5xx. Check the database connection pool and the payment gateway status.
```

## Channel routing

Scalyr has no tags on alerts, so the target channel is written **in the webhook itself**, as `channel_id` in the
body. Every alert (or group of alerts) carries the webhook with its own channel ID.

| Option | Example | Notes |
|--------|---------|-------|
| Body field (recommended) | `body={…,"channel_id":"C0123ABCDEF",…}` | as in the template above |
| Query parameter | `https://<your-host>/webhook/scalyr?channel_id=C0123ABCDEF&content-type=…` | the body wins when both are set |

Where to put the webhook:

| Where | When |
|-------|------|
| The alert's notification (email) field in the **Alerts** page | one alert, or a few alerts |
| `alertAddress` of an **alert group** in the `/scalyr/alerts` configuration file | many alerts going to the same channel: set it once on the group |

Example `/scalyr/alerts` with one group per team channel (webhooks shortened, use the full template from
[step 1](#1-add-the-webhooks-to-the-alert)):

```js
{
  alerts: [
    {
      // every alert in this group goes to #alerts-checkout
      alertAddress: "webhook-trigger:POST https://<your-host>/webhook/scalyr&content-type=application/json&body={\"status\":\"triggered\",\"channel_id\":\"C0123ABCDEF\",…}, webhook-resolve:POST …",
      alerts: [
        { trigger: "count:1 minutes(service = 'checkout-api' status >= 500) > 0", description: "[payments] checkout-api HTTP 5xx per 1 min" },
        { trigger: "count:5 minutes(service = 'checkout-worker' severity >= 5) > 10", description: "[payments] checkout-worker errors" }
      ]
    },
    {
      // every alert in this group goes to #alerts-search
      alertAddress: "webhook-trigger:POST https://<your-host>/webhook/scalyr&content-type=application/json&body={\"status\":\"triggered\",\"channel_id\":\"C0456GHIJKL\",…}, webhook-resolve:POST …",
      alerts: [
        { trigger: "count:1 minutes(service = 'search-api' status >= 500) > 0", description: "[search] search-api HTTP 5xx per 1 min" }
      ]
    }
  ]
}
```

Rules:

- Use the **channel ID** (`C0123ABCDEF`), not the name. It is upper-cased by the service.
- Use the **same** `channel_id` in `webhook-trigger` and `webhook-resolve`. The resolve goes to the thread's original
  channel anyway, but a mismatch is confusing to maintain.
- The bot must be in the channel (`/invite @Alert`), or have the `chat:write.public` scope for public channels.
- No `channel_id` in body or query → the webhook responds `400 invalid alert: slack channel id is required`.

## Alert lifecycle

Example: an alert on `checkout-api` 5xx responses, counted per minute.

### Open: the alert triggers

10:20, `webhook-trigger` fires. A new parent message is posted, the detail with the last log lines is the first
reply in its thread.

![Scalyr open](images/scalyr-1-open.png)

### Resolve: the alert resolves

10:28, `webhook-resolve` fires. The parent turns green with the total duration, the resolve detail is replied and the
thread is closed. The next trigger of this alert opens a new thread.

![Scalyr resolve](images/scalyr-2-resolve.png)

### Full thread

![Scalyr thread](images/scalyr-thread.png)

### Other cases

| Case | What happens |
|------|--------------|
| Trigger fires again while the thread is open | Parent is updated, the new trigger is added as a reply |
| Resolve arrives but the thread is unknown (restart, older than 7 days) | A standalone ✅ RESOLVED parent is posted with the detail reply |
| Alert never resolves | Thread is kept for 7 days, then the next trigger opens a new one |

Scalyr has no warning level, so the parent is either 🔴 ALERT or ✅ RESOLVED. `Started` is the time the trigger is
received, Scalyr sends no event time.

## Field mapping

| Slack              | Payload field                         | Notes                                             |
|--------------------|---------------------------------------|---------------------------------------------------|
| Status / color     | `status`                              | `triggered` → 🔴 ALERT, `resolved` → ✅ RESOLVED  |
| Title              | `alert_name`                          |                                                   |
| Summary line       | `alert_trigger`                       | the trigger query                                 |
| Detail message     | `alert_description`, `last_log_lines` | description hidden when equal to the title        |
| Last log lines     | `last_log_lines`                      | one event per line, truncated at 2,500 characters |
| Monitor link       | `link_to_alert`                       |                                                   |
| Started / Duration | time the trigger is received          |                                                   |
| Thread key         | `alert_id`                            | `scalyr:<alert_id>`                               |

Scalyr has no graph snapshot, scope or host, so those parts are not shown.

## Test it

```sh
# open
curl -X POST 'localhost:3000/webhook/scalyr?channel_id=C0123ABCDEF' \
  -H 'Content-Type: application/json' \
  -d '{
    "status": "triggered",
    "alert_id": "test-alert-1",
    "alert_name": "[payments] checkout-api HTTP 5xx per 1 min",
    "alert_description": "checkout-api returns 5xx.",
    "link_to_alert": "https://app.scalyr.com/alert?id=test-alert-1",
    "alert_trigger": "count:1 minutes(service = &quot;checkout-api&quot; status &gt;= 500) &gt; 0",
    "last_log_lines": "<br>checkout-api-7c9f4 - {&quot;path&quot;:&quot;/v1/orders&quot;,&quot;status&quot;:500}"
  }'

# resolve
curl -X POST 'localhost:3000/webhook/scalyr?channel_id=C0123ABCDEF' \
  -H 'Content-Type: application/json' \
  -d '{
    "status": "resolved",
    "alert_id": "test-alert-1",
    "alert_name": "[payments] checkout-api HTTP 5xx per 1 min",
    "alert_trigger": "count:1 minutes(service = &quot;checkout-api&quot; status &gt;= 500) &gt; 0"
  }'
```

## Troubleshooting

| Response / symptom                                | Cause                                                                     |
|---------------------------------------------------|---------------------------------------------------------------------------|
| `400 invalid payload`                             | body is not valid JSON, check quotes in the webhook template              |
| `400 invalid alert: slack channel id is required` | no `channel_id` in the body or query                                      |
| `400 invalid alert: thread key is required`       | `alert_id` missing, check `#id#` in the template                          |
| `500 … not_in_channel`                            | invite the bot to the channel, or add the `chat:write.public` scope       |
| Resolve creates a new message                     | `alert_id` differs between trigger and resolve, or the service restarted  |
| Thread never turns green                          | `webhook-resolve` entry missing                                           |
