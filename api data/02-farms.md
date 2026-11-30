# 2. Farms

**Where:** web app `/farms/new` · API `POST /api/v1/farms` (multipart works too, with an optional `file` logo).
**Entered by:** the owner shown in each row (verified email required). The owner becomes the farm's **Owner**.

## 2.1 Create the 10 farms

`farmType` is one of `Dairy`, `Beef`, `Breeding`, `Mixed`, `Research`. `capacity` = number of animals the sheds hold.
`totalArea.unit` is free text; Bangladeshi farms are measured in **decimal** (শতাংশ, 1 decimal ≈ 40.5 m²) or **bigha**
(33 decimals).

| #   | Owner                   | farmName                            | farmType | village     | union         | postOffice       | upazila          | district    | postalCode | country    | phone       | email                            | establishedDate | totalArea   | capacity | location (lat, long) |
| --- | ----------------------- | ----------------------------------- | -------- | ----------- | ------------- | ---------------- | ---------------- | ----------- | ---------- | ---------- | ----------- | -------------------------------- | --------------- | ----------- | -------- | -------------------- |
| F01 | Md. Abdur Rahim         | Shapla Dairy Farm                   | Dairy    | Jamsing     | Tetuljhora    | Savar            | Savar            | Dhaka       | 1340       | Bangladesh | 01711234501 | shapla.dairy@example.com         | 2018-02-15      | 120 decimal | 40       | 23.8583, 90.2667     |
| F02 | Md. Abdur Rahim         | Rahim Agro Beef Fattening           | Beef     | Betila      | Betila-Mitara | Betila           | Manikganj Sadar  | Manikganj   | 1800       | Bangladesh | 01711234501 | rahim.agro@example.com           | 2021-06-01      | 2 bigha     | 60       | 23.8617, 90.0003     |
| F03 | Rafiqul Islam           | Padma Goat & Cattle Farm            | Mixed    | Kathalbaria | Godagari      | Godagari         | Godagari         | Rajshahi    | 6290       | Bangladesh | 01812234508 | padma.farm@example.com           | 2016-09-10      | 3 bigha     | 80       | 24.4667, 88.3333     |
| F04 | Farhana Yasmin          | Sylhet Hill Dairy                   | Dairy    | Bhanugach   | Rahimpur      | Kamalganj        | Kamalganj        | Moulvibazar | 3220       | Bangladesh | 01912234509 | hill.dairy@example.com           | 2019-11-20      | 150 decimal | 35       | 24.3600, 91.8300     |
| F05 | Abul Kalam Azad         | Jamuna Mixed Farm                   | Mixed    | Baghabari   | Potajia       | Shahjadpur       | Shahjadpur       | Sirajganj   | 6770       | Bangladesh | 01712234510 | jamuna.mixed@example.com         | 2012-03-05      | 5 bigha     | 120      | 24.1750, 89.5917     |
| F06 | Mosammat Rokeya Khatun  | Teesta Breeding Centre              | Breeding | Lalbag      | Sadar         | Rangpur Sadar    | Rangpur Sadar    | Rangpur     | 5400       | Bangladesh | 01812234511 | teesta.breeding@example.com      | 2020-01-12      | 90 decimal  | 30       | 25.7439, 89.2752     |
| F07 | Habibur Rahman          | Meghna Beef Fattening               | Beef     | Madhabdi    | Madhabdi      | Madhabdi         | Narsingdi Sadar  | Narsingdi   | 1604       | Bangladesh | 01912234512 | meghna.beef@example.com          | 2022-04-18      | 1.5 bigha   | 50       | 23.9300, 90.7200     |
| F08 | Sabina Yasmin Chowdhury | Karnaphuli Dairy                    | Dairy    | Kolagaon    | Kolagaon      | Patiya           | Patiya           | Chattogram  | 4370       | Bangladesh | 01612234513 | karnaphuli.dairy@example.com     | 2017-07-01      | 110 decimal | 45       | 22.2950, 91.9790     |
| F09 | Mizanur Rahman          | Brahmaputra Dairy & Fattening       | Mixed    | Trishal     | Trishal       | Trishal          | Trishal          | Mymensingh  | 2220       | Bangladesh | 01512234514 | brahmaputra.farm@example.com     | 2015-10-25      | 4 bigha     | 90       | 24.5800, 90.3950     |
| F10 | Mizanur Rahman          | Brahmaputra Livestock Research Unit | Research | Boira       | Boira         | Mymensingh Sadar | Mymensingh Sadar | Mymensingh  | 2200       | Bangladesh | 01512234514 | brahmaputra.research@example.com | 2023-01-09      | 60 decimal  | 20       | 24.7471, 90.4203     |

`description` (optional):

| #   | description                                                                                                                    |
| --- | ------------------------------------------------------------------------------------------------------------------------------ |
| F01 | Family dairy with Holstein Friesian cross, Sahiwal cross and local cows. Milk goes to the Savar collection centre twice a day. |
| F02 | Bull fattening for the Eid-ul-Adha market: local, Pabna and Brahman cross bulls, 4–6 months per batch.                         |
| F03 | Black Bengal goats with a small cattle unit on the Barind tract.                                                               |
| F04 | Small hill dairy near the tea estates; grazing on hill slopes in the rainy season.                                             |
| F05 | Large mixed farm in the Baghabari milk belt: dairy cows, heifer rearing and a fattening shed.                                  |
| F06 | Artificial insemination point and heifer rearing for north Bengal smallholders.                                                |
| F07 | Fattening farm supplying Dhaka cattle markets.                                                                                 |
| F08 | Red Chittagong Cattle and crossbred dairy near Patiya.                                                                         |
| F09 | Mixed dairy and fattening farm on the Brahmaputra char land.                                                                   |
| F10 | Feed and growth trials on crossbred heifers.                                                                                   |

API example (F01):

```json
{
  "farmName": "Shapla Dairy Farm",
  "farmType": "Dairy",
  "address": { "village": "Jamsing", "union": "Tetuljhora", "postOffice": "Savar", "upazila": "Savar", "district": "Dhaka", "postalCode": "1340", "country": "Bangladesh" },
  "location": { "latitude": 23.8583, "longitude": 90.2667 },
  "phone": "01711234501",
  "email": "shapla.dairy@example.com",
  "establishedDate": "2018-02-15",
  "totalArea": { "size": 120, "unit": "decimal" },
  "capacity": 40,
  "description": "Family dairy with Holstein Friesian cross, Sahiwal cross and local cows. Milk goes to the Savar collection centre twice a day."
}
```

## 2.2 Activate the farms

**Entered by:** the platform admin (Shariful Islam) or the superAdmin.

A new farm is in **Setup**: it can be viewed, but no animals or records can be added. Open `/admin/farms` → farm →
**Change status** (API: `PATCH /api/v1/farms/:farmId/status`):

| Farm                                    | status           | Why                                      |
| --------------------------------------- | ---------------- | ---------------------------------------- |
| F01 – F09                               | `Active`         | normal working farms                     |
| F10 Brahmaputra Livestock Research Unit | leave in `Setup` | shows the "waiting for activation" state |

Optional status checks after the rest of the data is in: set **F07** to `Inactive` and see that it becomes read-only,
then set it back to `Active`.
