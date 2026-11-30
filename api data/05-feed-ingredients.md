# 5. Feed ingredients (global catalogue)

**Where:** web app `/feed-ingredients/new` · API `POST /api/v1/feed-ingredients`.
**Entered by:** the platform admin.

Enums: `unit` = `kg` / `g` / `liter` / `ml` / `piece` · `category` = `Roughage` / `Concentrate` / `Protein Supplement` /
`Mineral` / `Vitamin` / `Additive`.
Nutrition: `dryMatterPercentage`, `crudeProtein`, `crudeFiber`, `calcium`, `phosphorus` in **%**; `energy` = metabolisable
energy in **Mcal/kg DM**. `pricePerUnit` = typical Bangladeshi market price in **BDT per unit** (late 2026).

| # (code)  | ingredientName            | unit | category           | dryMatterPercentage | crudeProtein | crudeFiber | energy | calcium | phosphorus | pricePerUnit | isAvailable |
| --------- | ------------------------- | ---- | ------------------ | ------------------- | ------------ | ---------- | ------ | ------- | ---------- | ------------ | ----------- |
| ING-00001 | Rice Straw (Khor)         | kg   | Roughage           | 90                  | 4            | 33         | 1.6    | 0.2     | 0.08       | 8            | true        |
| ING-00002 | Napier Grass (Green)      | kg   | Roughage           | 20                  | 9            | 30         | 2.0    | 0.4     | 0.25       | 4            | true        |
| ING-00003 | Para Grass (Green)        | kg   | Roughage           | 22                  | 8            | 31         | 1.9    | 0.35    | 0.2        | 3            | true        |
| ING-00004 | Maize Silage              | kg   | Roughage           | 32                  | 8            | 22         | 2.4    | 0.3     | 0.2        | 12           | true        |
| ING-00005 | Wheat Bran (Gomer Bhushi) | kg   | Concentrate        | 89                  | 15           | 10         | 2.5    | 0.13    | 1.1        | 50           | true        |
| ING-00006 | Rice Polish (Kura)        | kg   | Concentrate        | 90                  | 12           | 8          | 2.7    | 0.07    | 1.5        | 38           | true        |
| ING-00007 | Crushed Maize             | kg   | Concentrate        | 88                  | 9            | 2.5        | 3.1    | 0.02    | 0.3        | 40           | true        |
| ING-00008 | Pulse Bran (Dal Bhushi)   | kg   | Concentrate        | 89                  | 14           | 15         | 2.3    | 0.25    | 0.5        | 35           | true        |
| ING-00009 | Mustard Oil Cake (Khoil)  | kg   | Protein Supplement | 90                  | 34           | 9          | 2.8    | 0.6     | 1.0        | 60           | true        |
| ING-00010 | Soybean Meal              | kg   | Protein Supplement | 89                  | 44           | 6          | 3.0    | 0.3     | 0.65       | 75           | true        |
| ING-00011 | Molasses (Chitagur)       | kg   | Additive           | 75                  | 3            | 0          | 2.6    | 0.8     | 0.08       | 45           | true        |
| ING-00012 | Dicalcium Phosphate (DCP) | kg   | Mineral            | 98                  | 0            | 0          | 0      | 24      | 18         | 120          | true        |
| ING-00013 | Common Salt               | kg   | Mineral            | 99                  | 0            | 0          | 0      | —       | —          | 30           | true        |
| ING-00014 | Vitamin-Mineral Premix    | kg   | Vitamin            | 98                  | 0            | 0          | 0      | 15      | 5          | 350          | true        |

`—` = leave empty.

`description` (optional):

| ingredientName            | description                                                                        |
| ------------------------- | ---------------------------------------------------------------------------------- |
| Rice Straw (Khor)         | Dry paddy straw, the main roughage on most Bangladeshi farms; chop before feeding. |
| Napier Grass (Green)      | High-yield cultivated fodder (BARI/BLRI Napier); cut at 45–60 days.                |
| Para Grass (Green)        | Grows well on low, wet land; good rainy-season fodder.                             |
| Maize Silage              | Fermented whole-plant maize; keeps milk steady in the dry season.                  |
| Wheat Bran (Gomer Bhushi) | Most common concentrate; good phosphorus source.                                   |
| Rice Polish (Kura)        | Energy-rich by-product of rice milling; buy fresh, it turns rancid quickly.        |
| Crushed Maize             | Main energy grain in dairy rations.                                                |
| Pulse Bran (Dal Bhushi)   | Husk and broken pieces from lentil and grass-pea mills.                            |
| Mustard Oil Cake (Khoil)  | Local protein cake; soak before feeding.                                           |
| Soybean Meal              | High-protein meal for high-yielding cows and calves.                               |
| Molasses (Chitagur)       | Sugar-mill by-product; improves taste and energy, up to 0.5 kg/day.                |
| Dicalcium Phosphate (DCP) | Calcium and phosphorus supplement, 50–100 g per cow per day.                       |
| Common Salt               | 30–50 g per cow per day.                                                           |
| Vitamin-Mineral Premix    | Ready mix with vitamins A, D3, E and trace minerals, 30–50 g per cow per day.      |

API example:

```json
{
  "ingredientName": "Wheat Bran (Gomer Bhushi)",
  "unit": "kg",
  "category": "Concentrate",
  "dryMatterPercentage": 89,
  "crudeProtein": 15,
  "crudeFiber": 10,
  "energy": 2.5,
  "calcium": 0.13,
  "phosphorus": 1.1,
  "pricePerUnit": 50,
  "isAvailable": true,
  "description": "Most common concentrate; good phosphorus source."
}
```
