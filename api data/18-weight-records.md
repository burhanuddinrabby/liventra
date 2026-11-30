# 18. Weight records

**Where:** web app `/farms/[farmId]/weight-records/new` (Weight & Growth → Log Weight) · API
`POST /api/v1/farms/:farmId/weight-records`.
**Farm:** Shapla Dairy Farm.
**Entered by:** Md. Jamal Uddin (Worker).
**Needs:** animals (step 10, plus the two calves of step 14.5).

Each animal already has one weight record: the `currentWeight` entered at registration (dated the day you registered
it). The rows below are the **earlier** monthly weighings, so the growth chart and the average daily gain (ADG) have a
history. Because they are older than the registration weight, they never overwrite the animal's current weight.

`weightUnit` = `kg` / `lb` · `measurementMethod` = `Digital Scale` / `Manual Scale` / `Estimated` / `Smart Device`
("Estimated" = weighing tape around the chest). The ADG is worked out by the server; never send it.

| #    | animalId          | recordedDate | weight | weightUnit | measurementMethod | remarks                                           |
| ---- | ----------------- | ------------ | ------ | ---------- | ----------------- | ------------------------------------------------- |
| WR01 | Tuni (SDF-009)    | 2026-10-30   | 82     | kg         | Digital Scale     | Monthly calf weighing                             |
| WR02 | Tuni (SDF-009)    | 2026-11-15   | 90     | kg         | Digital Scale     | —                                                 |
| WR03 | Babu (SDF-010)    | 2026-10-30   | 78     | kg         | Digital Scale     | —                                                 |
| WR04 | Babu (SDF-010)    | 2026-11-15   | 84     | kg         | Digital Scale     | Slower gain: lumpy skin since 5 Nov               |
| WR05 | Pori (SDF-007)    | 2026-10-30   | 276    | kg         | Manual Scale      | —                                                 |
| WR06 | Pori (SDF-007)    | 2026-11-15   | 283    | kg         | Manual Scale      | —                                                 |
| WR07 | Chandni (SDF-008) | 2026-11-15   | 259    | kg         | Estimated         | Weighing tape                                     |
| WR08 | Sultan (SDF-012)  | 2026-10-30   | 368    | kg         | Digital Scale     | Fattening started 10 Aug at about 300 kg          |
| WR09 | Sultan (SDF-012)  | 2026-11-15   | 381    | kg         | Digital Scale     | —                                                 |
| WR10 | Kalu (SDF-013)    | 2026-11-15   | 562    | lb         | Estimated         | Entered in lb to test the conversion (= 254.9 kg) |
| WR11 | Mithu (SDF-020)   | 2026-11-02   | 26     | kg         | Digital Scale     | Birth weight                                      |
| WR12 | Laali (SDF-021)   | 2026-11-18   | 30     | kg         | Digital Scale     | Birth weight                                      |
| WR13 | Lali (SDF-001)    | 2026-11-20   | 425    | kg         | Estimated         | Two days after calving                            |

API example (WR01):

```json
{ "animalId": "<_id of Tuni>", "recordedDate": "2026-10-30", "weight": 82, "weightUnit": "kg", "measurementMethod": "Digital Scale", "remarks": "Monthly calf weighing" }
```

## Correction and removal

| Record       | Who                     | Action         | Value     | reason                                                  |
| ------------ | ----------------------- | -------------- | --------- | ------------------------------------------------------- |
| WR07 Chandni | Nasrin Akter (Manager)  | Correct weight | 259 → 257 | Tape re-read the same day                               |
| WR10 Kalu    | Md. Abdur Rahim (Owner) | Remove (void)  | —         | Tape estimate replaced by the scale reading at the sale |

## Optional checks

| Check                            | Expected                                                                 |
| -------------------------------- | ------------------------------------------------------------------------ |
| Growth summary → Sultan          | about 0.8–0.9 kg/day, close to his 0.9 kg/day plan                       |
| Log 3000 kg for any animal       | refused: more than the 2000 kg limit                                     |
| "Overdue for weighing" (30 days) | the animals that only have their registration weight are not overdue yet |
