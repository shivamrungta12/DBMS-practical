# Unit 3 – Q3.1: Academic Records: DDL, DML & Constraints

## Aim
To create an academic database in PostgreSQL, insert the required sample data, perform ALTER, UPDATE and DELETE operations, and demonstrate constraints.

## Operations performed
1. Created Department, Student, Faculty, Course and Enrollment tables.
2. Added primary keys, foreign keys, UNIQUE, NOT NULL and CHECK constraints.
3. Inserted 8 students, 3 departments, 4 faculty members, 6 courses and 12 enrollments.
4. Added a column using ALTER TABLE.
5. Updated selected student/course records.
6. Deleted one enrollment safely.
7. Included commented invalid statements to demonstrate constraint enforcement.

## Expected verification
The verification queries at the end of the SQL script should return:
- 3 departments
- 8 students
- 4 faculty members
- 6 courses
- 11 enrollments after the sample deletion

## Result
The academic database and DDL/DML operations are implemented with integrity constraints.
