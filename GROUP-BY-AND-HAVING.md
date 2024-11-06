Group by:
SELECT name, gpa
FROM students
GROUP BY gpa, name
HAVING gpa >= 7;
![1000046737](https://github.com/user-attachments/assets/1b8ad6e2-e8c9-4f8a-b92e-d4ae4f3a4efb)

Having:
SELECT name, gpa
FROM students
GROUP BY name, gpa
HAVING gpa < 5;
![1000046738](https://github.com/user-attachments/assets/b842a73c-7a72-4dbe-a124-0491359ca21f)
