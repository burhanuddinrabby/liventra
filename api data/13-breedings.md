# 13. Breeding records

**Where:** web app `/farms/[farmId]/breedings/new` (Breeding → Log Breeding) · API `POST /api/v1/farms/:farmId/breedings`.
Result: the breeding page → **Record result** · API `PATCH /api/v1/farms/:farmId/breedings/:breedingId/pregnancy-result`.
**Farm:** Shapla Dairy Farm.
**Entered by:** Dr. Kamrul Hasan (Veterinarian). Workers may log a breeding but not record its result.
**Needs:** animals (step 10).

Rules the data respects:
- The cow must be female, Active, at least 12 months old, not `Calf` or `Pregnant`, and without an open pregnancy.
- Service (insemination) is 0–7 days after heat was seen.
- `Artificial Insemination` needs a `semenBatchNo`. `Natural Mating` needs an Active bull of the farm (`bullId`) and no
  semen batch.
- `expectedPregnancyCheckDate` defaults to service + 35 days. Leave it empty.
- A result of `Confirmed` needs at least 21 days since service. Confirming **creates the pregnancy** (step 14) and sets
  the cow to `Pregnant`.

Enter the breedings **in this order**. B01–B04 and B11–B14 are earlier in 2026, so the cows calve around now or later;
B05–B10 are recent services.

## 13.1 Log the breedings

`breedingMethod`: AI = `Artificial Insemination`, NM = `Natural Mating`. Semen batch numbers follow the straw label
(bull code + batch).

| # (code)            | animalId          | heatDetectedDate | inseminationDate | breedingMethod | bullId         | semenBatchNo | technicianName    | remarks                                         |
| ------------------- | ----------------- | ---------------- | ---------------- | -------------- | -------------- | ------------ | ----------------- | ----------------------------------------------- |
| B01 BRD-2026-000001 | Lali (SDF-001)    | 2026-02-09       | 2026-02-10       | AI             | —              | HF-2511-B07  | Md. Anwar Hossain | Clear mucus, standing heat in the evening       |
| B02 BRD-2026-000002 | Sheuli (SDF-015)  | 2026-02-24       | 2026-02-25       | AI             | —              | HF-2511-B07  | Md. Anwar Hossain | —                                               |
| B03 BRD-2026-000003 | Moyna (SDF-003)   | 2026-01-20       | 2026-01-21       | AI             | —              | SW-2510-A12  | Md. Anwar Hossain | Sahiwal semen to keep heat tolerance            |
| B04 BRD-2026-000004 | Kajol (SDF-004)   | 2026-03-15       | 2026-03-15       | NM             | Raja (SDF-011) | —            | Md. Jamal Uddin   | Served by the farm bull                         |
| B05 BRD-2026-000005 | Rupali (SDF-006)  | 2026-09-30       | 2026-10-01       | AI             | —              | RCC-2606-C03 | Md. Anwar Hossain | Pure Red Chittagong semen for a native calf     |
| B06 BRD-2026-000006 | Pori (SDF-007)    | 2026-10-05       | 2026-10-06       | AI             | —              | HF-2604-B11  | Md. Anwar Hossain | First service of the heifer                     |
| B07 BRD-2026-000007 | Pori (SDF-007)    | 2026-10-27       | 2026-10-28       | AI             | —              | HF-2604-B11  | Md. Anwar Hossain | Repeat service: heat came back after 21 days    |
| B08 BRD-2026-000008 | Chandni (SDF-008) | 2026-10-12       | 2026-10-13       | AI             | —              | SW-2510-A12  | Md. Anwar Hossain | —                                               |
| B09 BRD-2026-000009 | Bijli (SDF-014)   | 2026-10-20       | 2026-10-20       | NM             | Raja (SDF-011) | —            | Md. Jamal Uddin   | —                                               |
| B10 BRD-2026-000010 | Shonali (SDF-002) | 2026-11-03       | 2026-11-04       | AI             | —              | HF-2604-B11  | Md. Anwar Hossain | 95 days after her last calving                  |
| B11 BRD-2026-000011 | Champa (SDF-016)  | 2026-02-28       | 2026-03-01       | AI             | —              | HF-2511-B07  | Md. Anwar Hossain | —                                               |
| B12 BRD-2026-000012 | Mala (SDF-017)    | 2026-04-09       | 2026-04-10       | AI             | —              | SW-2510-A12  | Md. Anwar Hossain | —                                               |
| B13 BRD-2026-000013 | Shapla (SDF-018)  | 2026-05-14       | 2026-05-15       | AI             | —              | HF-2604-B11  | Md. Anwar Hossain | Crossbreeding the Pabna cow with Holstein semen |
| B14 BRD-2026-000014 | Jhumur (SDF-019)  | 2026-06-19       | 2026-06-20       | AI             | —              | HF-2604-B11  | Md. Anwar Hossain | —                                               |

Tip: record **B06's result (Failed, see 13.2) before logging B07**. Otherwise B07 is still saved, but with a warning
that B06 is waiting for its check.

API example (B04, natural mating):

```json
{
  "animalId": "<_id of Kajol>",
  "heatDetectedDate": "2026-03-15",
  "inseminationDate": "2026-03-15",
  "breedingMethod": "Natural Mating",
  "bullId": "<_id of Raja>",
  "technicianName": "Md. Jamal Uddin",
  "remarks": "Served by the farm bull"
}
```

## 13.2 Record the pregnancy check results

Enter these **in this order**: the pregnancies are numbered in the order they are confirmed.

| Breeding    | pregnancyResult | checkDate  | remarks                                       | Creates                          |
| ----------- | --------------- | ---------- | --------------------------------------------- | -------------------------------- |
| B03 Moyna   | Confirmed       | 2026-03-02 | Rectal palpation, about 6 weeks               | PRG-2026-000001 (due 2026-10-31) |
| B01 Lali    | Confirmed       | 2026-03-20 | Rectal palpation, about 5 weeks               | PRG-2026-000002 (due 2026-11-20) |
| B02 Sheuli  | Confirmed       | 2026-04-06 | Rectal palpation                              | PRG-2026-000003 (due 2026-12-05) |
| B11 Champa  | Confirmed       | 2026-04-08 | Rectal palpation                              | PRG-2026-000004 (due 2026-12-09) |
| B04 Kajol   | Confirmed       | 2026-04-22 | No heat returned; confirmed by palpation      | PRG-2026-000005 (due 2026-12-23) |
| B12 Mala    | Confirmed       | 2026-05-20 | Rectal palpation                              | PRG-2026-000006 (due 2027-01-18) |
| B13 Shapla  | Confirmed       | 2026-06-22 | Ultrasound at the Upazila Veterinary Hospital | PRG-2026-000007 (due 2027-02-22) |
| B14 Jhumur  | Confirmed       | 2026-07-28 | Rectal palpation                              | PRG-2026-000008 (due 2027-03-30) |
| B05 Rupali  | Confirmed       | 2026-11-06 | Rectal palpation, about 5 weeks               | PRG-2026-000009 (due 2027-07-11) |
| B06 Pori    | Failed          | 2026-11-10 | Not pregnant; came back in heat on 27 Oct     | —                                |
| B08 Chandni | Confirmed       | 2026-11-18 | Rectal palpation, about 5 weeks               | PRG-2026-000010 (due 2027-07-23) |

Leave B07 Pori, B09 Bijli and B10 Shonali **Pending**. B09's check date (2026-11-24) has passed, so it shows as an
overdue check, which is a useful test of the overdue view.

Leave `conceptionDate` and `expectedCalvingDate` empty when confirming: they default to the service date and service
date + 283 days.

API example:

```json
{ "pregnancyResult": "Confirmed", "checkDate": "2026-03-20", "remarks": "Rectal palpation, about 5 weeks" }
```

## Optional checks

| Check                                                | Expected                                         |
| ---------------------------------------------------- | ------------------------------------------------ |
| Log a breeding for Tuni (SDF-009), a calf            | blocked: too young / Calf                        |
| Log a breeding for Lali right after B01 is confirmed | blocked: she is Pregnant                         |
| AI without a semen batch number                      | refused                                          |
| Natural mating with Babu (SDF-010) as the bull       | refused: the bull must be at least 12 months old |
