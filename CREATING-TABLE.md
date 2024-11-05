CREATE TABLE students ( id INT PRIMARY KEY, name VARCHAR(50), gpa DECIMAL(3, 2) );

INSERT INTO students (id, name, gpa) VALUES (1, 'Ragavan', 5.75), (2, 'Ram', 7.60), (3, 'Gopi', 9.90), (4, 'Dharasan', 6.45), (5, 'Sai', 7.80), (6, 'Akash', 4.50), (7, 'Anand', 8.95), (8, 'Rajesh', 1.70);

![image](https://github.com/user-attachments/assets/0a9d238f-34f1-439a-875a-a81704a7eb02)



EXPLANATION

CREATE TABLE: Creates a table named students with columns id, name, and gpa.
INSERT INTO: Adds 8 rows of student data with their ID, name, and GPA.
SELECT * FROM students: Retrieves and displays all records from the students table.