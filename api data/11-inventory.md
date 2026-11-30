# 11. Inventory (stock items)

**Where:** web app `/farms/[farmId]/inventory/new` (Inventory → Stock Items → Add Item) · API
`POST /api/v1/farms/:farmId/inventory`.
**Farm:** Shapla Dairy Farm.
**Entered by:** Nasrin Akter (Manager) or Md. Abdur Rahim (Owner).
**Needs:** feed ingredients (step 5), medicines (step 9), vaccines (step 7).

Rules:
- `itemType` `Feed`, `Medicine` and `Vaccine` **must** pick the catalogue record (`referenceId`). The app then fills the
  name. `Equipment`, `Cleaning Supply` and `Other` are free text and must **not** have a `referenceId`.
- A **Feed** item's unit must be the ingredient's unit (`kg` for all of them here).
- `currentStock` here is the **opening stock**. It writes the first ledger line, of type `openingTransactionType`
  (`Purchase` with `openingUnitPrice`, or `Adjustment` for own produce). After this, stock only changes through
  movements (step 12) and the daily records.
- Vaccines are stocked in **ml**, the same unit as their dose, so each completed vaccination takes exactly one dose
  from stock.

Enums: `unit` = `kg` / `g` / `liter` / `ml` / `piece` / `packet` / `box` / `bottle`.
Opening date for every row: **`openingTransactionDate: 2026-11-01`**.

| # (code)        | itemType        | referenceId / itemName                        | category       | unit   | currentStock (opening) | minimumStock | reorderLevel | maximumStock | openingTransactionType | openingUnitPrice (BDT) | supplierName                        | storageLocation               | expiryDate |
| --------------- | --------------- | --------------------------------------------- | -------------- | ------ | ---------------------- | ------------ | ------------ | ------------ | ---------------------- | ---------------------- | ----------------------------------- | ----------------------------- | ---------- |
| INV-2026-000001 | Feed            | Rice Straw (Khor)                             | Roughage       | kg     | 3000                   | 500          | 800          | 5000         | Purchase               | 8                      | Abdul Karim Straw Supplier, Dhamrai | Straw stack behind Shed B     | —          |
| INV-2026-000002 | Feed            | Napier Grass (Green)                          | Green Fodder   | kg     | 1500                   | 300          | 500          | 3000         | Adjustment             | —                      | Own fodder plot (2 bigha)           | Fodder chopping area          | —          |
| INV-2026-000003 | Feed            | Para Grass (Green)                            | Green Fodder   | kg     | 800                    | 200          | 300          | 2000         | Adjustment             | —                      | Own low-land plot                   | Fodder chopping area          | —          |
| INV-2026-000004 | Feed            | Wheat Bran (Gomer Bhushi)                     | Concentrate    | kg     | 500                    | 100          | 150          | 1000         | Purchase               | 50                     | Rahman Feed Store, Savar Bazar      | Feed store room               | —          |
| INV-2026-000005 | Feed            | Crushed Maize                                 | Concentrate    | kg     | 400                    | 80           | 120          | 800          | Purchase               | 40                     | Rahman Feed Store, Savar Bazar      | Feed store room               | —          |
| INV-2026-000006 | Feed            | Rice Polish (Kura)                            | Concentrate    | kg     | 200                    | 40           | 60           | 400          | Purchase               | 38                     | Hazi Rice Mill, Savar               | Feed store room               | 2027-01-31 |
| INV-2026-000007 | Feed            | Mustard Oil Cake (Khoil)                      | Supplement     | kg     | 300                    | 50           | 80           | 600          | Purchase               | 60                     | Rahman Feed Store, Savar Bazar      | Feed store room               | —          |
| INV-2026-000008 | Feed            | Soybean Meal                                  | Supplement     | kg     | 100                    | 20           | 30           | 200          | Purchase               | 75                     | Rahman Feed Store, Savar Bazar      | Feed store room               | 2027-05-31 |
| INV-2026-000009 | Feed            | Dicalcium Phosphate (DCP)                     | Mineral        | kg     | 25                     | 5            | 8            | 50           | Purchase               | 120                    | Savar Vet Pharmacy                  | Feed store room, top shelf    | 2028-10-31 |
| INV-2026-000010 | Feed            | Common Salt                                   | Mineral        | kg     | 50                     | 10           | 15           | 100          | Purchase               | 30                     | Savar Bazar                         | Feed store room               | —          |
| INV-2026-000011 | Medicine        | Oxytetracycline 20% LA Injection              | Antibiotic     | ml     | 1000                   | 200          | 300          | 2000         | Purchase               | 3.2                    | Savar Vet Pharmacy                  | Medicine cabinet (locked)     | 2027-09-30 |
| INV-2026-000012 | Medicine        | Calcium Borogluconate 25% Injection           | Injection      | ml     | 2000                   | 400          | 800          | 4000         | Purchase               | 0.5                    | Savar Vet Pharmacy                  | Medicine cabinet (locked)     | 2027-12-31 |
| INV-2026-000013 | Medicine        | Meloxicam 0.5% Injection                      | Painkiller     | ml     | 300                    | 50           | 100          | 600          | Purchase               | 3                      | Savar Vet Pharmacy                  | Medicine cabinet (locked)     | 2027-06-30 |
| INV-2026-000014 | Medicine        | Albendazole 600 mg Bolus                      | Dewormer       | piece  | 50                     | 10           | 15           | 100          | Purchase               | 25                     | Savar Vet Pharmacy                  | Medicine cabinet              | 2028-03-31 |
| INV-2026-000015 | Medicine        | Triclabendazole 900 mg Bolus                  | Dewormer       | piece  | 30                     | 6            | 10           | 60           | Purchase               | 60                     | Savar Vet Pharmacy                  | Medicine cabinet              | 2028-01-31 |
| INV-2026-000016 | Medicine        | Diminazene Aceturate Injection                | Injection      | packet | 20                     | 4            | 6            | 40           | Purchase               | 85                     | Savar Vet Pharmacy                  | Medicine cabinet (locked)     | 2028-05-31 |
| INV-2026-000017 | Medicine        | Anti-Bloat Oral Liquid                        | Digestive      | ml     | 1000                   | 200          | 300          | 2000         | Purchase               | 0.9                    | Savar Vet Pharmacy                  | Medicine cabinet              | 2027-10-31 |
| INV-2026-000018 | Vaccine         | FMD Trivalent Vaccine (O, A, Asia-1)          | Killed Vaccine | ml     | 100                    | 20           | 30           | 200          | Purchase               | 20                     | Upazila Livestock Office, Savar     | Vaccine refrigerator (2–8 °C) | 2027-04-30 |
| INV-2026-000019 | Vaccine         | Haemorrhagic Septicaemia Oil-Adjuvant Vaccine | Killed Vaccine | ml     | 100                    | 20           | 30           | 200          | Purchase               | 5                      | Upazila Livestock Office, Savar     | Vaccine refrigerator (2–8 °C) | 2027-05-31 |
| INV-2026-000020 | Vaccine         | Lumpy Skin Disease Vaccine                    | Live Vaccine   | ml     | 50                     | 10           | 16           | 100          | Purchase               | 30                     | Savar Vet Pharmacy                  | Vaccine refrigerator (2–8 °C) | 2027-03-31 |
| INV-2026-000021 | Vaccine         | Brucella abortus S19 Vaccine                  | Live Vaccine   | ml     | 10                     | 2            | 4            | 20           | Purchase               | 60                     | Savar Vet Pharmacy                  | Vaccine refrigerator (2–8 °C) | 2027-02-28 |
| INV-2026-000022 | Equipment       | Stainless Steel Milk Can (40 L)               | Milking        | piece  | 4                      | 2            | 2            | 8            | Purchase               | 6500                   | Nawabpur Steel House, Dhaka         | Milk room                     | —          |
| INV-2026-000023 | Equipment       | Milking Bucket (Stainless, 15 L)              | Milking        | piece  | 6                      | 2            | 3            | 10           | Purchase               | 1200                   | Nawabpur Steel House, Dhaka         | Milk room                     | —          |
| INV-2026-000024 | Cleaning Supply | Bleaching Powder                              | Disinfectant   | kg     | 20                     | 4            | 6            | 40           | Purchase               | 80                     | Savar Bazar                         | Store room, dry corner        | 2027-11-30 |

`—` = leave empty.

API examples:

```json
{
  "itemType": "Feed",
  "referenceId": "<_id of Wheat Bran (Gomer Bhushi)>",
  "category": "Concentrate",
  "unit": "kg",
  "currentStock": 500,
  "minimumStock": 100,
  "reorderLevel": 150,
  "maximumStock": 1000,
  "supplierName": "Rahman Feed Store, Savar Bazar",
  "storageLocation": "Feed store room",
  "openingTransactionType": "Purchase",
  "openingUnitPrice": 50,
  "openingTransactionDate": "2026-11-01"
}
```

```json
{
  "itemType": "Equipment",
  "itemName": "Stainless Steel Milk Can (40 L)",
  "category": "Milking",
  "unit": "piece",
  "currentStock": 4,
  "minimumStock": 2,
  "reorderLevel": 2,
  "maximumStock": 8,
  "supplierName": "Nawabpur Steel House, Dhaka",
  "storageLocation": "Milk room",
  "openingTransactionType": "Purchase",
  "openingUnitPrice": 6500,
  "openingTransactionDate": "2026-11-01"
}
```
