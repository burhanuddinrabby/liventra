# 4. Breeds (global catalogue)

**Where:** web app `/breeds/new` · API `POST /api/v1/breeds`.
**Entered by:** the platform admin (Shariful Islam) or the superAdmin. Every signed-in user can read breeds.

Enums: `category` = `Indigenous` / `Crossbreed` / `Exotic` · `purpose` = `Dairy` / `Beef` / `Dual Purpose` / `Breeding`
· `heatTolerance`, `diseaseResistance` = `Low` / `Medium` / `High` · `temperament` = `Calm` / `Moderate` / `Aggressive`.
Units: `averageMilkPerDay` litres/day, `averageAdultWeight` kg, `averageDailyFeed` kg/day (fresh feed, all kinds).
Figures are typical for Bangladeshi farm conditions, not the breed's best performance abroad.

| # (code)    | breedName               | origin                                 | category   | purpose      | averageMilkPerDay | averageAdultWeight | averageDailyFeed | heatTolerance | temperament | colorPattern                               | diseaseResistance | isNative |
| ----------- | ----------------------- | -------------------------------------- | ---------- | ------------ | ----------------- | ------------------ | ---------------- | ------------- | ----------- | ------------------------------------------ | ----------------- | -------- |
| BREED-00001 | Local (Deshi)           | Bangladesh                             | Indigenous | Dual Purpose | 1.5               | 200                | 5                | High          | Calm        | Red, black, white or mixed                 | High              | true     |
| BREED-00002 | Red Chittagong Cattle   | Chattogram, Bangladesh                 | Indigenous | Dual Purpose | 2.5               | 250                | 6                | High          | Calm        | Reddish brown, light red muzzle and hooves | High              | true     |
| BREED-00003 | Pabna Cattle            | Pabna and Sirajganj, Bangladesh        | Indigenous | Dairy        | 3.5               | 300                | 7                | High          | Calm        | Grey, red or mixed                         | High              | true     |
| BREED-00004 | North Bengal Grey       | Rangpur and Dinajpur, Bangladesh       | Indigenous | Dual Purpose | 1.8               | 220                | 5                | High          | Moderate    | Grey to whitish grey                       | High              | true     |
| BREED-00005 | Munshiganj Cattle       | Munshiganj, Bangladesh                 | Indigenous | Dairy        | 3                 | 280                | 6.5              | High          | Calm        | Fawn to light red                          | Medium            | true     |
| BREED-00006 | Holstein Friesian       | Netherlands                            | Exotic     | Dairy        | 20                | 600                | 18               | Low           | Calm        | Black and white patches                    | Low               | false    |
| BREED-00007 | Jersey                  | Jersey, Channel Islands                | Exotic     | Dairy        | 12                | 400                | 12               | Medium        | Moderate    | Fawn to light brown                        | Medium            | false    |
| BREED-00008 | Sahiwal                 | Punjab, Pakistan                       | Exotic     | Dairy        | 8                 | 450                | 12               | High          | Calm        | Reddish dun                                | High              | false    |
| BREED-00009 | Holstein Friesian Cross | Bangladesh (Holstein Friesian × Local) | Crossbreed | Dairy        | 12                | 450                | 13               | Medium        | Calm        | Black and white                            | Medium            | false    |
| BREED-00010 | Sahiwal Cross           | Bangladesh (Sahiwal × Local)           | Crossbreed | Dairy        | 6                 | 350                | 9                | High          | Calm        | Red to reddish brown                       | High              | false    |
| BREED-00011 | Brahman                 | United States                          | Exotic     | Beef         | —                 | 650                | 15               | High          | Moderate    | Light grey to red                          | High              | false    |

`—` = leave empty (Brahman is kept for beef, so no milk figure).

`description` (optional):

| breedName               | description                                                                                                     |
| ----------------------- | --------------------------------------------------------------------------------------------------------------- |
| Local (Deshi)           | Small, hardy native cattle found in every district; low milk but low feed cost and strong disease resistance.   |
| Red Chittagong Cattle   | Native breed of Chattogram, valued for its rich milk, good fertility and tolerance of heat and parasites.       |
| Pabna Cattle            | Native dairy type of the Pabna–Sirajganj milk belt; better milk than most local cattle.                         |
| North Bengal Grey       | Hardy grey cattle of the northern districts, used for draught, beef and some milk.                              |
| Munshiganj Cattle       | Native dairy type of the Munshiganj area with good milk fat.                                                    |
| Holstein Friesian       | High-yield dairy breed; needs good feed, shade and fans in the Bangladeshi summer.                              |
| Jersey                  | Medium-size dairy breed with high milk fat; copes with heat better than Holstein.                               |
| Sahiwal                 | Heat-tolerant zebu dairy breed, widely used for crossbreeding in Bangladesh.                                    |
| Holstein Friesian Cross | The most common commercial dairy cow in Bangladesh (artificial insemination of local cows with Holstein semen). |
| Sahiwal Cross           | Hardy crossbred dairy cow with moderate milk and good heat tolerance.                                           |
| Brahman                 | Large heat-tolerant beef breed; Brahman cross bulls are popular for Eid fattening.                              |

API example:

```json
{
  "breedName": "Red Chittagong Cattle",
  "origin": "Chattogram, Bangladesh",
  "category": "Indigenous",
  "purpose": "Dual Purpose",
  "averageMilkPerDay": 2.5,
  "averageAdultWeight": 250,
  "averageDailyFeed": 6,
  "heatTolerance": "High",
  "temperament": "Calm",
  "colorPattern": "Reddish brown, light red muzzle and hooves",
  "diseaseResistance": "High",
  "isNative": true,
  "description": "Native breed of Chattogram, valued for its rich milk, good fertility and tolerance of heat and parasites."
}
```
