# Unit 2 – Q2.2: Relational Model, Keys & Integrity Constraints

## Aim
To design an online examination database, identify keys and demonstrate domain, entity and referential integrity.

## 1. Relational design and keys

| Relation | Primary key | Foreign keys |
|---|---|---|
| Student(student_id, student_name, email) | student_id | — |
| Subject(subject_id, subject_name) | subject_id | — |
| Exam(exam_id, subject_id, exam_date, total_marks) | exam_id | subject_id → Subject |
| Question(question_id, exam_id, question_text, max_marks) | question_id | exam_id → Exam |
| Student_Response(response_id, student_id, question_id, answer_text, marks_awarded) | response_id | student_id → Student; question_id → Question |

Candidate keys: `student_id` and `email` for Student; `subject_id` for Subject; `exam_id` for Exam; `question_id` for Question; `response_id` for Student_Response. The primary key is the selected candidate key.

A super key is any attribute set that uniquely identifies a row. A candidate key is a minimal super key.

## 2. Integrity constraints

- **Domain integrity:** marks must be between zero and the allowed maximum; email must have a valid stored string value.
- **Entity integrity:** primary keys must be unique and not NULL.
- **Referential integrity:** every foreign-key value must refer to an existing parent row.

## 3. Invalid operations

1. Inserting an exam with a non-existing `subject_id` is rejected by the foreign key.
2. Inserting a negative `total_marks` value is rejected by the CHECK constraint.
3. Inserting a Student with a duplicate email is rejected by the UNIQUE constraint.

## Result
The online examination schema uses primary and foreign keys and constraints to preserve valid data.
