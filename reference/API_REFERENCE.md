# BioTime 8.0 (ZKBio Time) API Reference

**Source:** ZKBio Time 8.0 `/docs/api-docs/` HTML + live API probing.

This reference documents what the live server actually returns. Where the official VuePress docs disagree with the live API, the live behavior is documented here. Example URLs use a placeholder host — replace with your own server.

---

## 1. Authentication

### Obtain JWT token

`POST /jwt-api-token-auth/`

Request body (JSON):
```json
{"username": "<user>", "password": "<password>"}
```

Response (200):
```json
{"token": "eyJ0eXAi...Dk-E"}
```

The JWT payload contains `user_id`, `username`, `exp` (epoch seconds — **valid 7 days** from `orig_iat`), `email`, `orig_iat`.

Alternative endpoints (less common): `POST /api-token-auth/` (legacy DRF token), `POST /staff-api-token-auth/` (for self-service `/staff/api/` endpoints).

### Use the token

All authenticated requests need this header:
```
Authorization: JWT <token>
```

Note: legacy token uses `Authorization: Token <token>`. JWT is what this server returns.

### Errors
- `401` — token missing / invalid / expired → re-auth
- `403` — token valid but user lacks permission
- `400` — bad request body (POST/PUT)
- `404` — resource or path doesn't exist
- `405` — method not allowed (e.g. GET on auth endpoint)
- `500` — server-side error
- Cold-start requests may take 30–45 seconds; warm requests are ~1–3 seconds

---

## 2. Response envelope

**Every list endpoint returns this shape** (NOT the standard DRF `results[]` shape):

```json
{
  "count": 233,
  "next": "http://.../employees/?page=2&page_size=2",
  "previous": null,
  "msg": "",
  "code": 0,
  "data": [ {...}, {...} ]
}
```

- `data` is the array (NOT `results`).
- `code == 0` means success; non-zero usually accompanies a `msg`.
- `next`/`previous` are absolute URLs (use directly for paging).
- Single-resource GET (`/employees/{id}/`) returns the object directly, no envelope.

### Pagination params
| Param | Default | Notes |
|---|---|---|
| `page` | 1 | 1-indexed |
| `page_size` | 10 | Max ~1000 in practice |

### Common list query params
| Param | Behavior |
|---|---|
| `search` | Full-text on common name/code fields |
| `ordering` | Field name, prefix `-` for desc (e.g. `-punch_time`) |
| `<field>` | Exact match |
| `<field>_icontains` | Case-insensitive substring match |
| `start_time`, `end_time` | Date range filters (format `YYYY-MM-DD HH:MM:SS`) |

---

## 3. API roots (discovered live)

| Root | Resources |
|---|---|
| `/personnel/api/` | departments, areas, positions, employees, **resigns** (hidden from root listing) |
| `/iclock/api/` | terminals, transactions |
| `/att/api/` | 60+ endpoints — rules, schedules, shifts, leaves, manuallogs, holidays, overtimes, breaktimes, plus 50+ report endpoints |
| `/staff/api/` | Self-service (employee-app): leaves, overtimes, manuallogs, trainings, changeschedules |
| `/base/api/` | systemSettings, security_policies, deviceStatus, dailyPresent, dailyAbsent, celery_task, etc. |

Hit any root path with `Accept: application/json` to get a fresh URL list (e.g. `GET /att/api/`).

---

## 4. Personnel — Employees

`/personnel/api/employees/`

### List — `GET /personnel/api/employees/`
Filter params (verified): `emp_code`, `emp_code_icontains`, `first_name`, `last_name`, `*_icontains`, `department`, `areas`, `position`, `app_status`, `gender`, `hire_date`, `search`, `ordering`.

### Get — `GET /personnel/api/employees/{id}/`

### Create — `POST /personnel/api/employees/`
Required: `emp_code`, `department` (int id), `area` (list of int ids).
Optional: `first_name`, `last_name`, `nickname`, `hire_date` (YYYY-MM-DD, default today), `gender` (M/F/S), `mobile`, `national`, `address`, `email`, `app_status` (1=enable, 0=disable), `app_role`, plus all the device-side fields (`device_password`, `card_no`, `verify_mode`, etc.).

### Update — `PUT|PATCH /personnel/api/employees/{id}/`
### Delete — `DELETE /personnel/api/employees/{id}/`

### Sample response fields (live)
```
id, emp_code, first_name, last_name, nickname, format_name, photo, full_name,
device_password, card_no,
department: {id, dept_code, dept_name},
position, hire_date, gender, birthday, verify_mode, emp_type,
contact_tel, office_tel, mobile, national, city, address, postcode, email,
enroll_sn, ssn, religion,
attemployee: {id, enable_attendance, enable_overtime, enable_holiday, enable_schedule},
dev_privilege,
area: [{id, area_code, area_name}, ...],
app_status, app_role, update_time,
fingerprint, face, palm, vl_face,
<custom_fields>          # e.g. "الموقف من التجنيد" in this deployment
```

---

## 5. Personnel — Departments

`/personnel/api/departments/`

### List
Filters: `dept_code`, `dept_name`, `*_icontains`, `parent_dept`, `ordering` (id|dept_code|dept_name).

### Create
Required: `dept_code` (string), `dept_name` (string).
Optional: `parent_dept` (int id).

### Sample fields
```
id, dept_code, dept_name, parent_dept
```

---

## 6. Personnel — Areas

`/personnel/api/areas/`

### List
Filters: `area_code`, `area_name`, `*_icontains`, `parent_area`, `ordering`.

### Create
Required: `area_code`, `area_name`. Optional: `parent_area`.

### Sample fields
```
id, area_code, area_name, parent_area, parent_area_name
```

---

## 7. Personnel — Positions

`/personnel/api/positions/`

### List / Create
Required: `position_code`, `position_name`. Optional: `parent_position`.

---

## 8. Personnel — Resigns

`/personnel/api/resigns/` (note: NOT `/resignations/`; not listed in root catalog but works)

### List
Filters: `employee`, `resign_type`, `resign_date`, `*_icontains`.

### Create
Required: `employee` (int id), `resign_type` (int), `resign_date` (YYYY-MM-DD), `disableatt` (bool).
Optional: `reason` (string).

### Sample fields
```
id,
employee: {id, emp_code, first_name, last_name, format_name, full_name, hire_date, dept_name, department, position, position_name},
resign_date, resign_type, disableatt
```

---

## 9. iClock — Terminals (devices)

`/iclock/api/terminals/`  (NOT `/iclock/api/devices/` — that's 404)

### List
Filters: `sn`, `alias`, `state`, `area`, `*_icontains`.

### Create
Required: `sn` (serial), `alias` (display name), `ip_address`.
Optional: `terminal_tz`, `heartbeat`, `area`, `port`, `longitude`, `latitude`.

### Sample fields (live)
```
id, sn, ip_address, alias, terminal_name, fw_ver, push_ver,
state,                   # "1" = online (live observed)
terminal_tz,             # offset hours
area: {id, area_code, area_name},
last_activity,           # last heartbeat / push
user_count, fp_count, face_count, palm_count, transaction_count,
push_time, transfer_time, transfer_interval,
is_attendance, area_name
```

**Health-check signals**: `state`, `last_activity` (gap from now), `transaction_count` (deltas over time).

---

## 10. iClock — Transactions (the core attendance log)

`/iclock/api/transactions/`

These are raw punch records (one row per check). This is **the primary data source for attendance audits**.

### List
Filters: `emp_code`, `terminal_sn`, `terminal_alias`, `start_time`, `end_time`, `punch_state`, `ordering` (e.g. `-punch_time`).
Date format for `start_time` / `end_time`: `YYYY-MM-DD HH:MM:SS` (URL-encode the space as `%20`).

### Get — `GET /iclock/api/transactions/{id}/`

### Export — `GET /iclock/api/transactions/export/?export_type=csv|txt|xls&...`

### Sample fields (live)
```
id, emp (int FK), emp_code, first_name, last_name, department, position,
punch_time,              # "YYYY-MM-DD HH:MM:SS", in terminal local time
punch_state,             # "0"=Check In, "1"=Check Out, "2"=Break Out,
                         # "3"=Break In, "4"=Overtime In, "5"=Overtime Out
punch_state_display,     # human label
verify_type, verify_type_display,
                         # 0=Any, 1=FP, 2=Pin, 3=Card, 4=ID, 5=Reserved, 6=Q, 7=Pwd, 15=Face, 16=Palm...
work_code, gps_location, area_alias,
terminal_sn, temperature, is_mask, terminal_alias,
upload_time              # when device pushed it to the server
```

---

## 11. Attendance (`/att/api/`)

### Configuration resources
| Path | Purpose |
|---|---|
| `att_rules` | Attendance rule sets |
| `attschedules` | Employee→shift assignment |
| `attshifts` | Shift definitions (timetable, cycle) |
| `breaktimes` | Break time definitions |
| `timeintervals` | Time interval blocks for shifts |
| `shift_details` | Shift detail records |
| `holidays` | Holiday calendar |
| `tempschedules` | Temporary schedule overrides |
| `changeschedules` | Schedule change requests |
| `deptattrules` | Per-department rules |
| `calculation` | Trigger attendance recalculation |

### Workflow resources
| Path | Purpose |
|---|---|
| `leaves` | Leave requests (with approval workflow) |
| `overtimes` | Overtime requests |
| `manuallogs` | Manual punch corrections (with approval workflow) |
| `webpunches` | Punches submitted via web/app |
| `trainings` | Training records |
| `leavegroups`, `leavegroupdetails` | Leave entitlement groups |
| `leaveyearbalances` | Per-year leave balances per employee |

### Report endpoints (~50+, all GET)
All accept `start_date`, `end_date` (YYYY-MM-DD), often `emp_code`, `department`, `area`, plus pagination. Return same envelope.

**Daily**: `dailyActivityReport`, `dailyOvertimeReport`, `dailyLeaveReport`, `dailyLateInReport`, `dailyEarlyOutReport`, `dailyAbsentReport`, `dailyExceptionReport`, `dailyMultiplePunchParingReport`, `dailyMultipleBreakParingReport`

**Weekly**: `weeklyWorkedHoursReport`, `weeklyOvertimeReport`

**Monthly**: `monthlyStatusReport`, `monthlyWorkHoursReport`, `monthlyPunchReport`, `monthlyOvertimeReport`, `monthlyAbsenceReport`

**Per-employee**: `employeeOvertimeReport`, `employeeLeaveReport`, `empSummaryReport`, `empScheduleReport`

**Punch pairing / time card**: `transactionReport`, `firstLastReport`, `firstInLastOutReport`, `timeCardReport`, `totalTimeCardReportV2`, `punchParingReport`, `scheduledPunchReport`

**Summaries**: `departmentSummaryReport`, `groupSummaryReport`, `departmentOvertimeReport`, `groupOvertimeReport`, `leaveBalanceSummaryReport`

**Misc**: `sageVIPReport`, `appReport`

**Staff (self-service) variants**: `staffTransactionReport`, `staffScheduledlogReport`, `staffTotalTimeCardReportV2`, `staffSummaryReport`, `staffMultipleTransactionReport`, `staffBreakTimeReport`, `stafftimeCardReport`

**Report params**: `report_params`, `report_template`, `report_setting` (configuration for reports).

### Sample `leaves` fields (live)
```
id, emp_code, first_name, last_name, department, position,
workflow_engine, workflow_name,
start_time, end_time, apply_reason, apply_time,
pay_code, pay_code_name, attachment,
approval_status, approval_status_display, approval_remark, approval_time,
last_approver, approver
```

### Sample `manuallogs` fields (live)
```
id, emp_code, first_name, last_name, department,
workflow_engine, workflow_name,
punch_time, punch_state, punch_state_display,
apply_reason, apply_time, work_code, attachment,
approval_status, approval_status_display, approval_remark, approval_time,
last_approver, approver
```

---

## 12. Staff self-service (`/staff/api/`)

Endpoints employees themselves use via the staff app:
- `leaves`, `overtimes`, `manuallogs`, `trainings`, `changeschedules`

Requires `Authorization: JWT <token>` from `/staff-api-token-auth/` (employee user, not admin).

---

## 13. System (`/base/api/`)

| Path | Purpose |
|---|---|
| `systemSettings` | Global system settings |
| `security_policies` | Password/login policies |
| `email_template` | Notification templates |
| `userNotification` | User notifications |
| `deviceStatus` | Device online/offline status snapshot |
| `dailyPresent`, `dailyAbsent` | Daily presence rollups |
| `dailyCalcAbsence` | Computed absence (also aliased as `dailyCalcNormal/Late/Early/LateEarly`) |
| `autoExportTask` | Scheduled export tasks |
| `celery_task` | Background task status |
| `todo_list` | System to-do items |

---

## 14. Practical patterns

### Auto-pagination
```python
url = f"{BASE}/iclock/api/transactions/?page_size=1000"
while url:
    r = requests.get(url, headers=auth)
    for row in r.json()["data"]:
        yield row
    url = r.json()["next"]
```

### Date-range punches for an employee
```
GET /iclock/api/transactions/?emp_code=3&start_time=2026-05-01%2000:00:00&end_time=2026-05-31%2023:59:59&ordering=punch_time&page_size=1000
```

### Pair punches (no native pairing endpoint — derive client-side)
Group `data[]` by `(emp_code, date(punch_time))`, sort by `punch_time`, then pair Check In (state `0`) with the next Check Out (state `1`).

### Device health
```
GET /iclock/api/terminals/?page_size=100
```
Flag rows where `state != "1"` or `last_activity` is more than e.g. 1 hour stale.

### Count without fetching
List endpoints return total `count` in the envelope — request `page_size=1` for cheap counts.
