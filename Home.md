# Civic Seva backend

Civic Seva is a platform for local civic issues. Citizens report problems in their area
(potholes, garbage, broken streetlights, blocked drains, water), field workers are assigned and
resolve them, and a hierarchy of admins (state, district, taluka, ward) manages both.

This repository, `civic-backend`, is the API behind it: one FastAPI codebase that runs as two
processes, an HTTP API and a background jobs process. The clients live in
[civic-frontend](https://github.com/manthan161203/civic-frontend):

| Client | Who uses it |
|---|---|
| Next.js admin console | Ward, taluka, district and state admins |
| Expo mobile app | Citizens and field workers |

> **Civic Seva is an independent platform.** It is not an official or government service, and it
> is not run by or on behalf of any government body or local authority.

## Public addresses

| Address | What it is |
|---|---|
| `civicseva.tech` | The public website |
| `api.civicseva.tech` | This API (`/api/v1`, health probes) |
| `admin.civicseva.tech` | The admin console |

## What the backend does

- Accepts issue reports with photos, voice notes and a map pin, and files each one in a ward.
- Finds duplicates, routes each report to a worker who is on shift in the area, and tracks it
  against an SLA, escalating up the admin tiers when it runs late.
- Lets workers accept, block and resolve tasks with an after-photo, which is checked by AI.
- Lets citizens rate a fix, dispute it or reopen it, and rewards both sides with points and badges.
- Gives admins a scoped dashboard, insights, worker management, announcements and moderation.
- Sends push notifications and status messages through an outbox, never inside a request.

## Pages

**Start**

- [Run Locally](Run-Locally): set up and run the API and jobs on your machine
- [Configuration](Configuration): setting groups, console vs real backends, production checks

**Architecture**

- [Architecture](Architecture): stack, processes, layers, middleware, folder map
- [API Overview](API-Overview): `/api/v1`, the response envelope, auth, idempotency, domains
- [Roles and Scope](Roles-and-Scope): role ladder, scope filters, override grants, privacy rules
- [Issue Lifecycle](Issue-Lifecycle): from report to resolution, SLA, escalation and rewards
- [AI Features](AI-Features): what uses Gemini, budgets, and how personal data is kept out
- [Background Jobs](Background-Jobs): the jobs process and each job it runs

**Operations**

- [Testing](Testing): real Postgres, fixtures, coverage, `make check` and CI
- [Deploy and Release](Deploy-and-Release): branches, tags, the release workflow, backups

**Project**

- [Release History](Release-History): every tagged release and what it brought
- [Contributing](Contributing): commits, pull requests and the rules for changes

## Related

- The frontend wiki: [civic-frontend wiki](https://github.com/manthan161203/civic-frontend/wiki)

Details in the repo:
[README.md](https://github.com/manthan161203/civic-backend/blob/development/README.md),
[docs/OVERVIEW.md](https://github.com/manthan161203/civic-backend/blob/development/docs/OVERVIEW.md)
