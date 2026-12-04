# Hedonist Stack Tracker: Requirements & Data Model (v0.1)

Dec 4, 2026 · @John

## Overview

This is a self-hosted tracker for a personal stack of supplements, peptides and medications. You can change it from an Android app or by talking to an LLM, and both go through the same API.

**Components**

- **Server**: a REST API, a database and an admin CLI. There is no web UI. It runs on a home machine and is reached over Tailscale or a public URL.
- **Mobile app**: React Native, Android first, built so iOS can be added later.

**Goals for v1**

- Record every item in the stack: what it is, what it contains, how much, when, why, notes and cycle rules.
- Show the plan for any day, with today as the default, and record what was actually taken and when, including as-needed items that are on hand but not scheduled.
- Forecast the plan on a calendar.
- Produce a weekly restocking list for portioning pills and doses.
- Schedule around cycles, with pause and resume, and remind the user when cycles start and stop.
- Let an LLM read and change the same data with an API key, including populating the whole stack the first time.

**Non-goals for v1**: a web UI, self sign-up, medical advice or interaction checking, push notifications sent from the server, and an iOS build.

**Tenancy**: a few users can share one server. Each user sees only their own data, whichever way they log in.

**For Claude Code**: this doc describes intent and the main design decisions. Where it says *recommended*, that is a default to use unless John has answered otherwise in Open questions.

## Architecture & tech stack

The server is Python with FastAPI and PostgreSQL; the app is Expo (React Native). They live in **two repos**: `HedonistStack-server` and `HedonistStack-app`.

| Layer | Choice | Why |
| --- | --- | --- |
| Server framework | Python 3.12, FastAPI, Pydantic v2 | Simple to run, and it generates OpenAPI docs that LLMs can read as a tool spec |
| Database | **PostgreSQL 16** via SQLAlchemy 2 (psycopg 3), with Alembic migrations | John's choice. It also gives `jsonb` for change history, proper `date`/`timestamptz` types, and room to grow |
| CLI | Typer, as a `hedonist` command in the server package | Shares the models and database code with the API |
| Auth libraries | PyJWT, argon2-cffi | Standard and well maintained |
| Process | systemd unit made by the installer; a Docker Compose file (API + Postgres) as an alternative | Restarts on reboot |
| Mobile | Expo (development builds, not Expo Go) with TypeScript, built to an APK with EAS | Fastest Android path; development builds allow the native modules below. iOS can be added later |
| App libraries | React Navigation, TanStack Query, expo-secure-store, expo-local-authentication, expo-notifications, date-fns | Navigation, server cache, Keystore storage, **biometric unlock**, local notifications with action buttons |
| Schedule math | RFC 5545 RRULE: python-dateutil on the server | A standard recurrence format that LLMs already know |

**Expo check**: every requirement so far fits Expo. That includes biometrics, secure storage, local scheduled notifications with snooze/stop action buttons, and background refresh. Nothing found yet needs leaving Expo.

**Request flow**: the app sends a JWT and the LLM sends an API key, both to the same `/api/v1.1/...` routes. Auth middleware turns either one into a `principal(user_id, actor_type, actor_id, scope)`. All data access is filtered by that `user_id`.

**Where the logic lives**: the server works out the plan, the restock list and cycle windows, so the app and the LLM always see the same answer. The **phone** owns reminders and nags, in its own time zone, so no push service is needed.

**Networking**: HTTPS only. On the tailnet the server sits behind `tailscale serve`, and `app.hedonist.dev` requires HTTPS anyway. The app won't allow plain HTTP. A future web version would run behind NGINX (or similar) on 443, so the server must work behind a reverse proxy: respect `X-Forwarded-*` headers and support a configurable root path.

## Server requirements (`HedonistStack-server`)

The server installs with one curl command, keeps its settings in one config file, and is managed entirely from the CLI.

### Install

- One-liner: `curl -fsSL https://raw.githubusercontent.com/<owner>/HedonistStack-server/main/install.sh | bash`
- The script:
  1. Checks for git, Python 3.11 or newer, and Docker with the Compose plugin.
  2. Sets up PostgreSQL with Docker Compose by default: it writes a compose file with a random database password and starts Postgres 16 on a named volume, bound to localhost. The old options remain as alternatives: **(a)** it installs Postgres from the OS packages (apt/dnf) and creates a `hedonist` role and database with a random password, or **(b)** with `--`host-postgres, it installs Postgres from the OS packages instead.
  3. Clones the repo to `~/HedonistStack-server`, or another path with `--dir`.
  4. Creates a venv and installs the package.
  5. Writes `config.toml` with the database URL and a newly generated JWT secret.
  6. Runs the database migrations.
  7. Installs and starts a systemd unit if the user agrees.
  8. Prints the next steps (create a user, create an API key).
- `--db-url postgresql://...` skips step 2 and uses a Postgres you already run.
- Re-running the script is safe and upgrades: it runs `git pull`, reinstalls and migrates.
- The README also documents a manual install step by step, plus a `tailscale serve` example.

### Config (`config.toml`; environment variables override it)

| Key | Default | Notes |
| --- | --- | --- |
| `port` | 4635 |  |
| `host` | `127.0.0.1` | Loopback, because `tailscale serve` or NGINX sits in front; set `0.0.0.0` to expose it directly |
| `database_url` | made at install | `postgresql+psycopg://hedonist:...@localhost/hedonist` |
| `root_path` | `""` | For running under a reverse-proxy path later |
| `jwt_secret` | made at install | 256-bit random value |
| `session_ttl` | 30d | Hard limit from sign-in; never extended |
| `session_ttl_no_remember` | 12h | Upper limit when Remember me is off |
| `log_level` | `info` | Logs never contain tokens or request bodies |

### CLI

| Command | What it does |
| --- | --- |
| `hedonist serve` | Run the API (the systemd unit calls this) |
| `hedonist user create` | Interactive prompts for name, email, birthdate, username, password and password confirmation; checks every field |
| `hedonist user list` / `disable` / `enable` / `reset-password` / `delete` | User admin; disabling a user or resetting a password revokes all their sessions |
| `hedonist session list --user <u>` / `revoke <id>` / `revoke-all --user <u>` | Lists devices and signs them out from the server |
| `hedonist apikey create --user <u> --name "claude" --scope read\|full` | Prints the key **once**; only a hash is stored; scope defaults to `full` |
| `hedonist apikey list --user <u>` / `revoke <id>` | Shows prefix, name, scope and last used time |
| `hedonist history list --user <u>` / `revert <change_id>` | Looks at or undoes changes from the shell too (see Change history) |
| `hedonist db migrate` / `db backup [path]` | Migrations; backup runs `pg_dump` in custom format |
| `hedonist version` | Server version and supported API versions |

### API versioning

- Every route is under `/api/v1.1/`. Each API version is its own router module, so an older version can keep running beside a newer one.
- `GET /api/meta` has no version prefix and no auth. It returns `server_version`, `api_versions: ["1.1"]`, `deprecated: []` and `min_app_version`.
- The app has a built-in list of API versions it supports. When it connects, it chooses the highest version both sides support. If there is none, it says whether the app or the server needs updating.
- Policy: adding new fields or routes does not change the version. Removing or renaming something, or changing what it means, needs a new version. A deprecated version keeps working for at least one app release.
- `GET /api/v1.1/health` has no auth and is the app's connection check. It returns `{status, server_version, api_version}`.

## Authentication & authorization

There are exactly two ways to authenticate. The app uses a username and password to get a 30-day JWT, which biometrics then unlock. An LLM uses an API key made in the CLI. Both reach the same routes, and both are limited to one user.

### App sign-in (JWT)

- `POST /api/v1.1/auth/login` takes `{username, password, remember_me, device: {name, platform, os_version, app_version, install_id}}` and returns `{token, session_id, expires_at, user}`.
- **Remember me on**: the token lasts exactly 30 days from sign-in and is never extended. After that the user must enter the password again.
- **Remember me off**: the token lasts up to 12 hours and is kept only in memory, so it is gone once Android kills the app.
- Claims: `sub` (user id), `jti` (= session id), `iat`, `exp`, `typ: "app"`. Each request checks four things before touching data: the signature, the expiry, that the session isn't revoked, and that the user is active. Otherwise it returns 401.
- **What the phone stores**: the username, to prefill the login screen, and the JWT, in expo-secure-store (backed by the Android Keystore). **The password is used only to get a token and is never stored.**
- Failed logins are rate-limited per username and per IP address, for example 5 per 15 minutes.

### Biometric unlock (app-side only)

Biometrics unlock the app while a valid token exists. They never replace the password and never extend the 30 days.

1. After the first successful sign-in with Remember me on, the app offers **Unlock with fingerprint / face**. It can be turned on or off in Settings.
2. When it's on, the token is saved in secure storage with `requireAuthentication`, so Android only releases it after a biometric check.
3. On app launch, and when the app returns after being in the background longer than the **lock timeout** (default 30 minutes, adjustable), the app shows a lock screen and prompts for biometrics.
4. On success the app reads the token and carries on. The device PIN, pattern or password is offered only as a fallback: when the phone has no biometrics enrolled, or after 3 failed biometric attempts in a row. On cancel it stays locked and offers **Use password instead**, which runs a full sign-in.
5. When the token expires or is revoked, the app shows the password login whatever the biometric setting.
6. If the phone's biometric enrollment changes (a fingerprint added), Android invalidates the key. The app then asks for the password and offers to turn biometrics back on.

Without Remember me, biometric unlock isn't offered, because there is no stored token to protect.

### Devices & sign-out

- Each sign-in creates a **session** row with the device name, platform, app version, sign-in time, last-seen time and IP address, and later its revoke time and reason.
- **Devices screen** in the app lists current sessions, with this device marked, and previous ones (expired or revoked, kept 90 days).
- From that screen, **Sign out this device** revokes one session and **Sign out all devices** revokes every session including the current one, after a confirm prompt.
- The same can be done from the CLI (`hedonist session revoke-all`). A password reset also revokes everything.
- `last_seen_at` is updated at most once every 5 minutes per session, so tracking it doesn't add a database write to every request.

### LLM (API key)

- Format: `hdn_<8-char prefix>_<32 random bytes, base64url>`. Only a SHA-256 hash and the prefix are stored, and the full key is shown once.
- The key is sent as `Authorization: Bearer hdn_...`. Each key belongs to exactly one user. `last_used_at` is updated on use.
- **Scopes**: `full` (the default) or `read` (GET only, so any write returns 403). The app always has full access.
- A future MCP server will probably decide which routes an LLM can see. These scopes are the server's own last line of defense.

### Isolation rules (for Claude Code)

- No endpoint takes a `user_id` parameter. The user always comes from the principal.
- Every table that holds user data has a `user_id` column, as a second layer of protection. Every repository query filters on it.
- An id that belongs to another user returns **404**, not 403, so no one can find out which ids exist.
- Required tests: user A tries to read, change and delete user B's data on every route, using both a JWT and an API key.
- Every write is recorded in the change history with who made it (see Change history in Data model).

## Mobile app requirements (`HedonistStack-app`)

The app has five bottom tabs (Today, Calendar, Stack, Restock, and Journal once phase 2 lands) and a settings screen behind a gear icon. On first launch it walks through connecting to a server and logging in. Later launches go through a biometric lock if that's turned on.

### First run

1. **Server screen**: a host field prefilled with `app.hedonist.dev` that also accepts a Tailscale hostname or URL, and a port field prefilled with 4635. HTTPS only. A **Test connection** button calls `/health`, then `/api/meta`.
2. If the server can't be reached, or its API version doesn't match the app's, show a clear error and stay on this screen.
3. **Login screen**: username (prefilled if known), password, and a **Remember me** checkbox that starts checked.
4. After the first sign-in with Remember me on, offer to turn on biometric unlock.
5. Ask for notification permission, and explain that the phone itself sends dose reminders.
6. Go to **Today**.

Later launches: valid token plus biometrics on → lock screen → Today. Valid token, biometrics off → Today. Expired or revoked token → Login, username prefilled.

### Screens

| Screen | Purpose | Key behavior |
| --- | --- | --- |
| **Today** (dashboard) | Shows what is planned for a day, and logs it | Grouped by the user's **time slots**, in slot order. Each row shows the name, the dose (e.g. *2 caps*, *10 units / 0.25 mg*), a category marker, and **Take** and **Skip** buttons. Taking or skipping records the time and can be undone. Each slot header has **Take all** for whatever is left in that slot; inside a slot with mixed types, each category group also gets its own Take all. A slot whose items are all done collapses with a check. An **As needed** button opens that screen. Arrows and a date picker move between days. On any other day the header changes color, shows a banner (*Past: Tue Dec 1* / *Upcoming: Fri Dec 11*) and adds a **Today** button. On past days, doses that were never logged show as missed in a muted color, and can still be logged late with the time editable. Notices at the top cover cycles ending, resume dates and the restock day. |
| **As needed** | Lists items you have on hand that aren't scheduled | A sheet or screen opened from Today. Items are grouped by category. Each row has **Log dose**, which prefills the default dose and the current time, both editable, plus an optional note. An Extra dose picker at the top lists active scheduled items too: pick one (e.g. melatonin), change the dose (10 mg instead of the usual 5 mg) and log it. It is saved as an extra dose, separate from the scheduled one. Recent as-needed and extra doses are listed underneath. |
| **Stack** | Lists every item | Supplements / Peptides / Medications segments, an Active / As-needed / Paused / Archived filter and search. Tap an item to see its details and history. Add with a **+** button. |
| **Add / Edit item** | Creates and changes items | One form with extra sections that depend on the category: basics, components (repeatable rows: name, amount, unit), schedule builder **or** an *as needed* toggle, cycle notes, reason and notes. Medication extras are all optional. Peptides show the calculated concentration, the mg-per-unit conversion and when the mixed vial expires. |
| **Pause / Resume** | Stops an item for a while | **Pause** opens a sheet with a reason and an optional resume date. On the resume date the app reminds the user; **Resume** reactivates the item, and it appears again in the plan and the Restock list from that day on. Every pause is kept in the item's history. |
| **Calendar** | Forecasts the plan over weeks | A month grid with colored dots per category per day. Cycle windows appear as bands across the days, and pauses as hatched ranges. Tap a day to open the Today view for that date. |
| **Restock** | The weekly portioning list | **One screen** covering the next 7 days from today, never one screen per day. Each category (Medications, Supplements, Peptides) has two lists. **Every day**: items with the same dose on all 7 days, grouped by slot and shown as a single day's portion, e.g. *Morning meds: Losartan potassium 50 mg, 2 tabs; Minocycline 100 mg, 1 tab; Sertraline 100 mg, 1 tab*. **Varies this week**: everything else, each with a short note, e.g. *starts Fri*, *Mon/Wed/Fri only*, *cycle ends Sun*, *resumes Thu*, *dose changes to 5 mg on Sat*. Peptides also show the doses and mg needed, and a warning if a vial expires or needs mixing in the window. Every-day rows also show the 7-day total in smaller text (e.g. 2 tabs/day · 14 total). Paused days and cycle off-days are left out. Rows can be checked off as loaded. |
| **Time slots** (in Settings) | Lets the user set their own slots | Create, rename, reorder and delete slots, e.g. *Morning supplements 7:30*, *Morning peptides 6:45*. Each has a reminder time, nag on/off and its own nag interval. |
| **Devices** (in Settings) | Shows sessions | Current and previous sessions; sign out one device, or all devices after a confirm prompt. |
| **Settings** | Account and app settings | Server address, biometric unlock and lock timeout, notifications (on/off, default nag interval), restock day (default Wednesday) and restock reminder time, time slots, devices, log out, and versions (app, server, API). |

### Reminder & nag screens

These are the notifications and the screen a notification opens. The rules are under Scheduling.

- A slot's notification reads *Time to take your morning peptides (2 left: Reta, KLOW)*.
- Notification action buttons: **Snooze 5 min**, **Snooze 30 min**, **Snooze 1 hr**. Android shows at most 3 buttons, so tapping the notification opens the **slot screen**.
- The slot screen lists what is left in that slot, with Take / Skip / Take all, the three snooze options, and **Stop nagging for this slot**. Stop nagging asks for confirmation first (*Stop reminders for Morning peptides today?*).
- The restock-day notification and the resume-date notification use the same snooze and stop pattern.

## Scheduling & cycle model

The server calculates the plan for any date from five layers: the item's status, pauses, cycle windows, schedule rules and per-date exceptions. Nothing is precomputed, so a change from the app or an LLM shows up everywhere straight away. The phone turns that plan into reminders and nags.

### Building blocks

- **Item**: the thing itself, e.g. *Magnesium glycinate* or *Epitalon 10 mg vial*.
- **As-needed item**: an item with `is_as_needed = true` and no schedules. It never appears in the plan, but it is listed on the As needed screen and logs doses like anything else. It is *on hand* if it's active.
- **Schedule** (one or more per item): a dose amount and unit, a **time slot**, an RRULE, `start_date`, an optional `end_date` and an optional label.
  - Several schedules per item handle cases like *1 cap morning + 1 cap evening*.
  - They also handle titration phases with date ranges, e.g. 2.5 mg for weeks 1–4, then 5 mg.
  - Common rules: daily; every N days; certain weekdays; N times a week; short on/off patterns such as *5 on / 2 off*.
- **Time slot** (user-defined): a name, a sort order, a reminder time, nag on/off and a nag interval. One user can have *Morning supplements* and *Morning peptides* as separate slots with different times.
- **Cycle notes**: free text on the item, e.g. *10 days on, 3x a year; take a break if sleep gets worse*. **An item counts as cycled exactly when its cycle notes aren't empty.** There is no separate flag to get out of sync. The server does not suggest dates.
- **Cycle windows**: dated windows (`start_date`, `end_date`, status `planned | active | completed | cancelled`, `source user | llm`). John or his LLM writes them, based on the notes. For a cycled item, doses appear only inside a window. If a cycled item has no current or upcoming window, the item is **flagged** on Today and in Stack (*Cycled, no window scheduled*) and not planned.
- **Pause**: `paused_on`, optional `planned_resume_on`, `resumed_on` and a reason. A pause overrides everything else.
- **Exception** (per schedule and date): skip that day, change the dose or slot, or add a one-off dose.

### Working out the plan for date D

1. The item is active, not as-needed, and was started on or before D.
2. No pause covers D.
3. If the item is cycled (notes not empty), D falls inside a planned or active cycle window.
4. Each schedule whose date range covers D and whose rule includes D gives one planned dose in its slot.
5. That date's exceptions are applied.
6. Each planned dose is joined to its dose log, giving `taken` (with a time), `skipped` or `pending` (a dose still pending once its date has passed is reported as missed).

Plan dates use the **user's home time zone**, stored on the user. Reminder times fire in the **phone's current time zone** (e.g. 7:30 local wherever you are). The tests must cover daylight-saving changes.

### Slot reminders & nags (phone-side)

- The app gets the plan for today plus the next 2 days, and schedules one local notification per slot at that slot's reminder time.
- **Nag loop**: while any item in the slot is still `pending`, the app keeps sending a reminder every *nag interval* (default 15 minutes) listing what is left. The nag stops in only three ways: every item in the slot is taken or skipped, Stop nagging is confirmed for that slot, or local midnight arrives (the next day). There is no other time limit.
- Taking only some items (Reta but not KLOW) keeps the nag going, with the list updated.
- **Snooze** 5, 30 or 60 minutes pushes the next nag back by that much.
- **Stop nagging** (confirmed) stops reminders for **that slot on that day only**. Other slots, and the same slot tomorrow, are unaffected.
- Snoozes and stops are kept on the phone. Logging a dose syncs to the server straight away, or is queued if the phone is offline and retried, so the nag list stays accurate.
- The app refreshes the plan and reschedules notifications on launch, after each log, and in a background task about every 30 minutes. Known gap: a change an LLM makes while the phone is offline is picked up at the next refresh.

### Other reminders

- **Resume date**: on `planned_resume_on`, a notification says *Ready to resume Epitalon?* and nags like a slot. **Resume** (in the app) reactivates the item; it is back in the plan and the Restock list from today. **Not yet** asks for a new date.
- **Restock day** (a setting, default Wednesday, with a time): a notification opens the Restock list and nags until the list is marked done, or nagging is stopped for that day.
- **Cycle notices**: notices on Today, and an optional notification, 1 day before a window starts or ends.
- **Mixed vial expiry**: a notice 2 days before a reconstituted peptide vial passes its expiry date.

## Data model

One `items` table holds the fields every category shares. Each category gets its own one-to-one details table, and components, schedules, cycle windows, pauses and logs hang off the item. Every write is also captured in the change history (`change_sets` + `changes`), so any mistake can be undone.

**Conventions (PostgreSQL)**:

- `uuid` primary keys (UUIDv7, made in the app code).
- `timestamptz` for moments; `date` for plan dates and the birthdate; `time` for slot times.
- `numeric` for amounts, never float. Postgres enums or check constraints for status fields.
- `created_at` and `updated_at` on every table.
- `user_id` on every table that holds user data, with an index.
- Items are soft-deleted with `deleted_at`. Hard deletes are allowed only for other tables, and history keeps a snapshot of whatever was deleted.

### Accounts & access

| Table | Key fields | Notes |
| --- | --- | --- |
| `users` | username (unique, case-insensitive), email (unique), name, birthdate (`date`), password\_hash (argon2id), home\_timezone (IANA name), is\_active | Created only from the CLI. Birthdate is stored as a real date so it can be used later |
| `user_settings` | user\_id (PK), restock\_weekday (default 3 = Wed), restock\_reminder\_time, default\_nag\_minutes (15), lock\_timeout\_minutes (30) | Settings that should follow the user across devices |
| `sessions` | id = jti (PK), user\_id, device\_name, platform, os\_version, app\_version, install\_id, ip\_first, ip\_last, remember\_me, issued\_at, expires\_at, last\_seen\_at, revoked\_at, revoked\_reason | Devices screen and revocation; kept 90 days after it ends |
| `api_keys` | user\_id, name, prefix, key\_hash, scope (`read` / `full`), last\_used\_at, revoked\_at | For LLM access |

### Stack

| Table | Key fields | Notes |
| --- | --- | --- |
| `items` | user\_id, category (`supplement` / `peptide` / `medication`), name, brand, form, dose\_unit, default\_dose\_amount, serving\_size, serving\_unit, is\_as\_needed, reason, notes, **cycle\_notes** (nullable), status (`active` / `paused` / `archived`), started\_on, deleted\_at | `is_cycled` = `cycle_notes IS NOT NULL AND trim(cycle_notes) <> ''`, as a generated column. Default dose prefills as-needed logging |
| `item_components` | item\_id, name, amount, unit (mg, mcg, g, IU, mL, %), basis (`per_serving` / `per_unit` / `per_vial`), sort\_order | Boron alone gets 1 row; a multivitamin gets many; a peptide blend lists the mg of each peptide per vial |
| `peptide_details` | item\_id (PK), vial\_amount\_mg, bac\_water\_ml, syringe\_type (default `U-100`), route, reconstituted\_on, mixed\_shelf\_life\_days (default 28, editable), vendor, lot, storage\_notes | Calculated: mg/mL, mg per unit = vial\_mg / bac\_ml / 100, and expiry = reconstituted\_on + shelf life |
| `medication_details` | item\_id (PK), strength, is\_prescription, prescriber, pharmacy, rx\_number, last\_filled\_on, refill\_due\_on, quantity\_per\_fill, label\_notes | **All optional.** These are meant to be filled by an LLM from a photo of the label |
| `time_slots` | user\_id, name, sort\_order, reminder\_time (`time`), nag\_enabled, nag\_interval\_minutes (nullable, falls back to the user default), is\_active | User-defined. A new user starts with Morning, Evening and Bedtime, all editable |

### Schedule & cycles

| Table | Key fields | Notes |
| --- | --- | --- |
| `schedules` | item\_id, label, dose\_amount, dose\_unit, time\_slot\_id, rrule, start\_date, end\_date (nullable), instructions | Several per item: splits and titration phases. Not allowed on as-needed items |
| `schedule_exceptions` | schedule\_id, date, action (`skip` / `modify` / `add`), dose\_amount, time\_slot\_id, note | Overrides for one day |
| `cycle_windows` | item\_id, start\_date, end\_date, status, source (`user` / `llm`), notes | Only for items with cycle notes |
| `pauses` | item\_id, paused\_on, planned\_resume\_on, resumed\_on, reason | Full history kept |

### Tracking

| Table | Key fields | Notes |
| --- | --- | --- |
| `dose_logs` | user\_id, item\_id, kind (scheduled / as\_needed / extra), schedule\_id (nullable), scheduled\_date (nullable), time\_slot\_id (nullable), status (`taken` / `skipped`), taken\_at (`timestamptz`), amount, unit, injection\_site, notes, source (`app` / `api`), batch\_id | Unique on (schedule\_id, scheduled\_date) when scheduled. An as-needed dose has no schedule and no scheduled\_date. One **Take all** writes a single `batch_id` |
| `reminders` | user\_id, item\_id (nullable), type (`custom`), due\_at, message, dismissed\_at | Only custom reminders are stored; resume, restock and cycle reminders are calculated |
| `restock_checks` | user\_id, period\_start, item\_id, checked\_at | Remembers ticks on the Restock list and marks it done for the restock-day nag |

### Change history (undo)

Every insert, update and delete through the API is recorded, so any change from the app or the LLM can be seen and undone.

| Table | Key fields | Notes |
| --- | --- | --- |
| `change_sets` | id, user\_id, actor\_type (`app` / `api_key` / `cli`), actor\_id (session or key id), request\_id, summary, created\_at, reverted\_by (nullable) | One per API request, so a bulk import or a Take all is one change set |
| `changes` | change\_set\_id, user\_id, entity\_table, entity\_id, op (`insert` / `update` / `delete`), before (`jsonb`), after (`jsonb`) | Full row snapshots, not field diffs, so undo is simple |

- The changes are written by the service layer, in the same database transaction as the write itself. Postgres triggers are an acceptable alternative.
- **Revert** (`POST /history/{change_set_id}/revert`) applies the inverse of each change in reverse order, as a new change set, so a revert can itself be undone.
- If a row has been changed again since, the revert returns 409 listing the conflicts. With `?force=true` it restores the old values anyway.
- History is kept forever by default; it is small.

## API surface (v1.1)

All routes below sit under `/api/v1.1` and accept either a JWT or an API key, except where marked *public* or *app only*. Item endpoints read and write the whole item (details, components, schedules) in one payload, so an LLM can create a complete item in one call.

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/meta` (no version prefix, *public*) | Server version, supported API versions, minimum app version |
| GET | `/health` (*public*) | Connection check |
| POST | `/auth/login` (*public*), `/auth/logout` | Start or end an app session |
| GET / PATCH | `/me`, `/me/settings` | Profile, home time zone, restock day, nag defaults |
| GET / DELETE | `/sessions`, `/sessions/{id}` (*app only*) | List current and previous devices; sign one out |
| POST | `/sessions/revoke-all` (*app only*) | Sign out all devices |
| GET / POST | `/items` | List (filter by category, status, `as_needed`, `cycled`, search) and create |
| GET / PATCH / DELETE | `/items/{id}` | Read, change, or archive/soft-delete one item |
| POST | `/items/{id}/pause`, `/items/{id}/resume` | Pause with a reason and optional resume date; resume |
| CRUD | `/items/{id}/schedules`, `/schedules/{id}/exceptions` | Schedules and per-date exceptions |
| CRUD | `/items/{id}/cycles` | Cycle windows, which the LLM writes based on the cycle notes |
| GET | `/plan?from=&to=` | Planned doses by date and slot, with their status (`pending` / `taken` / `skipped` / missed), plus flags (cycled with no window, resume due, vial expiring) |
| GET / POST / PATCH / DELETE | `/logs` | Dose logs, scheduled or as-needed |
| POST | `/logs/bulk` | **Take all** / skip all for a slot, or a category within a slot, on a date; one change set |
| GET | `/restock?days=7` | The next N days from today, grouped by category, each split into an every-day list (one day's portion per slot) and a varies list (item + notes on which days and doses), plus peptide mixing and expiry warnings |
| POST / DELETE | `/restock/checks` | Tick items off; mark the period done |
| CRUD | `/time-slots` | The user's slots, with reminder and nag settings |
| CRUD | `/reminders` | Custom reminders |
| GET | `/history?entity_table=&entity_id=&since=` | Change sets and changes, filterable to a single item |
| POST | `/history/{change_set_id}/revert?force=` | Undo a change set (409 on conflicts unless `force`) |
| POST | `/import?dry_run=` | Bulk-create a whole stack from JSON, for the LLM's first load |
| GET | `/export` | All of the user's data as JSON |

**Conventions**

- JSON in and out. Dates as `YYYY-MM-DD`, timestamps as ISO 8601 with an offset.
- Errors follow one shape: `{error: {code, message, details}}`.
- List endpoints use cursor pagination.
- Every mutating endpoint that an LLM might call in bulk supports `dry_run`.
- Writes can carry `If-Match: <updated_at>` so the app and the LLM don't silently overwrite each other's changes.
- A `read`-scope API key gets 403 on any non-GET route. Routes marked *app only* reject API keys entirely.
- The OpenAPI spec is served at `/api/v1.1/openapi.json`, with clear descriptions on every field, because LLMs (and the future MCP server) will rely on it. Example: a medication label photo becomes a single `POST /items`.

John will specify the LLM capabilities in more detail later.

## Journal

The journal records how you feel, as often as you like, so your LLM can later line it up against stack changes. Every field is optional, and an entry shows only what was answered.

### Entries

- Make an entry any time, as many as you want a day. `recorded_at` defaults to now and can be edited.
- An entry can have any of these, but needs **at least one**:
  - a 1–10 rating for any of your metrics;
  - exercise (type, minutes, intensity 1–10);
  - sleep hours;
  - free-text notes;
  - tags.
- Metrics you didn't answer are not stored, and never shown as blank or zero.

### Metrics

- **Predefined list**, copied into each new user's account: Mood, Energy, Sleep quality, Focus, Stress, Anxiety, Libido, Appetite, Soreness / pain, Digestion.
- **Custom metrics** per user: a name, an optional description, labels for the low and high ends (e.g. *exhausted* / *wired*) and a sort order. The scale is 1–10 for every metric, so ratings compare cleanly.
- Any metric, predefined or custom, can be hidden or reordered. Hiding a metric (archiving it) keeps its past ratings.

### Screens

| Screen | Behavior |
| --- | --- |
| **Quick entry** | Opened from a **+ Journal** button on Today, and from the Journal tab. Each metric is a row of 1–10 chips; leave a row untouched to skip it, and tap again to clear it. Exercise, sleep hours, notes and tags sit below the ratings. **Save** is enabled once anything is filled in. |
| **Journal timeline** | Entries grouped by day, newest first. Each card shows the time, only the answered ratings, and any notes or tags. Tap a card to edit it. |
| **Metrics** (in Settings) | Add, rename, hide and reorder metrics. |

Journal is the fifth bottom tab, with a + Journal shortcut on Today. Scope: the journal tables and migrations ship in phase 1 (v1), so nothing needs migrating later. The screens and endpoints are phase 2, built right after the core tracker works.

### Data & API

| Table | Key fields | Notes |
| --- | --- | --- |
| `journal_metrics` | user\_id, key, name, description, low\_label, high\_label, is\_predefined, sort\_order, archived\_at | Seeded from the predefined list when a user is created |
| `journal_entries` | user\_id, recorded\_at (`timestamptz`), notes, tags (`text[]`), exercise\_type, exercise\_minutes, exercise\_intensity, sleep\_hours | At least one field or rating required |
| `journal_ratings` | entry\_id, metric\_id, value (1–10, check constraint) | Unique on (entry\_id, metric\_id); a row exists only if the metric was answered |

- `CRUD /journal`, filterable by date range, metric and tag.
- `CRUD /journal/metrics`.
- `GET /timeline?from=&to=` returns one feed in time order: dose logs, item changes from the change history, pauses and resumes, cycle windows, and journal entries. This is what the LLM reads when it compares how you felt against what you changed.
- Journal writes are recorded in the change history too.

## Non-functional requirements & security

This is personal health data, so the server is private by default and every security choice favors being safe over being convenient.

- **Transport**: HTTPS only, via `tailscale serve` now and NGINX on 443 later. The server binds to loopback by default.
- **Secrets**: the JWT secret and the database password are generated at install. API keys and passwords are only ever stored hashed. Logs leave out tokens, keys and request bodies.
- **On the phone**: the token is in the Keystore and can be tied to biometrics. The app hides its content in the recent-apps switcher (`FLAG_SECURE`, optional in Settings).
- **Backups**: `hedonist db backup` (`pg_dump`), and the README includes a sample nightly cron line. Change history covers small mistakes; backups cover disasters.
- **Testing**:
  - pytest against a real Postgres (testcontainers or the Compose stack) for every route, including the cross-user isolation tests and the revert tests.
  - Golden-case tests for the plan logic: every other day, 5 on / 2 off, cycle windows, a cycled item with no window, a pause that overlaps a window, titration phases, a daylight-saving change, exceptions, as-needed items left out of the plan.
  - Jest for the app's nag scheduler: what gets scheduled, cancelled and snoozed, and stop-for-today.
- **Offline**: the app caches the last plan, read-only. Dose logs made offline are queued and synced later; logs from the phone carry the time the dose was actually taken.
- **Disclaimer**: the app records intent and history. It does not check for interactions or give dosing advice.

## Deferred / future work

None of these are in v1, but the schema above is designed so they can be added without breaking anything.

- **Inventory**: how much is left (capsules in a bottle, mg left in a vial), and low-stock or reorder alerts. John wants this, but not yet.
- An **MCP server** that wraps the API and decides which routes the LLM can see. John will also spec the LLM capabilities.
- Push notifications from the server (FCM or ntfy), so changes made by an LLM update reminders without opening the app.
- A web app behind NGINX on 443, and an iOS build.
- Adherence stats and links to lab results or Health Connect.
- A second API version, and a real deprecation and upgrade process.

## Decisions log (round 1, Dec 4)

All 16 first-round questions are answered and written into the sections above.

| # | Topic | Decision |
| --- | --- | --- |
| 1 | Dose logging | Take and Skip per item, Take all per slot (and per category within a slot); the time taken is logged |
| 2 | Phone credentials | Store the username and token only; biometrics unlock the app while the token is valid |
| 3 | Session length | Hard 30 days per sign-in; sign out one device or all devices; Devices screen |
| 4 | Time slots | User-defined, each with its own reminder time |
| 5 | Reminders | Per-slot reminder, then nags until everything is taken or skipped; snooze 5/30/60 min; confirmed stop per slot |
| 6 | Cycles | The server stores cycle notes; cycled = notes present; John or his LLM sets the windows; no server suggestions |
| 7 | Resume date | Remind, then reactivate on confirm, and put back in Restock |
| 8 | Restock | Always the next 7 days; separate list per category; restock-day setting (Wed) with nags |
| 9 | Inventory | Later |
| 10 | Peptide math | U-100 conversion; track the reconstitution date and mixed-vial expiry |
| 11 | Medications | All extra fields optional; meant to be filled by an LLM from a photo |
| 12 | Network | HTTPS via `tailscale serve`; NGINX on 443 for a future web app |
| 13 | Stack | FastAPI + **Postgres** + Expo; repos `HedonistStack-server` and `HedonistStack-app` |
| 14 | LLM permissions | `full` and `read` keys; full change history with revert |
| 15 | Birthdate | Stored as a real date for future use |
| 16 | Time zones | Reminders follow the phone's local time zone |
| — | New: As needed | Items on hand without a schedule, logged from a screen linked on Today |
| — | New: Journal | Noted under Deferred; to spec next |

## Decisions log (round 2, Dec 4)

| # | Topic | Decision |
| --- | --- | --- |
| 1 | Nag duration | Nags repeat until everything in the slot is taken or skipped, Stop nagging is confirmed, or local midnight arrives; there is no other limit. The interval is still configurable (default 15 min) |
| 2 | Stop nagging scope | That slot, today only |
| 3 | Biometric re-lock | Lock after 30 min in the background; device PIN only when no biometrics are enrolled or after 3 failed attempts |
| 4 | Extra doses | Extra dose picker on the As needed screen: choose a scheduled item, change the dose, log it as `extra` |
| 5 | Restock | One screen: per category, an every-day list (one day's portion per slot) plus a varies-this-week list with notes |
| 6 | Postgres install | Docker Compose by default; `--host-postgres` and `--db-url` as alternatives |
| 7 | Vial shelf life | 28-day default, editable per vial |
| 8 | Undo in the app | None in v1; undo through the API, LLM or CLI only |
| 9 | Journal | Optional 1–10 ratings per entry from a predefined list plus custom metrics per user; only answered ones are shown. Spec in the Journal section |

## Decisions log (round 3, Dec 4)

| # | Topic | Decision |
| --- | --- | --- |
| 1 | Journal scope | Schema in v1; screens and API in phase 2, right after the core tracker |
| 2 | Journal placement | Fifth bottom tab, plus a + Journal shortcut on Today |
| 3 | Restock totals | Every-day rows show the 7-day total in smaller text |
| 4 | Unfinished slots | Past unlogged doses show as missed (muted) and can still be logged late |

## Open questions

None right now. The next input from John is the **LLM capabilities spec** (what the LLM and the future MCP server can do through the API), which goes in a new section.
