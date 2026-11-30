# 24. Device assignments

**Where:** device page → **Assign**, or web app `/farms/[farmId]/device-assignments` · API
`POST /api/v1/farms/:farmId/device-assignments`.
**Farm:** Shapla Dairy Farm.
**Entered by:** Nasrin Akter (Manager) or the Owner.
**Needs:** devices (step 23) and Active animals (step 10). Kalu (SDF-013) is sold in step 22, so he gets no device.

`assignedDate` is a date and time (Bangladesh time, +06:00). `assignmentReason` = `New Installation` / `Reassignment` /
`Testing`. A device can be on one animal at a time. A second device of the same type on the same animal needs
"assign it as well" (`confirmSameType`). Environment Sensor, Water Meter and Milk Meter are farm-level hardware, but in
this version they are assigned to an animal too (the app shows a note about it).

| # (code)   | deviceId                          | animalId          | assignedDate              | assignmentReason | remarks                           |
| ---------- | --------------------------------- | ----------------- | ------------------------- | ---------------- | --------------------------------- |
| ASN-000001 | CT2-26-0001 (Neck Collar)         | Lali (SDF-001)    | 2026-11-15T09:00:00+06:00 | New Installation | —                                 |
| ASN-000002 | CT2-26-0002 (Neck Collar)         | Shonali (SDF-002) | 2026-11-15T09:10:00+06:00 | New Installation | —                                 |
| ASN-000003 | CT2-26-0003 (Neck Collar)         | Sheuli (SDF-015)  | 2026-11-15T09:20:00+06:00 | New Installation | Watch activity before calving     |
| ASN-000004 | RB1-26-1001 (Bolus)               | Moyna (SDF-003)   | 2026-11-15T10:00:00+06:00 | New Installation | Given with a bolus gun by the vet |
| ASN-000005 | RB1-26-1002 (Bolus)               | Champa (SDF-016)  | 2026-11-15T10:10:00+06:00 | New Installation | —                                 |
| ASN-000006 | FT-E1-500101 (Ear Tag)            | Sultan (SDF-012)  | 2026-11-15T11:00:00+06:00 | New Installation | —                                 |
| ASN-000007 | FT-E1-500102 (Ear Tag)            | Raja (SDF-011)    | 2026-11-15T11:10:00+06:00 | New Installation | —                                 |
| ASN-000008 | MF20-26-0007 (Milk Meter)         | Lali (SDF-001)    | 2026-11-15T11:30:00+06:00 | Testing          | Meter trial on one cow first      |
| ASN-000009 | TV3-26-0303 (Temperature Sensor)  | Tuni (SDF-009)    | 2026-11-15T12:00:00+06:00 | New Installation | —                                 |
| ASN-000010 | ENV1-26-0010 (Environment Sensor) | Raja (SDF-011)    | 2026-11-15T12:15:00+06:00 | New Installation | Mounted in the Bull Shed          |
| ASN-000011 | WM15-26-0011 (Water Meter)        | Bijli (SDF-014)   | 2026-11-15T12:30:00+06:00 | New Installation | Trough line of Shed A             |

API example:

```json
{ "deviceId": "<_id of device CT2-26-0001>", "animalId": "<_id of Lali>", "assignedDate": "2026-11-15T09:00:00+06:00", "assignmentReason": "New Installation" }
```

## Changes after assigning

| Assignment                    | Action                                                   | Body                                                                                                                                                             |
| ----------------------------- | -------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ASN-000009 Tuni's thermometer | **Remove** (`PATCH …/device-assignments/:id/remove`)     | `{ "removalReason": "Maintenance", "removedDate": "2026-11-28T16:00:00+06:00", "remarks": "Probe cover cracked; sent for repair", "deviceToMaintenance": true }` |
| ASN-000003 Sheuli's collar    | **Reassign** (`POST …/:id/reassign`) to Champa (SDF-016) | `{ "animalId": "<_id of Champa>", "date": "2026-11-29T09:00:00+06:00", "remarks": "Moved to the next cow due to calve" }`                                        |

Do these **after** the sensor readings of step 25, so the readings before the change stay linked to the first animal.

## Optional checks

| Check                                             | Expected                                                                  |
| ------------------------------------------------- | ------------------------------------------------------------------------- |
| Assign CT2-26-0001 to Shonali while it is on Lali | refused: the device is already assigned                                   |
| Assign a device to Kalu (Sold)                    | refused: only Active animals                                              |
| Delete an assignment                              | always refused (403); use Cancel (within 24 hours, no readings) or Remove |
