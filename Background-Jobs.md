# Background Jobs

Background work runs only in the `jobs` process, never in the API. The same codebase starts it:

```bash
make run-jobs          # locally
python -m app.jobs     # the `jobs` service in Docker Compose and production
```

`RUN_BACKGROUND_JOBS` must be `true` for this process and `false` for the API.

## The loop

The loop lives in `app/jobs/job_runner.py`. It has two beats:

| Beat | How often | What runs |
|---|---|---|
| Maintenance cycle | Once an hour, and at once on start | Reclaim, escalation, announcement push, weekly streaks (Sundays), cleanup |
| Short beat | Every `OUTBOX_POLL_SECONDS` | Outbox delivery, then one batch of AI moderation |

The first cycle runs as soon as the process starts, so a restart or deploy never delays
escalations by an hour. The cycle's blocking database work runs in a thread so the loop stays free
to handle a shutdown signal.

## The advisory lock

Each maintenance cycle first takes a Postgres advisory lock on its own dedicated connection. If
another process already holds it, the cycle is skipped. This is a second guard on top of
`RUN_BACKGROUND_JOBS`: even if two runners are started by mistake, issues are not escalated twice,
notifications are not sent twice, and rewards are not paid twice.

The lock is held on a separate connection (not the cycle's own session, which commits along the
way and returns its connection to the pool), so it is always released on the connection that took
it.

## The jobs, in order

| Job | Module | What it does |
|---|---|---|
| Assignment reclaim | `assignment_reclaim_job.py` | Issues left in `assigned` that the worker never started (after `ASSIGNMENT_TIMEOUT_MINUTES`) go back to `open`, and that worker is not offered them again |
| Escalation | `escalation_job.py` | Unfinished issues past their SLA are escalated in tiers: 1x the SLA to the ward admin, 2x to the taluka admin, 3x to the district admin and the state admin. Deleted issues are skipped |
| Announcement push | `announcement_push_job.py` | Tells every citizen in an announcement's area about it, in pages, exactly once even if a cycle fails halfway and runs again |
| Weekly streaks | `rewards_service` | On Sundays, pays the weekly streak bonus to workers who earned it |
| Cleanup | `cleanup_job.py` | Removes expired one-time codes, stale refresh tokens and old idempotency keys; lapses worker invitations nobody accepted within 7 days |

Reclaim runs before escalation, so an issue whose worker never started it goes back to the pool
in the same cycle instead of paging an admin.

## The outbox drain

Requests never call push or SMS providers. They add a row to `outbox_messages` in the same
transaction as the change, so a message exists exactly when the change was saved. The jobs process
then delivers it:

- Delivery is at least once. A drainer claims a batch with `FOR UPDATE SKIP LOCKED`, marks it
  `sending` and commits before any network call, so no transaction stays open while sending and
  two drainers never take the same row.
- A message left in `sending` by a crashed drainer is claimed again after a timeout.
- Failures are retried with exponential backoff and given up (marked dead) after a maximum number
  of attempts.
- When the push provider retires a device token, the outbox clears it from the account.

One-time sign-in and password-reset codes are the only exception: the user is waiting, so the API
sends them directly.

## AI moderation

On the short beat, the jobs process reads a small batch of new comments and issue descriptions
and asks Gemini whether they are abuse or spam. Matches become flags with source `ai` in the
admins' moderation queue; nothing is hidden automatically. It is switched by
`AI_MODERATION_ENABLED`, and a failure is logged and never stops the loop.

## Running it

- Locally, run `make run-jobs` in a second terminal to see push notifications and status messages
  delivered (with `console` backends they appear in its log).
- In Docker, the `jobs` container has no health status because it serves no HTTP.
- Jobs that sweep many rows use `FOR UPDATE SKIP LOCKED` so they never block a request.
- Each job is a plain function that can be called directly by a test or an operator.

Details in the repo:
[app/jobs/job_runner.py](https://github.com/manthan161203/civic-backend/blob/development/app/jobs/job_runner.py),
[app/jobs/](https://github.com/manthan161203/civic-backend/blob/development/app/jobs),
[app/services/outbox_service.py](https://github.com/manthan161203/civic-backend/blob/development/app/services/outbox_service.py),
[app/services/moderation_service.py](https://github.com/manthan161203/civic-backend/blob/development/app/services/moderation_service.py)
