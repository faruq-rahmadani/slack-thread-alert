# Datadog

[← Back to README](../README.md)

Send Datadog monitor notifications to `POST /webhook/datadog`. Every alert cycle of a monitor (from the first
warning / alert until recovery) lives in one Slack thread, keyed by `$ALERT_CYCLE_KEY`.

- [Setup](#1-create-the-webhook)
- [Channel routing](#channel-routing)
- [Alert lifecycle](#alert-lifecycle)
- [Field mapping](#field-mapping)
- [Test it](#test-it)
- [Troubleshooting](#troubleshooting)

## 1. Create the webhook

**Integrations → Webhooks → New Webhook**

| Field   | Value                                           |
|---------|-------------------------------------------------|
| Name    | `Slack-Thread-Alert`                            |
| URL     | `https://<your-host>/webhook/datadog`           |
| Payload | the JSON below, with **Custom Payload** enabled |

```json
{
  "id": "$ID",
  "alert_id": "$ALERT_ID",
  "alert_cycle_key": "$ALERT_CYCLE_KEY",
  "aggreg_key": "$AGGREG_KEY",
  "alert_transition": "$ALERT_TRANSITION",
  "alert_type": "$ALERT_TYPE",
  "alert_priority": "$ALERT_PRIORITY",
  "alert_title": "$ALERT_TITLE",
  "alert_status": "$ALERT_STATUS",
  "alert_query": "$ALERT_QUERY",
  "alert_scope": "$ALERT_SCOPE",
  "event_type": "$EVENT_TYPE",
  "message": "$EVENT_MSG",
  "link": "$LINK",
  "snapshot": "$SNAPSHOT",
  "hostname": "$HOSTNAME",
  "tags": "$TAGS",
  "date": "$DATE",
  "last_updated": "$LAST_UPDATED",
  "org": {
    "id": "$ORG_ID",
    "name": "$ORG_NAME"
  }
}
```

One webhook serves every channel, the target channel comes from the monitor tags.

## 2. Configure the monitor

1. **Tags**: add `channel_id:<slack channel id>`, e.g. `channel_id:C0123ABCDEF`. This picks the Slack channel, see
   [Channel routing](#channel-routing).
2. **Message**: mention the webhook, e.g.

   ```
   {{#is_alert}}checkout-api returns too many errors.{{/is_alert}}
   {{#is_warning}}checkout-api error count is rising.{{/is_warning}}

   ## Related links
   - [APM service page](https://app.datadoghq.com/apm/services/checkout-api)
   - [Runbook](https://wiki.example.com/runbooks/checkout-api-5xx)

   @webhook-Slack-Thread-Alert
   ```

3. **Notify on recovery** (and warning / no data if wanted). Keep the `@webhook-…` mention outside
   `{{#is_alert}}`, otherwise Datadog never sends the recovery and the thread stays open.
4. Optional: set a **priority** (`P1`–`P5`), it is shown in the title as `[P1]`.

## Channel routing

The target channel is set **per monitor** with a Datadog **monitor tag** `channel_id:<slack channel id>`.
The webhook sends every tag in `$TAGS`, the service picks the `channel_id` one. No config change or redeploy is needed
to add a channel.

| Where | How |
|-------|-----|
| Monitor UI | **Monitors → edit monitor → Tags** (in the monitor's details / "Say what's happening" step): add `channel_id:C0123ABCDEF` |
| Many monitors at once | **Monitors → Manage Monitors** → select the monitors → **Edit Tags** |
| Terraform | `tags = ["team:payments", "channel_id:C0123ABCDEF"]` on `datadog_monitor` |
| API | `"tags": ["channel_id:C0123ABCDEF"]` in the monitor definition |

```hcl
resource "datadog_monitor" "checkout_api_errors" {
  name    = "checkout-api error rate high"
  type    = "metric alert"
  query   = "sum(last_5m):sum:trace.http.request.errors{env:production,service:checkout-api}.as_count() > 100"
  message = "checkout-api returns too many errors. @webhook-Slack-Thread-Alert"
  tags    = ["service:checkout-api", "channel_id:C0123ABCDEF"]

  monitor_thresholds {
    warning  = 80
    critical = 100
  }
}
```

Rules:

- Use the **channel ID** (`C0123ABCDEF`), not the name (`#alerts-checkout`). Datadog lowercases tags, the service
  upper-cases the ID back.
- **One channel per monitor.** If several `channel_id` tags are present, the first one is used. To send one alert to
  several channels, duplicate the monitor or let Slack forward it.
- Keep `channel_id` as a **monitor tag only**. Do not use it as a host, metric or service tag, those tags can also
  end up in `$TAGS` and route the alert to an unexpected channel.
- The bot must be in the channel (`/invite @Alert`), or have the `chat:write.public` scope for public channels.
- Moving a monitor to another channel takes effect on the next alert cycle. An open thread stays in its original
  channel until it resolves.
- No `channel_id` tag → the webhook responds `400 invalid alert: slack channel id is required` and nothing is posted.

## Alert lifecycle

Example: a monitor on `checkout-api` errors with warning `> 80` and alert `> 100`.

### Open: first event of a cycle

10:00, the error count crosses the warning threshold. A new parent message is posted, the event detail is the first
reply in its thread.

![Datadog open](images/datadog-1-open.png)

### Update: the alert changes state

10:03, the error count crosses the alert threshold. The **same** parent message is edited: status, color, summary and
graph follow the latest event, `Started` stays at the first event. The ALERT detail is added to the thread.
The same happens for `Re-Triggered`, `Renotify`, `Warn` and `No Data`.

![Datadog update](images/datadog-2-update.png)

### Resolve: the monitor recovers

10:12, the monitor recovers. The parent turns green with the total duration, the recovery detail is replied and the
thread is closed. The next trigger of this monitor opens a new thread.

![Datadog resolve](images/datadog-3-resolve.png)

### Full thread

Every event of the cycle, in order:

![Datadog thread](images/datadog-thread.png)

### Other cases

| Case | What happens |
|------|--------------|
| Datadog retries an event (same `$ID` within 1 hour) | Skipped, responds `200` |
| Recovery arrives but the thread is unknown (restart, older than 7 days) | A standalone ✅ RESOLVED parent is posted with the detail reply |
| Multi alert monitor (one alert per host / group) | Each group has its own `$ALERT_CYCLE_KEY`, so its own thread |

## Field mapping

| Slack                | Payload field                    | Notes                                             |
|----------------------|----------------------------------|---------------------------------------------------|
| Status / color       | `alert_transition`               | see the status table in the README                |
| Title                | `alert_priority` + `alert_title` | `[P1] checkout-api error rate high`               |
| Summary line         | `alert_status`                   | `… was > 100.0 in total during the last 5m.`      |
| Started              | `date` of the first event        | epoch ms, shown in the reader's timezone          |
| Scope / Host         | `alert_scope` / `hostname`       | hidden when empty                                 |
| Graph                | `snapshot`                       | parent shows the latest one                       |
| Detail message       | `message`                        | `@mentions` and Datadog's auto link list removed  |
| Query                | `alert_query`                    | detail reply only                                 |
| View event / Monitor | `link` / `alert_id`              | monitor link uses the same Datadog site as `link` |
| Footer               | `org.name`                       |                                                   |
| Thread key           | `alert_cycle_key`                | `datadog:<alert_cycle_key>`                       |
| Dedup key            | `id`                             | retries within 1 hour are skipped                 |

## Test it

**Monitors → your monitor → Test Notifications**, or replay the lifecycle by hand. Every event needs a new `id`,
the same `alert_cycle_key` keeps them in one thread:

```sh
send() { # $1 = event id, $2 = transition, $3 = status line
  curl -s -X POST localhost:3000/webhook/datadog -H 'Content-Type: application/json' -d '{
    "id": "'"$1"'",
    "alert_id": "123456",
    "alert_cycle_key": "test-cycle-1",
    "alert_transition": "'"$2"'",
    "alert_priority": "P1",
    "alert_title": "checkout-api error rate high",
    "alert_status": "'"$3"'",
    "alert_scope": "env:production,service:checkout-api",
    "link": "https://app.datadoghq.com/event/event?id='"$1"'",
    "tags": "env:production,channel_id:c0123abcdef",
    "date": "'"$(($(date +%s) * 1000))"'",
    "org": {"name": "Acme"}
  }'; echo
}

send 1001 "Warn"      "errors was > 80.0 in total during the last 5m."    # open
send 1002 "Triggered" "errors was > 100.0 in total during the last 5m."   # update
send 1003 "Recovered" "errors was <= 80.0 in total during the last 5m."   # resolve
```

## Troubleshooting

| Response / symptom                                | Cause                                                                     |
|---------------------------------------------------|---------------------------------------------------------------------------|
| `400 invalid alert: slack channel id is required` | monitor has no `channel_id:…` tag, or `tags` missing in the payload       |
| `400 invalid alert: thread key is required`       | `alert_cycle_key` missing in the payload                                  |
| `500 … not_in_channel`                            | invite the bot to the channel, or add the `chat:write.public` scope       |
| `500 … channel_not_found`                         | wrong channel ID, or a private channel the bot is not in                  |
| Every event opens a new thread                    | service restarted or runs with more than one replica                      |
| Thread never turns green                          | recovery notification disabled, or webhook mention inside `{{#is_alert}}` |
