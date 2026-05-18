# claude-skill-biotime

A [Claude Code](https://docs.claude.com/en/docs/claude-code) skill for querying and auditing a **ZKBio Time / BioTime 8.x** server (ZKTeco biometric attendance system) through natural language.

Ask Claude:
- *"Give me a BioTime audit overview"*
- *"Which terminals are offline?"*
- *"How many punches did we get on May 17?"*
- *"Audit employee 3's attendance for May"*
- *"Show me everyone who didn't punch yesterday"*

It also ships a standalone CLI (`scripts/biotime`) you can drive from a normal shell.

## What's in the box

| File / dir | Purpose |
|---|---|
| `SKILL.md` | Claude's instructions: when to trigger, command playbook |
| `scripts/biotime` | Single-file Python CLI: auth, list, get, count, raw, export, audit |
| `reference/API_REFERENCE.md` | Live-verified catalog of ~80 endpoints, with response shapes and quirks |
| `config/config.example.yaml` | Config template |
| `LICENSE` | MIT |

## Install

### As a Claude Code skill (recommended)

```bash
git clone https://github.com/fadyelgawly/claude-skill-biotime ~/.claude/skills/biotime
```

That's it — Claude Code will pick up `~/.claude/skills/biotime/SKILL.md` automatically in any session on this machine.

### Configure credentials

```bash
mkdir -p ~/.config/biotime
cp ~/.claude/skills/biotime/config/config.example.yaml ~/.config/biotime/config.yaml
chmod 600 ~/.config/biotime/config.yaml
# edit the file: set url, username, password
```

Or use env vars: `BIOTIME_URL`, `BIOTIME_USERNAME`, `BIOTIME_PASSWORD`, `BIOTIME_TIMEOUT`.

### Verify

```bash
~/.claude/skills/biotime/scripts/biotime login
~/.claude/skills/biotime/scripts/biotime audit overview
```

You should see a JSON snapshot with employee/department/terminal/transaction counts and per-terminal health.

## CLI tour

```bash
biotime status                                   # config + token state
biotime resources                                # auto-discover all resource roots
biotime count transactions                       # cheap total via page_size=1
biotime list employees --search Mina --format table
biotime list transactions \
  --filter "start_time=2026-05-01 00:00:00" \
  --filter "end_time=2026-05-31 23:59:59" \
  --all --limit 5000
biotime get employees 3
biotime export transactions \
  --filter "start_time=2026-05-01 00:00:00" \
  --filter "end_time=2026-05-31 23:59:59" \
  --out /tmp/may.json
biotime raw GET /att/api/monthlyAbsenceReport/ \
  --param start_date=2026-05-01 --param end_date=2026-05-31
```

### Audit subcommands

All accept `--date YYYY-MM-DD` / `--days N` / `--month YYYY-MM` / `--start ... --end ...` (default: today).

```bash
biotime audit overview                           # system snapshot
biotime audit device-health --stale-minutes 60   # per-terminal online + last-activity age
biotime audit no-punches --date 2026-05-17       # active employees with zero punches in window
biotime audit incomplete-days --month 2026-05    # days with only IN or only OUT
biotime audit duplicates --days 7 --window-seconds 60   # likely double-scans
biotime audit summary --month 2026-05            # per-employee punch counts + first/last
biotime audit employee --emp-code 3 --month 2026-05     # day-by-day for one person
```

## Known resource shortcuts

`employees`, `departments`, `areas`, `positions`, `resigns`, `terminals`, `transactions`, `leaves`, `overtimes`, `manuallogs`, `webpunches`, `holidays`, `attschedules`, `attshifts`, `trainings`, `system-settings`, `device-status`, `daily-present`, `daily-absent`.

For anything else (e.g. the 50+ `/att/api/*Report/` endpoints), pass an absolute path:

```bash
biotime list /att/api/timeintervals/
biotime raw GET /att/api/monthlyStatusReport/ --param start_date=2026-05-01 --param end_date=2026-05-31
```

## Where to look when something doesn't fit

`reference/API_REFERENCE.md` documents the live response envelope (it's `data`, not `results` — the VuePress docs are wrong) plus 80+ endpoints. The official manual is also useful: [BioTime 8.5 API User Manual (PDF)](https://www.zkteco.me/download-file/2051).

## Requirements

- Python 3.9+ with [`requests`](https://pypi.org/project/requests/). [`PyYAML`](https://pypi.org/project/PyYAML/) optional (JSON config also works).
- Claude Code if you want the conversational interface; the CLI works standalone.
- Network access to your BioTime server.

## Security notes

- Credentials live only in `~/.config/biotime/config.yaml` (chmod 600) or env vars. Never committed.
- JWT tokens cached at `~/.cache/biotime/token.json` (chmod 600), auto-refreshed near expiry.
- `.gitignore` excludes both — but double-check before contributing.

## License

[MIT](LICENSE) — use it however you like.
