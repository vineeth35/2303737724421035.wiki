CREATE TABLE departments ( dept_id INT PRIMARY KEY, dept_name VARCHAR(50) );

INSERT INTO departments (dept_id, dept_name) VALUES (1, 'AIDS'), (2, 'CSBS'), (3, 'CS'), (4, 'IT'), (5, 'CIVIL'), (6, 'AIDS'); select * from departments;


![image](https://github.com/user-attachments/assets/b67a44d7-a474-4f01-9b7a-62250756da10)


DISTINCT

SELECT DISTINCT dept_name FROM department;

![image](https://github.com/user-attachments/assets/7b467460-dce3-45e0-a318-4a41ef8b19b8)

ORDER BY

SELECT * FROM departments ORDER BY dept_name ASC;


![image](https://github.com/user-attachments/assets/bb35ed8f-58d6-4de6-ada4-c034b47c9595)



EXPLANATION

DISTINCT removes duplicate rows from the result set, while ORDER BY arranges the rows in ascending or descending order based on specified columns.

