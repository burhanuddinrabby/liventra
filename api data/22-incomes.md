# 22. Incomes

**Where:** web app `/farms/[farmId]/incomes/new` (Finance → Record Income: milk / animal / breeding / other) · API
`POST /api/v1/farms/:farmId/incomes` (other income), `POST …/incomes/milk-sale`, `POST …/incomes/animal-sale`.
**Farm:** Shapla Dairy Farm.
**Entered by:** Tanvir Ahmed (Accountant). The animal sale may also be entered by the Owner or Manager.
**Needs:** milk records (step 17) and animals (step 10).

Enums: `incomeCategory` = `Milk Sale` / `Animal Sale` / `Calf Sale` / `Manure Sale` / `Breeding Service` /
`Insurance Claim` / `Government Subsidy` / `Other` · `unit` = `Liter` / `Kg` / `Piece` / `Service` ·
`status` = `Received` or `Pending`.

Units per category: Milk Sale → Liter or Kg · Manure Sale → Kg · Insurance Claim and Government Subsidy → no quantity,
just an amount · Other → any unit. A priced income's amount is `quantity × unitPrice` (don't send `amount`).
The farm-gate milk price around Savar in late 2026 is about 60–65 BDT per litre.

## 22.1 Milk sales (`/incomes/milk-sale`)

Most of each day's milk goes to the collection centre; 2 litres a day are kept for the calves.

| #   | incomeDate | quantity | unit  | unitPrice (BDT) | customerName                 | customerPhone | paymentMethod  | invoiceNumber | status   | description                      |
| --- | ---------- | -------- | ----- | --------------- | ---------------------------- | ------------- | -------------- | ------------- | -------- | -------------------------------- |
| I01 | 2026-11-28 | 28       | Liter | 62              | Savar Milk Collection Centre | 01717001122   | Mobile Banking | SMC-2811-044  | Received | Morning and evening milk, 28 Nov |
| I02 | 2026-11-29 | 27       | Liter | 62              | Savar Milk Collection Centre | 01717001122   | Mobile Banking | SMC-2911-047  | Received | Morning and evening milk, 29 Nov |
| I03 | 2026-11-30 | 18       | Liter | 62              | Savar Milk Collection Centre | 01717001122   | Mobile Banking | SMC-3011-051  | Received | Morning milk, 30 Nov             |
| I04 | 2026-11-21 | 196      | Liter | 62              | Savar Milk Collection Centre | 01717001122   | Bank           | SMC-W47       | Received | Weekly payment, 15–21 Nov        |
| I05 | 2026-11-14 | 190      | Liter | 61              | Savar Milk Collection Centre | 01717001122   | Bank           | SMC-W46       | Received | Weekly payment, 8–14 Nov         |

```json
{ "unit": "Liter", "quantity": 28, "unitPrice": 62, "incomeDate": "2026-11-28", "customerName": "Savar Milk Collection Centre", "customerPhone": "01717001122", "paymentMethod": "Mobile Banking", "invoiceNumber": "SMC-2811-044", "status": "Received", "description": "Morning and evening milk, 28 Nov" }
```

## 22.2 Other incomes (`/incomes`)

| #   | incomeCategory     | quantity | unit  | unitPrice | amount (BDT) | incomeDate | customerName                            | customerPhone | paymentMethod | status   | description                                                          |
| --- | ------------------ | -------- | ----- | --------- | ------------ | ---------- | --------------------------------------- | ------------- | ------------- | -------- | -------------------------------------------------------------------- |
| I06 | Manure Sale        | 2000     | Kg    | 3         | —            | 2026-11-20 | Rahman Nursery, Savar                   | 01716543210   | Cash          | Received | Dried cow dung for compost, one truck                                |
| I07 | Government Subsidy | —        | —     | —         | 25000        | 2026-11-15 | Upazila Livestock Office, Savar         | —             | Bank          | Received | Support for fodder cultivation under a livestock development project |
| I08 | Insurance Claim    | —        | —     | —         | 15000        | 2026-11-25 | Livestock insurer (policy LI-2026-0315) | —             | Bank          | Pending  | Claim for Mala's aborted pregnancy (August 2026), papers submitted   |
| I09 | Other              | 40       | Piece | 15        | —            | 2026-11-27 | Scrap buyer, Savar Bazar                | —             | Cash          | Received | Empty feed sacks                                                     |

```json
{ "incomeCategory": "Manure Sale", "quantity": 2000, "unit": "Kg", "unitPrice": 3, "incomeDate": "2026-11-20", "customerName": "Rahman Nursery, Savar", "customerPhone": "01716543210", "paymentMethod": "Cash", "status": "Received", "description": "Dried cow dung for compost, one truck" }
```

```json
{ "incomeCategory": "Government Subsidy", "amount": 25000, "incomeDate": "2026-11-15", "customerName": "Upazila Livestock Office, Savar", "paymentMethod": "Bank", "status": "Received", "description": "Support for fodder cultivation under a livestock development project" }
```

## 22.3 Animal sale (`/incomes/animal-sale`)

`markAsSold: true` sets the animal to **Sold** in the same step. Enter this **last** among the Kalu steps: after it,
Kalu can no longer get new records.

| #   | animalId       | incomeCategory | amount (BDT) | incomeDate | customerName                           | customerPhone | paymentMethod | markAsSold | status   | description                          |
| --- | -------------- | -------------- | ------------ | ---------- | -------------------------------------- | ------------- | ------------- | ---------- | -------- | ------------------------------------ |
| I10 | Kalu (SDF-013) | Animal Sale    | 98000        | 2026-11-30 | Md. Hanif, cattle trader, Gabtoli haat | 01819876543   | Cash          | true       | Received | Local bull, about 255 kg live weight |

```json
{ "animalId": "<_id of Kalu>", "incomeCategory": "Animal Sale", "amount": 98000, "incomeDate": "2026-11-30", "customerName": "Md. Hanif, cattle trader, Gabtoli haat", "customerPhone": "01819876543", "paymentMethod": "Cash", "markAsSold": true, "status": "Received", "description": "Local bull, about 255 kg live weight" }
```

## 22.4 Receive

| Income              | Action                                                                    | Body                                       |
| ------------------- | ------------------------------------------------------------------------- | ------------------------------------------ |
| I08 Insurance claim | leave **Pending** (shows in "money to come")                              | —                                          |
| I09 Feed sacks      | (example of a correction) **Cancel** then enter again with `quantity: 45` | `{ "reason": "Counted 45 sacks, not 40" }` |

Total received after this step (with I09 re-entered as 45 × 15 = 675): **157,943 BDT**.

## After steps 21 and 22

Finance → **Profit & Loss** for November 2026 shows about **157,943 BDT** received against **109,350 BDT** paid
(a surplus of about 48,600 BDT), with I08 (15,000 BDT) still to come. Settled, pending and cancelled money are
shown apart, never added together.

## Optional checks

| Check                                                       | Expected                             |
| ----------------------------------------------------------- | ------------------------------------ |
| Milk sale with unit `Piece`                                 | refused: milk is sold in Liter or Kg |
| Sell Kalu again                                             | refused: he is already Sold          |
| Sign in as Dr. Kamrul Hasan (Veterinarian) and open Finance | blocked                              |
