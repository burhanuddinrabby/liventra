# 16. Feed records (feedings)

**Where:** web app `/farms/[farmId]/feed-records/new` (Feed Management → Log Feeding) · API
`POST /api/v1/farms/:farmId/feed-records`.
**Farm:** Shapla Dairy Farm.
**Entered by:** Md. Jamal Uddin or Shahida Begum (Workers).
**Needs:** animals (step 10), stock items (step 11), feed plans (step 15).

Each saved feeding **takes the quantities out of stock** (a ledger line of type `Consumption` linked to the record).
Only stocked ingredients are used here. `recommendationId` links the feeding to the animal's plan (the app's
"Fill from plan" button splits the daily plan over the sessions); `—` = an ad-hoc feeding without a plan.

`feedingSession` = `Morning` / `Afternoon` / `Evening` / `Night`. All quantities are in **kg**. Do not send prices or
totals: the server uses the catalogue price.

| #    | Entered by      | animalId          | recommendationId | feedingDate | feedingSession | items (ingredient — kg)                                                                                                                                                                     | remarks                                 |
| ---- | --------------- | ----------------- | ---------------- | ----------- | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| FR01 | Md. Jamal Uddin | Lali (SDF-001)    | REC-2026-000001  | 2026-11-29  | Morning        | Rice Straw (Khor) 2 · Napier Grass (Green) 10 · Wheat Bran (Gomer Bhushi) 1.25 · Crushed Maize 1 · Mustard Oil Cake (Khoil) 0.75 · Dicalcium Phosphate (DCP) 0.04 · Common Salt 0.025       | Ate everything                          |
| FR02 | Shahida Begum   | Lali (SDF-001)    | REC-2026-000001  | 2026-11-29  | Evening        | Rice Straw (Khor) 2 · Napier Grass (Green) 10 · Wheat Bran (Gomer Bhushi) 1.25 · Crushed Maize 1 · Mustard Oil Cake (Khoil) 0.75 · Dicalcium Phosphate (DCP) 0.04 · Common Salt 0.025       | —                                       |
| FR03 | Md. Jamal Uddin | Shonali (SDF-002) | REC-2026-000002  | 2026-11-29  | Morning        | Rice Straw (Khor) 2 · Napier Grass (Green) 10 · Wheat Bran (Gomer Bhushi) 1.25 · Crushed Maize 1 · Mustard Oil Cake (Khoil) 0.75 · Dicalcium Phosphate (DCP) 0.04 · Common Salt 0.025       | Left some straw                         |
| FR04 | Shahida Begum   | Shonali (SDF-002) | REC-2026-000002  | 2026-11-29  | Evening        | Rice Straw (Khor) 2 · Napier Grass (Green) 10 · Wheat Bran (Gomer Bhushi) 1.25 · Crushed Maize 1 · Mustard Oil Cake (Khoil) 0.75 · Dicalcium Phosphate (DCP) 0.04 · Common Salt 0.025       | —                                       |
| FR05 | Md. Jamal Uddin | Moyna (SDF-003)   | REC-2026-000003  | 2026-11-29  | Morning        | Rice Straw (Khor) 2 · Napier Grass (Green) 7.5 · Wheat Bran (Gomer Bhushi) 0.75 · Rice Polish (Kura) 0.5 · Mustard Oil Cake (Khoil) 0.5 · Dicalcium Phosphate (DCP) 0.03 · Common Salt 0.02 | —                                       |
| FR06 | Shahida Begum   | Bijli (SDF-014)   | REC-2026-000004  | 2026-11-29  | Morning        | Rice Straw (Khor) 1.5 · Para Grass (Green) 5 · Wheat Bran (Gomer Bhushi) 0.5 · Mustard Oil Cake (Khoil) 0.25 · Dicalcium Phosphate (DCP) 0.02 · Common Salt 0.015                           | —                                       |
| FR07 | Shahida Begum   | Dhola (SDF-005)   | REC-2026-000005  | 2026-11-29  | Morning        | Rice Straw (Khor) 2.5 · Napier Grass (Green) 7.5 · Wheat Bran (Gomer Bhushi) 0.75 · Mustard Oil Cake (Khoil) 0.25 · Dicalcium Phosphate (DCP) 0.03 · Common Salt 0.02                       | Dry cow, kept on a lighter ration       |
| FR08 | Md. Jamal Uddin | Pori (SDF-007)    | REC-2026-000006  | 2026-11-29  | Morning        | Rice Straw (Khor) 1.5 · Napier Grass (Green) 6 · Wheat Bran (Gomer Bhushi) 0.5 · Crushed Maize 0.25 · Mustard Oil Cake (Khoil) 0.25 · Dicalcium Phosphate (DCP) 0.02 · Common Salt 0.015    | —                                       |
| FR09 | Shahida Begum   | Tuni (SDF-009)    | REC-2026-000007  | 2026-11-29  | Morning        | Napier Grass (Green) 1.5 · Wheat Bran (Gomer Bhushi) 0.2 · Crushed Maize 0.15 · Soybean Meal 0.1 · Dicalcium Phosphate (DCP) 0.01 · Common Salt 0.005                                       | Plus 3 litres of milk (not a feed item) |
| FR10 | Md. Jamal Uddin | Sultan (SDF-012)  | REC-2026-000009  | 2026-11-29  | Morning        | Rice Straw (Khor) 1.5 · Napier Grass (Green) 4 · Crushed Maize 1.25 · Wheat Bran (Gomer Bhushi) 1 · Mustard Oil Cake (Khoil) 0.75 · Dicalcium Phosphate (DCP) 0.025 · Common Salt 0.025     | No silage in stock this week            |
| FR11 | Md. Jamal Uddin | Kalu (SDF-013)    | —                | 2026-11-29  | Morning        | Rice Straw (Khor) 1.5 · Napier Grass (Green) 4 · Wheat Bran (Gomer Bhushi) 0.75 · Crushed Maize 0.5 · Mustard Oil Cake (Khoil) 0.4                                                          | Ad-hoc ration before the sale           |
| FR12 | Md. Jamal Uddin | Raja (SDF-011)    | —                | 2026-11-29  | Morning        | Rice Straw (Khor) 3 · Napier Grass (Green) 8 · Wheat Bran (Gomer Bhushi) 1 · Mustard Oil Cake (Khoil) 0.5 · Common Salt 0.03                                                                | Breeding bull, no plan yet              |
| FR13 | Md. Jamal Uddin | Lali (SDF-001)    | REC-2026-000001  | 2026-11-30  | Morning        | Rice Straw (Khor) 2 · Napier Grass (Green) 10 · Wheat Bran (Gomer Bhushi) 1.25 · Crushed Maize 1 · Mustard Oil Cake (Khoil) 0.75 · Dicalcium Phosphate (DCP) 0.04 · Common Salt 0.025       | —                                       |

API example (FR01):

```json
{
  "animalId": "<_id of Lali>",
  "recommendationId": "<_id of plan REC-2026-000001>",
  "feedingDate": "2026-11-29",
  "feedingSession": "Morning",
  "items": [
    { "ingredientId": "<_id of Rice Straw (Khor)>", "quantity": 2, "unit": "kg" },
    { "ingredientId": "<_id of Napier Grass (Green)>", "quantity": 10, "unit": "kg" },
    { "ingredientId": "<_id of Wheat Bran (Gomer Bhushi)>", "quantity": 1.25, "unit": "kg" },
    { "ingredientId": "<_id of Crushed Maize>", "quantity": 1, "unit": "kg" },
    { "ingredientId": "<_id of Mustard Oil Cake (Khoil)>", "quantity": 0.75, "unit": "kg" },
    { "ingredientId": "<_id of Dicalcium Phosphate (DCP)>", "quantity": 0.04, "unit": "kg" },
    { "ingredientId": "<_id of Common Salt>", "quantity": 0.025, "unit": "kg" }
  ],
  "remarks": "Ate everything"
}
```

## Corrections

| Record       | Who                     | Change                       | reason                                         |
| ------------ | ----------------------- | ---------------------------- | ---------------------------------------------- |
| FR03 Shonali | Nasrin Akter (Manager)  | Rice Straw (Khor) 2 → 1.5 kg | She left about half a kilo of straw            |
| FR12 Raja    | Md. Abdur Rahim (Owner) | **Void**                     | Entered for the wrong bull; logged again later |

## Optional checks

| Check                                               | Expected                                                    |
| --------------------------------------------------- | ----------------------------------------------------------- |
| Log FR01 again (same animal, day, session)          | warned as a duplicate session; saved only with "log anyway" |
| Log 5000 kg of Wheat Bran                           | blocked: not enough stock (Owner / Manager may override)    |
| Stock of Napier Grass after this step (FR12 voided) | 1359.5 kg (1440 − 88.5 used + 8 returned by the void)       |
