# 23. Devices

**Where:** web app `/farms/[farmId]/devices/new` (Devices → Add Device) · API `POST /api/v1/farms/:farmId/devices`.
**Farm:** Shapla Dairy Farm.
**Entered by:** Nasrin Akter (Manager) or the Owner. Accountants cannot see devices.

Enums: `deviceType` = `Bolus` / `Neck Collar` / `Ear Tag` / `Milk Meter` / `Temperature Sensor` / `Environment Sensor` /
`Water Meter` / `Other` · `batteryType` = `Rechargeable` / `Replaceable` / `Internal` / `Not Applicable` ·
`communicationProtocol` = `Bluetooth` / `WiFi` / `LoRaWAN` / `NB-IoT` / `LTE` / `RFID` / `API`.
`batteryLevel` is a % (0–100); leave it empty for devices without a battery (empty = unknown, never 0 %).

The companies and models are **made-up sample names**. Put the real hardware you install.

| # (code)   | company      | model       | serialNumber | deviceType         | batteryType    | communicationProtocol | firmwareVersion | purchaseDate | installationDate | warrantyExpiry | batteryLevel | notes                                                          |
| ---------- | ------------ | ----------- | ------------ | ------------------ | -------------- | --------------------- | --------------- | ------------ | ---------------- | -------------- | ------------ | -------------------------------------------------------------- |
| DEV-000001 | AgriSense BD | CowTrack C2 | CT2-26-0001  | Neck Collar        | Rechargeable   | LoRaWAN               | 2.4.1           | 2026-11-01   | 2026-11-15       | 2028-10-31     | 92           | Activity and rumination collar                                 |
| DEV-000002 | AgriSense BD | CowTrack C2 | CT2-26-0002  | Neck Collar        | Rechargeable   | LoRaWAN               | 2.4.1           | 2026-11-01   | 2026-11-15       | 2028-10-31     | 88           | —                                                              |
| DEV-000003 | AgriSense BD | CowTrack C2 | CT2-26-0003  | Neck Collar        | Rechargeable   | LoRaWAN               | 2.4.1           | 2026-11-01   | 2026-11-15       | 2028-10-31     | 95           | —                                                              |
| DEV-000004 | RumenSense   | RB-100      | RB1-26-1001  | Bolus              | Internal       | Bluetooth             | 1.2.0           | 2026-11-01   | 2026-11-15       | 2029-10-31     | 100          | Stays in the rumen for life; body temperature every 10 minutes |
| DEV-000005 | RumenSense   | RB-100      | RB1-26-1002  | Bolus              | Internal       | Bluetooth             | 1.2.0           | 2026-11-01   | 2026-11-15       | 2029-10-31     | 100          | —                                                              |
| DEV-000006 | FarmTag      | UHF-E1      | FT-E1-500101 | Ear Tag            | Not Applicable | RFID                  | —               | 2026-11-01   | 2026-11-15       | —              | —            | Passive RFID tag, read at the gate                             |
| DEV-000007 | FarmTag      | UHF-E1      | FT-E1-500102 | Ear Tag            | Not Applicable | RFID                  | —               | 2026-11-01   | 2026-11-15       | —              | —            | —                                                              |
| DEV-000008 | DairyFlow    | MF-20       | MF20-26-0007 | Milk Meter         | Not Applicable | WiFi                  | 3.0.2           | 2026-10-20   | 2026-11-15       | 2027-10-19     | —            | Mains powered, in the milking area                             |
| DEV-000009 | ThermoVet    | TV-3        | TV3-26-0303  | Temperature Sensor | Replaceable    | Bluetooth             | 1.0.5           | 2026-11-01   | 2026-11-15       | 2027-10-31     | 76           | Ear-base thermometer for calves                                |
| DEV-000010 | ShedSense    | ENV-1       | ENV1-26-0010 | Environment Sensor | Rechargeable   | WiFi                  | 1.1.0           | 2026-10-20   | 2026-11-15       | 2027-10-19     | 64           | Shed temperature and humidity, Bull Shed                       |
| DEV-000011 | AquaCount    | WM-15       | WM15-26-0011 | Water Meter        | Replaceable    | NB-IoT                | 2.0.0           | 2026-10-20   | 2026-11-15       | 2028-10-19     | 81           | On the trough line of Shed A                                   |

`—` = leave empty.

API example:

```json
{
  "company": "AgriSense BD",
  "model": "CowTrack C2",
  "serialNumber": "CT2-26-0001",
  "deviceType": "Neck Collar",
  "batteryType": "Rechargeable",
  "communicationProtocol": "LoRaWAN",
  "firmwareVersion": "2.4.1",
  "purchaseDate": "2026-11-01",
  "installationDate": "2026-11-15",
  "warrantyExpiry": "2028-10-31",
  "batteryLevel": 92,
  "notes": "Activity and rumination collar"
}
```

## Device keys (optional, for machine ingestion)

Device page → **Connect device** → **Create key** (Owner only). The secret is shown **once**: copy it into the device.
Do this for DEV-000001 and DEV-000004 if you want to test `POST /api/v1/ingest/sensor-data` with
`Authorization: Device <keyId>.<secret>`.

## Optional checks

| Check                                               | Expected                                                            |
| --------------------------------------------------- | ------------------------------------------------------------------- |
| Add a device with serial number `CT2-26-0001` again | refused as a duplicate                                              |
| Tanvir Ahmed (Accountant) opens Devices             | blocked                                                             |
| Device dashboard                                    | 11 devices; battery list shows the Environment Sensor (64 %) lowest |
