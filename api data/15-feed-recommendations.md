# 15. Feed recommendations (feed plans)

**Where:** web app `/farms/[farmId]/feed-recommendations/new` · API `POST /api/v1/farms/:farmId/feed-recommendations`
(`POST …/preview` shows the plan without saving).
**Farm:** Shapla Dairy Farm.
**Entered by:** Nasrin Akter (Manager). Workers and Vets may preview; only the Owner / Manager save.
**Needs:** animals (step 10), feed formulas (step 6), and the breeding results of steps 13–14 (they change each animal's
stage).

You only choose the animal and the context. The server copies the animal's details and the formula's ration into an
unchangeable snapshot and works out the quantities and cost. `formulaId` is optional (the server picks the best match);
it is given here so the result is predictable. `stage` / `purpose` / `season` are given where the animal's own status
does not map to a formula stage (pregnant cows, bulls) or its purpose differs from the formula's.

`status`: `Confirmed` (the plan in use; it replaces the animal's previous plan) or `Draft`.

| #   | animalId          | formulaId                              | stage     | purpose         | season     | milkYield (L/day) | targetADG (kg/day) | status    |
| --- | ----------------- | -------------------------------------- | --------- | --------------- | ---------- | ----------------- | ------------------ | --------- |
| R01 | Lali (SDF-001)    | HF Cross Lactating – Winter (12 L)     | Lactating | Milk Production | Winter     | 13                | —                  | Confirmed |
| R02 | Shonali (SDF-002) | HF Cross Lactating – Winter (12 L)     | Lactating | Milk Production | Winter     | 12                | —                  | Confirmed |
| R03 | Moyna (SDF-003)   | Sahiwal Cross Lactating – Winter (7 L) | Lactating | Milk Production | Winter     | 7                 | —                  | Confirmed |
| R04 | Bijli (SDF-014)   | Munshiganj Lactating – Winter (3 L)    | Lactating | Milk Production | Winter     | 3                 | —                  | Confirmed |
| R05 | Dhola (SDF-005)   | HF Cross Dry Cow – Winter              | Dry       | Maintenance     | Winter     | —                 | —                  | Confirmed |
| R06 | Pori (SDF-007)    | HF Cross Heifer Growth – Winter        | Heifer    | Growth          | Winter     | —                 | 0.5                | Confirmed |
| R07 | Tuni (SDF-009)    | HF Cross Calf Starter – All Season     | Calf      | Growth          | All Season | —                 | 0.5                | Confirmed |
| R08 | Babu (SDF-010)    | HF Cross Calf Starter – All Season     | Calf      | Growth          | All Season | —                 | 0.6                | Draft     |
| R09 | Sultan (SDF-012)  | Brahman Bull Fattening – Winter        | Growing   | Growth          | Winter     | —                 | 0.9                | Confirmed |
| R10 | Chandni (SDF-008) | Pabna Heifer Growth – Winter           | Heifer    | Growth          | Winter     | —                 | 0.4                | Confirmed |
| R11 | Rupali (SDF-006)  | RCC Breeding Cow – All Season          | Breeding  | Breeding        | All Season | —                 | —                  | Confirmed |
| R12 | Kalu (SDF-013)    | Local Bull Fattening – Winter          | Growing   | Growth          | Winter     | —                 | 0.6                | Confirmed |

The plan numbers are `REC-2026-000001` … `REC-2026-000012` in this order.

API example (R01):

```json
{
  "animalId": "<_id of Lali>",
  "formulaId": "FF-000001",
  "stage": "Lactating",
  "purpose": "Milk Production",
  "season": "Winter",
  "milkYield": 13,
  "status": "Confirmed"
}
```

## Review and status changes

| Plan     | Who                             | Action                     | Body                                                                                                                                |
| -------- | ------------------------------- | -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| R01 Lali | Dr. Kamrul Hasan (Veterinarian) | Review → `Expert Approved` | `{ "decision": "Expert Approved", "reviewNote": "Ration fits a fresh cow; raise concentrate by 0.5 kg if milk stays above 13 L." }` |
| R08 Babu | Nasrin Akter (Manager)          | Status → `Rejected`        | `{ "status": "Rejected", "reason": "Calf moved to a milk-replacer plan for two more weeks." }`                                      |

API: `PATCH …/feed-recommendations/:id/review` and `PATCH …/feed-recommendations/:id/status`.

## Optional checks

| Check                                       | Expected                                              |
| ------------------------------------------- | ----------------------------------------------------- |
| Preview a plan for Tuni without `formulaId` | the server picks "HF Cross Calf Starter – All Season" |
| Save a second Confirmed plan for Lali       | the first one becomes Superseded                      |
| Delete R02                                  | refused: only Drafts can be deleted (Owner only)      |
