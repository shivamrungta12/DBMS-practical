# Unit 2 – Q2.1: ER Model for a Campus Placement System

## Aim
To design an ER model for a campus placement system and convert it into relational tables.

## 1. Entities and attributes

- **Department:** department_id (key), department_name.
- **Student:** student_id (key), name, email, phone, date_of_birth.
- **Company:** company_id (key), company_name, industry.
- **Job:** job_id (key), company_id, job_title, package, location.
- **Application:** application_id (key), student_id, job_id, applied_on, status.
- **Interview:** interview_id (key), application_id, interview_date, round_name, result.

## 2. Attribute types

- Simple: `student_id`, `email`, `package`.
- Composite: `student_name` can be represented as first_name and last_name.
- Multivalued: a student may have multiple skills; represent them in a separate `Student_Skill` relation.
- Derived: age can be derived from date_of_birth and the current date; it need not be stored.

## 3. Relationships and cardinalities

- Department 1 : many Student.
- Company 1 : many Job.
- Student many : many Job, resolved by Application.
- Application 1 : many Interview.

## 4. ER diagram

```mermaid
erDiagram
    DEPARTMENT ||--o{ STUDENT : has
    COMPANY ||--o{ JOB : posts
    STUDENT ||--o{ APPLICATION : submits
    JOB ||--o{ APPLICATION : receives
    APPLICATION ||--o{ INTERVIEW : has
    STUDENT ||--o{ STUDENT_SKILL : possesses
```

Participation: every Student belongs to a Department; every Job belongs to a Company; every Application must reference one Student and one Job. A student or job may exist without an application.

## 5. Relational tables

`Department(department_id PK, department_name UNIQUE)`

`Student(student_id PK, first_name, last_name, email UNIQUE, phone, date_of_birth, department_id FK)`

`Company(company_id PK, company_name, industry)`

`Job(job_id PK, company_id FK, job_title, package, location)`

`Application(application_id PK, student_id FK, job_id FK, applied_on, status, UNIQUE(student_id, job_id))`

`Interview(interview_id PK, application_id FK, interview_date, round_name, result)`

`Student_Skill(student_id FK, skill, PRIMARY KEY(student_id, skill))`

## Result
The many-to-many relationship between Student and Job is resolved through Application, and the ER design is mapped to relational tables.
