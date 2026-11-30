# 9. Medicines (global catalogue)

**Where:** web app `/medicines/new` · API `POST /api/v1/medicines`.
**Entered by:** the platform admin.

Enums: `category` = `Antibiotic` / `Anthelmintic` / `Antipyretic` / `Vitamin` / `Mineral` / `Pain Killer` / `Hormone` /
`Supplement` / `Other` · `dosageForm` = `Injection` / `Tablet` / `Bolus` / `Powder` / `Liquid` / `Spray` / `Ointment` ·
`administrationRoute` = `IM` / `IV` / `SC` / `Oral` / `Topical` / `Intranasal`.

The route must suit the form: Injection → IM / IV / SC · Bolus, Tablet → Oral · Powder → Oral / Topical / IM / IV / SC ·
Liquid → Oral / Topical / Intranasal · Spray → Topical / Intranasal · Ointment → Topical.
`strength` must start with a number and a unit. `withdrawalPeriodDays` = the longest wait (meat or milk) after the last dose.

The generic names, strengths and withdrawal periods are the common veterinary ones. The **manufacturer names are
made-up sample values**: replace them with the products you really stock and check each leaflet.

| # (code)  | medicineName                        | genericName                                     | manufacturer              | category     | dosageForm | strength     | administrationRoute | storageCondition                                     | withdrawalPeriodDays | prescriptionRequired |
| --------- | ----------------------------------- | ----------------------------------------------- | ------------------------- | ------------ | ---------- | ------------ | ------------------- | ---------------------------------------------------- | -------------------- | -------------------- |
| MED-00001 | Oxytetracycline 20% LA Injection    | Oxytetracycline dihydrate                       | Padma Vet Pharma Ltd.     | Antibiotic   | Injection  | 200 mg/ml    | IM                  | Below 25 °C, protect from light                      | 28                   | true                 |
| MED-00002 | Penicillin-Streptomycin Injection   | Procaine benzylpenicillin + Dihydrostreptomycin | Meghna AgroVet Ltd.       | Antibiotic   | Powder     | 2.5 g        | IM                  | Dry place below 25 °C; use within 24 hours of mixing | 21                   | true                 |
| MED-00003 | Ceftiofur Injection                 | Ceftiofur sodium                                | Sonali Animal Health Ltd. | Antibiotic   | Injection  | 50 mg/ml     | IM                  | 2–8 °C                                               | 8                    | true                 |
| MED-00004 | Albendazole 600 mg Bolus            | Albendazole                                     | Padma Vet Pharma Ltd.     | Anthelmintic | Bolus      | 600 mg       | Oral                | Dry place below 30 °C                                | 14                   | false                |
| MED-00005 | Ivermectin 1% Injection             | Ivermectin                                      | Meghna AgroVet Ltd.       | Anthelmintic | Injection  | 10 mg/ml     | SC                  | Below 30 °C, protect from light                      | 35                   | true                 |
| MED-00006 | Triclabendazole 900 mg Bolus        | Triclabendazole                                 | Sonali Animal Health Ltd. | Anthelmintic | Bolus      | 900 mg       | Oral                | Dry place below 30 °C                                | 56                   | false                |
| MED-00007 | Paracetamol 2 g Bolus               | Paracetamol                                     | Padma Vet Pharma Ltd.     | Antipyretic  | Bolus      | 2 g          | Oral                | Dry place below 30 °C                                | 0                    | false                |
| MED-00008 | Meloxicam 0.5% Injection            | Meloxicam                                       | Meghna AgroVet Ltd.       | Pain Killer  | Injection  | 5 mg/ml      | SC                  | Below 25 °C                                          | 15                   | true                 |
| MED-00009 | Calcium Borogluconate 25% Injection | Calcium borogluconate                           | Sonali Animal Health Ltd. | Mineral      | Injection  | 250 mg/ml    | IV                  | Below 25 °C; warm to body temperature before use     | 0                    | true                 |
| MED-00010 | Vitamin AD3E Injection              | Vitamin A, D3 and E                             | Padma Vet Pharma Ltd.     | Vitamin      | Injection  | 500000 IU/ml | IM                  | 2–8 °C, protect from light                           | 0                    | false                |
| MED-00011 | Oral Electrolyte Powder             | Sodium chloride + Potassium chloride + Glucose  | Meghna AgroVet Ltd.       | Supplement   | Powder     | 100 g        | Oral                | Dry place, keep sachet closed                        | 0                    | false                |
| MED-00012 | Diminazene Aceturate Injection      | Diminazene aceturate + Phenazone                | Sonali Animal Health Ltd. | Other        | Powder     | 2.36 g       | IM                  | Dry place below 30 °C                                | 21                   | true                 |
| MED-00013 | Anti-Bloat Oral Liquid              | Dimethicone                                     | Padma Vet Pharma Ltd.     | Other        | Liquid     | 100 mg/ml    | Oral                | Below 30 °C                                          | 0                    | false                |

`description` (optional):

| medicineName                        | description                                                                                             |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Oxytetracycline 20% LA Injection    | Long-acting broad-spectrum antibiotic: 1 ml per 10 kg, deep IM, repeat after 72 hours if needed.        |
| Penicillin-Streptomycin Injection   | Mix the vial with 10 ml water for injection; for mastitis, wounds and HS together with supportive care. |
| Ceftiofur Injection                 | 1 ml per 50 kg once a day for 3–5 days; short milk withdrawal.                                          |
| Albendazole 600 mg Bolus            | Roundworms and tapeworms: 1 bolus per 75–100 kg. Not in the first three months of pregnancy.            |
| Ivermectin 1% Injection             | Worms, lice and mites: 1 ml per 50 kg, SC. Do not use in lactating dairy cows.                          |
| Triclabendazole 900 mg Bolus        | Liver fluke (all stages): 1 bolus per 75 kg.                                                            |
| Paracetamol 2 g Bolus               | Fever and pain: 1 bolus per 100 kg, twice a day.                                                        |
| Meloxicam 0.5% Injection            | Anti-inflammatory and pain relief: 2.5 ml per 100 kg, once.                                             |
| Calcium Borogluconate 25% Injection | Milk fever: 400–450 ml slowly IV (or part SC) under a vet.                                              |
| Vitamin AD3E Injection              | Before breeding, in late pregnancy and for weak calves: 5 ml for a cow, 2 ml for a calf.                |
| Oral Electrolyte Powder             | One 100 g sachet in 2 litres of water for calf diarrhoea and heat stress.                               |
| Diminazene Aceturate Injection      | Babesiosis and trypanosomiasis: one 2.36 g sachet in 15 ml water per 100 kg.                            |
| Anti-Bloat Oral Liquid              | Frothy bloat: 100 ml as a drench, repeat after 30 minutes if needed.                                    |

API example:

```json
{
  "medicineName": "Oxytetracycline 20% LA Injection",
  "genericName": "Oxytetracycline dihydrate",
  "manufacturer": "Padma Vet Pharma Ltd.",
  "category": "Antibiotic",
  "dosageForm": "Injection",
  "strength": "200 mg/ml",
  "administrationRoute": "IM",
  "storageCondition": "Below 25 °C, protect from light",
  "withdrawalPeriodDays": 28,
  "prescriptionRequired": true,
  "description": "Long-acting broad-spectrum antibiotic: 1 ml per 10 kg, deep IM, repeat after 72 hours if needed."
}
```
