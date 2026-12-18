# 🎓 Placement Database

[← Both college projects](../README.md) · [Portfolio →](../Portfolio/)

**One student. Three offers. How do you show them on one row?**

I built this with real data from my college placement cell while I was learning PHP and MySQL. The part that taught me the most was turning a handful of IDs into something a person could read.

## Follow a placement record

In [`gotopage.php`](./gotopage.php), choose **Placement**. For each record, the page looks up the student by university seat number (USN), then looks up as many as three companies by ID. Each company appears beside its compensation figure (CTC).

Here’s a fictional example of how those lookups come together.

| Student | USN | Company 1 | CTC 1 | Company 2 | CTC 2 | Company 3 | CTC 3 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Asha | DEMO01 | Acorn | 6 | Birch | 8 | Cedar | 9 |

The **Student** and **Company** views let you browse the underlying records separately. [Insert.php](./Insert.php) handles new student entries.

## Under the hood

[Entity–relationship diagram](./er.png) · [Database schema](./schema.png) · [Original hosting copy](./for%20hosting/)

I managed the database through phpMyAdmin and deployed the site on free hosting. The `for hosting` folder preserves the version I prepared for that server.

## Running a local copy

1. Use a local web server with PHP, MySQLi, and MySQL. Serve this folder at `/PDB_/`. Several navigation links use that exact path.
2. Create a local database named `user_db` or adjust [database3.php](./database3.php) to match your connection.
3. Recreate the tables using the schema diagram and PHP queries. There’s no SQL dump included. The [registration page](./registration.php) and [login page](./Login2.php) also expect a `user_form` table with `id`, `name`, `email`, and `password` fields.
4. Add fictional test records, open `/PDB_/registration.php`, then sign in and try the three views.

Keep real student records out of public demos.
