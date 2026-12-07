# slack-thread-alert

Turns noisy monitoring alerts into **one Slack thread per alert cycle**.

Instead of a new channel message for every state change (warning → alert → resolved …), the service posts a single
parent message that always shows the **latest status**, and puts every event as a reply in its thread. When the
alert resolves, the parent message turns green and the thread is closed.

![One message per alert cycle](docs/images/channel-overview.png)

## Alert sources

An **alert source** is any monitoring / observability tool that sends alert notifications by webhook. Each source has
its own endpoint that maps its payload to a common alert model, so the Slack behavior is the same for every source.

| Alert source | Endpoint                | Status          | Setup guide                        |
|--------------|-------------------------|-----------------|------------------------------------|
| Datadog      | `POST /webhook/datadog` | ✅ supported    | [docs/datadog.md](docs/datadog.md) |
| Scalyr       | `POST /webhook/scalyr`  | ✅ supported    | [docs/scalyr.md](docs/scalyr.md)   |
| Others       | -                       | not implemented | see [CONTRIBUTING.md](CONTRIBUTING.md#adding-an-alert-source) |

## How it works

```
 alert source            webhook
 (Datadog, Scalyr, …) ─────────────▶ slack-thread-alert ─────▶ Slack
```

Events are grouped into an **alert cycle** by a thread key from the source (Datadog `$ALERT_CYCLE_KEY`, Scalyr `#id#`).
Each cycle has:

- **Parent message (summary)**: status, title with priority, one-line summary, started time, duration
  (`just started` / `ongoing for 11m` / `resolved after 12m`), scope, host, latest graph and links.
  It is **edited in place** on every event, so the channel always shows the current state.
- **Thread replies (detail)**: one reply per event with the full message, query, logs, graph and links.

| Status      | Color  | Datadog transitions                     | Scalyr status |
|-------------|--------|-----------------------------------------|---------------|
| 🔴 ALERT    | red    | `Triggered`, `Re-Triggered`, `Renotify` | `triggered`   |
| 🟠 WARNING  | yellow | `Warn`, `Re-Warn`                       | -             |
| ⚪ NO DATA  | grey   | `No Data`, `Re-No Data`                 | -             |
| ✅ RESOLVED | green  | `Recovered`                             | `resolved`    |

## Alert lifecycle

The same rules apply to every alert source. Screenshots per source: [Datadog](docs/datadog.md#alert-lifecycle),
[Scalyr](docs/scalyr.md#alert-lifecycle).

| Case | When | What happens in Slack |
|------|------|-----------------------|
| **Open** | first event of a cycle | New parent message is posted, the event detail is the first reply. Duration: `just started`. |
| **Update** | next event of an open cycle (warning, alert, re-notify, no data) | Parent is edited to the new status, color and graph. The event is added as a reply. Duration: `ongoing for …`. |
| **Resolve** | resolved event of an open cycle | Parent turns ✅ green with `resolved after …`, the resolve detail is replied, the thread is closed. |
| **Re-open** | the alert fires again after it resolved | A new cycle: a new parent message and thread. The old thread stays as history. |
| **Resolve without thread** | resolved event, but no open thread is known (service restarted, thread older than 7 days) | A standalone ✅ parent message is posted with the detail reply, nothing is kept. |
| **Duplicate** | the same event is delivered again (Datadog retry, same `$ID` within 1 hour) | Skipped, responds `200`. |
| **Slack error** | posting or editing in Slack fails | Responds `500`, the event is not marked as processed so the source retry is handled normally. |

## Channel routing

Each alert says which Slack channel it goes to, using the **channel ID** (`C0123ABCDEF`). One deployment serves every
team, adding a channel needs no config change.

| Alert source | Set the channel with | Guide |
|--------------|----------------------|-------|
| Datadog | monitor tag `channel_id:C0123ABCDEF` | [docs/datadog.md](docs/datadog.md#channel-routing) |
| Scalyr | `channel_id` in the webhook body (or `?channel_id=`), per alert or per alert group | [docs/scalyr.md](docs/scalyr.md#channel-routing) |

Find a channel ID: open the channel → click the channel name → **About** → bottom of the dialog. The bot must be a
member of the channel (`/invite @Alert`).

## Getting started

### 1. Create the Slack app

1. Create an app at <https://api.slack.com/apps> (from scratch), name it e.g. `Alert` and set an icon.
2. **OAuth & Permissions** → add the bot token scope `chat:write`
   (add `chat:write.public` to post to public channels without inviting the bot).
3. Install the app to the workspace and copy the **Bot User OAuth Token** (`xoxb-…`).
4. Invite the bot to each alert channel: `/invite @Alert`.
5. Get the channel ID: open the channel → channel name → **About** → bottom of the dialog (`C0123ABCDEF`).

### 2. Configure

```sh
cp config.yaml.example config.yaml
```

```yaml
client:
  slack:
    bot_token: "xoxb-your-bot-token"
```

| `ENV`                 | Config file                                  |
|-----------------------|----------------------------------------------|
| empty / `development` | `./config.yaml`                              |
| `production`          | `/etc/slack-thread-alert-config/config.yaml` |

### 3. Run

```sh
go run ./cmd/http
# configuration loaded: app=slack-thread-alert env=development port=3000 ...

curl localhost:3000/health
# {"message":"ok"}
```

The webhook endpoints must be reachable from the alert source (public URL or ingress).

### 4. Connect an alert source

- [Datadog](docs/datadog.md)
- [Scalyr](docs/scalyr.md)

## API

| Method | Path               | Description                                                      |
|--------|--------------------|------------------------------------------------------------------|
| `GET`  | `/health`          | Health check                                                     |
| `POST` | `/webhook/datadog` | Datadog webhook, channel from monitor tag `channel_id:…`         |
| `POST` | `/webhook/scalyr`  | Scalyr webhook, channel from body `channel_id` or `?channel_id=` |

| Code  | Meaning                                                                          |
|-------|----------------------------------------------------------------------------------|
| `200` | Processed, or skipped as a duplicate                                             |
| `400` | Invalid payload, missing thread key or channel ID. Retrying will not help        |
| `500` | Slack error. The source may retry, the event is not marked as processed          |

## Limitations

- Threads are stored **in memory**: they are lost on restart and not shared between instances, so run a **single
  replica**. After a restart, the next event of an ongoing alert opens a new thread.
- An open thread is kept for 7 days, for alerts that never resolve (e.g. log alerts).

## Development

```sh
go test ./...
```

```
cmd/http/                     entrypoint
internal/config/              config.yaml schema and loader
internal/delivery/http/       echo server, routes and webhook controllers
internal/domain/              Alert model, payload mapping per alert source
internal/usecase/alert/       alert lifecycle: open, update, resolve
internal/repository/slack/    Slack message layout (summary + detail)
internal/repository/memory/   in-memory thread and event store
```

### Adding an alert source

A new source needs a **webhook on every state change**, a **correlation ID** that is the same for every event of one
alert (trigger → update → resolve), a **status** and a **Slack channel ID**. It only maps its payload to
`domain.Alert`; the lifecycle and Slack layout are shared.

See [CONTRIBUTING.md](CONTRIBUTING.md#adding-an-alert-source) for the requirements, the code pattern and the pull
request checklist.
