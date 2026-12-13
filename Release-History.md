# Release History

Releases are tags on `production` (see [Deploy and Release](Deploy-and-Release)). Each one is a
release pull request from `development`; the pull requests it carried are listed in the README's
"Status and recent changes" table.

## Tagged releases

| Tag | Date | What it brought | Pull requests |
|---|---|---|---|
| `v1.2.0` | 2026-12-11 | Fixes from the sixth round of app testing: reports with no ward within 10 km are refused; the reporter is told when a worker gets their issue; block replies and rejection reasons became staff-only notes; dispute decisions carry the admin's note; reopening clears the rating; pushes carry `issue_id` and `action_type`; custom issue types can be unapproved, renamed and deleted; the admin CSV export follows the list's filters. Also: the read transaction ends before every Gemini call, deleted issues no longer escalate, SLA compliance counts resolved issues, first-report and first-resolution bonuses are paid, sub-admins get a verified email, and messaging follows the admin chain | #104, #105, #106 (release #107) |
| `v1.0.6` | 2026-12-10 | Rural talukas get wards: gram panchayats become the wards of rural talukas, and a taluka with none gets one "whole taluka" ward | #102 (release #103) |
| `v1.0.5` | 2026-12-10 | Districts, talukas and urban wards rebuilt from the Local Government Directory's published data | #100 (release #101) |
| `v1.0.4` | 2026-12-10 | Account deletion also removes the profile photo, and support can run the same deletion for requests sent by email | #98 (release #99) |
| `v1.0.3` | 2026-12-10 | One release at a time on the server, guarded by a file lock | #96 (release #97) |
| `v1.0.2` | 2026-12-10 | Redesigned sign-in code, worker invitation and contact-form emails under the Civic Seva name | #94 (release #95) |
| `v1.0.1` | 2026-12-10 | Off-server backups work with a storage key limited to one bucket | #92 (release #93) |
| `v1.0.0` | 2026-12-10 | The first production release (see below) | #1 to #90 (release #91) |

There is no `v1.1.0` tag; the version moved from `v1.0.6` to `v1.2.0`.

A tag must match `vMAJOR.MINOR.PATCH`, or the Release workflow refuses it.

## What v1.0.0 contained

The first release collected all the work merged before it, in roughly these stages:

| Stage | Pull requests | Highlights |
|---|---|---|
| Tooling and early fixes | #1 to #8 | uv, the Makefile and CI; scope holes and 500s closed; hardened uploads and one-time codes; one distance module |
| The `/api/v1` foundation | #9 to #13 | Versioned router, response envelope and pagination; async engine and repositories; jobs moved to their own package; the `create_app()` factory |
| Domains moved to `/api/v1` | #15 to #62 | Auth, issues, comments, votes, disputes, surveys, worker tasks, rewards, notifications, the admin areas and offline sync, each moved to async services with fixes for the bugs found on the way |
| Reliability | #24 to #31 | Row locks on issue writes, database timeouts and graceful shutdown, the outbox, Redis rate limits and cache, idempotency keys, indexes |
| AI | #32 to #34, #64 to #69 | One Gemini client with a budget; chat with scoped lookups; transcription; report assist; before/after resolution check; moderation; translation; semantic duplicates; explained worker suggestions |
| Security and privacy | #59, #63, #71 to #76 | Verified-email Google sign-in, Sentry without personal data, PyJWT and Argon2, refresh-token reuse detection, signed photo links, cookie sign-in with CSRF for the admin console |
| Cleanup | #79 to #84 | Coverage floor raised, docs rewritten from the code, legacy routes and the sync engine removed, reports filed in the ward nearest the pin |
| Production | #85 to #90 | One-server deploy, tag-based releases with approval, health check and rollback, the website's contact form, the `development` and `production` branches |

Details in the repo:
[README.md](https://github.com/manthan161203/civic-backend/blob/development/README.md),
[deploy/DEPLOY.md](https://github.com/manthan161203/civic-backend/blob/development/deploy/DEPLOY.md)
