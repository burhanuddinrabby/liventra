# 8. Diseases (global catalogue)

**Where:** web app `/diseases/new` · API `POST /api/v1/diseases`.
**Entered by:** the platform admin.
**Needs:** vaccines (step 7). `recommendedVaccineIds` is written as vaccine names; the server also adds the disease
to each vaccine's target list.

Enums: `category` = `Viral` / `Bacterial` / `Parasitic` / `Metabolic` / `Nutritional` / `Reproductive` / `Other` ·
`severity` = `Low` / `Medium` / `High` / `Critical`. `symptoms` (at least one) and `causes` are lists: one item per line
in the app, a JSON array in the API.

### DIS-00001 · Foot and Mouth Disease
- category: `Viral` · severity: `High` · contagious: `true`
- symptoms: High fever · Blisters in the mouth and on the tongue · Heavy drooling · Blisters between the hooves · Lameness · Sudden drop in milk
- causes: Foot-and-mouth disease virus (serotypes O, A, Asia-1) · Contact with infected animals · Contaminated feed, vehicles and people
- prevention: Vaccinate every six months, isolate new animals for two weeks, disinfect sheds and vehicles.
- recommendedVaccineIds: **FMD Trivalent Vaccine (O, A, Asia-1)**
- description: The most common contagious cattle disease in Bangladesh; heavy losses from milk drop and weight loss.

### DIS-00002 · Haemorrhagic Septicaemia
- category: `Bacterial` · severity: `Critical` · contagious: `true`
- symptoms: Very high fever · Swelling of the throat and brisket · Difficult, noisy breathing · Profuse salivation · Sudden death
- causes: Pasteurella multocida · Stress from rain, flooding and transport
- prevention: Yearly vaccination before the rainy season; avoid crowding and long transport in the monsoon.
- recommendedVaccineIds: **Haemorrhagic Septicaemia Oil-Adjuvant Vaccine**, **HS + BQ Combined Vaccine**
- description: Kills quickly, mostly during the monsoon; treat at the very first sign of fever.

### DIS-00003 · Black Quarter
- category: `Bacterial` · severity: `High` · contagious: `false`
- symptoms: Hot painful swelling on the hip or shoulder · Crackling sound when the swelling is pressed · Lameness · High fever · Sudden death in young cattle
- causes: Clostridium chauvoei spores in the soil
- prevention: Yearly vaccination of cattle from 6 months to 3 years; burn or deeply bury carcasses.
- recommendedVaccineIds: **Black Quarter Vaccine**, **HS + BQ Combined Vaccine**

### DIS-00004 · Anthrax
- category: `Bacterial` · severity: `Critical` · contagious: `true`
- symptoms: Sudden death · Dark blood that does not clot from the nose, mouth and anus · High fever · Trembling · Swollen neck
- causes: Bacillus anthracis spores in the soil · Grazing on contaminated land
- prevention: Yearly vaccination in risk areas; never open the carcass; bury deeply with lime and inform the Upazila Livestock Office.
- recommendedVaccineIds: **Anthrax Spore Vaccine**
- description: Also infects people. Report every suspected case.

### DIS-00005 · Lumpy Skin Disease
- category: `Viral` · severity: `High` · contagious: `true`
- symptoms: Fever · Firm round nodules all over the skin · Swollen lymph nodes · Watery eyes and nose · Drop in milk · Swollen legs
- causes: Lumpy skin disease virus (capripoxvirus) · Biting flies, mosquitoes and ticks
- prevention: Yearly vaccination, control flies and mosquitoes, isolate affected animals.
- recommendedVaccineIds: **Lumpy Skin Disease Vaccine**

### DIS-00006 · Mastitis
- category: `Bacterial` · severity: `Medium` · contagious: `true`
- symptoms: Swollen, hot or hard udder · Pain when milking · Clots or flakes in the milk · Watery or bloody milk · Drop in milk yield
- causes: Staphylococcus and Streptococcus bacteria · Dirty sheds and hands · Incomplete milking · Teat injuries
- prevention: Clean, dry bedding, wash and dry teats, milk completely, dip teats after milking, test with CMT monthly.
- description: The costliest disease of dairy farms; milk from treated cows must be withheld for the withdrawal period.

### DIS-00007 · Milk Fever (Hypocalcaemia)
- category: `Metabolic` · severity: `High` · contagious: `false`
- symptoms: Weakness and staggering soon after calving · Cold ears and legs · Lying down with the head turned to the flank · Unable to stand · Low body temperature
- causes: Sudden drop in blood calcium at the start of milking · High-yielding older cows
- prevention: Balanced minerals in the dry period, do not over-milk in the first two days, calcium after calving for high-risk cows.

### DIS-00008 · Bloat (Tympany)
- category: `Nutritional` · severity: `High` · contagious: `false`
- symptoms: Swollen left side of the belly · Drum-like sound when tapped · Difficult breathing · Restlessness and kicking at the belly · Stops eating
- causes: Too much young legume or lush grass · Sudden change of feed · Wet green fodder fed on an empty stomach
- prevention: Feed some straw before green fodder, change feed slowly, do not graze lush legumes when wet.

### DIS-00009 · Fascioliasis (Liver Fluke)
- category: `Parasitic` · severity: `Medium` · contagious: `false`
- symptoms: Weight loss · Pale gums (anaemia) · Swelling under the jaw (bottle jaw) · Rough coat · Drop in milk · Diarrhoea
- causes: Fasciola gigantica flukes · Grazing on low, wet land with water snails
- prevention: Deworm against flukes before and after the monsoon; avoid grazing in waterlogged fields.

### DIS-00010 · Babesiosis (Tick Fever)
- category: `Parasitic` · severity: `High` · contagious: `false`
- symptoms: High fever · Red or coffee-coloured urine · Pale or yellow gums · Weakness · Fast breathing
- causes: Babesia parasites spread by ticks
- prevention: Regular tick control, especially for crossbred and exotic cattle in summer and the rainy season.

### DIS-00011 · Brucellosis
- category: `Reproductive` · severity: `High` · contagious: `true`
- symptoms: Abortion in the last three months of pregnancy · Retained placenta · Swollen joints · Swollen testicles in bulls · Repeat breeding
- causes: Brucella abortus · Contact with aborted calves, placenta and discharges
- prevention: Vaccinate female calves with S19, test new animals, bury aborted material safely and wear gloves.
- recommendedVaccineIds: **Brucella abortus S19 Vaccine**
- description: Also infects people (undulant fever).

### DIS-00012 · Retained Placenta
- category: `Reproductive` · severity: `Medium` · contagious: `false`
- symptoms: Placenta hanging from the vulva more than 12 hours after calving · Foul-smelling discharge · Fever · Drop in appetite and milk
- causes: Difficult calving · Twins · Milk fever · Selenium and vitamin E deficiency · Brucellosis
- prevention: Good minerals and vitamins in the dry period, clean calving area, do not pull the placenta by force.

API example (DIS-00001):

```json
{
  "diseaseName": "Foot and Mouth Disease",
  "category": "Viral",
  "severity": "High",
  "contagious": true,
  "symptoms": ["High fever", "Blisters in the mouth and on the tongue", "Heavy drooling", "Blisters between the hooves", "Lameness", "Sudden drop in milk"],
  "causes": ["Foot-and-mouth disease virus (serotypes O, A, Asia-1)", "Contact with infected animals", "Contaminated feed, vehicles and people"],
  "prevention": "Vaccinate every six months, isolate new animals for two weeks, disinfect sheds and vehicles.",
  "recommendedVaccineIds": ["<_id of FMD Trivalent Vaccine (O, A, Asia-1)>"],
  "description": "The most common contagious cattle disease in Bangladesh; heavy losses from milk drop and weight loss."
}
```

Optional checks: try to add "Foot & Mouth Disease" → refused as a duplicate (`&` = `and`); try "FMD" (the initials) → asks you to
confirm it is a different disease. The **Symptom checker** (`/diseases/symptom-checker`) with "fever, red urine" should
rank Babesiosis first.
