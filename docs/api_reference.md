# ChorusCert API Reference

**Version:** 2.3.1 (last updated 2026-05-14 by me, blame me if something's wrong)
**Base URL:** `https://api.choruscert.io/v2`

---

> ⚠️ v1 is deprecated as of 2026-01-01. It still works because Marcus refuses to take it down until "after Easter season." It will be removed eventually. Don't build on v1.

---

## Authentication

All requests require a Bearer token in the Authorization header. Get your token from the dashboard. Don't hardcode it. I say this knowing full well that I hardcoded ours in three places.

```
Authorization: Bearer <your_api_token>
```

Tokens expire after 90 days. We'll add refresh tokens eventually (TODO: add refresh tokens, see ticket #CR-2291 — Fatima's been asking since February).

### Test credentials

For sandbox testing only. These will stop working whenever Dmitri rotates them, which he does randomly with no warning.

```
sandbox_token: cc_sandbox_t0k_9xWqB2mP4rK7vJ3nL8dF5hA0cE6gI1yT
```

---

## Rate Limits

- **Free tier:** 100 req/min
- **Pro tier:** 1,000 req/min
- **Enterprise:** unlimited (it's not actually unlimited, the real cap is 50,000/min but we don't advertise that — don't tell anyone)

Rate limit headers are returned on every response:

```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 847
X-RateLimit-Reset: 1748910234
```

847 is a weirdly common number I keep seeing in logs. Haven't investigated. Probably fine.

---

## Endpoints

### Songs

#### `GET /songs`

Returns all songs in the organization's library. Paginated.

**Query params:**

| Param | Type | Default | Notes |
|---|---|---|---|
| `page` | int | 1 | |
| `per_page` | int | 25 | max 100 |
| `search` | string | — | searches title and CCLI number |
| `license_status` | string | — | `valid`, `expired`, `pending`, `unknown` |
| `sort` | string | `title_asc` | see sort options below |

**Sort options:** `title_asc`, `title_desc`, `last_used_asc`, `last_used_desc`, `ccli_number_asc`

There's no `last_added` sort yet. I know. It's on the list. #441.

**Example response:**

```json
{
  "data": [
    {
      "id": "song_a1b2c3d4e5f6",
      "title": "How Great Is Our God",
      "ccli_number": "4348399",
      "authors": ["Chris Tomlin", "Jesse Reeves", "Ed Cash"],
      "license_status": "valid",
      "license_expires_at": "2027-01-31T00:00:00Z",
      "last_reported_at": "2026-05-11T09:14:22Z",
      "tags": ["worship", "opener"]
    }
  ],
  "meta": {
    "total": 312,
    "page": 1,
    "per_page": 25
  }
}
```

---

#### `POST /songs`

Add a song to the library by CCLI number. We look it up from CCLI's database automatically.

**Request body:**

```json
{
  "ccli_number": "4348399",
  "tags": ["worship"]
}
```

If the CCLI number doesn't exist in the database, you get a 422. If CCLI's API is down (which happens — sorry, not our fault), you get a 503 with `"source": "ccli_upstream"` in the error body. Cache aggressively, their uptime is not our uptime.

**Response:** `201 Created` with the full song object.

---

#### `GET /songs/:id`

Gets a single song. Nothing complicated here.

---

#### `PATCH /songs/:id`

Update tags, internal notes, or custom fields. You cannot change the CCLI number — delete and re-add if you messed that up.

**Patchable fields:** `tags`, `notes`, `custom_fields`, `archived`

Setting `archived: true` hides the song from default listings but preserves all reporting history. This matters for audits. Don't hard-delete songs. Seriously.

---

#### `DELETE /songs/:id`

Hard delete. Gone. No recovery. Only available to org admins. We log this to an append-only audit table because someone at a church in Portland deleted their entire library by accident in 2025 and we had no recovery path. That was a bad week. The audit log doesn't help recovery but at least now we can tell them exactly what they did wrong.

---

### Reports

This is the core of what ChorusCert does. A "report" is a service setlist submitted to CCLI on behalf of your organization.

#### `POST /reports`

Submit a service report.

**Request body:**

```json
{
  "service_date": "2026-05-25",
  "service_type": "sunday_morning",
  "attendance": 247,
  "songs": [
    {
      "song_id": "song_a1b2c3d4e5f6",
      "times_performed": 1,
      "arrangement": "original"
    },
    {
      "song_id": "song_x9y8z7w6v5u4",
      "times_performed": 2,
      "arrangement": "key_of_g"
    }
  ],
  "notes": "Had a guest worship leader this week"
}
```

`attendance` is required because CCLI uses it for royalty calculations. If you genuinely don't know, put your average. This is a legal document. Please don't put 1. A church in Texas put 1 for two years. Their audit was not fun to read.

**Response:** `202 Accepted` — reports are queued for submission, not synchronous. Use the returned `report_id` to poll status.

```json
{
  "report_id": "rpt_2026_0525_k3mN7pQ2",
  "status": "queued",
  "estimated_submission_at": "2026-05-25T23:00:00Z"
}
```

Submissions go out at 11pm in the org's configured timezone. You cannot change this per-request right now. #JIRA-8827.

---

#### `GET /reports/:id`

Check status of a submitted report.

**Status values:**

| Status | Meaning |
|---|---|
| `queued` | Waiting for nightly submission window |
| `submitting` | Currently being sent to CCLI |
| `submitted` | Accepted by CCLI |
| `failed` | CCLI rejected it or we had a network error |
| `cancelled` | You cancelled it before submission |

If status is `failed`, the `error` field will have details. Most common failure: song isn't covered under your CCLI license tier. Check `/license` endpoint.

---

#### `GET /reports`

List all reports. Supports `?status=`, `?from=`, `?to=` filters. Date format is ISO 8601. Don't send me Unix timestamps. Je suis sérieux.

---

#### `DELETE /reports/:id`

Cancel a queued report. Only works if status is `queued`. Once it's `submitting` or `submitted`, it's gone — call CCLI directly if you need to retract a submission, there's no API for that on their end (as of writing this, May 2026, this has been the case since forever and I've given up asking).

---

### License

#### `GET /license`

Returns the organization's current CCLI license information.

**Response:**

```json
{
  "ccli_license_number": "11223344",
  "license_type": "Church Copyright License",
  "tier": "standard",
  "valid_from": "2026-01-01",
  "valid_through": "2026-12-31",
  "status": "active",
  "song_cap": null,
  "streaming_included": true,
  "podcast_included": false,
  "covered_song_count": 312,
  "last_synced_at": "2026-05-24T03:00:00Z"
}
```

`song_cap: null` means unlimited songs (standard for most tiers). We sync license data from CCLI nightly at 3am UTC. If the data looks stale, call `POST /license/sync` to force a refresh.

---

#### `POST /license/sync`

Forces a fresh pull from CCLI for license metadata. Rate limited to once per hour per org. Returns 429 if you hit this too fast.

---

### Organizations

#### `GET /org`

Returns your organization's ChorusCert account info. Name, tier, billing status, configured timezone, etc.

---

#### `PATCH /org`

Update org settings. Patchable fields: `display_name`, `timezone`, `default_service_type`, `notification_emails`.

`notification_emails` is an array of email addresses that get notified when reports succeed or fail. Keep this up to date. A lot of churches have their tech person leave and then nobody knows the reports stopped going through until their CCLI audit. We've seen this exact scenario five times. Five.

---

### Users

#### `GET /users`

List users in the org. Admins only.

#### `POST /users/invite`

Invite a user by email. They get an email with a signup link. Roles: `admin`, `worship_leader`, `read_only`.

#### `DELETE /users/:id`

Remove a user. Doesn't delete their historical reporting data — attribution is preserved for audit purposes.

---

### Webhooks

Configure webhooks to get notified about async events instead of polling.

#### `POST /webhooks`

```json
{
  "url": "https://your-app.example.com/hooks/choruscert",
  "events": ["report.submitted", "report.failed", "license.expiring_soon"],
  "secret": "your_signing_secret"
}
```

We sign webhook payloads with HMAC-SHA256. Validate the `X-ChorusCert-Signature` header. Please actually do this. I'll write better docs on verification eventually — for now look at `/examples/webhook-verification` in the repo.

**Available events:**

- `report.queued`
- `report.submitted`
- `report.failed`
- `license.expiring_soon` (fires 60 days before expiry)
- `license.expired`
- `song.added`
- `song.license_changed`
- `org.billing_failed`

#### `GET /webhooks`

List configured webhooks.

#### `DELETE /webhooks/:id`

Remove a webhook. Delivery in flight will still be attempted.

---

## WebSocket API

For real-time updates, connect to the WebSocket endpoint. Useful if you're building a live dashboard or want instant notification when a Sunday morning submission goes through.

**Endpoint:** `wss://ws.choruscert.io/v2/stream`

### Connection

Include your token in the initial handshake:

```json
{
  "type": "auth",
  "token": "your_api_token"
}
```

You'll get back:

```json
{
  "type": "auth_ok",
  "org_id": "org_k3mN7pQ2xR9",
  "connected_at": "2026-05-26T02:14:33Z"
}
```

If auth fails you get `auth_error` and the connection closes. No retries on our end.

### Subscribing to channels

```json
{
  "type": "subscribe",
  "channels": ["reports", "license"]
}
```

Available channels: `reports`, `license`, `songs`, `org`

### Message format

All messages have this shape:

```json
{
  "type": "event",
  "channel": "reports",
  "event": "report.submitted",
  "payload": { ... },
  "ts": 1748909673
}
```

### Keepalive

Send `{"type": "ping"}` and we'll respond `{"type": "pong"}`. We disconnect idle connections after 90 seconds. Send a ping every 30s. This is not optional, the load balancer is aggressive. Dmitri set the timeout and I haven't convinced him to change it. #CR-2281.

---

## Errors

Standard HTTP status codes. Error bodies look like:

```json
{
  "error": {
    "code": "song_not_licensed",
    "message": "Song 4348399 is not covered under your current CCLI license tier.",
    "docs": "https://docs.choruscert.io/errors/song_not_licensed"
  }
}
```

Common error codes:

| Code | HTTP | Notes |
|---|---|---|
| `unauthorized` | 401 | Token invalid or expired |
| `forbidden` | 403 | Valid token but wrong role |
| `not_found` | 404 | Resource doesn't exist or you don't have access |
| `validation_error` | 422 | Bad request shape — check `details` field |
| `song_not_licensed` | 422 | Self-explanatory. Check your CCLI tier |
| `report_already_submitted` | 409 | Can't modify a submitted report |
| `rate_limited` | 429 | Slow down |
| `ccli_upstream_error` | 503 | CCLI's problem, not ours |
| `internal_error` | 500 | Our problem. Please open a ticket |

---

## Pagination

All list endpoints use cursor-based pagination as of v2. (v1 used offset pagination which caused duplicate records during concurrent writes. C'est la vie.)

Response envelopes include:

```json
"meta": {
  "total": 312,
  "page": 1,
  "per_page": 25,
  "next_cursor": "cur_aGVsbG93b3JsZA==",
  "prev_cursor": null
}
```

Pass `?cursor=cur_aGVsbG93b3JsZA==` to get the next page. Cursors expire after 10 minutes. Don't cache them.

---

## Changelog

**v2.3.1 (2026-05-14)**
- Fixed `license_expires_at` returning UTC offset wrong for orgs in negative UTC zones. Nobody noticed for four months. Sorry, Australian churches.
- Added `podcast_included` field to license response

**v2.3.0 (2026-04-02)**
- WebSocket API now available
- Added `org.billing_failed` webhook event
- Deprecated `GET /songs/:id/status` (just use `GET /songs/:id`, the `license_status` field has been there since v2.1, idk why people kept using the old endpoint)

**v2.2.0 (2026-02-18)**
- Cursor-based pagination (the old `page` param still works for backward compat but don't use it)
- `streaming_included` added to license endpoint

---

*Having trouble? api-support@choruscert.io. Response time is usually same-day unless it's a Sunday, which, given who our customers are, is ironic.*