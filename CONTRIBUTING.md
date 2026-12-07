# Contributing

[← Back to README](README.md)

Contributions are welcome, the most common one is **adding a new alert source** (Grafana, Prometheus Alertmanager,
New Relic, Sentry, …). This guide covers what a source must provide, the code pattern to follow and the checklist for
the pull request.

- [Development setup](#development-setup)
- [Adding an alert source](#adding-an-alert-source)
  - [1. Check the source requirements](#1-check-the-source-requirements)
  - [2. Map the payload to `domain.Alert`](#2-map-the-payload-to-domainalert)
  - [3. Add the domain mapping](#3-add-the-domain-mapping)
  - [4. Add the controller and route](#4-add-the-controller-and-route)
  - [5. Add tests](#5-add-tests)
  - [6. Add the docs](#6-add-the-docs)
- [Conventions](#conventions)
- [Pull request checklist](#pull-request-checklist)

## Development setup

```sh
cp config.yaml.example config.yaml   # set a Slack bot token, see README
go run ./cmd/http
go test ./...
```

Use a test Slack channel and a test monitor / alert rule in the source while developing.

## Adding an alert source

The alert lifecycle (open, update, resolve) and the Slack layout are **source independent**. A new source only
translates its webhook payload into the common `domain.Alert`, everything after that is shared:

```
 source webhook ──▶ controller ──▶ <Source>Request.ToAlert() ──▶ alertUC.Handle() ──▶ Slack
                    (new)          (new)                          (shared, do not change)
```

### 1. Check the source requirements

Before writing code, check the source can send what the service needs.

| # | Requirement | Required | Why | Examples |
|---|-------------|----------|-----|----------|
| 1 | **Webhook on every state change** | yes | the service only reacts to incoming events, it never polls the source | HTTP `POST` with a JSON body (other formats need a custom decoder) |
| 2 | **Correlation ID** | yes | groups every event of the same alert into one thread, see below | Datadog `$ALERT_CYCLE_KEY`, Scalyr `#id#`, Grafana / Alertmanager `fingerprint` |
| 3 | **Resolve notification** | strongly recommended | closes the thread and turns the parent green. Without it a thread stays open for 7 days | Datadog `Recovered`, Scalyr `webhook-resolve`, Grafana `status: resolved` |
| 4 | **Status / state** | yes | decides the color and label (ALERT, WARNING, NO DATA, RESOLVED) | `Triggered`, `firing`, `resolved`, `Warn` |
| 5 | **Slack channel routing** | yes | one deployment serves every team, each alert says where it goes | a tag / label (`channel_id:C0123ABCDEF`), a body field, or a `?channel_id=` query parameter |
| 6 | **Event ID** | optional | skips duplicate deliveries when the source retries | Datadog `$ID`. Must be unique per event and the same on every retry of that event |
| 7 | **Event time** | optional | `Started` and the reply timestamps. Falls back to the time the webhook is received | Datadog `$DATE`, Grafana `startsAt` / `endsAt` |
| 8 | **Content** | optional | makes the message useful | title, summary, description, links, graph image URL, query, scope, host, priority |

#### The correlation ID

This is the most important part. It must be:

- **the same** for every event of one alert: the trigger, every update and the resolve. If the resolve carries a
  different ID, it opens a new thread instead of closing the old one.
- **different** for unrelated alerts. For multi-dimensional alerts (one alert per host, per service, …) it must be
  per group, otherwise `host:a` and `host:b` end up in the same thread.

| Source ID kind | Example | Behavior |
|----------------|---------|----------|
| Per alert cycle (best) | Datadog `$ALERT_CYCLE_KEY` | each trigger → resolve cycle is its own thread |
| Per alert group | Grafana / Alertmanager `fingerprint` (hash of the labels) | works the same, because the thread is deleted on resolve and the next trigger opens a new one |
| Per alert rule | Scalyr `#id#` | fine when the rule has a single dimension, not for multi-group rules |

If the source has no such ID, build one from stable fields (e.g. rule ID + sorted group labels). Never use a value
that changes between events, like a timestamp, the event ID or the current value.

### 2. Map the payload to `domain.Alert`

`domain.Alert` ([internal/domain/alert.go](internal/domain/alert.go)) is the only contract between a source and the
rest of the service.

| Field | Required | Shown in Slack as | Notes |
|-------|----------|-------------------|-------|
| `Source` | yes | footer (`datadog`, `scalyr`) | constant `Source<Name>` |
| `ThreadKey` | yes | - | `<source>:<correlation id>`, empty when the ID is missing so `Validate` rejects it |
| `Status` | yes | emoji, label and color | one of `AlertStatusTriggered`, `Warn`, `NoData`, `Recovered`, otherwise `"Unknown"` (grey) |
| `SlackChannelID` | yes | - | trimmed and upper-cased |
| `EventID` | no | - | enables duplicate skipping, leave empty if the source has no stable per-event ID |
| `EventTime` | no | `Started`, reply time | **when this event happened**, not when the cycle started. Use `time.Now()` if unknown |
| `Title` | no | headline | plain text |
| `Priority` | no | `[P1]` before the title | |
| `Summary` | no | first line of parent and replies | plain text, one line of what happened |
| `Message` | no | detail reply | Markdown, converted to Slack mrkdwn, truncated at ~2,900 characters |
| `Link` | no | `View event` | link to this event |
| `MonitorLink` | no | `Monitor` | link to the rule / monitor definition |
| `Snapshot` | no | graph image | must be a URL Slack can fetch without auth |
| `Query`, `Scope`, `Hostname`, `OrgName` | no | detail query, fields, footer | hidden when empty |

### 3. Add the domain mapping

`internal/domain/<source>_webhook.go`: a request struct matching the payload and a `ToAlert()` with small
`Get…` helpers. Example for Grafana Alerting (not implemented, for illustration):

```go
package domain

import (
	"strings"
	"time"
)

const SourceGrafana = "grafana"

// GrafanaAlertWebhookRequest is the payload of a Grafana Alerting webhook contact point.
// One request can hold several alerts of the same notification group.
type GrafanaAlertWebhookRequest struct {
	Alerts []GrafanaAlert `json:"alerts"`
}

type GrafanaAlert struct {
	Status       string            `json:"status"` // firing, resolved
	Fingerprint  string            `json:"fingerprint"`
	Labels       map[string]string `json:"labels"`
	Annotations  map[string]string `json:"annotations"`
	StartsAt     time.Time         `json:"startsAt"`
	EndsAt       time.Time         `json:"endsAt"`
	GeneratorURL string            `json:"generatorURL"`
	PanelURL     string            `json:"panelURL"`
}

func (a *GrafanaAlert) ToAlert() Alert {
	return Alert{
		Source:         SourceGrafana,
		ThreadKey:      a.GetThreadKey(),
		Status:         a.GetAlertStatus(),
		Title:          a.Labels["alertname"],
		Summary:        a.Annotations["summary"],
		Message:        a.Annotations["description"],
		Link:           a.PanelURL,
		MonitorLink:    a.GeneratorURL,
		Priority:       a.Labels["priority"],
		EventTime:      a.GetEventTime(),
		SlackChannelID: strings.ToUpper(strings.TrimSpace(a.Labels["channel_id"])),
	}
}

// GetThreadKey uses the fingerprint, the same for every event of one alert group
func (a *GrafanaAlert) GetThreadKey() string {
	if a.Fingerprint == "" {
		return ""
	}
	return SourceGrafana + ":" + a.Fingerprint
}

func (a *GrafanaAlert) GetAlertStatus() AlertStatus {
	switch a.Status {
	case "firing":
		return AlertStatusTriggered
	case "resolved":
		return AlertStatusRecovered
	default:
		return "Unknown"
	}
}

// GetEventTime returns when this event happened: the end for a resolve, the start otherwise
func (a *GrafanaAlert) GetEventTime() time.Time {
	if a.Status == "resolved" && !a.EndsAt.IsZero() {
		return a.EndsAt
	}
	if a.StartsAt.IsZero() {
		return time.Now()
	}
	return a.StartsAt
}
```

### 4. Add the controller and route

`internal/delivery/http/controller/<source>.go`, following [datadog.go](internal/delivery/http/controller/datadog.go):

```go
// GrafanaAlertWebhook handles POST /webhook/grafana
func (ctrl *GrafanaController) GrafanaAlertWebhook(c echo.Context) error {
	var req domain.GrafanaAlertWebhookRequest
	if err := c.Bind(&req); err != nil {
		return c.JSON(http.StatusBadRequest, echo.Map{"message": "invalid payload"})
	}

	// A batched payload is handled alert by alert, each one has its own thread
	for _, a := range req.Alerts {
		alert := a.ToAlert()
		if err := ctrl.alertUC.Handle(c.Request().Context(), &alert); err != nil {
			if errors.Is(err, domain.ErrInvalidAlert) {
				return c.JSON(http.StatusBadRequest, echo.Map{"message": err.Error()})
			}
			return c.JSON(http.StatusInternalServerError, echo.Map{"message": err.Error()})
		}
	}

	return c.JSON(http.StatusOK, echo.Map{"message": "ok"})
}
```

Then wire it up:

- [controller.go](internal/delivery/http/controller/controller.go): add `GrafanaController` to `Controller` and
  `NewController`.
- [router.go](internal/delivery/http/router.go): `webhook.POST("/grafana", ctrl.GrafanaController.GrafanaAlertWebhook)`.

Source quirks belong in the controller or domain, never in the use case or the Slack repository. Existing examples:

| Quirk | Where it is handled |
|-------|---------------------|
| JSON body sent with a form content-type (Scalyr) | controller decodes the raw body with `json.Unmarshal` |
| Channel ID from a query parameter (Scalyr) | controller, body value wins |
| HTML-escaped values (Scalyr) | domain, `html.UnescapeString` |
| Notification noise in the message (Datadog `@mentions`, link list) | domain, `GetCleanMessage` |
| Several alerts in one request (Grafana, Alertmanager) | controller loops and calls `Handle` per alert |

### 5. Add tests

| File | What to test |
|------|--------------|
| `internal/domain/<source>_webhook_test.go` | `ToAlert` with a **real captured payload** (trimmed, secrets removed), every status mapping, same `ThreadKey` for trigger and resolve, missing correlation ID fails `Validate` |
| `internal/delivery/http/controller/<source>_test.go` | `200` on a valid payload, `400` on invalid JSON / missing channel / missing ID. Reuse `fakeAlertUC` from `scalyr_test.go` |

See [scalyr_webhook_test.go](internal/domain/scalyr_webhook_test.go) and
[scalyr_test.go](internal/delivery/http/controller/scalyr_test.go) for the pattern.

```sh
go test ./...
```

Then test end to end against a Slack test channel: trigger, update (if the source has it) and resolve should end up
in **one** thread with a green parent.

### 6. Add the docs

- `docs/<source>.md`, with the same sections as [docs/datadog.md](docs/datadog.md):
  Setup → Alert lifecycle (screenshots of open / update / resolve) → Field mapping → Test it → Troubleshooting.
- A row in the **Alert sources** table of the [README](README.md), and the status mapping in its status table.
- Screenshots in `docs/images/<source>-*.png`. Use a test channel and fake data, no internal names, hosts or
  customer data.

## Conventions

- Keep the layering: `delivery` (HTTP) → `usecase` (lifecycle) → `repository` (Slack, storage). `domain` has no
  dependencies on the other layers.
- `ThreadKey` is always prefixed with the source name, so IDs from different sources never collide.
- Return `400` for payloads that will never succeed (`domain.ErrInvalidAlert`) and `500` for temporary failures, so
  sources that retry on 5xx retry only what can succeed.
- Do not escape Slack characters in the domain, the Slack repository does it.
- Comments explain *why*, short, in English.
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/), e.g.
  `feat(webhook): add grafana alert webhook support`.

## Pull request checklist

- [ ] Source provides a webhook per state change, a stable correlation ID and a resolve notification
- [ ] `domain/<source>_webhook.go` with `ToAlert()`, `ThreadKey` prefixed with the source name
- [ ] Controller, `controller.go` and `router.go` updated
- [ ] Domain and controller tests with a real captured payload, `go test ./...` passes
- [ ] Tested end to end: open → (update) → resolve in one Slack thread
- [ ] `docs/<source>.md` with screenshots, README alert source table updated
- [ ] No secrets, tokens or internal data in payload samples and screenshots
