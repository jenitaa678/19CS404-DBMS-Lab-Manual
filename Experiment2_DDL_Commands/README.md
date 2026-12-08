# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
-- 
<img width="920" height="199" alt="image" src="https://github.com/user-attachments/assets/91c4032f-6d9b-4c27-9e20-40c16dcb14cf" />

```sql
-- CREATE TABLE Bonuses(
BonusID INT PRIMARY KEY,
EmployeeID INT,
BonusAmount REAL CHECK(BonusAmount>0),
BonusDate DATE,
Reason TEXT NOT NULL
);
```

**Output:**

<img width="1289" height="292" alt="image" src="https://github.com/user-attachments/assets/4bc4db49-3e76-4381-b67b-8003103a1bef" />


**Question 2**
---
<img width="920" height="199" alt="image" src="https://github.com/user-attachments/assets/091da70e-7640-4a1d-85ed-6ba3801315d6" />


```sql
-- INSERT INTO Products(ProductID,Name,Category,Price,Stock)
VALUES(101,'Laptop','Electronics',1500,50);
```

**Output:**

<img width="1243" height="174" alt="image" src="https://github.com/user-attachments/assets/dd3e1961-0955-4060-bd06-769b4714e371" />


**Question 3**
---
<img width="850" height="355" alt="image" src="https://github.com/user-attachments/assets/637c1d37-7410-4457-a5b1-d8b3872232ee" />


```sql
-- CREATE TABLE item(
item_id TEXT PRIMARY KEY,
item_desc TEXT NOT NULL,
rate INT NOT NULL,
icom_id TEXT(4),
FOREIGN KEY (icom_id) REFERENCES company(com_id)
ON UPDATE CASCADE
ON DELETE CASCADE
);
```

**Output:**

<img width="1256" height="260" alt="image" src="https://github.com/user-attachments/assets/2cea375b-a974-4018-80aa-52f3dfda7c9e" />



**Question 4**
---
<img width="1152" height="250" alt="image" src="https://github.com/user-attachments/assets/435c7a8a-0bd8-4684-b77f-28a474dce5d3" />

```sql
-- CREATE TABLE ProjectAssignments(
AssignmentID INT PRIMARY KEY,
EmployeeID INT,
ProjectID INT,
AssignmentDate DATE NOT NULL,
FOREIGN KEY (EmployeeID) REFERENCES Employees(EmployeeID),
FOREIGN KEY (ProjectID) REFERENCES Projects(ProjectID)
);
```

**Output:**

<img width="1246" height="211" alt="image" src="https://github.com/user-attachments/assets/2378e979-8e6f-4242-9abb-05977e3af3ea" />


**Question 5**
---
-- <img width="796" height="266" alt="image" src="https://github.com/user-attachments/assets/d99fd4f3-1c6a-4add-a6a0-22a3b52ea31d" />


```sql
-- INSERT INTO Books(ISBN,Title,Author,Publisher,YearPublished)
SELECT  ISBN, Title, Author, Publisher, YearPublished
FROM  Out_of_print_books;
```

**Output:**

<img width="1238" height="220" alt="image" src="https://github.com/user-attachments/assets/6da17216-dc94-4e73-b0a1-5c824e38f39c" />


**Question 6**
---
-- <img width="754" height="313" alt="image" src="https://github.com/user-attachments/assets/4bcdb815-8b30-4447-b4fd-7b785ec28e40" />


```sql
-- CREATE TABLE Events(
EventID INTEGER,
EventName TEXT,
EventDate DATE
);
```

**Output:**

<img width="1245" height="294" alt="image" src="https://github.com/user-attachments/assets/42016d9e-7436-4e04-8588-ec90e831c018" />


**Question 7**
---
<img width="1257" height="396" alt="image" src="https://github.com/user-attachments/assets/a71fbcaa-962a-46c4-a659-3363a4c8dba1" />


```sql
-- INSERT INTO Products(ProductID,Name,Category,Price,Stock)
VALUES(106,'Fitness Tracker','Wearables',NULL,NULL);
INSERT INTO Products(ProductID,Name,Category,Price,Stock)
VALUES(107,'Laptop','Electronics',999.99,50);
INSERT INTO Products(ProductID,Name,Category,Price,Stock)
VALUES(108,'Wireless Earbuds','Accessories',NULL,100);
```

**Output:**

<img width="1244" height="201" alt="image" src="https://github.com/user-attachments/assets/abe480e2-559f-4fd6-8e36-eac559073bc8" />


**Question 8**
---
-- <img width="846" height="467" alt="image" src="https://github.com/user-attachments/assets/e5d0eed5-3d88-4a60-9c90-ec679cb34fc0" />


```sql
-- ALTER TABLE Companies ADD COLUMN designation varchar(50);
ALTER TABLE Companies ADD COLUMN net_salary number;
ALTER TABLE Companies ADD COLUMN dob date;
```

**Output:**

<img width="1247" height="321" alt="image" src="https://github.com/user-attachments/assets/d6c759d6-5f68-44f3-a537-8ad5aa033ad8" />


**Question 9**
---
-- <img width="1258" height="197" alt="image" src="https://github.com/user-attachments/assets/03e70c19-78fb-453f-8283-9b6e565e379f" />


```sql
-- CREATE TABLE jobs(
job_id INT,
job_title TEXT DEFAULT '',
min_salary INT DEFAULT 8000,
max_salary INT DEFAULT NULL);
```

**Output:**

<img width="1249" height="252" alt="image" src="https://github.com/user-attachments/assets/194791fd-1a01-4884-aaf3-7c77fcf8282d" />


**Question 10**
---
-- <img width="1210" height="182" alt="image" src="https://github.com/user-attachments/assets/26174f2b-2d2a-47d9-9a97-502bdd9ccb91" />


```sql
-- ALTER TABLE Student_details ADD COLUMN Email VARCHAR(50);
ALTER TABLE Student_details ADD COLUMN MARKS INT DEFAULT 0;
```

**Output:**

<img width="1246" height="183" alt="image" src="https://github.com/user-attachments/assets/86bfd5f3-ec57-4961-8a21-ba969cd073e7" />



## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
