# 27. Reports and report schedules

**Where:** web app `/farms/[farmId]/reports/new` (Reports → Generate report) and `/reports/schedules` · API
`POST /api/v1/farms/:farmId/reports` (`POST …/reports/preview-count` estimates the rows) and
`POST /api/v1/farms/:farmId/report-schedules`.
**Farm:** Shapla Dairy Farm (must be Active to generate).
**Needs:** everything above. Do this step last.

Reports are made in the background: you get a **Report Ready** notification (and an email, if turned on), then
**Download** from the report page.

Who may generate what: Farm Summary → Owner, Manager · Animal, Weight → Owner, Manager, Vet · Milk, Feed → Owner,
Manager, Worker (PDF / CSV, at most 31 days) · Health, Vaccination, Treatment → Owner, Manager, Vet · Inventory,
Expense, Income, Finance → Owner, Manager, Accountant · Audit Log → Owner only · Device, Sensor → Owner, Manager, Vet.

Limits: the date range may not reach into the future and is at most 366 days (Sensor 31, Audit Log 92). Health and Farm
Summary have no CSV. Each person may make **10 reports per hour**.

## 27.1 Reports

`reportFormat` = `PDF` / `Excel` / `CSV` / `JSON`. Leave `filters` empty unless given.

| #    | Entered by                      | reportType   | reportFormat | reportName                              | dateRange from | dateRange to | filters            |
| ---- | ------------------------------- | ------------ | ------------ | --------------------------------------- | -------------- | ------------ | ------------------ |
| RP01 | Md. Abdur Rahim (Owner)         | Farm Summary | PDF          | Shapla Dairy – November 2026 summary    | 2026-11-01     | 2026-11-30   | —                  |
| RP02 | Nasrin Akter (Manager)          | Animal       | Excel        | Herd register – November 2026           | 2026-01-01     | 2026-11-30   | —                  |
| RP03 | Nasrin Akter (Manager)          | Milk         | PDF          | Milk production – last week of November | 2026-11-24     | 2026-11-30   | —                  |
| RP04 | Md. Jamal Uddin (Worker)        | Milk         | CSV          | Morning milk – November                 | 2026-11-01     | 2026-11-30   | session: `Morning` |
| RP05 | Nasrin Akter (Manager)          | Feed         | Excel        | Feed use – November 2026                | 2026-11-01     | 2026-11-30   | —                  |
| RP06 | Dr. Kamrul Hasan (Veterinarian) | Weight       | CSV          | Growth check – Oct–Nov 2026             | 2026-10-01     | 2026-11-30   | —                  |
| RP07 | Dr. Kamrul Hasan (Veterinarian) | Health       | PDF          | Herd health – November 2026             | 2026-11-01     | 2026-11-30   | —                  |
| RP08 | Dr. Kamrul Hasan (Veterinarian) | Vaccination  | PDF          | Vaccination register – November 2026    | 2026-11-01     | 2026-11-30   | —                  |
| RP09 | Nasrin Akter (Manager)          | Treatment    | Excel        | Treatments – Oct–Nov 2026               | 2026-10-01     | 2026-11-30   | —                  |
| RP10 | Tanvir Ahmed (Accountant)       | Inventory    | Excel        | Stock ledger – November 2026            | 2026-11-01     | 2026-11-30   | —                  |
| RP11 | Tanvir Ahmed (Accountant)       | Expense      | CSV          | Expenses – November 2026                | 2026-11-01     | 2026-11-30   | —                  |
| RP12 | Tanvir Ahmed (Accountant)       | Income       | PDF          | Income – November 2026                  | 2026-11-01     | 2026-11-30   | —                  |
| RP13 | Md. Abdur Rahim (Owner)         | Finance      | PDF          | Profit and loss – November 2026         | 2026-11-01     | 2026-11-30   | —                  |
| RP14 | Md. Abdur Rahim (Owner)         | Audit Log    | Excel        | Change history – Sep–Nov 2026           | 2026-09-01     | 2026-11-30   | —                  |
| RP15 | Nasrin Akter (Manager)          | Device       | PDF          | Devices and assignments – November 2026 | 2026-11-01     | 2026-11-30   | —                  |
| RP16 | Md. Abdur Rahim (Owner)         | Sensor       | CSV          | Sensor readings – November 2026         | 2026-11-01     | 2026-11-30   | —                  |

The numbers are `REP-2026-00001` … in the order they are made.

API example (RP04):

```json
{
  "reportType": "Milk",
  "reportFormat": "CSV",
  "reportName": "Morning milk – November",
  "dateRange": { "from": "2026-11-01", "to": "2026-11-30" },
  "filters": { "session": "Morning" }
}
```

## 27.2 Report schedules

A schedule makes the report automatically as the person who created it (the backend must run with
`JOBS_ENABLED=true`). `frequency` = `Daily` (covers yesterday) / `Weekly` + `dayOfWeek` (0 = Sunday … 6 = Saturday;
covers the 7 days before) / `Monthly` + `dayOfMonth` (1–28; covers the previous month). `hour` = 0–23, Bangladesh time.
Limits: 5 schedules per person per farm, 20 per farm. The working week in Bangladesh starts on **Saturday**, so the
weekly ones run on Saturday morning.

| #    | Created by                      | name                    | reportType   | reportFormat | frequency | dayOfWeek | dayOfMonth | hour |
| ---- | ------------------------------- | ----------------------- | ------------ | ------------ | --------- | --------- | ---------- | ---- |
| SC01 | Md. Abdur Rahim (Owner)         | Weekly milk report      | Milk         | PDF          | Weekly    | 6         | —          | 8    |
| SC02 | Md. Abdur Rahim (Owner)         | Monthly farm summary    | Farm Summary | PDF          | Monthly   | —         | 1          | 9    |
| SC03 | Md. Abdur Rahim (Owner)         | Monthly profit and loss | Finance      | Excel        | Monthly   | —         | 1          | 10   |
| SC04 | Md. Abdur Rahim (Owner)         | Monthly change history  | Audit Log    | Excel        | Monthly   | —         | 2          | 9    |
| SC05 | Nasrin Akter (Manager)          | Daily milk sheet        | Milk         | CSV          | Daily     | —         | —          | 7    |
| SC06 | Nasrin Akter (Manager)          | Weekly feed use         | Feed         | Excel        | Weekly    | 6         | —          | 8    |
| SC07 | Nasrin Akter (Manager)          | Monthly stock report    | Inventory    | Excel        | Monthly   | —         | 1          | 8    |
| SC08 | Tanvir Ahmed (Accountant)       | Weekly expenses         | Expense      | CSV          | Weekly    | 6         | —          | 18   |
| SC09 | Tanvir Ahmed (Accountant)       | Monthly income          | Income       | PDF          | Monthly   | —         | 1          | 11   |
| SC10 | Dr. Kamrul Hasan (Veterinarian) | Weekly vaccination list | Vaccination  | PDF          | Weekly    | 6         | —          | 7    |

`POST …/report-schedules/preview` with `{ "frequency": "Weekly", "dayOfWeek": 6, "hour": 8 }` shows the next three runs
and the period each one covers, without saving.

API example (SC01):

```json
{ "name": "Weekly milk report", "reportType": "Milk", "reportFormat": "PDF", "frequency": "Weekly", "dayOfWeek": 6, "hour": 8 }
```

After saving: **pause** SC04 (`PATCH …/report-schedules/:id` with `{ "isActive": false }`) to see a paused schedule.

## Optional checks

| Check                                                                     | Expected                        |
| ------------------------------------------------------------------------- | ------------------------------- |
| Tanvir Ahmed (Accountant) asks for an Animal report                       | the type is not offered / 403   |
| Sensor report for 2026-09-01 – 2026-11-30                                 | refused: more than 31 days      |
| Health report as CSV                                                      | refused: Health has no CSV      |
| Md. Jamal Uddin's report list                                             | only his own report (RP04)      |
| Generate a report on Brahmaputra Livestock Research Unit (still in Setup) | refused: the farm is not Active |
