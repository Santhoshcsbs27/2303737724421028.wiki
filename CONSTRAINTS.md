Constraints in SQL are rules applied to table columns to ensure data accuracy, consistency, and integrity.

CREATE TABLE emp ( emp_id INT PRIMARY KEY , ename VARCHAR(30) NOT NULL, job_desc VARCHAR(20) DEFAULT 'unassigned', salary INT, pan VARCHAR(10) UNIQUE );

INSERT INTO emp(emp_id,ename, job_desc, salary, pan) VALUES (1,'Sai', 'Network manager', 120000, 'ABCDE1234F'), (2,'Mogesh', 'Software Developer', 150000, 'FGHIJ5678K'), (3,'Santhosh', 'unassigned', 110000, 'KLMNO9876P');

SELECT * FROM emp;

![image](https://github.com/user-attachments/assets/980bd6be-d654-4bbc-9ef1-5c242a0f53d7)

ERRORS


CREATE TABLE emp ( emp_id INT PRIMARY KEY , ename VARCHAR(30) NOT NULL, job_desc VARCHAR(20) DEFAULT 'unassigned', salary INT, pan VARCHAR(10) UNIQUE );

INSERT INTO emp(emp_id,ename, job_desc, salary, pan) VALUES (1,'Sai', 'Network manager', 120000, 'ABCDE1234F'), (2,'Mogesh', 'Software Developer', 150000, 'FGHIJ5678K'), (3,'Santhosh', 'unassigned', 110000, 'KLMNO9876P');

SELECT * FROM em;

![image](https://github.com/user-attachments/assets/8e350911-b586-4290-84d6-9c05404f1e90)

EXPLANATION


PRIMARY KEY: Uniquely identifies each record in a table and cannot contain null values.

NOT NULL: Ensures that a column cannot have a null value, requiring data entry for that column.

DEFAULT: Specifies a default value for a column when no value is provided during record insertion.

UNIQUE: Ensures all values in a column are distinct, preventing duplicate entries.