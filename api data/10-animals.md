# 10. Animals

**Where:** web app `/farms/[farmId]/animals/new` (Animals → Farm Herd → Register Animal) · API
`POST /api/v1/farms/:farmId/animals`.
**Farm:** Shapla Dairy Farm (must be **Active**).
**Entered by:** Nasrin Akter (Manager) or Md. Abdur Rahim (Owner). Only these roles and the Accountant see or send the
purchase price.
**Needs:** breeds (step 4).

Enums: `gender` = `Male` / `Female` · `purpose` = `Dairy` / `Beef` / `Breeding` / `Dual Purpose` ·
`reproductiveStatus` = `Calf` / `Heifer` / `Open` / `Pregnant` / `Lactating` / `Dry` · `healthStatus` = `Healthy` (all of
them here) · `initialWeightMethod` = `Digital Scale` / `Manual Scale` / `Estimated` / `Smart Device`.

Rules the data respects: males are only `Calf` or `Open`; `Heifer`, `Pregnant`, `Lactating` and `Dry` are female-only;
`Pregnant` / `Lactating` / `Dry` need an animal of at least 9 months. Nobody is registered as `Pregnant`: the
pregnancies are created by the breeding records in step 13. `currentWeight` (kg) becomes the animal's first weight
record, with `initialWeightMethod` as the way it was measured ("Estimated" = weighing tape or by eye).

`purchasePrice` is in BDT. `—` = leave empty (the animal was born on the farm). The animal code (`AN-…`) and QR code are
created by the server. In later files an animal is written as **Name (tag)**, e.g. **Lali (SDF-001)**.

| #   | name    | tagNumber | breedId                 | gender | purpose  | color                    | birthDate  | purchaseDate | purchasePrice | currentWeight | initialWeightMethod | reproductiveStatus | location (shed / pen / stall) |
| --- | ------- | --------- | ----------------------- | ------ | -------- | ------------------------ | ---------- | ------------ | ------------- | ------------- | ------------------- | ------------------ | ----------------------------- |
| A01 | Lali    | SDF-001   | Holstein Friesian Cross | Female | Dairy    | Black and white          | 2021-03-12 | —            | —             | 430           | Estimated           | Lactating          | Shed A / A1 / 1               |
| A02 | Shonali | SDF-002   | Holstein Friesian Cross | Female | Dairy    | Black with white face    | 2020-08-05 | 2022-01-10   | 165000        | 455           | Digital Scale       | Lactating          | Shed A / A1 / 2               |
| A03 | Moyna   | SDF-003   | Sahiwal Cross           | Female | Dairy    | Reddish brown            | 2021-11-20 | 2023-03-15   | 110000        | 365           | Estimated           | Lactating          | Shed A / A1 / 3               |
| A04 | Kajol   | SDF-004   | Jersey                  | Female | Dairy    | Fawn                     | 2022-01-15 | 2023-08-20   | 140000        | 385           | Digital Scale       | Lactating          | Shed A / A1 / 4               |
| A05 | Dhola   | SDF-005   | Holstein Friesian Cross | Female | Dairy    | White with black patches | 2019-12-01 | —            | —             | 510           | Digital Scale       | Dry                | Shed A / A2 / 1               |
| A06 | Rupali  | SDF-006   | Red Chittagong Cattle   | Female | Breeding | Reddish brown            | 2022-06-10 | 2024-05-02   | 68000         | 245           | Estimated           | Open               | Shed B / B1 / 1               |
| A07 | Pori    | SDF-007   | Holstein Friesian Cross | Female | Dairy    | Black and white          | 2024-03-10 | —            | —             | 290           | Manual Scale        | Heifer             | Shed B / B2 / 1               |
| A08 | Chandni | SDF-008   | Pabna Cattle            | Female | Dairy    | Grey                     | 2023-04-18 | 2024-11-05   | 55000         | 265           | Estimated           | Heifer             | Shed B / B2 / 2               |
| A09 | Tuni    | SDF-009   | Holstein Friesian Cross | Female | Dairy    | Black and white          | 2026-05-20 | —            | —             | 98            | Digital Scale       | Calf               | Calf Shed / C1 / 1            |
| A10 | Babu    | SDF-010   | Holstein Friesian Cross | Male   | Beef     | Black and white          | 2026-06-02 | —            | —             | 92            | Digital Scale       | Calf               | Calf Shed / C1 / 2            |
| A11 | Raja    | SDF-011   | Sahiwal                 | Male   | Breeding | Reddish dun              | 2021-02-10 | 2023-01-25   | 210000        | 540           | Digital Scale       | Open               | Bull Shed / D1 / 1            |
| A12 | Sultan  | SDF-012   | Brahman                 | Male   | Beef     | Light grey               | 2024-01-05 | 2026-08-10   | 145000        | 395           | Digital Scale       | Open               | Bull Shed / D2 / 1            |
| A13 | Kalu    | SDF-013   | Local (Deshi)           | Male   | Beef     | Black                    | 2024-03-15 | 2026-08-10   | 62000         | 255           | Estimated           | Open               | Bull Shed / D2 / 2            |
| A14 | Bijli   | SDF-014   | Munshiganj Cattle       | Female | Dairy    | Fawn                     | 2022-09-09 | 2024-02-14   | 72000         | 295           | Estimated           | Lactating          | Shed A / A2 / 2               |
| A15 | Sheuli  | SDF-015   | Holstein Friesian Cross | Female | Dairy    | Black and white          | 2021-07-07 | —            | —             | 440           | Digital Scale       | Lactating          | Shed A / A2 / 3               |
| A16 | Champa  | SDF-016   | Holstein Friesian Cross | Female | Dairy    | White with black spots   | 2020-04-01 | 2021-12-12   | 150000        | 470           | Digital Scale       | Lactating          | Shed A / A2 / 4               |
| A17 | Mala    | SDF-017   | Sahiwal Cross           | Female | Dairy    | Red                      | 2021-05-05 | 2023-03-15   | 105000        | 355           | Estimated           | Lactating          | Shed A / A3 / 1               |
| A18 | Shapla  | SDF-018   | Pabna Cattle            | Female | Dairy    | Grey and white           | 2021-08-08 | 2023-06-01   | 75000         | 310           | Estimated           | Open               | Shed B / B1 / 2               |
| A19 | Jhumur  | SDF-019   | Holstein Friesian Cross | Female | Dairy    | Black and white          | 2022-02-02 | —            | —             | 415           | Digital Scale       | Open               | Shed B / B1 / 3               |

Optional extras for a few animals (any of these may be left empty):

| Animal            | rfid            | remarks                                           |
| ----------------- | --------------- | ------------------------------------------------- |
| Lali (SDF-001)    | 050000012345001 | Best milker of 2025; calm in the milking parlour. |
| Shonali (SDF-002) | 050000012345002 | Bought from a farmer in Baghabari, Sirajganj.     |
| Raja (SDF-011)    | 050000012345011 | Farm breeding bull; semen-tested 2025.            |
| Sultan (SDF-012)  | 050000012345012 | Fattening for Eid-ul-Adha 2027.                   |
| Kalu (SDF-013)    | —               | Bought at Savar cattle haat for fattening.        |

API example (A02):

```json
{
  "name": "Shonali",
  "tagNumber": "SDF-002",
  "breedId": "<_id of Holstein Friesian Cross>",
  "gender": "Female",
  "purpose": "Dairy",
  "color": "Black with white face",
  "birthDate": "2020-08-05",
  "purchaseDate": "2022-01-10",
  "purchasePrice": 165000,
  "currentWeight": 455,
  "initialWeightMethod": "Digital Scale",
  "reproductiveStatus": "Lactating",
  "healthStatus": "Healthy",
  "location": { "shed": "Shed A", "pen": "A1", "stall": "2" },
  "rfid": "050000012345002",
  "remarks": "Bought from a farmer in Baghabari, Sirajganj."
}
```

## Optional checks

| Check                                                | Expected                    |
| ---------------------------------------------------- | --------------------------- |
| Register a `Male` animal as `Heifer`                 | refused (female-only stage) |
| Register a calf born 2026-09-01 as `Lactating`       | refused (under 9 months)    |
| Sign in as Md. Jamal Uddin (Worker) and open Shonali | no purchase price shown     |
| Quick find `SDF-012` on the herd page                | opens Sultan                |
