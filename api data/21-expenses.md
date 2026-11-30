# 21. Expenses

**Where:** web app `/farms/[farmId]/expenses/new` (Finance → Record Expense) and `/expenses/purchase` (stock purchase) ·
API `POST /api/v1/farms/:farmId/expenses` and `POST …/expenses/purchase`.
**Farm:** Shapla Dairy Farm.
**Entered by:** Tanvir Ahmed (Accountant). Finance is for the Owner, Manager and Accountant only; Workers and Vets
cannot open it.

Enums: `expenseCategory` = `Feed Purchase` / `Medicine Purchase` / `Vaccine Purchase` / `Salary` / `Veterinary Service` /
`Electricity` / `Water` / `Transportation` / `Equipment` / `Repair` / `Maintenance` / `Miscellaneous` ·
`referenceType` = `Manual` / `Salary` / `Treatment` / `InventoryTransaction` / `Other` · `paymentMethod` = `Cash` / `Bank` /
`Mobile Banking` / `Cheque` / `Card` · `status` = `Paid` or `Pending` (Cancelled only through the cancel action).

Rules: the three stock categories (Feed / Medicine / Vaccine Purchase) go through the **purchase** form (21.2), which
adds the stock and the expense in one step. `Salary` uses `referenceType: Salary`. A vet bill may point at the
treatment it belongs to (`referenceType: Treatment` + the treatment). Entries are never deleted, only cancelled.

## 21.1 Manual expenses

| #   | expenseCategory    | referenceType / referenceId         | amount (BDT) | expenseDate | paymentMethod  | paidTo                             | invoiceNumber   | status  | description                                        |
| --- | ------------------ | ----------------------------------- | ------------ | ----------- | -------------- | ---------------------------------- | --------------- | ------- | -------------------------------------------------- |
| E01 | Salary             | Salary                              | 15000        | 2026-11-30  | Cash           | Md. Jamal Uddin                    | —               | Paid    | November salary                                    |
| E02 | Salary             | Salary                              | 14000        | 2026-11-30  | Mobile Banking | Shahida Begum                      | BKASH-8XK2P7    | Paid    | November salary (bKash)                            |
| E03 | Salary             | Salary                              | 32000        | 2026-11-30  | Bank           | Nasrin Akter                       | —               | Pending | November salary, bank transfer on 1 December       |
| E04 | Veterinary Service | Treatment / TRT-2026-000007 (Dhola) | 2500         | 2026-11-23  | Cash           | Upazila Veterinary Hospital, Savar | UVH-2611-219    | Paid    | Udder drainage and lab test for Dhola              |
| E05 | Electricity        | Manual                              | 4850         | 2026-11-10  | Mobile Banking | Palli Bidyut Samity, Savar         | PBS-1026-558812 | Paid    | October bill: fans, lights and chaff cutter        |
| E06 | Water              | Manual                              | 600          | 2026-11-10  | Cash           | Deep tube-well committee, Jamsing  | —               | Paid    | Monthly share of the tube-well pump                |
| E07 | Transportation     | Manual                              | 3000         | 2026-11-30  | Cash           | Abul Hossain (milk van)            | —               | Paid    | Milk transport to the collection centre, November  |
| E08 | Repair             | Manual                              | 7500         | 2026-11-16  | Cash           | Rahim Tin & Hardware, Savar        | RTH-3381        | Paid    | Six roof sheets on Shed B replaced after the storm |
| E09 | Maintenance        | Manual                              | 1200         | 2026-11-19  | Cash           | Md. Rubel (electrician)            | —               | Paid    | Servicing of 8 ceiling fans in Shed A              |
| E10 | Equipment          | Manual                              | 18500        | 2026-11-05  | Bank           | Krishi Jontro Ghor, Savar          | KJG-0512        | Paid    | Electric chaff cutter, 1 HP                        |
| E11 | Miscellaneous      | Manual                              | 900          | 2026-11-27  | Cash           | Savar Bazar                        | —               | Pending | Mosquito coils and fly repellent                   |

The numbers are `EXP-2026-000001` … in the order you save them.

API example (E04):

```json
{
  "expenseCategory": "Veterinary Service",
  "referenceType": "Treatment",
  "referenceId": "<_id of treatment TRT-2026-000007>",
  "amount": 2500,
  "expenseDate": "2026-11-23",
  "paymentMethod": "Cash",
  "paidTo": "Upazila Veterinary Hospital, Savar",
  "invoiceNumber": "UVH-2611-219",
  "status": "Paid",
  "description": "Udder drainage and lab test for Dhola"
}
```

## 21.2 Stock purchases (stock + expense together)

Do **not** send `amount`: it is `quantity × unitPrice`.

| #   | Item                                                                                                                                                        | quantity | unitPrice (BDT) | expenseCategory   | expenseDate | paymentMethod  | paidTo                              | invoiceNumber | status | expiryDate |
| --- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | --------------- | ----------------- | ----------- | -------------- | ----------------------------------- | ------------- | ------ | ---------- |
| E12 | existing item **Rice Straw (Khor)**                                                                                                                         | 1000 kg  | 9               | Feed Purchase     | 2026-11-26  | Cash           | Abdul Karim Straw Supplier, Dhamrai | AK-0921       | Paid   | —          |
| E13 | **new item**: Medicine · Ivermectin 1% Injection · unit `ml` · category Dewormer · storage "Medicine cabinet (locked)" · minimumStock 50 · reorderLevel 100 | 500 ml   | 2.4             | Medicine Purchase | 2026-11-28  | Mobile Banking | Savar Vet Pharmacy                  | SVP-11287     | Paid   | 2028-06-30 |

```json
{
  "newItem": { "itemType": "Medicine", "unit": "ml", "referenceId": "<_id of Ivermectin 1% Injection>", "category": "Dewormer", "storageLocation": "Medicine cabinet (locked)", "minimumStock": 50, "reorderLevel": 100 },
  "quantity": 500,
  "unitPrice": 2.4,
  "expiryDate": "2028-06-30",
  "expenseCategory": "Medicine Purchase",
  "expenseDate": "2026-11-28",
  "paymentMethod": "Mobile Banking",
  "paidTo": "Savar Vet Pharmacy",
  "invoiceNumber": "SVP-11287",
  "status": "Paid"
}
```

## 21.3 Pay and cancel

| Expense             | Action                                     | Body                                                                                                       |
| ------------------- | ------------------------------------------ | ---------------------------------------------------------------------------------------------------------- |
| E03 Nasrin's salary | **Pay** (`PATCH …/expenses/:id/pay`)       | `{ "paymentMethod": "Bank", "paymentDate": "2026-11-30", "remarks": "Transferred from the farm account" }` |
| E11 Mosquito coils  | **Cancel** (`PATCH …/expenses/:id/cancel`) | `{ "reason": "Bought by the owner for home use; not a farm cost" }`                                        |

Total paid expenses after this step: **109,350 BDT** (E01–E10 with E03 paid = 99,150, plus E12 9,000 and E13 1,200;
E11 cancelled).

## Optional checks

| Check                                                | Expected                                                |
| ---------------------------------------------------- | ------------------------------------------------------- |
| Record a `Feed Purchase` through the manual form     | refused: use the purchase form                          |
| Save E05 a second time                               | 409 "possible duplicate"; saved only with "save anyway" |
| Sign in as Md. Jamal Uddin (Worker) and open Finance | blocked message, no finance data loaded                 |
