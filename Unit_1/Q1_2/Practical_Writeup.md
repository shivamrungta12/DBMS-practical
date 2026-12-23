# Unit 1 – Q1.2: Relational Database Design for a Clinic

## Aim
To design a clinic database, prepare a data dictionary, distinguish schema from instance and explain the advantages of a DBMS over independent files.

## 1. Entities and relationships

- **Patient** books appointments.
- **Doctor** attends appointments.
- **Appointment** connects one patient with one doctor at a scheduled time.
- **Prescription** is written for an appointment.
- **Bill** records the amount charged for an appointment.

A patient can have many appointments, and a doctor can attend many appointments. An appointment may have zero or one prescription and one bill.

## 2. Data dictionary

| Table | Attribute | Data type | Description |
|---|---|---|---|
| Patient | patient_id | INTEGER | Primary key |
| Patient | full_name | VARCHAR(100) | Patient name |
| Patient | phone | VARCHAR(15) | Contact number |
| Patient | date_of_birth | DATE | Date of birth |
| Doctor | doctor_id | INTEGER | Primary key |
| Doctor | full_name | VARCHAR(100) | Doctor name |
| Doctor | specialization | VARCHAR(80) | Medical specialty |
| Appointment | appointment_id | INTEGER | Primary key |
| Appointment | patient_id | INTEGER | Patient foreign key |
| Appointment | doctor_id | INTEGER | Doctor foreign key |
| Appointment | appointment_time | TIMESTAMP | Appointment date and time |
| Prescription | prescription_id | INTEGER | Primary key |
| Prescription | appointment_id | INTEGER | Appointment foreign key |
| Prescription | medicines | TEXT | Prescribed medicines/instructions |
| Bill | bill_id | INTEGER | Primary key |
| Bill | appointment_id | INTEGER | Appointment foreign key |
| Bill | amount | NUMERIC(10,2) | Bill amount |

## 3. Schema and instance

- **Database schema** is the defined structure: table names, columns, data types, keys and constraints.
- **Database instance** is the actual data stored at a particular moment.

Example schema: `Patient(patient_id INTEGER, full_name VARCHAR(100), phone VARCHAR(15))`.

Example instance: `(1, 'Ananya Das', '9876543210')`.

The schema usually changes infrequently, while the instance changes whenever records are inserted, updated or deleted.

## 4. Why use a DBMS instead of independent files?

- **Redundancy control:** patient details are stored once and referenced by patient ID.
- **Consistency:** constraints prevent invalid foreign keys and negative bills.
- **Concurrent access:** multiple authorized staff can work with records safely.
- **Recovery:** backups and transaction logs help recover data after failures.
- **Security:** roles and privileges restrict access to sensitive information.

## Result
A relational clinic database is designed with linked tables, a data dictionary and integrity constraints.
