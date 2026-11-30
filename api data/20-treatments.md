# 20. Treatments

**Where:** web app `/farms/[farmId]/treatments/new` (Health Management → Treatments → Add Treatment) · API
`POST /api/v1/farms/:farmId/treatments`.
**Farm:** Shapla Dairy Farm.
**Entered by:** Dr. Kamrul Hasan (Veterinarian). Prescription-only medicines need an Owner, Manager or Veterinarian as
the person entering it or as `treatedBy`.
**Needs:** animals (step 10), diseases (step 8), medicines (step 9), medicine stock (step 11).

- A treatment is always created as `Ongoing`, and creating it **does not** take medicine from stock. Stock moves only
  with **Record medicine usage** (`POST …/treatments/:id/consume-inventory`), shown in 20.2.
- Each medicine line: `medicineId`, `dosage`, `dosageUnit`, `frequency`, `duration`, `administrationRoute`, optional
  `instructions`. The unit must suit the form: Injection → `ml` / `mg` / `dose`; Bolus → `bolus` / `mg` / `g`;
  Powder → `g` / `mg` / `sachet` / `dose` / `ml`; Liquid → `ml` / `dose`.
- Doses are worked out from the animal's weight and the leaflet dose in step 9.
- Milking cows (Lali, Shonali, Moyna, Bijli) only get medicines with **no withdrawal period** here, so their milk in
  step 17 is saleable. Mala's mastitis treatment starts a 28-day milk withdrawal.

## 20.1 Create the treatments

### T01 · Mala (SDF-017) — Mastitis
- diagnosisDate: 2026-11-20 · followUpDate: 2026-11-27 · estimatedCost: 1500
- symptoms: Swollen udder · Clots in the milk · Pain when milking
- medicines:
  - Oxytetracycline 20% LA Injection — 35 ml · Once every 72 hours · 7 days · IM · Deep in the neck muscle, max 20 ml per site
  - Meloxicam 0.5% Injection — 9 ml · Once · 1 day · SC
- remarks: Rear-left quarter. Milk from all quarters discarded for 28 days.

### T02 · Sultan (SDF-012) — Bloat (Tympany)
- diagnosisDate: 2026-11-12 · followUpDate: 2026-11-13 · estimatedCost: 300
- symptoms: Swollen left side of the belly · Restlessness · Stopped eating
- medicines:
  - Anti-Bloat Oral Liquid — 100 ml · Once, repeat after 30 minutes if needed · 1 day · Oral · Drench slowly with the head slightly raised
- remarks: Ate wet Napier on an empty stomach in the morning.

### T03 · Rupali (SDF-006) — Fascioliasis (Liver Fluke)
- diagnosisDate: 2026-10-25 · followUpDate: 2026-11-25 · estimatedCost: 400
- symptoms: Weight loss · Pale gums · Rough coat
- medicines:
  - Triclabendazole 900 mg Bolus — 3 bolus · Once · 1 day · Oral
- remarks: Fluke eggs found in the dung sample at the Upazila Veterinary Hospital.

### T04 · Moyna (SDF-003) — Milk Fever (Hypocalcaemia)
- diagnosisDate: 2026-11-03 · followUpDate: 2026-11-04 · estimatedCost: 800
- symptoms: Unable to stand · Cold ears and legs · Head turned to the flank
- medicines:
  - Calcium Borogluconate 25% Injection — 400 ml · Once, slowly over 15 minutes · 1 day · IV · Warm the bottle first; stop if the heartbeat becomes irregular
- remarks: Down the morning after calving; stood up within an hour.

### T05 · Chandni (SDF-008) — Babesiosis (Tick Fever)
- diagnosisDate: 2026-11-08 · followUpDate: 2026-11-11 · estimatedCost: 1200
- symptoms: High fever · Red urine · Pale gums
- medicines:
  - Diminazene Aceturate Injection — 3 sachet · Once · 1 day · IM · One sachet in 15 ml water per 100 kg
  - Paracetamol 2 g Bolus — 3 bolus · Twice a day · 3 days · Oral
- remarks: Temperature 40.8 °C. Ticks removed and the shed sprayed.

### T06 · Babu (SDF-010) — Lumpy Skin Disease
- diagnosisDate: 2026-11-05 · followUpDate: 2026-11-12 · estimatedCost: 900
- symptoms: Firm round nodules all over the skin · Fever · Watery eyes and nose
- medicines:
  - Meloxicam 0.5% Injection — 2.5 ml · Once a day · 3 days · SC
  - Oxytetracycline 20% LA Injection — 9 ml · Once every 72 hours · 7 days · IM · Against secondary infection of the nodules
- remarks: Isolated in the calf shed; mosquito net at night.

### T07 · Dhola (SDF-005) — Mastitis
- diagnosisDate: 2026-11-22 · followUpDate: 2026-11-25 · estimatedCost: 2500
- symptoms: Hard, hot udder · Watery or bloody milk · Fever
- medicines:
  - Penicillin-Streptomycin Injection — 2.5 g · Once a day · 5 days · IM · One vial in 10 ml water for injection
- remarks: Dry cow; severe case, to be referred.

### T08 · Jhumur (SDF-019) — Fascioliasis (Liver Fluke)
- diagnosisDate: 2026-11-15 · followUpDate: 2026-12-15 · estimatedCost: 450
- symptoms: Swelling under the jaw · Drop in appetite
- medicines:
  - Triclabendazole 900 mg Bolus — 6 bolus · Once · 1 day · Oral · Safe in pregnancy at this dose
- remarks: Grazed on the low land during the monsoon.

### T09 · Raja (SDF-011) — Babesiosis (Tick Fever)
- diagnosisDate: 2026-11-25 · followUpDate: 2026-11-28 · estimatedCost: 1500
- symptoms: High fever · Coffee-coloured urine · Weakness
- medicines:
  - Diminazene Aceturate Injection — 5 sachet · Once · 1 day · IM
  - Paracetamol 2 g Bolus — 5 bolus · Twice a day · 3 days · Oral
- remarks: No breeding service until recovered.

### T10 · Pori (SDF-007) — Lumpy Skin Disease
- diagnosisDate: 2026-11-26 · followUpDate: 2026-12-03 · estimatedCost: 600
- symptoms: Firm round nodules all over the skin · Swollen lymph nodes
- medicines:
  - Meloxicam 0.5% Injection — 7 ml · Once a day · 3 days · SC
- remarks: Probably caught from Babu; both kept apart from the herd.

### T11 · Shapla (SDF-018) — Bloat (Tympany)
- diagnosisDate: 2026-11-27 · estimatedCost: —
- symptoms: Swollen left side of the belly
- medicines:
  - Anti-Bloat Oral Liquid — 100 ml · Once · 1 day · Oral
- remarks: Entered for the wrong cow (cancelled below).

The numbers are `TRT-2026-000001` … `TRT-2026-000011` in this order.

API example (T01):

```json
{
  "animalId": "<_id of Mala>",
  "diseaseId": "<_id of Mastitis>",
  "diagnosisDate": "2026-11-20",
  "symptoms": ["Swollen udder", "Clots in the milk", "Pain when milking"],
  "medicines": [
    { "medicineId": "<_id of Oxytetracycline 20% LA Injection>", "dosage": 35, "dosageUnit": "ml", "frequency": "Once every 72 hours", "duration": "7 days", "administrationRoute": "IM", "instructions": "Deep in the neck muscle, max 20 ml per site" },
    { "medicineId": "<_id of Meloxicam 0.5% Injection>", "dosage": 9, "dosageUnit": "ml", "frequency": "Once", "duration": "1 day", "administrationRoute": "SC" }
  ],
  "estimatedCost": 1500,
  "followUpDate": "2026-11-27",
  "remarks": "Rear-left quarter. Milk from all quarters discarded for 28 days."
}
```

## 20.2 Record medicine usage (takes stock)

Treatment page → **Record medicine usage** · API `POST …/treatments/:id/consume-inventory`. `quantity` is in the stock
item's unit (ml, piece, packet); stock is taken first-expiry-first-out.

| Treatment   | medicine                            | quantity (stock unit) | remarks                   |
| ----------- | ----------------------------------- | --------------------- | ------------------------- |
| T01 Mala    | Oxytetracycline 20% LA Injection    | 105 ml                | Three injections of 35 ml |
| T01 Mala    | Meloxicam 0.5% Injection            | 9 ml                  | —                         |
| T02 Sultan  | Anti-Bloat Oral Liquid              | 100 ml                | —                         |
| T03 Rupali  | Triclabendazole 900 mg Bolus        | 3 piece               | —                         |
| T04 Moyna   | Calcium Borogluconate 25% Injection | 400 ml                | —                         |
| T05 Chandni | Diminazene Aceturate Injection      | 3 packet              | —                         |
| T06 Babu    | Meloxicam 0.5% Injection            | 7.5 ml                | 3 days × 2.5 ml           |
| T09 Raja    | Diminazene Aceturate Injection      | 5 packet              | —                         |

```json
{ "items": [ { "medicineId": "<_id of Oxytetracycline 20% LA Injection>", "quantity": 105 } ], "remarks": "Three injections of 35 ml" }
```

Paracetamol is not stocked on this farm, so its lines are not drawn from stock.

## 20.3 Status changes

Treatment page → status buttons · API `PATCH …/treatments/:id/status`.

| Treatment   | status    | completedDate | remarks                                                                | restoreStock           |
| ----------- | --------- | ------------- | ---------------------------------------------------------------------- | ---------------------- |
| T02 Sultan  | Recovered | 2026-11-12    | Belly soft again after one drench                                      | —                      |
| T03 Rupali  | Recovered | 2026-11-25    | Dung sample clear at follow-up                                         | —                      |
| T04 Moyna   | Recovered | 2026-11-03    | Standing and eating the same day                                       | —                      |
| T05 Chandni | Recovered | 2026-11-11    | Fever gone, urine clear                                                | —                      |
| T06 Babu    | Recovered | 2026-11-24    | Nodules drying, eating well                                            | —                      |
| T07 Dhola   | Referred  | —             | Referred to the Upazila Veterinary Hospital, Savar, for udder drainage | —                      |
| T11 Shapla  | Cancelled | —             | Entered for the wrong cow                                              | — (no stock was drawn) |

T01, T08, T09 and T10 stay **Ongoing**. T01's and T09's follow-up dates have passed, so they show as overdue follow-ups.

## Optional checks

| Check                                                                  | Expected                                                                           |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Md. Jamal Uddin (Worker) enters T07 alone, with `treatedBy` left empty | refused: Penicillin-Streptomycin needs a prescriber                                |
| Mala's animal profile                                                  | health status Under Treatment; withdrawal banner until 28 days after the last dose |
| Delete T02                                                             | refused: only Ongoing / Cancelled treatments with no stock movement can be deleted |
| Treatment dashboard                                                    | top diseases: Mastitis, Babesiosis, Lumpy Skin Disease, Fascioliasis, Bloat        |
