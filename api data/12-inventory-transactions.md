# 12. Inventory transactions (stock movements)

**Where:** web app `/farms/[farmId]/inventory-transactions/new` (Inventory → Record Movement) · API
`POST /api/v1/farms/:farmId/inventory-transactions`.
**Farm:** Shapla Dairy Farm.
**Needs:** stock items (step 11).

Who may record which type: `Purchase` / `Return` → Owner, Manager, Accountant · `Consumption` → also Worker and
Veterinarian · `Damage` / `Expired` / `Adjustment` → Owner, Manager. `Vaccination Usage` and `Treatment Usage` are never
entered by hand: steps 19 and 20 write them.

- `quantity` is always positive. The type decides the direction; only `Adjustment` needs a `direction` (`In` / `Out`),
  or a `physicalCount` (the counted stock) instead.
- The unit must be the item's unit. A `Purchase` needs a `unitPrice`; the server updates the average purchase price.
- Enter them **in this order**, before the feed records of step 16, so the stock figures match.

| #   | Entered by                | inventoryId                                   | transactionType | transactionDate | quantity | unit  | direction / physicalCount | unitPrice (BDT) | supplierName                    | expiryDate | remarks                                                      |
| --- | ------------------------- | --------------------------------------------- | --------------- | --------------- | -------- | ----- | ------------------------- | --------------- | ------------------------------- | ---------- | ------------------------------------------------------------ |
| T01 | Tanvir Ahmed (Accountant) | Wheat Bran (Gomer Bhushi)                     | Purchase        | 2026-11-15      | 200      | kg    | —                         | 52              | Rahman Feed Store, Savar Bazar  | —          | Monthly concentrate purchase, memo #RFS-1108                 |
| T02 | Tanvir Ahmed (Accountant) | Mustard Oil Cake (Khoil)                      | Purchase        | 2026-11-15      | 100      | kg    | —                         | 62              | Rahman Feed Store, Savar Bazar  | —          | Price up 2 taka per kg this month                            |
| T03 | Tanvir Ahmed (Accountant) | Haemorrhagic Septicaemia Oil-Adjuvant Vaccine | Purchase        | 2026-11-08      | 50       | ml    | —                         | 5               | Upazila Livestock Office, Savar | 2027-05-31 | Government vaccine for the yearly HS round                   |
| T04 | Tanvir Ahmed (Accountant) | Calcium Borogluconate 25% Injection           | Purchase        | 2026-11-12      | 800      | ml    | —                         | 0.5             | Savar Vet Pharmacy              | 2027-12-31 | Two 400 ml bottles kept ready for the calving season         |
| T05 | Md. Jamal Uddin (Worker)  | Bleaching Powder                              | Consumption     | 2026-11-20      | 2        | kg    | —                         | —               | —                               | —          | Weekly disinfection of Shed A floor and drains               |
| T06 | Md. Jamal Uddin (Worker)  | Rice Straw (Khor)                             | Consumption     | 2026-11-22      | 150      | kg    | —                         | —               | —                               | —          | Bedding for the calving pen                                  |
| T07 | Nasrin Akter (Manager)    | Napier Grass (Green)                          | Damage          | 2026-11-18      | 60       | kg    | —                         | —               | —                               | —          | Cut fodder left out in the rain and spoiled                  |
| T08 | Nasrin Akter (Manager)    | Milking Bucket (Stainless, 15 L)              | Damage          | 2026-11-21      | 1        | piece | —                         | —               | —                               | —          | Bottom split, cannot be repaired                             |
| T09 | Nasrin Akter (Manager)    | Para Grass (Green)                            | Adjustment      | 2026-11-24      | 300      | kg    | direction: `In`           | —               | —                               | —          | Extra cutting from the own low-land plot                     |
| T10 | Nasrin Akter (Manager)    | Common Salt                                   | Adjustment      | 2026-11-25      | —        | kg    | physicalCount: `48`       | —               | —                               | —          | Monthly stock count: 48 kg on the shelf                      |
| T11 | Tanvir Ahmed (Accountant) | Albendazole 600 mg Bolus                      | Return          | 2026-11-26      | 5        | piece | —                         | —               | —                               | —          | Unused boluses returned after the Rahim Agro deworming round |

The ledger numbers continue after the 24 opening lines of step 11: T01 becomes `TRX-2026-000025` and T11
`TRX-2026-000035`.

API examples:

```json
{ "inventoryId": "<_id of the Wheat Bran item>", "transactionType": "Purchase", "transactionDate": "2026-11-15", "quantity": 200, "unit": "kg", "unitPrice": 52, "supplierName": "Rahman Feed Store, Savar Bazar", "remarks": "Monthly concentrate purchase, memo #RFS-1108" }
```

```json
{ "inventoryId": "<_id of the Common Salt item>", "transactionType": "Adjustment", "transactionDate": "2026-11-25", "physicalCount": 48, "remarks": "Monthly stock count: 48 kg on the shelf" }
```

## After this step

| Item                      | Stock   |
| ------------------------- | ------- |
| Wheat Bran (Gomer Bhushi) | 700 kg  |
| Mustard Oil Cake (Khoil)  | 400 kg  |
| Napier Grass (Green)      | 1440 kg |
| Para Grass (Green)        | 1100 kg |
| Rice Straw (Khor)         | 2850 kg |
| Common Salt               | 48 kg   |
| HS vaccine                | 150 ml  |

## Optional checks

| Check                                       | Expected                                                                     |
| ------------------------------------------- | ---------------------------------------------------------------------------- |
| Md. Jamal Uddin (Worker) tries a `Purchase` | the type is not offered / 403                                                |
| Consumption of 5000 kg Rice Straw           | blocked: stock would go negative                                             |
| Delete T07                                  | always refused (403); use **Reverse** instead, which writes an opposite line |
