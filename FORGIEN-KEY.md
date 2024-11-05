CREATE TABLE project ( project_id INT PRIMARY KEY , project_name VARCHAR(50) NOT NULL, start_date DATE, end_date DATE );

CREATE TABLE EMP ( emp_id INT PRIMARY KEY , emp_name VARCHAR(30) NOT NULL, job_title VARCHAR(20) DEFAULT 'unassigned', project_id INT, FOREIGN KEY (project_id) REFERENCES project(project_id) );

INSERT INTO project (project_id,project_name, start_date, end_date) VALUES (1,'Software developer', '2023-12-5', '2024-12-30'), (2,'App developer', '2023-12-15', '2024-12-15');

INSERT INTO ab (emp_id,emp_name, job_title, project_id) VALUES (1,'Sam', 'Software  developer', 1), (2,'Rohith', 'App developer', 2);

SELECT * FROM project;

SELECT * FROM EMP;

![image](https://github.com/user-attachments/assets/8f6bb587-c58a-404a-99bf-6a1e9773ed9d)

![image](https://github.com/user-attachments/assets/01767797-3fad-4259-b808-ac5a0f23b5e5)

EXPLANATION

A foreign key is a field (or collection of fields) in one table that uniquely identifies a row of another table, establishing a link between the two tables to maintain referential integrity in the database.In your code, the foreign key is used in the EMP table to create a relationship with the project table.