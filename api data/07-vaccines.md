# 7. Vaccines (global catalogue)

**Where:** web app `/vaccines/new` · API `POST /api/v1/vaccines`.
**Entered by:** the platform admin.

Enter vaccines **before diseases**. Leave `targetDiseaseIds` empty here: when the diseases are created in step 8 with
their recommended vaccines, the server fills in each vaccine's target diseases automatically (`syncVaccineTargets`).

Enums: `category` = `Viral` / `Bacterial` / `Parasitic` / `Combined` · `dosageUnit` = `ml` / `mg` / `tablet` / `dose` ·
`administrationRoute` = `IM` / `SC` / `IV` / `Oral` / `Nasal`. `minimumAge` in **months**; `boosterAfterDays` and
`repeatIntervalDays` in days (`—` = leave empty). If `boosterRequired` is `true`, `boosterAfterDays` is required.

Doses and schedules follow the usual Department of Livestock Services practice in Bangladesh. Manufacturer names are
sample values: put the product you actually buy, and always follow its leaflet.

| # (code)  | vaccineName                                   | shortCode | manufacturer                       | category  | dosage | dosageUnit | administrationRoute | minimumAge | boosterRequired | boosterAfterDays | repeatIntervalDays | storageTemperature           | isMandatory |
| --------- | --------------------------------------------- | --------- | ---------------------------------- | --------- | ------ | ---------- | ------------------- | ---------- | --------------- | ---------------- | ------------------ | ---------------------------- | ----------- |
| VAC-00001 | FMD Trivalent Vaccine (O, A, Asia-1)          | FMD       | Livestock Research Institute (DLS) | Viral     | 2      | ml         | SC                  | 4          | true            | 28               | 180                | 2–8 °C, do not freeze        | true        |
| VAC-00002 | Haemorrhagic Septicaemia Oil-Adjuvant Vaccine | HS        | Livestock Research Institute (DLS) | Bacterial | 2      | ml         | IM                  | 6          | false           | —                | 365                | 2–8 °C                       | true        |
| VAC-00003 | Black Quarter Vaccine                         | BQ        | Livestock Research Institute (DLS) | Bacterial | 5      | ml         | SC                  | 6          | false           | —                | 365                | 2–8 °C                       | true        |
| VAC-00004 | Anthrax Spore Vaccine                         | ANTHRAX   | Livestock Research Institute (DLS) | Bacterial | 1      | ml         | SC                  | 6          | false           | —                | 365                | 2–8 °C, keep away from light | true        |
| VAC-00005 | Lumpy Skin Disease Vaccine                    | LSD       | Imported (Neethling strain)        | Viral     | 2      | ml         | SC                  | 4          | false           | —                | 365                | 2–8 °C, do not freeze        | false       |
| VAC-00006 | Brucella abortus S19 Vaccine                  | BRU-S19   | Imported                           | Bacterial | 2      | ml         | SC                  | 4          | false           | —                | —                  | 2–8 °C                       | false       |
| VAC-00007 | HS + BQ Combined Vaccine                      | HSBQ      | Imported                           | Combined  | 2      | ml         | SC                  | 6          | false           | —                | 365                | 2–8 °C                       | false       |
| VAC-00008 | Rabies Vaccine (Cell Culture)                 | RABIES    | Imported                           | Viral     | 2      | ml         | IM                  | 3          | false           | —                | 365                | 2–8 °C                       | false       |
| VAC-00009 | IBR Vaccine (Inactivated)                     | IBR       | Imported                           | Viral     | 2      | ml         | IM                  | 3          | true            | 28               | 180                | 2–8 °C                       | false       |
| VAC-00010 | BVD Vaccine (Inactivated)                     | BVD       | Imported                           | Viral     | 2      | ml         | IM                  | 6          | true            | 28               | 365                | 2–8 °C                       | false       |

`description` (optional):

| shortCode | description                                                                                                                  |
| --------- | ---------------------------------------------------------------------------------------------------------------------------- |
| FMD       | Two doses four weeks apart for first-time animals, then every six months, before the monsoon and before winter.              |
| HS        | Once a year before the rainy season (April–May), when HS outbreaks peak.                                                     |
| BQ        | Once a year for animals of 6 months to 3 years, before the rainy season.                                                     |
| ANTHRAX   | Yearly in anthrax-prone districts (Sirajganj, Pabna, Meherpur, Kushtia, Tangail). Never open a carcass suspected of anthrax. |
| LSD       | Yearly, before the hot humid season when biting flies spread the virus.                                                      |
| BRU-S19   | Female calves of 4–8 months only, once in a lifetime. Do not use in pregnant cows or males.                                  |
| HSBQ      | One injection protects against both HS and BQ for a year.                                                                    |
| RABIES    | After a dog or jackal bite (with the vet's post-bite schedule) or yearly in high-risk areas.                                 |
| IBR       | For breeding herds and bulls; two doses four weeks apart, then every six months.                                             |
| BVD       | For breeding herds; two doses before the first service.                                                                      |

API example:

```json
{
  "vaccineName": "FMD Trivalent Vaccine (O, A, Asia-1)",
  "shortCode": "FMD",
  "manufacturer": "Livestock Research Institute (DLS)",
  "category": "Viral",
  "dosage": 2,
  "dosageUnit": "ml",
  "administrationRoute": "SC",
  "minimumAge": 4,
  "boosterRequired": true,
  "boosterAfterDays": 28,
  "repeatIntervalDays": 180,
  "storageTemperature": "2–8 °C, do not freeze",
  "isMandatory": true,
  "description": "Two doses four weeks apart for first-time animals, then every six months, before the monsoon and before winter."
}
```
