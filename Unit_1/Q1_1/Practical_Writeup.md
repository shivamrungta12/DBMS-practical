# Unit 1 – Q1.1: University Database Blueprint

## Aim
To identify database users and their responsibilities, represent the three-schema architecture, propose a logical schema and explain logical and physical data independence.

## 1. Database users and responsibilities

| User | Responsibilities | Required data |
|---|---|---|
| Database administrator (DBA) | Creates users, grants permissions, performs backup/recovery, monitors performance | All database objects, user accounts, logs and backup information |
| Faculty | Views class lists and records course-related academic information | Student names/IDs, courses, enrollments and grades for assigned courses |
| Student | Views personal profile, registered courses and results | Own profile, course registration and grades |
| Examination cell | Manages examination registration and publishes results | Student records, course records, enrollment and examination results |

## 2. Three-schema architecture

```mermaid
flowchart TB
    E1[Student external view]
    E2[Faculty external view]
    E3[Examination-cell external view]
    C[Conceptual schema: Student, Department, Course, Enrollment]
    I[Internal schema: files, pages, indexes and storage]
    E1 --> C
    E2 --> C
    E3 --> C
    C --> I
```

- **External level:** Individual user views. A student sees personal information; faculty sees assigned classes.
- **Conceptual level:** The complete logical structure of the database, including entities, attributes and relationships.
- **Internal level:** How records, indexes and files are physically stored.

## 3. Proposed logical schema

- `Department(Department_ID, Department_Name)`
- `Student(Student_ID, Student_Name, Email, Date_Of_Birth, Department_ID)`
- `Course(Course_ID, Course_Name, Credits, Department_ID)`
- `Enrollment(Student_ID, Course_ID, Semester, Academic_Year, Grade)`

Primary keys: `Department_ID`, `Student_ID`, `Course_ID`, and the composite key `(Student_ID, Course_ID, Semester, Academic_Year)` for Enrollment.

Foreign keys: `Student.Department_ID`, `Course.Department_ID`, `Enrollment.Student_ID`, and `Enrollment.Course_ID`.

## 4. Data independence

**Logical data independence** means changes to the conceptual schema need not require changes to every external view. Example: adding a `Phone_Number` column to Student does not require changing the faculty view if that view does not use the new column.

**Physical data independence** means changes to internal storage do not require changes to the conceptual schema. Example: creating an index on `Student_Name` or moving database files to faster storage should not change application queries.

## Result
The university database blueprint identifies the users, three schema levels, core relations and the two forms of data independence.
