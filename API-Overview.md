# API Overview

Every route lives under `/api/v1`, except the health probes. Routes are async and go
route -> service -> repository. The interactive reference is `/docs`, served in development only.
The original unversioned paths (`/issues`, `/admin/...`) are gone; both apps call only `/api/v1`.

## The response envelope

Every `/api/v1` response, success or error, uses one envelope:

```json
{
  "success": true,
  "data": { "id": "3f2c...", "status": "assigned" },
  "message": "",
  "errors": null,
  "request_id": "a1b2c3d4e5f6"
}
```

An error keeps the same shape with `success: false`. Each entry in `errors` is
`{field, message, code}`; `code` is set where a client must react (for example when a phone-number
change is not available). One global handler renders every `CivicException`.

```json
{
  "success": false,
  "data": null,
  "message": "Validation failed",
  "errors": [{ "field": "description", "message": "Field required", "code": null }],
  "request_id": "a1b2c3d4e5f6"
}
```

### Lists

Lists put a page in `data`:

```json
{
  "success": true,
  "data": { "items": [], "total": 0, "page": 1, "size": 20 },
  "message": "",
  "errors": null,
  "request_id": "a1b2c3d4e5f6"
}
```

## Authentication

| Client | How it sends credentials |
|---|---|
| Mobile app | `Authorization: Bearer <access token>` |
| Admin console | `X-Auth-Mode: cookie` at sign-in; tokens then live in httpOnly cookies |

- Access tokens are HS256 JWTs. Each request checks the token type, that the user is active, and
  that the token is newer than the user's sessions cutoff (so "sign out everywhere", a password
  change and deactivation end every session at once).
- Refresh tokens are stored hashed and rotate on every use. A rotated token used again after a
  30-second grace window ends every session of that user.
- **Cookie mode and CSRF:** every write authenticated by the cookie must echo the readable
  `civic_csrf` cookie's value in the `X-CSRF-Token` header, or it gets a 403.
- Sign-in paths: phone one-time code, password, Google, Aadhaar, and a worker invitation.

## Idempotency keys

A signed-in write to `/api/v1` that sends `Idempotency-Key` is done once (keys are kept for 24
hours):

| Situation | Answer |
|---|---|
| Retry with the same key and request | The first response again, with `Idempotent-Replayed: true` |
| Same key, different request | 422 |
| Same key while the first request is still running | 409 |

## Rate limits and limits

- Limits are per user for signed-in requests, otherwise per client address, and are shared across
  API workers through Redis. Sign-in routes have tighter per-address limits.
- AI routes have per-user daily limits (chat turns, transcriptions, report drafts).
- Request bodies over the size cap are refused before they are read.
- A cancelled slow statement answers 503 and a lock timeout answers 409: both mean "retry".

## Health probes (no envelope)

| Path | Meaning |
|---|---|
| `GET /health/live` | The process is running |
| `GET /health/ready` | The database answers (used by the release health check) |
| `GET /health/integrity` | Super admin only: rows that break a data invariant |

## Meta

`GET /api/v1/meta` returns the API version and `phone_change_enabled`, so clients know whether to
offer a phone-number change.

## Domains

| Domain | Paths |
|---|---|
| Setup | `/api/v1/setup` (first admin) |
| Sign-in and account | `/api/v1/auth/*`, `/api/v1/me` |
| Places | `/api/v1/locations/*` (districts, talukas, wards, geocoding) |
| Issues | `/api/v1/issues` (report, list, nearby, search, photos, timeline, SLA, reopen) with comments, upvotes, bookmarks, flags, disputes and surveys |
| Custom issue types | `/api/v1/custom-issue-types` |
| AI | `/api/v1/chat`, `/api/v1/ai/*` (transcription, report assist, translation) |
| Workers | `/api/v1/workers/me/*` (tasks, stats, availability, location, shifts) |
| Worker complaints | `/api/v1/worker-complaints` |
| Rewards | `/api/v1/rewards/*` (points, leaderboard, badges) |
| Notifications | `/api/v1/me/notifications`, `/api/v1/me/ward-subscriptions` |
| Announcements | `/api/v1/announcements` |
| Public | `/api/v1/public/*` (website contact form, leaderboard, issue map) |
| Offline sync | `/api/v1/sync` (replays actions the app queued offline) |
| Admin | `/api/v1/admin/*`: dashboard, analytics, insights, issues, workers, citizens, admins, users, overrides, messages, announcements, geofences, geofence alerts, flags, disputes, surveys, custom issue types, worker complaints, heatmap, SOS, scope |

Router order matters: static paths such as `/issues/search` are registered before
`/issues/{issue_id}`, both inside a module and across the routers mounted in `router.py`.

Details in the repo:
[app/api/v1/router.py](https://github.com/manthan161203/civic-backend/blob/development/app/api/v1/router.py),
[app/schemas/api_response_schemas.py](https://github.com/manthan161203/civic-backend/blob/development/app/schemas/api_response_schemas.py),
[app/core/idempotency.py](https://github.com/manthan161203/civic-backend/blob/development/app/core/idempotency.py),
[docs/SECURITY.md](https://github.com/manthan161203/civic-backend/blob/development/docs/SECURITY.md)
