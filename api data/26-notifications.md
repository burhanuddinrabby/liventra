# 26. Notifications (farm announcements)

**Where:** web app `/farms/[farmId]/notifications` → **New announcement** · API
`POST /api/v1/farms/:farmId/notifications/announcements`.
**Farm:** Shapla Dairy Farm (must be Active).
**Entered by:** Md. Abdur Rahim (Owner) or Nasrin Akter (Manager).

Most notifications are created by the system (vaccination due, calving soon, low stock, sensor battery, report ready),
so they already fill up from the earlier steps. Announcements are the ones people write.

`roles` = one or more of `Owner` / `Manager` / `Worker` / `Veterinarian` / `Accountant` (who receives it) ·
`priority` = `Low` / `Medium` / `High` (default Medium) · `title` ≤ 120 characters · `message` ≤ 1000 · `expiresAt`
optional (date and time).

| #   | Sent by         | title                                    | message                                                                                                                                                        | roles                                     | priority | expiresAt                 |
| --- | --------------- | ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------- | -------- | ------------------------- |
| N01 | Md. Abdur Rahim | Winter FMD round done                    | All milking cows and bulls got the FMD vaccine on 10 Nov. Sultan needs his booster on 8 Dec.                                                                   | Manager, Worker, Veterinarian             | Medium   | —                         |
| N02 | Nasrin Akter    | Night shift during calving               | Sheuli, Champa and Kajol are due in December. Check the calving pen every 2 hours at night and call Dr. Kamrul at once if a cow strains for more than an hour. | Worker, Veterinarian                      | High     | 2026-12-31T23:59:00+06:00 |
| N03 | Nasrin Akter    | Do not sell Mala's milk                  | Mala is under mastitis treatment. Milk her last, into a separate bucket, and throw the milk away until 24 Dec (28 days after her last injection on 26 Nov).    | Worker                                    | High     | 2026-12-24T23:59:00+06:00 |
| N04 | Md. Abdur Rahim | Salary day                               | November salaries will be paid on 30 Nov after the evening milking.                                                                                            | Manager, Worker, Accountant, Veterinarian | Low      | 2026-12-01T23:59:00+06:00 |
| N05 | Nasrin Akter    | Keep wet Napier away from empty stomachs | After Sultan's bloat, always give some straw first and let cut Napier wilt for a few hours before feeding.                                                     | Worker                                    | Medium   | —                         |
| N06 | Nasrin Akter    | Lumpy skin: Babu and Pori isolated       | Keep Babu and Pori in the calf shed, spray for flies twice a day and use separate buckets.                                                                     | Worker, Veterinarian                      | High     | 2026-12-15T23:59:00+06:00 |
| N07 | Md. Abdur Rahim | Feed purchase approved                   | Order 1 ton of rice straw and 300 kg wheat bran this week. Keep the receipts for Tanvir.                                                                       | Manager, Accountant                       | Medium   | —                         |
| N08 | Nasrin Akter    | Shed disinfection on Friday              | Bleaching powder wash of Shed A floor and drains on Friday morning, before the milk van comes.                                                                 | Worker                                    | Low      | 2026-12-05T12:00:00+06:00 |
| N09 | Md. Abdur Rahim | Upazila vaccination camp                 | The Upazila Livestock Office holds an LSD vaccination camp on 3 Dec. Bring Tuni and Raja.                                                                      | Manager, Veterinarian                     | Medium   | 2026-12-03T18:00:00+06:00 |
| N10 | Nasrin Akter    | Collar battery low                       | Sheuli's neck collar (CT2-26-0003) is at 15 %. Charge it today.                                                                                                | Worker                                    | Medium   | —                         |

API example (N02):

```json
{
  "title": "Night shift during calving",
  "message": "Sheuli, Champa and Kajol are due in December. Check the calving pen every 2 hours at night and call Dr. Kamrul at once if a cow strains for more than an hour.",
  "roles": ["Worker", "Veterinarian"],
  "priority": "High",
  "expiresAt": "2026-12-31T23:59:00+06:00"
}
```

## Optional checks

| Check                                          | Expected                                           |
| ---------------------------------------------- | -------------------------------------------------- |
| Md. Jamal Uddin (Worker) sends an announcement | refused: Owner and Manager only                    |
| Sign in as Shahida Begum                       | N02, N03, N05, N06, N08, N10 in her inbox; not N07 |
| Mark all read                                  | the bell count goes to 0                           |
