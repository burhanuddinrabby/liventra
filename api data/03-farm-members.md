# 3. Farm members

**Where:** web app `/farms/[farmId]/members` → **Add Member** · API `POST /api/v1/farms/:farmId/members`.
**Entered by:** the farm Owner (a Manager may add only Workers, Veterinarians and Accountants).

The Owner row is created with the farm. Each person must already have an account (step 1). `userId` is the public user
ID shown on that person's Profile page (`U-26-…`); in the table below it is written as the person's name.

- `role`: `Manager`, `Worker`, `Veterinarian` or `Accountant` (`Owner` cannot be given here).
- `nid`: Bangladeshi National ID, 10, 13 or 17 digits. Only the Owner and Managers can see it.
- `salary`: monthly, in BDT. Only the Owner and Managers can see it.

| #   | Farm                      | userId (person)  | role         | nid               | joiningDate | salary (BDT/month) | Added by                 |
| --- | ------------------------- | ---------------- | ------------ | ----------------- | ----------- | ------------------ | ------------------------ |
| M01 | Shapla Dairy Farm         | Nasrin Akter     | Manager      | 1990123456789     | 2019-01-10  | 32000              | Md. Abdur Rahim          |
| M02 | Shapla Dairy Farm         | Md. Jamal Uddin  | Worker       | 4612345678        | 2020-03-01  | 15000              | Md. Abdur Rahim          |
| M03 | Shapla Dairy Farm         | Shahida Begum    | Worker       | 7712345678        | 2021-07-15  | 14000              | Nasrin Akter (Manager)   |
| M04 | Shapla Dairy Farm         | Dr. Kamrul Hasan | Veterinarian | 19852613456789012 | 2019-05-20  | 18000              | Md. Abdur Rahim          |
| M05 | Shapla Dairy Farm         | Tanvir Ahmed     | Accountant   | 1994261345678     | 2022-01-02  | 22000              | Nasrin Akter (Manager)   |
| M06 | Rahim Agro Beef Fattening | Md. Selim Reza   | Manager      | 5612345678        | 2021-06-01  | 28000              | Md. Abdur Rahim          |
| M07 | Rahim Agro Beef Fattening | Md. Jamal Uddin  | Worker       | 4612345678        | 2023-02-01  | 6000               | Md. Selim Reza (Manager) |
| M08 | Rahim Agro Beef Fattening | Dr. Kamrul Hasan | Veterinarian | 19852613456789012 | 2021-06-15  | 10000              | Md. Abdur Rahim          |
| M09 | Rahim Agro Beef Fattening | Tanvir Ahmed     | Accountant   | 1994261345678     | 2022-01-02  | 8000               | Md. Abdur Rahim          |
| M10 | Sylhet Hill Dairy         | Dr. Kamrul Hasan | Veterinarian | 19852613456789012 | 2024-03-01  | 12000              | Farhana Yasmin           |

The veterinarian's and the part-time workers' salaries are retainers for regular visits, which is common in Bangladesh.

API example (M01):

```json
{ "userId": "U-26-0003", "role": "Manager", "nid": "1990123456789", "joiningDate": "2019-01-10", "salary": 32000 }
```

## Optional checks

| Check                                                        | Expected                                                            |
| ------------------------------------------------------------ | ------------------------------------------------------------------- |
| Nasrin Akter (Manager) tries to add someone as `Manager`     | refused: a Manager adds only Worker / Veterinarian / Accountant     |
| Sign in as Md. Jamal Uddin (Worker) and open the member list | no salary or NID shown                                              |
| Sign in as Tanvir Ahmed and open Shapla Dairy Farm           | the Accountant sees finance and stock, but no animal health editing |
