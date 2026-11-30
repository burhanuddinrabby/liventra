# 1. Users and sign-in

**Where:** web app `/register`, then `/verify-email` · API `POST /api/v1/users/register-user` (multipart: JSON in the
`data` field, optional photo in `file`), then `POST /api/v1/users/verify-email`.
**Entered by:** each person registers their own account.

Password for every account: **`Liventra@2026`**. Replace the `@example.com` emails with inboxes you can open (see the README).

## 1.1 Register these 15 accounts

| #   | fullName                | phone       | email                       | gender | dateOfBirth | village      | postOffice    | upazila         | district    | country    | Will be                                              |
| --- | ----------------------- | ----------- | --------------------------- | ------ | ----------- | ------------ | ------------- | --------------- | ----------- | ---------- | ---------------------------------------------------- |
| U01 | Md. Abdur Rahim         | 01711234501 | rahim.owner@example.com     | male   | 1978-04-12  | Jamsing      | Savar         | Savar           | Dhaka       | Bangladesh | Owner, Shapla Dairy Farm + Rahim Agro Beef Fattening |
| U02 | Nasrin Akter            | 01811234502 | nasrin.manager@example.com  | female | 1988-09-03  | Bank Town    | Savar         | Savar           | Dhaka       | Bangladesh | Manager, Shapla Dairy Farm                           |
| U03 | Md. Jamal Uddin         | 01911234503 | jamal.worker@example.com    | male   | 1992-01-20  | Bhakurta     | Bhakurta      | Savar           | Dhaka       | Bangladesh | Worker, Shapla Dairy + Rahim Agro                    |
| U04 | Shahida Begum           | 01611234504 | shahida.worker@example.com  | female | 1990-06-15  | Tetuljhora   | Hemayetpur    | Savar           | Dhaka       | Bangladesh | Worker, Shapla Dairy Farm                            |
| U05 | Dr. Kamrul Hasan        | 01511234505 | kamrul.vet@example.com      | male   | 1985-11-28  | Radio Colony | Savar         | Savar           | Dhaka       | Bangladesh | Veterinarian, three farms                            |
| U06 | Tanvir Ahmed            | 01311234506 | tanvir.accounts@example.com | male   | 1994-02-07  | Ashulia      | Ashulia       | Savar           | Dhaka       | Bangladesh | Accountant, Shapla Dairy + Rahim Agro                |
| U07 | Md. Selim Reza          | 01712234507 | selim.manager@example.com   | male   | 1986-07-19  | Betila       | Betila        | Manikganj Sadar | Manikganj   | Bangladesh | Manager, Rahim Agro Beef Fattening                   |
| U08 | Rafiqul Islam           | 01812234508 | rafiq.owner@example.com     | male   | 1975-03-25  | Kathalbaria  | Godagari      | Godagari        | Rajshahi    | Bangladesh | Owner, Padma Goat & Cattle Farm                      |
| U09 | Farhana Yasmin          | 01912234509 | farhana.owner@example.com   | female | 1983-12-01  | Bhanugach    | Kamalganj     | Kamalganj       | Moulvibazar | Bangladesh | Owner, Sylhet Hill Dairy                             |
| U10 | Abul Kalam Azad         | 01712234510 | kalam.owner@example.com     | male   | 1970-08-14  | Baghabari    | Shahjadpur    | Shahjadpur      | Sirajganj   | Bangladesh | Owner, Jamuna Mixed Farm                             |
| U11 | Mosammat Rokeya Khatun  | 01812234511 | rokeya.owner@example.com    | female | 1980-05-30  | Lalbag       | Rangpur Sadar | Rangpur Sadar   | Rangpur     | Bangladesh | Owner, Teesta Breeding Centre                        |
| U12 | Habibur Rahman          | 01912234512 | habib.owner@example.com     | male   | 1979-10-09  | Madhabdi     | Madhabdi      | Narsingdi Sadar | Narsingdi   | Bangladesh | Owner, Meghna Beef Fattening                         |
| U13 | Sabina Yasmin Chowdhury | 01612234513 | sabina.owner@example.com    | female | 1987-01-17  | Kolagaon     | Patiya        | Patiya          | Chattogram  | Bangladesh | Owner, Karnaphuli Dairy                              |
| U14 | Mizanur Rahman          | 01512234514 | mizan.owner@example.com     | male   | 1976-06-22  | Trishal      | Trishal       | Trishal         | Mymensingh  | Bangladesh | Owner, two Mymensingh farms                          |
| U15 | Shariful Islam          | 01312234515 | shariful.admin@example.com  | male   | 1989-09-09  | Mirpur 10    | Mirpur        | Mirpur          | Dhaka       | Bangladesh | Platform admin                                       |

**Rate limits:** the backend allows **10 new accounts per hour** from one network, and **10 verification calls per
15 minutes**. Register U01–U10 first, then U11–U15 an hour later (the counters are kept in memory, so restarting a local backend also clears them).
Each account needs two verification calls (send code + verify), so verify about five accounts, then wait 15 minutes.

User IDs (`U-26-0001` …) are created by the server and shown on each person's **Profile** page. The superAdmin seeded
from `.env` usually takes the first number, so U01 may get `U-26-0002`. Farm owners need these IDs in step 3.

API example for U01 (`data` field of the multipart form):

```json
{
  "fullName": "Md. Abdur Rahim",
  "phone": "01711234501",
  "email": "rahim.owner@example.com",
  "password": "Liventra@2026",
  "gender": "male",
  "dateOfBirth": "1978-04-12",
  "address": { "village": "Jamsing", "postOffice": "Savar", "upazila": "Savar", "district": "Dhaka", "country": "Bangladesh" }
}
```

## 1.2 Verify each email

Registering does not send a code. For each account:

1. `/verify-email` → **Send code** (API: `POST /users/verify-email` with `{ "email": "…" }`).
2. Enter the 6-digit code from the inbox within **2 minutes** (API: the same call with `{ "email": "…", "otp": "123456" }`).

Farm owners (U01, U08–U14) **must** be verified before they can create a farm. Only verified emails receive alert emails.

## 1.3 Make U15 a platform admin

**Entered by:** the superAdmin (sign in with `SUPER_ADMIN_EMAIL` / `SUPER_ADMIN_PASS`).

`/admin/users` → **Shariful Islam** → Role editor → **admin** (API: `PATCH /users/:userId/system-role` with
`{ "systemRole": "admin" }`).

U15 now manages the global catalogues (steps 4–9) and activates farms (step 2.2).

## 1.4 Optional: sign-in checks

| Check              | Input                                                          | Expected                                                        |
| ------------------ | -------------------------------------------------------------- | --------------------------------------------------------------- |
| Sign in with phone | `01711234501` / `Liventra@2026`                                | signed in as Md. Abdur Rahim                                    |
| Wrong password     | `rahim.owner@example.com` / `liventra2026`                     | "Invalid email/phone or password!"                              |
| Forgot password    | `nasrin.manager@example.com`                                   | the same success message for any email; reset link in the inbox |
| Email preferences  | Profile → Email notifications: Critical **on**, Reports **on** | saved                                                           |
