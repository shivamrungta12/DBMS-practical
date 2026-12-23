# Unit 4 – Q4.1: Functional Dependency & Candidate-Key Analyzer

## Aim
To define functional dependencies for UNIVERSITY_RECORD, calculate attribute closures and identify candidate, primary and super keys.

## Relation
`UNIVERSITY_RECORD(Student_ID, Student_Name, Dept_ID, Dept_Name, Course_ID, Course_Name, Faculty_ID, Faculty_Name, Grade)`

## Assumptions and functional dependencies
For this example, assume each student has one department, each course has one course name and one assigned faculty member, and a student's grade is recorded per course.

1. `Student_ID → Student_Name, Dept_ID`
2. `Dept_ID → Dept_Name`
3. `Course_ID → Course_Name, Faculty_ID`
4. `Faculty_ID → Faculty_Name`
5. `(Student_ID, Course_ID) → Grade`

## Candidate key and closure

Let `K = {Student_ID, Course_ID}`.

- Start: `K+ = {Student_ID, Course_ID}`
- From FD 1: add Student_Name and Dept_ID.
- From FD 2: add Dept_Name.
- From FD 3: add Course_Name and Faculty_ID.
- From FD 4: add Faculty_Name.
- From FD 5: add Grade.

Therefore `K+` contains every attribute in the relation, so `{Student_ID, Course_ID}` is a super key. Neither attribute alone determines all attributes, so it is a candidate key.

## Candidate, primary and super keys

- Candidate key: minimal super key; here `(Student_ID, Course_ID)`.
- Primary key: selected candidate key; here `(Student_ID, Course_ID)`.
- Super key: any superset of a candidate key, such as `(Student_ID, Course_ID, Grade)`.

## Partial and transitive dependencies

- Partial dependencies: `Student_ID → Student_Name, Dept_ID` and `Course_ID → Course_Name, Faculty_ID` depend on only part of the composite key.
- Transitive dependencies: `Student_ID → Dept_ID → Dept_Name` and `Course_ID → Faculty_ID → Faculty_Name`.

## Result
The candidate key is `(Student_ID, Course_ID)`. The closure calculation identifies all attributes, and the relation contains partial and transitive dependencies.
