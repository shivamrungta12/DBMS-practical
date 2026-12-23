
# DBMS Practical Assignment

**Student Name:** Shivam Tiwari  
**Roll Number / ERP:** RU-25-11380  
**Database Platform:** PostgreSQL  
**Submission:** 2 practicals from each of 5 units (10 practicals total)

## Practicals selected

| Unit | Question | Practical |
|---|---|---|
| 1 | 1.1 | University Database Blueprint |
| 1 | 1.2 | Relational Database Design for a Clinic |
| 2 | 2.1 | ER Model for a Campus Placement System |
| 2 | 2.2 | Relational Model, Keys & Integrity Constraints |
| 3 | 3.1 | Academic Records: DDL, DML & Constraints |
| 3 | 3.2 | Retail Analytics Using Joins, Subqueries & Aggregates |
| 4 | 4.1 | Functional Dependency & Candidate-Key Analyzer |
| 4 | 4.2 | Normalization Case Study: 1NF to BCNF |
| 5 | 5.2 | Automated Audit Trail Using Triggers |
| 5 | 5.3 | Database Backup, Recovery & Relational-to-NoSQL Mapping |

> These are the selected practicals. The assignment PDF requires exactly two practicals from every unit.

## Repository structure

Each unit folder contains two question folders. Each question folder contains a practical write-up (`.md`) and, where implementation is applicable, a PostgreSQL script (`.sql`).

## Requirements

- PostgreSQL 14 or later (PostgreSQL 14+ recommended).
- pgAdmin or `psql`.
- For Unit 5 Q5.3: PostgreSQL command-line utilities (`pg_dump`, `pg_restore`) and MongoDB shell or Compass for the document example.

## How to run SQL scripts

1. Open pgAdmin and connect to your PostgreSQL server.
2. Open Query Tool and load the relevant `.sql` file.
3. Execute the script from top to bottom.
4. Review the result grids and Messages tab.
5. Save screenshots of important outputs in the corresponding `outputs/` folder before submission.

Alternatively, run from a terminal:

```bash
psql -U postgres -d postgres -f Unit_3/Q3_1/Unit_3_Q3_1.sql
```

Some scripts create their own database. For those scripts, connect to the default `postgres` database first and run the script as instructed in its header.

## Student details in SQL headers

Every SQL file includes the student name, roll/ERP number, unit, question number and practical title.

## Important execution notes

- Run each script in a test database first.
- The scripts use `DROP TABLE IF EXISTS` for repeatable practice. Do not run them against important existing data.
- Q5.3 backup commands are operating-system terminal commands, not SQL statements. Follow the practical write-up.
- Add your own genuine execution screenshots. Expected output descriptions are provided in the write-ups; screenshots should be captured after running the scripts on your system.

## Submission checklist

- [ ] All 10 selected practicals are present.
- [ ] Every SQL script runs successfully in PostgreSQL.
- [ ] Screenshots/text outputs are saved in `outputs/` folders.
- [ ] README contains student details and selected question numbers.
- [ ] Repository is public and named `DBMS-Practical-Shivam-Tiwari-RU-25-11380`.
