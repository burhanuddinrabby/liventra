# 14. Pregnancies

**Where:** web app `/farms/[farmId]/pregnancies` · API `/api/v1/farms/:farmId/pregnancies`.
**Farm:** Shapla Dairy Farm.
**Entered by:** Dr. Kamrul Hasan (Veterinarian), or the Owner / Manager.
**Needs:** the confirmed breedings of step 13.

## 14.1 The 10 pregnancies already exist

You do **not** create pregnancies by hand here. Each `Confirmed` result in step 13.2 created one, with
`conceptionDate` = service date and `expectedCalvingDate` = conception + 283 days:

| Pregnancy       | Mother            | From breeding | conceptionDate | expectedCalvingDate | Status after this step              |
| --------------- | ----------------- | ------------- | -------------- | ------------------- | ----------------------------------- |
| PRG-2026-000001 | Moyna (SDF-003)   | B03           | 2026-01-21     | 2026-10-31          | Delivered (14.2)                    |
| PRG-2026-000002 | Lali (SDF-001)    | B01           | 2026-02-10     | 2026-11-20          | Delivered (14.2)                    |
| PRG-2026-000003 | Sheuli (SDF-015)  | B02           | 2026-02-25     | 2026-12-05          | Pregnant: calving within 7 days     |
| PRG-2026-000004 | Champa (SDF-016)  | B11           | 2026-03-01     | 2026-12-09          | Pregnant: due date corrected (14.4) |
| PRG-2026-000005 | Kajol (SDF-004)   | B04           | 2026-03-15     | 2026-12-23          | Pregnant                            |
| PRG-2026-000006 | Mala (SDF-017)    | B12           | 2026-04-10     | 2027-01-18          | Aborted (14.3)                      |
| PRG-2026-000007 | Shapla (SDF-018)  | B13           | 2026-05-15     | 2027-02-22          | Pregnant                            |
| PRG-2026-000008 | Jhumur (SDF-019)  | B14           | 2026-06-20     | 2027-03-30          | Pregnant                            |
| PRG-2026-000009 | Rupali (SDF-006)  | B05           | 2026-10-01     | 2027-07-11          | Pregnant                            |
| PRG-2026-000010 | Chandni (SDF-008) | B08           | 2026-10-13     | 2027-07-23          | Pregnant                            |

`POST /pregnancies` (the **New pregnancy** form) only lists confirmed breedings that have no pregnancy yet, so after
step 13 it correctly shows nothing to add.

## 14.2 Record the two calvings

Pregnancy page → **Record calving** · API `PATCH /api/v1/farms/:farmId/pregnancies/:pregnancyId/deliver`.
`calfGender` = `Male` / `Female` / `Twin` (`Twin` only with `calfCount: 2`). The mother becomes `Lactating`.

| Pregnancy             | actualCalvingDate | calfCount | calfGender | remarks                                                              |
| --------------------- | ----------------- | --------- | ---------- | -------------------------------------------------------------------- |
| PRG-2026-000001 Moyna | 2026-11-02        | 1         | Male       | Normal calving at night, 2 days after the due date; calf about 26 kg |
| PRG-2026-000002 Lali  | 2026-11-18        | 1         | Female     | Normal calving, 2 days early; calf about 30 kg                       |

```json
{ "actualCalvingDate": "2026-11-18", "calfCount": 1, "calfGender": "Female", "remarks": "Normal calving, 2 days early; calf about 30 kg" }
```

## 14.3 Record the abortion

Pregnancy page → **Record outcome** · API `PATCH /api/v1/farms/:farmId/pregnancies/:pregnancyId/outcome`.
`outcome` = `Aborted` or `Failed`; `reason` is required (at least 3 characters). The mother becomes `Open`.

| Pregnancy            | outcome | reason                                                 | remarks                                                                                            |
| -------------------- | ------- | ------------------------------------------------------ | -------------------------------------------------------------------------------------------------- |
| PRG-2026-000006 Mala | Aborted | Aborted at about 4 months after two days of high fever | Blood sample sent to the district laboratory for a brucellosis test; aborted calf buried with lime |

```json
{ "outcome": "Aborted", "reason": "Aborted at about 4 months after two days of high fever", "remarks": "Blood sample sent to the district laboratory for a brucellosis test; aborted calf buried with lime" }
```

## 14.4 Correct a due date

Pregnancy page → **Correct record** · API `PUT /api/v1/farms/:farmId/pregnancies/:pregnancyId`. Changing a date
needs a reason. The new date must be 240–320 days after conception.

| Pregnancy              | expectedCalvingDate | reason                                              |
| ---------------------- | ------------------- | --------------------------------------------------- |
| PRG-2026-000004 Champa | 2026-12-12          | Ultrasound on 25 Nov puts the due date 3 days later |

## 14.5 Register the two new calves (step 10 again)

Calves are not added to the herd automatically. Register them like the other animals:

| name  | tagNumber | breedId                 | gender | purpose | color           | birthDate  | currentWeight | initialWeightMethod | reproductiveStatus | location           | remarks                                  |
| ----- | --------- | ----------------------- | ------ | ------- | --------------- | ---------- | ------------- | ------------------- | ------------------ | ------------------ | ---------------------------------------- |
| Mithu | SDF-020   | Sahiwal Cross           | Male   | Beef    | Red             | 2026-11-02 | 34            | Digital Scale       | Calf               | Calf Shed / C2 / 1 | Calf of Moyna (SDF-003), PRG-2026-000001 |
| Laali | SDF-021   | Holstein Friesian Cross | Female | Dairy   | Black and white | 2026-11-18 | 32            | Digital Scale       | Calf               | Calf Shed / C2 / 2 | Calf of Lali (SDF-001), PRG-2026-000002  |

## Optional checks

| Check                                                     | Expected                                                     |
| --------------------------------------------------------- | ------------------------------------------------------------ |
| Delete any pregnancy                                      | always refused (403): pregnancies are closed with an outcome |
| Record calving with `calfCount: 1` and `calfGender: Twin` | refused                                                      |
| Pregnancy list → **Upcoming** calvings (30 days)          | Sheuli, Champa and Kajol                                     |
