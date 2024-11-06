And:
SELECT * 
FROM students
WHERE gpa > 6.0 AND name LIKE 'R%';
![1000046750](https://github.com/user-attachments/assets/2818c08b-1afe-4984-85a6-11468fd18b8a)


Or:
SELECT * 
FROM students
WHERE gpa > 8.0 OR name LIKE 'S%';
![1000046751](https://github.com/user-attachments/assets/c78a15d9-58fa-4c7b-8f96-bfd6a62213d8)


In:
SELECT * 
FROM students
WHERE id IN (2, 4, 6);
![1000046752](https://github.com/user-attachments/assets/c59f43da-24d2-4070-8300-648d23c75a2e)


NotIn:
SELECT * 
FROM students
WHERE id NOT IN (2, 4, 6);
![1000046753](https://github.com/user-attachments/assets/a75aa675-ca12-4bf9-94e2-7b0d7a36f23a)

Like:
SELECT * 
FROM students
WHERE name LIKE '%ra%';

![1000046754](https://github.com/user-attachments/assets/a6aab4e3-3916-4603-83eb-be9c313e83cf)
