# 6. Feed formulas (global catalogue)

**Where:** web app `/feed-formulas/new` · API `POST /api/v1/feed-formulas`.
**Entered by:** the platform admin.
**Needs:** breeds (step 4) and feed ingredients (step 5).

A formula is a **daily ration for one animal**. The server works out dry matter, crude protein, energy and daily cost
from the ingredient lines, so never type those in.

Enums: `stage` = `Calf` / `Growing` / `Heifer` / `Lactating` / `Dry` / `Breeding` · `purpose` = `Maintenance` /
`Breeding` / `Growth` / `Milk Production` · `season` = `Summer` (Mar–Jun) / `Rainy` (Jul–Oct) / `Winter` (Nov–Feb) /
`All Season`. `targetWeightRange` in kg, `targetMilkYield` in L/day, `targetADG` in kg/day. `ruleVersion`: `v1.0` for all.

Ingredient lines are `ingredient — quantity unit` (kg per animal per day). Leave the **percentage** column empty: it is
all-or-nothing and the server derives the shares from the quantities.

### FF-000001 · HF Cross Lactating – Winter (12 L)
- breedId: **Holstein Friesian Cross** · stage: `Lactating` · purpose: `Milk Production` · season: `Winter`
- targetWeightRange: 400 – 500 · targetMilkYield: 10 – 14 · targetADG: 0
- ingredients: Rice Straw (Khor) — 4 kg · Napier Grass (Green) — 20 kg · Wheat Bran (Gomer Bhushi) — 2.5 kg · Crushed Maize — 2 kg · Mustard Oil Cake (Khoil) — 1.5 kg · Dicalcium Phosphate (DCP) — 0.08 kg · Common Salt — 0.05 kg · Vitamin-Mineral Premix — 0.04 kg
- description: Winter ration for a crossbred cow giving about 12 litres a day.

### FF-000002 · HF Cross Lactating – Summer (12 L)
- breedId: **Holstein Friesian Cross** · stage: `Lactating` · purpose: `Milk Production` · season: `Summer`
- targetWeightRange: 400 – 500 · targetMilkYield: 10 – 14 · targetADG: 0
- ingredients: Rice Straw (Khor) — 3 kg · Napier Grass (Green) — 25 kg · Maize Silage — 5 kg · Wheat Bran (Gomer Bhushi) — 2.5 kg · Crushed Maize — 1.5 kg · Mustard Oil Cake (Khoil) — 1.5 kg · Dicalcium Phosphate (DCP) — 0.08 kg · Common Salt — 0.06 kg
- description: More green fodder and silage, less straw, for hot months; give plenty of clean water.

### FF-000003 · HF Cross Dry Cow – Winter
- breedId: **Holstein Friesian Cross** · stage: `Dry` · purpose: `Maintenance` · season: `Winter`
- targetWeightRange: 420 – 520 · targetADG: 0
- ingredients: Rice Straw (Khor) — 5 kg · Napier Grass (Green) — 15 kg · Wheat Bran (Gomer Bhushi) — 1.5 kg · Mustard Oil Cake (Khoil) — 0.5 kg · Dicalcium Phosphate (DCP) — 0.06 kg · Common Salt — 0.04 kg · Vitamin-Mineral Premix — 0.05 kg
- description: Last two months before calving; keeps body condition without fattening.

### FF-000004 · HF Cross Heifer Growth – Winter
- breedId: **Holstein Friesian Cross** · stage: `Heifer` · purpose: `Growth` · season: `Winter`
- targetWeightRange: 200 – 320 · targetADG: 0.5
- ingredients: Rice Straw (Khor) — 3 kg · Napier Grass (Green) — 12 kg · Wheat Bran (Gomer Bhushi) — 1 kg · Crushed Maize — 0.5 kg · Mustard Oil Cake (Khoil) — 0.5 kg · Dicalcium Phosphate (DCP) — 0.04 kg · Common Salt — 0.03 kg
- description: For heifers to reach breeding weight (about 280 kg) at 15–18 months.

### FF-000005 · HF Cross Calf Starter – All Season
- breedId: **Holstein Friesian Cross** · stage: `Calf` · purpose: `Growth` · season: `All Season`
- targetWeightRange: 60 – 120 · targetADG: 0.5
- ingredients: Napier Grass (Green) — 3 kg · Wheat Bran (Gomer Bhushi) — 0.4 kg · Crushed Maize — 0.3 kg · Soybean Meal — 0.2 kg · Dicalcium Phosphate (DCP) — 0.02 kg · Common Salt — 0.01 kg
- description: Solid feed for calves of 3–8 months, alongside milk until weaning.

### FF-000006 · Sahiwal Cross Lactating – Winter (7 L)
- breedId: **Sahiwal Cross** · stage: `Lactating` · purpose: `Milk Production` · season: `Winter`
- targetWeightRange: 300 – 400 · targetMilkYield: 5 – 8 · targetADG: 0
- ingredients: Rice Straw (Khor) — 4 kg · Napier Grass (Green) — 15 kg · Wheat Bran (Gomer Bhushi) — 1.5 kg · Rice Polish (Kura) — 1 kg · Mustard Oil Cake (Khoil) — 1 kg · Dicalcium Phosphate (DCP) — 0.06 kg · Common Salt — 0.04 kg

### FF-000007 · Munshiganj Lactating – Winter (3 L)
- breedId: **Munshiganj Cattle** · stage: `Lactating` · purpose: `Milk Production` · season: `Winter`
- targetWeightRange: 250 – 310 · targetMilkYield: 2 – 4 · targetADG: 0
- ingredients: Rice Straw (Khor) — 3 kg · Para Grass (Green) — 10 kg · Wheat Bran (Gomer Bhushi) — 1 kg · Mustard Oil Cake (Khoil) — 0.5 kg · Dicalcium Phosphate (DCP) — 0.04 kg · Common Salt — 0.03 kg

### FF-000008 · Pabna Heifer Growth – Winter
- breedId: **Pabna Cattle** · stage: `Heifer` · purpose: `Growth` · season: `Winter`
- targetWeightRange: 180 – 280 · targetADG: 0.4
- ingredients: Rice Straw (Khor) — 3 kg · Napier Grass (Green) — 10 kg · Wheat Bran (Gomer Bhushi) — 0.8 kg · Pulse Bran (Dal Bhushi) — 0.5 kg · Mustard Oil Cake (Khoil) — 0.4 kg · Common Salt — 0.03 kg

### FF-000009 · RCC Breeding Cow – All Season
- breedId: **Red Chittagong Cattle** · stage: `Breeding` · purpose: `Breeding` · season: `All Season`
- targetWeightRange: 200 – 280 · targetADG: 0.1
- ingredients: Rice Straw (Khor) — 3 kg · Para Grass (Green) — 10 kg · Wheat Bran (Gomer Bhushi) — 0.8 kg · Mustard Oil Cake (Khoil) — 0.4 kg · Dicalcium Phosphate (DCP) — 0.04 kg · Common Salt — 0.03 kg · Vitamin-Mineral Premix — 0.03 kg
- description: Flushing ration around service and early pregnancy for native cows.

### FF-000010 · Brahman Bull Fattening – Winter
- breedId: **Brahman** · stage: `Growing` · purpose: `Growth` · season: `Winter`
- targetWeightRange: 300 – 500 · targetADG: 0.9
- ingredients: Rice Straw (Khor) — 3 kg · Maize Silage — 8 kg · Napier Grass (Green) — 8 kg · Crushed Maize — 2.5 kg · Wheat Bran (Gomer Bhushi) — 2 kg · Mustard Oil Cake (Khoil) — 1.5 kg · Molasses (Chitagur) — 0.4 kg · Dicalcium Phosphate (DCP) — 0.05 kg · Common Salt — 0.05 kg
- description: 120-day fattening ration ahead of the Eid-ul-Adha market.

### FF-000011 · Local Bull Fattening – Winter
- breedId: **Local (Deshi)** · stage: `Growing` · purpose: `Growth` · season: `Winter`
- targetWeightRange: 180 – 300 · targetADG: 0.6
- ingredients: Rice Straw (Khor) — 3 kg · Napier Grass (Green) — 8 kg · Wheat Bran (Gomer Bhushi) — 1.5 kg · Crushed Maize — 1 kg · Mustard Oil Cake (Khoil) — 0.8 kg · Molasses (Chitagur) — 0.3 kg · Common Salt — 0.04 kg

API example (FF-000001; `breedId` and every `ingredientId` are the `_id`s of the named records):

```json
{
  "formulaName": "HF Cross Lactating – Winter (12 L)",
  "breedId": "<_id of Holstein Friesian Cross>",
  "stage": "Lactating",
  "purpose": "Milk Production",
  "season": "Winter",
  "targetWeightRange": { "min": 400, "max": 500 },
  "targetMilkYield": { "min": 10, "max": 14 },
  "targetADG": 0,
  "ruleVersion": "v1.0",
  "ingredients": [
    { "ingredientId": "<_id of Rice Straw (Khor)>", "quantity": 4, "unit": "kg" },
    { "ingredientId": "<_id of Napier Grass (Green)>", "quantity": 20, "unit": "kg" },
    { "ingredientId": "<_id of Wheat Bran (Gomer Bhushi)>", "quantity": 2.5, "unit": "kg" },
    { "ingredientId": "<_id of Crushed Maize>", "quantity": 2, "unit": "kg" },
    { "ingredientId": "<_id of Mustard Oil Cake (Khoil)>", "quantity": 1.5, "unit": "kg" },
    { "ingredientId": "<_id of Dicalcium Phosphate (DCP)>", "quantity": 0.08, "unit": "kg" },
    { "ingredientId": "<_id of Common Salt>", "quantity": 0.05, "unit": "kg" },
    { "ingredientId": "<_id of Vitamin-Mineral Premix>", "quantity": 0.04, "unit": "kg" }
  ],
  "description": "Winter ration for a crossbred cow giving about 12 litres a day."
}
```
