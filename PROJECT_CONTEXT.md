# Feedback automation: project context

This file records how the current project works so later work can continue here
or use it as a reference when building a similar automation. Confirm details
against the code and local machine because schedules, portal markup, and settings
can change.

## What the app does

- `streamlit_app.py` is the Streamlit entry point. Students create or sign into a
  local profile, choose End Semester or Intermediate feedback, submit manually,
  or schedule a run for a date.
- The two feedback type values are `0` for End Semester and `1` for Intermediate.
- The app uses `Asia/Kolkata` for displayed and selected schedule times. New
  schedules are set to 12:37 AM IST (`SCHEDULE_TIME` in `streamlit_app.py`);
  the schedule date defaults to tomorrow. Today is only selectable before
  12:37 AM IST. The time is not shown in the date picker label.
- The schedule section links to the PSG Tech academic calendar at
  `https://academicschedule.psgtech.ac.in/`.
- Scheduled times are stored in UTC. The schedule table converts them back to
  IST for display.
- Local development uses SQLite (`feedback_jobs.sqlite3` by default;
  `FEEDBACK_DATABASE_PATH` can override the path). Streamlit Community Cloud
  uses Supabase Postgres through `FEEDBACK_DATABASE_URL` and
  `FEEDBACK_DATABASE_MODE=postgres`; its tables and indexes initialize at app
  startup. `database.py` retains the SQLite backend for the existing local app.
- In Postgres mode, job claiming uses row locks with `SKIP LOCKED`; SQLite uses
  `BEGIN IMMEDIATE`. The worker still uses a local file lock for duplicate
  processes on one machine.
- Saved portal credentials and email addresses are stored as plain
  text (`saved_credentials.roll_number`, `password`, `email`; legacy
  `scheduled_jobs.roll_number`, `password`). There is no encryption and no
  `FEEDBACK_ENCRYPTION_KEY`. Sign-in matches roll numbers case-insensitively
  through a unique index on `lower(roll_number)`.
- Encryption was removed on 2026-11-23. The Supabase rows were decrypted in
  place with a one-time script (not kept in the repo) and the old
  `roll_number_lookup` / `*_encrypted` columns were dropped. `initialize_database`
  refuses to start if those legacy columns still exist, so an old encrypted
  database must be decrypted before this code can use it. Old (pre-removal)
  app code re-adds an empty `email_encrypted` column on startup; this happened
  once before the new code was deployed and the empty column was dropped. If
  the startup guard fires again, check whether any copy of the old code is still
  running against the same database.

## Main flow and files

- `streamlit_app.py`: sign-in and profile creation, profile email editing,
  notification display, manual feedback submission, schedule creation, and the
  schedule/status table. It calls database and notification helpers rather than
  implementing those details in the UI.
- `automation.py`: Selenium browser automation for the eCampus StudZone portal.
  It runs Chrome headless, signs in, opens Feedback, then performs the selected
  form. It always closes the browser in a `finally` block. It expects the portal
  selectors and page structure currently encoded in this file.
- `database.py`: schema creation/migrations, plain-text credential and email
  storage, authentication, UTC schedule storage, due-job claiming, job results,
  and account-scoped notifications. A DB-API adapter selects SQLite locally or
  Postgres when the URL is configured. The schedule status can be `pending`,
  `running`, `completed`, or `failed`; `result` describes the outcome.
- `worker.py`: queue-draining worker. It claims due jobs one at a time, oldest
  `scheduled_at` first, re-reading the clock on every claim, so backlog from
  earlier days finishes before newer days and jobs that become due mid-run are
  picked up. For each job it loads the account's saved credentials, runs
  automation, records the outcome, and creates in-app/email notifications. It
  exits only when nothing is due, or when the optional
  `FEEDBACK_WORKER_MAX_SECONDS` budget is used up (checked before each claim, so
  an in-progress job always finishes). It then writes `remaining`/`continue` to
  `GITHUB_OUTPUT` when running in Actions. A cross-platform file lock prevents
  two worker copies on one machine from processing jobs at once.
- `notification_delivery.py`: writes the in-app notification first, then tries
  to email the account's saved address. Email delivery failure does not undo the
  in-app notice or the feedback outcome.
- `email_notification.py`: SMTP configuration and message templates.
- `README.md`: user-facing setup and operational notes.
- `settings.py`: loads the known top-level Streamlit secrets into environment
  variables so the database and SMTP modules can share configuration with the
  GitHub Actions worker.
- `.streamlit/secrets.example.toml`: safe template only; real `secrets.toml` is
  ignored by Git.
- `.github/workflows/run-feedback.yml`: GitHub Actions worker at 12:37 AM IST
  (cron `7 19 * * *`, 19:07 UTC the previous day) plus manual dispatch. Keep
  the cron and `SCHEDULE_TIME` in sync, otherwise jobs wait for a later run. It
  expects repository secrets for the database URL and optional SMTP settings.
  Continuous cycle (added 2026-11-24): `timeout-minutes: 350` (GitHub's hard cap
  is 6 h) with `FEEDBACK_WORKER_MAX_SECONDS=19200` (5 h 20 min). If due jobs
  remain, the last step runs `gh workflow run run-feedback.yml` with
  `GITHUB_TOKEN` (`permissions: actions: write`; `workflow_dispatch` is one of
  the events that token may trigger). The `feedback-worker` concurrency group
  queues the new run behind the current one, so the chain repeats until the
  queue is empty. The repo is public, so long runs do not consume paid Actions
  minutes. Jobs are processed serially (about 30 per hour at 2 min each).

## Feedback outcomes

- A completed automation run sets the schedule status to `completed` and result
  to `completed`, and creates a `feedback_completed` notification.
- If the Intermediate form is absent, `automation.py` raises
  `FeedbackUnavailableError`. The worker records status `failed`, result
  `form_not_found`, and sends a `feedback_form_not_found` notification. This
  means no form was available; it is distinct from a Selenium/login/portal or
  submission error.
- Other exceptions set status `failed`, result `failed`, and create a
  `feedback_failed` notification. Worker logs include the exception type and a
  shortened message.
- A saved scheduled row's status is the overall completion state; its result
  explains the reason. For example, `failed` plus `form_not_found` is a missing
  form, while `failed` plus `failed` is a general automation error.
- The app displays notifications by the signed-in credential account. The
  schedule table shows each job, type, scheduled IST time, status, and result.

## Email behavior

- Email is required (since 2026-11-24). Profile creation rejects a missing
  email in both the UI and `save_credentials`, and it cannot be cleared later.
  Older accounts saved without an email are shown an "add your email" form after
  sign-in and cannot use the app until they save one. Email addresses are
  stored as plain text. SMTP settings are still optional: without them, emails
  are not sent but in-app notifications still work.
- Set these Windows User environment variables for the Windows account that
  runs both Streamlit and Task Scheduler:
  - `FEEDBACK_SMTP_HOST`
  - `FEEDBACK_SMTP_USERNAME`
  - `FEEDBACK_SMTP_PASSWORD`
  - `FEEDBACK_SMTP_FROM` (optional; defaults to SMTP username)
  - `FEEDBACK_SMTP_PORT` (optional; defaults to 587)
- Port 465 uses SMTP over SSL; other configured ports use STARTTLS. Gmail
  typically uses `smtp.gmail.com`, port 587, and an app password if required.
- Notification email status is stored separately as `sent`, `failed`,
  `not_configured`, or other database-defined status. Missing SMTP config or an
  email send failure leaves the in-app notification intact.
- Templates exist for successful feedback, general failure, and missing
  Intermediate form. Missing-form email includes the scheduled time converted to
  IST when available.
- Do not put SMTP passwords, portal passwords, or database URLs in code or
  documentation. Restart long-running app/task processes after changing
  environment variables so they receive the new values.

## Schedule and worker hosting

- The Streamlit UI sets newly created schedules to **12:37 AM IST** (changed
  from 10:00 AM IST on 2026-11-24; no pending jobs existed at the change).
- On the project machine, the daily Windows task is named
  `FeedbackAuto355PM` (the name is historical; it has not been renamed). Its
  trigger was changed to 10:00 AM IST on 2026-10-18. As of 2026-11-24 the task
  is disabled and was not moved to 12:37 AM; GitHub Actions is the scheduler. It starts the virtual
  environment's Python executable with `worker.py`, using this project as the
  working directory. It runs once and exits; `StartWhenAvailable` is enabled.
- For Community Cloud, the GitHub Actions workflow is the scheduler because
  Streamlit Community Cloud apps hibernate when idle. Configure Supabase Postgres
  and secrets in both Streamlit Cloud and GitHub Actions.
- `.github/workflows/keep-streamlit-awake.yml` requests the deployed Streamlit
  URL every 10 minutes (cron `*/10 * * * *`, changed from hourly on
  2026-12-05). This is best-effort only; Community Cloud may still suspend or
  restart the app according to its hosting policies.
- The worker checks all schedules due at or before its run time, so late or
  missed schedules can be picked up by a later invocation.
- Previously saved jobs retain their original scheduled timestamps when the
  daily trigger or default app time changes. Check the schedule table/database
  if a date-specific job appears to have an older time.
- When the task starts Python directly, the process closes at completion and
  its console output is not currently persisted to a log file. Task Scheduler
  History / Event Viewer can show task/action start and completion if history is
  enabled, but not the worker's full stdout/stderr. Application outcomes remain
  available in SQLite and in the app's schedule/notification views.
- `worker.py` writes Python logging to its console only. For detailed historical
  diagnostics, use Windows Task Scheduler output redirection locally; in cloud,
  inspect the GitHub Actions run log. Avoid storing secrets in logs.
- `automation.py` supports Chromium and chromedriver overrides via
  `FEEDBACK_CHROME_BINARY` and `FEEDBACK_CHROMEDRIVER`; defaults search common
  Chromium/Chrome executable names and then use Selenium's driver management.
  A real cloud run is needed to confirm the eCampus portal accepts the hosted
  network/browser.

## Community Cloud configuration

- Set these Streamlit Cloud secrets: `FEEDBACK_DATABASE_MODE="postgres"` and
  `FEEDBACK_DATABASE_URL`; SMTP settings are optional. App code maps top-level
  secrets to environment variables in `settings.py`. A leftover
  `FEEDBACK_ENCRYPTION_KEY` secret is ignored and can be deleted.
- Set the database URL and any SMTP settings as GitHub Actions repository
  secrets for the worker.
- Use `.streamlit/secrets.example.toml` as the local template; never commit real
  secrets or `.streamlit/secrets.toml`.
- `requirements.txt` pins the runtime libraries. `packages.txt` contains Debian
  Chromium and chromedriver packages used by the Community Cloud app.
- `FEEDBACK_DATABASE_MODE=postgres` with a missing URL fails fast rather than
  silently creating an ephemeral SQLite database.
- The local SQLite database is gitignored. The SQLite-to-Postgres copy script
  was deleted on 2026-11-23 because Supabase is the live database and no local
  SQLite data needed copying; local SQLite and Supabase data are separate.
- App profile sign-in is separate from Streamlit Cloud viewer authentication.
  Restrict the deployed app if it is intended only for a known group.

## Reuse for another automation

The reusable pattern is: Streamlit profile/UI -> account data in
SQLite/Postgres -> UTC schedule rows -> daily/periodic one-shot worker -> atomic claim and
lock -> browser/API automation -> durable outcome -> in-app notification and
optional SMTP email. Keep the automation-specific form interaction separate
from scheduling, persistence, and notifications. Define explicit error types
for expected business outcomes (such as a form not yet being available) and
reserve the generic failure status for unexpected errors.

For a new project, adapt rather than blindly copy: account data and consent,
external service selectors/APIs, job types, timezone, schedule trigger,
notification templates, and all environment variable names/values need review.
