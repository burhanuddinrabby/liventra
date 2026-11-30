# 25. Sensor data

**Where:** web app `/farms/[farmId]/sensor-data/new` (manual entry) and `/sensor-data/import` (CSV) · API
`POST /api/v1/farms/:farmId/sensor-data` and `POST …/sensor-data/import` (multipart, `file`).
**Farm:** Shapla Dairy Farm.
**Entered by:** Dr. Kamrul Hasan (Veterinarian) or Nasrin Akter (Manager). CSV import is Owner / Manager only.
**Needs:** devices (step 23) and their assignments (step 24): a reading is linked to the animal the device was on at
that moment.

Body: the device (`deviceId`, `deviceCode` or `serialNumber`), `recordedAt` (date and time, not in the future) and
`metrics`. A missing metric means "not measured": never send 0 for it. Readings are never edited or deleted.

Metric keys and fixed units: `bodyTemperature` °C · `ruminationMinutes` min/24 h (0–1440) · `activityScore` · `steps`
(whole number) · `waterIntake` L · `feedIntake` kg · `milkYield` L · `heartRate` beats/min · `respirationRate`
breaths/min · `batteryLevel` % (0–100).
Normal values for an adult cow: body temperature 38.0–39.3 °C, rumination 400–550 min a day.

Sensor alerts are observations, not a diagnosis. In this version only battery alerts are raised (medical limits wait
for vet-supplied values).

## 25.1 Manual readings

| #   | Device (serialNumber) | Animal at that time | recordedAt                | metrics                                                                 | Note                                                        |
| --- | --------------------- | ------------------- | ------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------- |
| S01 | CT2-26-0001           | Lali                | 2026-11-28T06:00:00+06:00 | ruminationMinutes 470 · activityScore 62 · steps 3150 · batteryLevel 91 | —                                                           |
| S02 | CT2-26-0001           | Lali                | 2026-11-29T06:00:00+06:00 | ruminationMinutes 485 · activityScore 65 · steps 3320 · batteryLevel 90 | —                                                           |
| S03 | CT2-26-0002           | Shonali             | 2026-11-29T06:00:00+06:00 | ruminationMinutes 455 · activityScore 58 · steps 2980 · batteryLevel 87 | —                                                           |
| S04 | CT2-26-0002           | Shonali             | 2026-11-30T06:00:00+06:00 | ruminationMinutes 360 · activityScore 44 · steps 2210 · batteryLevel 86 | Rumination down: matches the udder problem seen on 29 Nov   |
| S05 | CT2-26-0003           | Sheuli              | 2026-11-28T06:00:00+06:00 | ruminationMinutes 410 · activityScore 81 · steps 4620 · batteryLevel 15 | Restless before calving; low battery raises a battery alert |
| S06 | RB1-26-1001           | Moyna               | 2026-11-28T08:00:00+06:00 | bodyTemperature 38.6                                                    | —                                                           |
| S07 | RB1-26-1001           | Moyna               | 2026-11-29T08:00:00+06:00 | bodyTemperature 38.7                                                    | —                                                           |
| S08 | RB1-26-1002           | Champa              | 2026-11-29T08:00:00+06:00 | bodyTemperature 38.5                                                    | —                                                           |
| S09 | RB1-26-1002           | Champa              | 2026-11-30T08:00:00+06:00 | bodyTemperature 37.9                                                    | A drop of about 0.5 °C often comes a day before calving     |
| S10 | TV3-26-0303           | Tuni                | 2026-11-28T07:00:00+06:00 | bodyTemperature 39.2                                                    | Normal for a calf                                           |
| S11 | MF20-26-0007          | Lali                | 2026-11-29T06:30:00+06:00 | milkYield 7.2                                                           | Same as milk record MR07                                    |
| S12 | MF20-26-0007          | Lali                | 2026-11-29T18:30:00+06:00 | milkYield 5.6                                                           | Same as milk record MR08                                    |
| S13 | WM15-26-0011          | Bijli               | 2026-11-29T20:00:00+06:00 | waterIntake 48                                                          | Day total from the trough meter                             |

API example (S01):

```json
{
  "serialNumber": "CT2-26-0001",
  "recordedAt": "2026-11-28T06:00:00+06:00",
  "metrics": { "ruminationMinutes": 470, "activityScore": 62, "steps": 3150, "batteryLevel": 91 }
}
```

## 25.2 CSV import

Save this as `sensor-import.csv` and upload it on `/sensor-data/import`: press **Check** first, then **Import**.
Columns may be in any order; `recordedAt` and `serialNumber` (or `deviceCode`) are required, then any metric keys.

```csv
recordedAt,serialNumber,bodyTemperature,ruminationMinutes,activityScore,steps,batteryLevel
2026-11-27T06:00:00+06:00,CT2-26-0001,,462,60,3010,92
2026-11-27T06:00:00+06:00,CT2-26-0002,,470,57,2900,88
2026-11-27T06:00:00+06:00,CT2-26-0003,,430,66,3400,16
2026-11-27T08:00:00+06:00,RB1-26-1001,38.5,,,,
2026-11-27T08:00:00+06:00,RB1-26-1002,38.4,,,,
```

Empty cells are "not measured". The first collar row and the S01 timestamps differ, so there is no "reading already
exists at this moment" conflict.

## Optional checks

| Check                      | Expected                                                             |
| -------------------------- | -------------------------------------------------------------------- |
| Enter S01 again            | 409: this device already has a reading at this moment                |
| `ruminationMinutes: 1500`  | refused: more minutes than a day has                                 |
| `recordedAt` tomorrow      | refused: in the future                                               |
| Trends → Lali, last 7 days | rumination and activity charts with a gap where nothing was recorded |
| Notifications              | a low-battery notice for CT2-26-0003                                 |
