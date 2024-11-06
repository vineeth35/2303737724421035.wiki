1. COUNT() - Number of students
sql
SELECT COUNT(*) AS total_students FROM students;
![1000046720](https://github.com/user-attachments/assets/072ee38a-5d9f-4f1d-9356-20faace7fe78)


2. AVG() - Average GPA
sql

SELECT AVG(gpa) AS average_gpa FROM students;
![1000046721](https://github.com/user-attachments/assets/39df27ef-358d-4001-8748-3388ea5e2fe9)

3. SUM() - Sum of GPAs
sql

SELECT SUM(gpa) AS total_gpa FROM students;
![1000046722](https://github.com/user-attachments/assets/58d0f128-1960-4c43-bed2-6179858c377d)

4. MIN() - Minimum GPA
sql

SELECT MIN(gpa) AS lowest_gpa FROM students;
![1000046723](https://github.com/user-attachments/assets/721f2bf8-30cd-4735-8a31-648639102c1b)

5. MAX() - Maximum GPA
sql

SELECT MAX(gpa) AS highest_gpa FROM students;
![1000046724](https://github.com/user-attachments/assets/3cd700fc-92b5-42dd-bbdd-77a41244c482)
