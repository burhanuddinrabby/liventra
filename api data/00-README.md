# Liventra — seed data for an empty database

Test data for filling an empty Liventra database **through the web app or the API**, in order, from creating the first
account to a working farm. Every value was checked against the backend validation (`Backend/src/app/modules/*/*.validation.ts`)
and the business rules in `Backend/api_documentation/*.md`. All of it is realistic for Bangladeshi farming: local and
cross breeds, local feeds and prices in BDT, the vaccines and diseases common in Bangladesh, real districts and upazilas.
The people, farms and phone numbers are made up.

## How to read the files

- **Follow the files in number order.** Each one needs data from the files before it (a farm needs a user, an animal
  needs a breed, a feed record needs stock, …).
- **Linked records are written by name, not by id.** For example, an animal row says `breedId: Holstein Friesian Cross`.
  In the web app you choose that name in the Breed picker. With the API, look up the `_id` of that breed (or its code,
  such as `BREED-00009`, where the API accepts codes) and send that instead.
- People in linked fields are written as `Name (role)`, e.g. `administeredBy: Dr. Kamrul Hasan (Veterinarian)`. In the
  app it is the member picker; with the API it is the **FarmMember `_id`** of that person on that farm.
- **Who enters it** is given for each file. Sign in as that person, because the roles decide what is allowed.
- A field that is not listed is optional. Leave it empty.
- Codes such as `AN-…`, `INV-2026-000001` and `TRX-…` are created by the server. The ones shown here are what you get
  if you enter the rows in the given order into an empty database. They are for reference only; never type them in.

## The date anchor (important)

All dates assume that **today is 30 November 2026**. The backend refuses dates that are too far in the past or the
future, for example feed records more than 365 days old, or any date more than about a day ahead. If you enter the data
on a later day, move **every** date forward by the same number of days so the gaps between them stay the same.

## Accounts and passwords

- Every account uses the password **`Liventra@2026`**.
- The emails are `@example.com` placeholders. **Email verification sends a real 6-digit code**, so swap them for
  inboxes you can open. Gmail aliases work well (`yourname+owner@gmail.com`, `yourname+manager@gmail.com`, …).
- The **superAdmin** is not registered. The backend creates it on first start from `SUPER_ADMIN_EMAIL` /
  `SUPER_ADMIN_PASS` in `Backend/.env`.

## Sequence

| #   | File                           | What                                                                   | Entered by                                  |
| --- | ------------------------------ | ---------------------------------------------------------------------- | ------------------------------------------- |
| 1   | `01-users-auth.md`             | 15 user accounts, email verification, 1 platform admin                 | each user, then the superAdmin              |
| 2   | `02-farms.md`                  | 10 farms, then activation                                              | farm owners, then the admin                 |
| 3   | `03-farm-members.md`           | 10 farm memberships with roles                                         | farm owners / managers                      |
| 4   | `04-breeds.md`                 | 11 cattle breeds                                                       | admin                                       |
| 5   | `05-feed-ingredients.md`       | 14 feed ingredients                                                    | admin                                       |
| 6   | `06-feed-formulas.md`          | 11 feed formulas                                                       | admin                                       |
| 7   | `07-vaccines.md`               | 10 vaccines                                                            | admin                                       |
| 8   | `08-diseases.md`               | 12 diseases (linked to the vaccines)                                   | admin                                       |
| 9   | `09-medicines.md`              | 13 medicines                                                           | admin                                       |
| 10  | `10-animals.md`                | 19 animals on Shapla Dairy Farm                                        | Owner / Manager                             |
| 11  | `11-inventory.md`              | 24 stock items with opening stock                                      | Owner / Manager                             |
| 12  | `12-inventory-transactions.md` | 11 stock movements                                                     | Manager / Accountant / Worker               |
| 13  | `13-breedings.md`              | 14 breeding events and their check results                             | Veterinarian                                |
| 14  | `14-pregnancies.md`            | 10 pregnancies (made by step 13), 2 calvings, 1 abortion, 2 new calves | Veterinarian / Manager                      |
| 15  | `15-feed-recommendations.md`   | 12 feed plans                                                          | Manager                                     |
| 16  | `16-feed-records.md`           | 13 feedings                                                            | Workers                                     |
| 17  | `17-milk-records.md`           | 12 milk records + 1 session round                                      | Workers                                     |
| 18  | `18-weight-records.md`         | 13 weighings                                                           | Worker                                      |
| 19  | `19-vaccinations.md`           | 14 vaccinations                                                        | Veterinarian                                |
| 20  | `20-treatments.md`             | 11 treatments, medicine use, status changes                            | Veterinarian                                |
| 21  | `21-expenses.md`               | 13 expenses (11 manual + 2 stock purchases)                            | Accountant                                  |
| 22  | `22-incomes.md`                | 10 incomes (milk, manure, subsidy, insurance, animal sale …)           | Accountant                                  |
| 23  | `23-devices.md`                | 11 devices                                                             | Manager                                     |
| 24  | `24-device-assignments.md`     | 11 device assignments                                                  | Manager                                     |
| 25  | `25-sensor-data.md`            | 13 sensor readings + a 5-row CSV import                                | Veterinarian / Manager                      |
| 26  | `26-notifications.md`          | 10 farm announcements                                                  | Owner / Manager                             |
| 27  | `27-reports.md`                | 16 reports + 10 report schedules                                       | Owner / Manager / Accountant / Vet / Worker |

Steps 13 and 14 come before the daily records on purpose: two cows calve in November, so their milk records only make
sense after the calvings are entered.

Read-only modules have no data file: the **audit log** and **notifications** fill themselves from the steps above,
and **finance** (profit and loss) is worked out from the expenses and incomes.

## The main farm

Almost all farm data goes into **Shapla Dairy Farm** (Savar, Dhaka), owned by **Md. Abdur Rahim**. Its team is used
throughout:

| Person           | Farm role on Shapla Dairy Farm | Used for                                    |
| ---------------- | ------------------------------ | ------------------------------------------- |
| Md. Abdur Rahim  | Owner                          | farm, members, owner-only actions           |
| Nasrin Akter     | Manager                        | animals, stock, plans, devices              |
| Md. Jamal Uddin  | Worker                         | milk, feeding, weight                       |
| Shahida Begum    | Worker                         | milk, feeding                               |
| Dr. Kamrul Hasan | Veterinarian                   | breeding, pregnancy, vaccination, treatment |
| Tanvir Ahmed     | Accountant                     | expenses, incomes, stock purchases          |

The other nine farms exist so that the farm lists, the admin pages and the multi-farm menus have real data.
