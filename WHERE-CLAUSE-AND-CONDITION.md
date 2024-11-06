And:
SELECT * 
FROM students
WHERE gpa > 6.0 AND name LIKE 'R%';
![1000046750](https://github.com/user-attachments/assets/d46cfdda-3930-4572-be14-a5b546d26bd9)

Or:
SELECT * 
FROM students
WHERE gpa > 8.0 OR name LIKE 'S%';
![Uploading 1000046751.jpg…]()

In:
SELECT * 
FROM students
WHERE id IN (2, 4, 6);
![Uploading 1000046752.jpg…]()

NotIn:
SELECT * 
FROM students
WHERE id NOT IN (2, 4, 6);
![Uploading 1000046753.jpg…]()

Like:
SELECT * 
FROM students
WHERE name LIKE '%ra%';
![Uploading 1000046754.jpg…]()


