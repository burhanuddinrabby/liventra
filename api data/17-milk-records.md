# 17. Milk records

**Where:** web app `/farms/[farmId]/milk-records/new` (Milk Production → Log Milk) and `/bulk` (Session Round) · API
`POST /api/v1/farms/:farmId/milk-records` and `POST …/milk-records/bulk`.
**Farm:** Shapla Dairy Farm.
**Entered by:** Md. Jamal Uddin or Shahida Begum (Workers).
**Needs:** animals (step 10) and the calvings of step 14 (Lali and Moyna calved in November).

The milking cows now are Lali (fresh, calved 18 Nov), Moyna (calved 2 Nov), Shonali (7 months into lactation) and Bijli
(local Munshiganj cow). Sheuli, Champa and Kajol are close to calving and dried off, so they are not milked.

`milkingSession` = `Morning` / `Afternoon` / `Evening` / `Night` · `unit` = `liter` / `ml` · `quality` = `Excellent` /
`Good` / `Average` / `Poor` / `Rejected` · `milkingMethod` = `Manual` / `Milking Machine` / `Automatic`.
Fat, protein and SNF (%) come from the collection centre's milk tester. Leave them empty when not measured: empty means
"not measured", never 0.

## 17.1 Single records

| #    | Entered by      | animalId          | recordDate | milkingSession | quantity | unit  | fatPercentage | proteinPercentage | snfPercentage | quality   | milkingMethod | remarks                                             |
| ---- | --------------- | ----------------- | ---------- | -------------- | -------- | ----- | ------------- | ----------------- | ------------- | --------- | ------------- | --------------------------------------------------- |
| MR01 | Md. Jamal Uddin | Lali (SDF-001)    | 2026-11-28 | Morning        | 7.0      | liter | 3.8           | 3.2               | 8.3           | Good      | Manual        | —                                                   |
| MR02 | Shahida Begum   | Lali (SDF-001)    | 2026-11-28 | Evening        | 5.5      | liter | 4.0           | 3.3               | 8.4           | Good      | Manual        | —                                                   |
| MR03 | Md. Jamal Uddin | Shonali (SDF-002) | 2026-11-28 | Morning        | 6.0      | liter | 3.9           | 3.2               | 8.3           | Good      | Manual        | —                                                   |
| MR04 | Shahida Begum   | Shonali (SDF-002) | 2026-11-28 | Evening        | 4.5      | liter | —             | —                 | —             | Good      | Manual        | Not tested in the evening                           |
| MR05 | Md. Jamal Uddin | Moyna (SDF-003)   | 2026-11-28 | Morning        | 4.0      | liter | 4.6           | 3.4               | 8.8           | Excellent | Manual        | —                                                   |
| MR06 | Shahida Begum   | Moyna (SDF-003)   | 2026-11-28 | Evening        | 3.0      | liter | 4.8           | 3.5               | 8.9           | Excellent | Manual        | —                                                   |
| MR07 | Md. Jamal Uddin | Lali (SDF-001)    | 2026-11-29 | Morning        | 7.2      | liter | 3.8           | 3.2               | 8.2           | Good      | Manual        | —                                                   |
| MR08 | Shahida Begum   | Lali (SDF-001)    | 2026-11-29 | Evening        | 5.6      | liter | 3.9           | 3.3               | 8.4           | Good      | Manual        | —                                                   |
| MR09 | Md. Jamal Uddin | Shonali (SDF-002) | 2026-11-29 | Morning        | 5.8      | liter | 3.9           | 3.1               | 8.2           | Good      | Manual        | —                                                   |
| MR10 | Shahida Begum   | Shonali (SDF-002) | 2026-11-29 | Evening        | 4.4      | liter | —             | —                 | —             | Average   | Manual        | Slightly watery; check the udder                    |
| MR11 | Md. Jamal Uddin | Moyna (SDF-003)   | 2026-11-29 | Morning        | 4.1      | liter | 4.7           | 3.4               | 8.8           | Excellent | Manual        | —                                                   |
| MR12 | Shahida Begum   | Bijli (SDF-014)   | 2026-11-29 | Morning        | 1800     | ml    | 5.0           | 3.6               | 9.0           | Excellent | Manual        | Entered in ml to test the unit conversion (= 1.8 L) |

API example (MR01):

```json
{
  "animalId": "<_id of Lali>",
  "recordDate": "2026-11-28",
  "milkingSession": "Morning",
  "quantity": 7.0,
  "unit": "liter",
  "fatPercentage": 3.8,
  "proteinPercentage": 3.2,
  "snfPercentage": 8.3,
  "quality": "Good",
  "milkingMethod": "Manual"
}
```

## 17.2 Session round (whole herd, one session)

`/farms/[farmId]/milk-records/bulk`: date **2026-11-30**, session **Morning**, method **Manual**, unit **liter**.
Press **Check** first (`dryRun: true`), then **Save**.

| animalId          | quantity | quality   |
| ----------------- | -------- | --------- |
| Lali (SDF-001)    | 7.3      | Good      |
| Shonali (SDF-002) | 5.7      | Good      |
| Moyna (SDF-003)   | 4.2      | Excellent |
| Bijli (SDF-014)   | 1.9      | Excellent |

```json
{
  "recordDate": "2026-11-30",
  "milkingSession": "Morning",
  "milkingMethod": "Manual",
  "unit": "liter",
  "dryRun": true,
  "entries": [
    { "animalId": "<_id of Lali>", "quantity": 7.3, "quality": "Good" },
    { "animalId": "<_id of Shonali>", "quantity": 5.7, "quality": "Good" },
    { "animalId": "<_id of Moyna>", "quantity": 4.2, "quality": "Excellent" },
    { "animalId": "<_id of Bijli>", "quantity": 1.9, "quality": "Excellent" }
  ]
}
```

## 17.3 Quality change and correction

| Record       | Who                    | Action                           | Value     | reason                                            |
| ------------ | ---------------------- | -------------------------------- | --------- | ------------------------------------------------- |
| MR10 Shonali | Nasrin Akter (Manager) | Re-grade (`PATCH …/:id/quality`) | `Poor`    | CMT test positive in one quarter; milk kept apart |
| MR09 Shonali | Nasrin Akter (Manager) | Correct quantity                 | 5.8 → 5.6 | Measuring jug misread                             |

Totals for 28–30 November: about 77.8 litres (30.0 + 28.7 + 19.1).

## Optional checks

| Check                               | Expected                                                                               |
| ----------------------------------- | -------------------------------------------------------------------------------------- |
| Log milk for Tuni (SDF-009), a calf | refused: calves are not milked                                                         |
| Log MR01 again                      | refused: one record per animal, day and session                                        |
| Milk summary → Daily                | 28 Nov 30.0 L, 29 Nov 28.7 L (after the MR09 correction), 30 Nov 19.1 L (morning only) |
