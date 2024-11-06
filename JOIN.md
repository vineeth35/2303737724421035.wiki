Inner Join:
SELECT students.id, students.name, students.gpa, courses.course_name
FROM students
INNER JOIN courses ON students.id = courses.student_id;
![1000046733](https://github.com/user-attachments/assets/f27bd0da-abf0-43ee-abde-7a35010fd942)

Left Join:
SELECT students.id, students.name, students.gpa, courses.course_name
FROM students
LEFT JOIN courses ON students.id = courses.student_id;
![1000046734](https://github.com/user-attachments/assets/bdbdf699-cc4b-4e0f-9e5c-73e74d481813)


Right Join:
SELECT students.id, students.name, students.gpa, courses.course_name
FROM students
RIGHT JOIN courses ON students.id = courses.student_id;
![1000046734](https://github.com/user-attachments/assets/efd38d4a-7576-46bf-831a-f43128972313)
