Constraints in SQL are rules applied to table columns to ensure data accuracy, consistency, and integrity.

CREATE TABLE emp ( emp_id INT PRIMARY KEY , ename VARCHAR(30) NOT NULL, job_desc VARCHAR(20) DEFAULT 'unassigned', salary INT, pan VARCHAR(10) UNIQUE );

INSERT INTO em (emp_id,ename, job_desc, salary, pan) VALUES (1,'Vineeth', 'Software Developer', 100000, 'ABCDE1234F'), (2,'Mogesh', 'Systems Administrator', 120000, 'FGHIJ5678K'), (3,'Kumar', 'IT Project Manager', 200000, 'KLMNO9876P');

SELECT * FROM emp;

![image](https://github.com/user-attachments/assets/70c36263-5fea-4083-828d-658948756235)


ERRORS

CREATE TABLE emp ( emp_id INT PRIMARY KEY , ename VARCHAR(30) NOT NULL, job_desc VARCHAR(20) DEFAULT 'unassigned', salary INT, pan VARCHAR(10) UNIQUE );

INSERT INTO emp (emp_id,ename, job_desc, salary, pan) VALUES (1,'Vineeth', 'Software Developer', 100000, 'ABCDE1234F'), (2,'Mogesh', 'Systems Administrator', 120000, 'ABCDE1234F'), (3,'Sundar', 'IT Project Manager', 200000, 'KLMNO9876P');

SELECT * FROM em;

![image](https://github.com/user-attachments/assets/a92af220-f312-4abb-a982-fa2aa60c5fdd)

EXPLANATION

PRIMARY KEY: Uniquely identifies each record in a table and cannot contain null values.
NOT NULL: Ensures that a column cannot have a null value, requiring data entry for that column.
DEFAULT: Specifies a default value for a column when no value is provided during record insertion.
UNIQUE: Ensures all values in a column are distinct, preventing duplicate entries.