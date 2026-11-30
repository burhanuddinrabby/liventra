# 19. Vaccinations

**Where:** web app `/farms/[farmId]/vaccinations/new` · API `POST /api/v1/farms/:farmId/vaccinations`
(`POST …/preview` shows age and health warnings, the dose stage, the next due date and the stock check without saving).
**Farm:** Shapla Dairy Farm.
**Entered by:** Dr. Kamrul Hasan (Veterinarian). Workers may also schedule and give doses.
**Needs:** animals (step 10), vaccines (step 7), vaccine stock (step 11).

- `status`: `Completed` = "Record a given dose" (needs `administeredBy` and `batchNumber`; takes one dose from stock,
  2 ml here, as a `Vaccination Usage` ledger line) · `Scheduled` = "Schedule a dose" (no stock moves yet).
- `nextDueDate` is worked out by the server (booster after a first FMD dose, otherwise the repeat interval). Never send it.
- Batch numbers are copied from the vial label.

| #   | animalId          | vaccineId                                     | status    | vaccinationDate | administeredBy                  | batchNumber     | remarks                                           |
| --- | ----------------- | --------------------------------------------- | --------- | --------------- | ------------------------------- | --------------- | ------------------------------------------------- |
| V01 | Lali (SDF-001)    | FMD Trivalent Vaccine (O, A, Asia-1)          | Completed | 2026-11-10      | Dr. Kamrul Hasan (Veterinarian) | FMD-LRI-2610-07 | Winter FMD round                                  |
| V02 | Shonali (SDF-002) | FMD Trivalent Vaccine (O, A, Asia-1)          | Completed | 2026-11-10      | Dr. Kamrul Hasan (Veterinarian) | FMD-LRI-2610-07 | Winter FMD round                                  |
| V03 | Moyna (SDF-003)   | FMD Trivalent Vaccine (O, A, Asia-1)          | Completed | 2026-11-10      | Dr. Kamrul Hasan (Veterinarian) | FMD-LRI-2610-07 | 8 days after calving                              |
| V04 | Bijli (SDF-014)   | FMD Trivalent Vaccine (O, A, Asia-1)          | Completed | 2026-11-10      | Dr. Kamrul Hasan (Veterinarian) | FMD-LRI-2610-07 | —                                                 |
| V05 | Raja (SDF-011)    | FMD Trivalent Vaccine (O, A, Asia-1)          | Completed | 2026-11-10      | Dr. Kamrul Hasan (Veterinarian) | FMD-LRI-2610-07 | —                                                 |
| V06 | Sultan (SDF-012)  | FMD Trivalent Vaccine (O, A, Asia-1)          | Completed | 2026-11-10      | Md. Jamal Uddin (Worker)        | FMD-LRI-2610-07 | First dose since purchase; booster due in 28 days |
| V07 | Kalu (SDF-013)    | Haemorrhagic Septicaemia Oil-Adjuvant Vaccine | Completed | 2026-11-12      | Dr. Kamrul Hasan (Veterinarian) | HS-LRI-2609-15  | —                                                 |
| V08 | Sultan (SDF-012)  | Haemorrhagic Septicaemia Oil-Adjuvant Vaccine | Completed | 2026-11-12      | Dr. Kamrul Hasan (Veterinarian) | HS-LRI-2609-15  | —                                                 |
| V09 | Pori (SDF-007)    | Haemorrhagic Septicaemia Oil-Adjuvant Vaccine | Completed | 2026-11-12      | Dr. Kamrul Hasan (Veterinarian) | HS-LRI-2609-15  | —                                                 |
| V10 | Tuni (SDF-009)    | Lumpy Skin Disease Vaccine                    | Scheduled | 2026-12-03      | —                               | —               | Calf at 6½ months                                 |
| V11 | Tuni (SDF-009)    | Brucella abortus S19 Vaccine                  | Scheduled | 2026-12-10      | —                               | —               | Female calf, 4–8 months: once in a lifetime       |
| V12 | Raja (SDF-011)    | Lumpy Skin Disease Vaccine                    | Scheduled | 2026-12-03      | —                               | —               | —                                                 |
| V13 | Babu (SDF-010)    | FMD Trivalent Vaccine (O, A, Asia-1)          | Scheduled | 2026-12-15      | —                               | —               | After he recovers from lumpy skin disease         |
| V14 | Champa (SDF-016)  | FMD Trivalent Vaccine (O, A, Asia-1)          | Scheduled | 2026-11-10      | —                               | —               | Becomes "Missed" below                            |

The numbers are `VACLOG-2026-000001` … `VACLOG-2026-000014` in this order.

API examples:

```json
{ "animalId": "<_id of Lali>", "vaccineId": "<_id of FMD Trivalent Vaccine>", "status": "Completed", "vaccinationDate": "2026-11-10", "administeredBy": "<FarmMember _id of Dr. Kamrul Hasan>", "batchNumber": "FMD-LRI-2610-07", "remarks": "Winter FMD round" }
```

```json
{ "animalId": "<_id of Tuni>", "vaccineId": "<_id of Lumpy Skin Disease Vaccine>", "status": "Scheduled", "vaccinationDate": "2026-12-03", "remarks": "Calf at 6½ months" }
```

## Status changes

| Vaccination | Who                    | Action                  | Values                                                                     |
| ----------- | ---------------------- | ----------------------- | -------------------------------------------------------------------------- |
| V14 Champa  | Dr. Kamrul Hasan       | **Missed** + reschedule | reason: "Too close to calving; give after she calves", new date 2026-12-28 |
| V06 Sultan  | Nasrin Akter (Manager) | Correct (edit)          | remarks → "First dose since purchase at Savar haat"; reason: "More detail" |

## After this step

| Stock item  | Before | After                   |
| ----------- | ------ | ----------------------- |
| FMD vaccine | 100 ml | 88 ml (6 doses × 2 ml)  |
| HS vaccine  | 150 ml | 144 ml (3 doses × 2 ml) |

## Optional checks

| Check                                                | Expected                                                |
| ---------------------------------------------------- | ------------------------------------------------------- |
| Brucella S19 for Babu (male) or for a 2-year-old cow | warned in the preview                                   |
| FMD for Laali (SDF-021), 12 days old                 | blocked or warned: under the 4-month minimum age        |
| Compliance page                                      | mandatory coverage per vaccine; Champa listed as missed |
| Search by batch `FMD-LRI-2610-07`                    | the six FMD doses (a recall check)                      |
