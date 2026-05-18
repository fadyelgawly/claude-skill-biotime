---
name: biotime
description: Query and audit a ZKBio Time (BioTime 8.x) attendance/biometric server. Use when the user asks about BioTime, ZKBio, ZKTeco devices, punches/transactions, employees in their attendance system, attendance reports, terminal/device health, leaves, manual logs, overtimes, or any URL pointing at /personnel/api/, /iclock/api/, /att/api/, /staff/api/, or /base/api/.
---

# BioTime skill

This skill wraps a ZKBio Time 8.x server. The deployment this is configured against runs at the URL in `~/.config/biotime/config.yaml`.

You drive everything through a bundled CLI: `scripts/biotime`. It handles auth, token caching, pagination, and audit aggregations so you do not have to construct curl calls yourself.

## When to use

Trigger this skill whenever the user mentions any of:
- BioTime / ZKBio Time / ZKTeco / iclock
- "the attendance server", "the biometric system", "the punch clock"
- punches, transactions, check-in/out logs
- employees in the context of attendance/HR (vs. application users)
- terminals, devices, fingerprint/face readers
- leaves, overtimes, manual logs, shifts, schedules, holidays
- attendance reports, late/early, absences
- a URL on the configured BioTime host

## Setup (one-time, per machine)

If `~/.config/biotime/config.yaml` does not exist:
1. Ask the user for the BioTime URL, username, and password (don't assume).
2. Write the YAML config (the file `config/config.example.yaml` in this skill is the template) and `chmod 600` it.
3. Run `scripts/biotime login` to verify auth.

The CLI also accepts env vars: `BIOTIME_URL`, `BIOTIME_USERNAME`, `BIOTIME_PASSWORD`, `BIOTIME_TIMEOUT`.

JWT tokens are cached at `~/.cache/biotime/token.json` and auto-refreshed on 401 or near expiry.

## How to call the CLI

The script is at `<skill-dir>/scripts/biotime`. Call it directly with Bash. Examples below assume it is on `PATH` or referenced by its absolute path.

All commands print JSON to stdout by default. Pass `--format table` for a quick human view, `--format csv` for CSV, `--format jsonl` for streaming.

### Common patterns

```bash
# System snapshot — start most audits here. Returns counts + terminal health.
biotime audit overview

# Discover what resource roots exist on this server.
biotime resources

# List with filters. Filters use BioTime's own param names (exact match by default;
# add _icontains for case-insensitive substring). See API_REFERENCE.md.
biotime list employees --filter department=1 --page-size 50
biotime list employees --search Mina
biotime list transactions --filter "start_time=2026-05-01 00:00:00" --filter "end_time=2026-05-31 23:59:59" --all --limit 5000

# Cheap total counts (asks the server with page_size=1).
biotime count transactions --filter "start_time=2026-05-01 00:00:00" --filter "end_time=2026-05-31 23:59:59"

# Get one record.
biotime get employees 3

# Bulk export (full pagination, write to file).
biotime export transactions --filter "start_time=2026-05-01 00:00:00" --filter "end_time=2026-05-31 23:59:59" --out /tmp/may_punches.json
biotime --format csv export employees --out /tmp/employees.csv

# Anything not exposed as a shortcut — use raw:
biotime raw GET /att/api/monthlyAbsenceReport/ --param start_date=2026-05-01 --param end_date=2026-05-31
biotime raw POST /personnel/api/departments/ --data '{"dept_code":"X","dept_name":"New"}'
```

### Audit commands (compute on top of raw data)

```bash
# Health: terminal online state + last_activity age, with healthy/stale flags
biotime audit device-health --stale-minutes 60

# Who hasn't punched in the window?
biotime audit no-punches --date 2026-05-17
biotime audit no-punches --days 7
biotime audit no-punches --month 2026-05

# Days where an employee only checked IN or only checked OUT (no pair).
biotime audit incomplete-days --month 2026-05
biotime audit incomplete-days --start 2026-05-01 --end 2026-05-17 --emp-code 3

# Punches within N seconds of each other (likely duplicate scans).
biotime audit duplicates --month 2026-05 --window-seconds 60

# Per-employee summary: punch count, active days, first/last, terminals used.
biotime audit summary --month 2026-05

# Day-by-day timeline for one employee.
biotime audit employee --emp-code 3 --month 2026-05
```

### Window selectors (shared by audit subcommands)

Pass exactly one of:
- `--date YYYY-MM-DD` — single day
- `--days N` — last N days ending now
- `--month YYYY-MM` — full calendar month
- `--start ... --end ...` — explicit (date or `YYYY-MM-DD HH:MM:SS`)

Default (none given) is today.

## Known resource shortcuts (for `list` / `count` / `export`)

| Shortcut | Path |
|---|---|
| `employees` | `/personnel/api/employees/` |
| `departments` | `/personnel/api/departments/` |
| `areas` | `/personnel/api/areas/` |
| `positions` | `/personnel/api/positions/` |
| `resigns` | `/personnel/api/resigns/` |
| `terminals` | `/iclock/api/terminals/` |
| `transactions` | `/iclock/api/transactions/` |
| `leaves` | `/att/api/leaves/` |
| `overtimes` | `/att/api/overtimes/` |
| `manuallogs` | `/att/api/manuallogs/` |
| `webpunches` | `/att/api/webpunches/` |
| `holidays` | `/att/api/holidays/` |
| `attschedules` | `/att/api/attschedules/` |
| `attshifts` | `/att/api/attshifts/` |
| `trainings` | `/att/api/trainings/` |
| `system-settings` | `/base/api/systemSettings/` |
| `device-status` | `/base/api/deviceStatus/` |
| `daily-present` | `/base/api/dailyPresent/` |
| `daily-absent` | `/base/api/dailyAbsent/` |

For anything else, pass an absolute path: `biotime list /att/api/timeintervals/`.

## Response envelope (important!)

Every list endpoint returns:
```json
{"count": N, "next": "url", "previous": null, "msg": "", "code": 0, "data": [...]}
```
The array is `data` (not `results`). When the user wants "the records" you usually want `data[]`. `count` is the total across all pages — useful for cheap aggregation via `biotime count`.

## When the user asks a question — playbook

1. **"How many X are there?"** → `biotime count X [--filter ...]` (returns just the number)
2. **"List/show me X"** → `biotime list X --filter ...` (omit `--all` for first page; add `--all` only if you need to count or sort across pages)
3. **"Audit today / this week / this month"** → start with `biotime audit overview`, then drill into `audit summary`, `audit no-punches`, `audit incomplete-days`, `audit duplicates` as appropriate
4. **"Are the devices working?"** → `biotime audit device-health`
5. **"Show me employee EMP_CODE's attendance"** → `biotime audit employee --emp-code EMP_CODE --month YYYY-MM`
6. **"Punches for date X"** → `biotime list transactions --filter "start_time=X 00:00:00" --filter "end_time=X 23:59:59" --all`
7. **Anything else** → consult `reference/API_REFERENCE.md` in this skill and use `biotime raw GET /path/` with the right params.

## Tips for efficient queries

- Use `biotime count` for "how many" questions — it asks for `page_size=1`, much cheaper than fetching everything.
- For wide date ranges, prefer the server-side report endpoints under `/att/api/*Report/` (use `biotime raw GET ...`) rather than aggregating raw transactions locally.
- The server can be slow on a cold request (30–45 s on first hit, then ~1–3 s). Don't retry on a slow first call — let it finish.
- `--fields a,b,c.d` lets you project into nested fields using dot-paths (works for table/csv output).
- Many filter params are documented in `reference/API_REFERENCE.md`. Common ones: `emp_code`, `department`, `area`, `terminal_sn`, `start_time`/`end_time`, `search`, `ordering`.

## Reference

Full live-verified endpoint catalog: `reference/API_REFERENCE.md` in this skill. Always trust the live API over the official VuePress docs — at least one path (`/iclock/api/devices/` → actually `/terminals/`) and the response shape (`results` → actually `data`) differ.

## Security note

Credentials live in `~/.config/biotime/config.yaml` (chmod 600) or env vars. The JWT cache at `~/.cache/biotime/token.json` is also chmod 600. Never paste tokens or passwords into chat output.
