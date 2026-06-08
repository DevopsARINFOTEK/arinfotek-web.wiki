
# 1. Connect to PostgreSQL

## Option 1: SQL Shell (psql)

Press:

```text
Windows Key → SQL Shell (psql)
```

Enter:

```text
Server [localhost]:
Database [postgres]:
Port [5432]:
Username [postgres]:
Password for user postgres:
```

Press **Enter** for default values and provide your PostgreSQL password.

---

## Option 2: Command Prompt

Navigate to PostgreSQL's bin directory.

### PostgreSQL 15

```cmd
cd "C:\Program Files\PostgreSQL\15\bin"
```

### PostgreSQL 16

```cmd
cd "C:\Program Files\PostgreSQL\16\bin"
```

### PostgreSQL 17

```cmd
cd "C:\Program Files\PostgreSQL\17\bin"
```

### Check Installed Version

```cmd
dir "C:\Program Files\PostgreSQL"
```

Example:

```text
15
16
17
```

Connect:

```cmd
psql -U postgres
```

---

# 2. Reset PostgreSQL Password

```sql
ALTER USER postgres
PASSWORD 'NewPassword123';
```

---

# 3. Show Existing Databases

```sql
\l
```

or

```sql
SELECT datname
FROM pg_database;
```

---

# 4. Create Database

```sql
CREATE DATABASE testdb;
```

Verify:

```sql
\l
```

---

# 5. Connect to Database

```sql
\c testdb
```

Verify:

```sql
SELECT current_database();
```

Expected Output:

```text
testdb
```

---

# 6. Create Tables

## Login Table

```sql
CREATE TABLE login (
    login_id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    password VARCHAR(100) NOT NULL
);
```

Verify:

```sql
\d login
```

---

## Student Table

```sql
CREATE TABLE student (
    student_id SERIAL PRIMARY KEY,
    reg_no VARCHAR(20) UNIQUE NOT NULL,
    student_name VARCHAR(100) NOT NULL,
    dob DATE,
    course VARCHAR(50),
    email VARCHAR(100) UNIQUE,
    login_id INTEGER UNIQUE REFERENCES login(login_id)
);
```

Verify:

```sql
\d student
```

---

# 7. Show Tables

```sql
\dt
```

Expected Output:

```text
login
student
```

---

# 8. Insert Data

## Insert into Login

```sql
INSERT INTO login(username,password)
VALUES
('arun','pass123'),
('priya','pass456'),
('kavin','pass789');
```

View Data:

```sql
SELECT * FROM login;
```

---

## Insert into Student

```sql
INSERT INTO student
(reg_no,student_name,dob,course,email,login_id)
VALUES
('2025001','Arun Kumar','2005-05-15','BCA','arun@gmail.com',1),
('2025002','Priya Devi','2004-12-10','BSc CS','priya@gmail.com',2),
('2025003','Kavin Raj','2005-08-20','BCom','kavin@gmail.com',3);
```

View Data:

```sql
SELECT * FROM student;
```

---

# 9. Query Data

## Display All Login Records

```sql
SELECT * FROM login;
```

## Display All Student Records

```sql
SELECT * FROM student;
```

## Display Selected Columns

```sql
SELECT reg_no,
       student_name,
       course
FROM student;
```

## Filter Records

```sql
SELECT *
FROM student
WHERE course='BCA';
```

## Sort Records

```sql
SELECT *
FROM student
ORDER BY student_name;
```

## Count Records

```sql
SELECT COUNT(*)
FROM student;
```

---

# 10. Join Queries

## Inner Join

```sql
SELECT
    s.reg_no,
    s.student_name,
    s.course,
    l.username
FROM student s
JOIN login l
ON s.login_id = l.login_id;
```

## Left Join

```sql
SELECT
    s.student_name,
    l.username
FROM student s
LEFT JOIN login l
ON s.login_id = l.login_id;
```

## Right Join

```sql
SELECT
    s.student_name,
    l.username
FROM student s
RIGHT JOIN login l
ON s.login_id = l.login_id;
```

---

# 11. Update Data

## Update Course

```sql
UPDATE student
SET course='MCA'
WHERE reg_no='2025001';
```

Verify:

```sql
SELECT * FROM student;
```

## Update Email

```sql
UPDATE student
SET email='arunkumar@gmail.com'
WHERE reg_no='2025001';
```

## Update Username

```sql
UPDATE login
SET username='arunkumar'
WHERE login_id=1;
```

Verify:

```sql
SELECT * FROM login;
```

---

# 12. Delete Data

## Delete One Student

```sql
DELETE FROM student
WHERE reg_no='2025003';
```

## Delete One Login

```sql
DELETE FROM login
WHERE login_id=3;
```

## Delete All Records

```sql
DELETE FROM student;
```

```sql
DELETE FROM login;
```

## Truncate Tables

```sql
TRUNCATE TABLE student RESTART IDENTITY;
```

```sql
TRUNCATE TABLE login RESTART IDENTITY CASCADE;
```

---

# 13. Alter Table Operations

## Rename Column

```sql
ALTER TABLE student
RENAME COLUMN student_name TO name;
```

## Add Column

```sql
ALTER TABLE student
ADD COLUMN phone VARCHAR(15);
```

## Modify Column Type

```sql
ALTER TABLE student
ALTER COLUMN phone TYPE VARCHAR(20);
```

## Remove Column

```sql
ALTER TABLE student
DROP COLUMN phone;
```

## Rename Table

```sql
ALTER TABLE student
RENAME TO students;
```

---

# 14. Drop Objects

## Drop Student Table

```sql
DROP TABLE student;
```

## Drop Login Table

```sql
DROP TABLE login;
```

## Drop Database

Switch first:

```sql
\c postgres
```

Then:

```sql
DROP DATABASE testdb;
```

---

# 15. Useful psql Commands

| Command | Description |
|----------|-------------|
| `\l` | Show databases |
| `\c testdb` | Connect to database |
| `\dt` | Show tables |
| `\d login` | Show login structure |
| `\d student` | Show student structure |
| `\du` | Show users |
| `\q` | Exit PostgreSQL |

---

# 16. Complete SQL Script

Save as `testdb.sql`

```sql
CREATE DATABASE testdb;

\c testdb

CREATE TABLE login (
    login_id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    password VARCHAR(100) NOT NULL
);

CREATE TABLE student (
    student_id SERIAL PRIMARY KEY,
    reg_no VARCHAR(20) UNIQUE NOT NULL,
    student_name VARCHAR(100) NOT NULL,
    dob DATE,
    course VARCHAR(50),
    email VARCHAR(100) UNIQUE,
    login_id INTEGER UNIQUE REFERENCES login(login_id)
);

INSERT INTO login(username,password)
VALUES
('arun','pass123'),
('priya','pass456'),
('kavin','pass789');

INSERT INTO student
(reg_no,student_name,dob,course,email,login_id)
VALUES
('2025001','Arun Kumar','2005-05-15','BCA','arun@gmail.com',1),
('2025002','Priya Devi','2004-12-10','BSc CS','priya@gmail.com',2),
('2025003','Kavin Raj','2005-08-20','BCom','kavin@gmail.com',3);

SELECT * FROM login;

SELECT * FROM student;

SELECT
    s.reg_no,
    s.student_name,
    s.course,
    l.username
FROM student s
JOIN login l
ON s.login_id = l.login_id;
```

---

# 17. How to Run the SQL Script

## Method 1: From psql

Open psql:

```cmd
psql -U postgres
```

Run script:

```sql
\i C:/Scripts/testdb.sql
```

or

```sql
\i D:/postgres/testdb.sql
```

Example:

```sql
\i D:/sql/testdb.sql
```

---

## Method 2: Directly from Command Prompt

Navigate to PostgreSQL bin folder:

```cmd
cd "C:\Program Files\PostgreSQL\17\bin"
```

Run:

```cmd
psql -U postgres -f D:\sql\testdb.sql
```

Example:

```cmd
psql -U postgres -f C:\Users\Admin\Documents\testdb.sql
```

---

## Method 3: Execute Against a Specific Database

```cmd
psql -U postgres -d testdb -f D:\sql\queries.sql
```

Where:

- `-U` = PostgreSQL user
- `-d` = Database name
- `-f` = SQL script file

---

## Verify Execution

Connect to database:

```sql
\c testdb
```

Show tables:

```sql
\dt
```

View records:

```sql
SELECT * FROM login;

SELECT * FROM student;
```

If the tables and records are displayed, the script executed successfully.