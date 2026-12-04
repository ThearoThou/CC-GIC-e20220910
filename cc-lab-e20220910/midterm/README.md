# Midterm Practical Exam — Variant 9 (Course Enrollments in DynamoDB with an Instance Role)

- **Student name: Thou Thearo** 
- **Student ID: e20220910**
- **Learner Lab user name: voclabs/user5763615=THOU_THEARO**
- **Date completed: 12/4/2026**

## 1. Custom VPC & /26 Subnets

![data-vpc subnets and route table](images/01-data-vpc-subnets.png)

## 2. Table Design

![enrollments keys, on-demand capacity, and point-in-time recovery](images/02-enrollments-table.png)

## 3. Instance Role, No Keys

![LabRole on ddb-client and AWS CLI credential checks](images/03-instance-role-no-keys.png)

## 4. Batch Data Load

![Batch write and six enrollment items](images/04-batch-write-items.png)

## 5. Access Patterns

![Queries by student and course prefix](images/05-query-by-student.png)

![course-index and the query by course](images/06-gsi-query-course.png)

## 6. Safe Writes

![Duplicate enrollment refused and original score verified](images/07-duplicate-refused.png)

![Final score of 83 and count of six enrollments](images/08-update-and-count.png)

## 7. README Question

A Query on the base table requires a `student_id` because it is the partition key, so `course_code` alone cannot find everyone enrolled in `GIC-CC`. A filtered Scan reads the whole table before discarding non-matching items, so it still consumes read capacity and takes longer as the table grows. The `course-index` uses `course_code` as its partition key, allowing DynamoDB to query the course directly.

## Clean-Up Confirmation

- [ ] `ddb-client`, `enrollments`, `cli-sg`, `data-igw`, and `data-vpc` deleted.


