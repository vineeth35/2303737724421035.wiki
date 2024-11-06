CREATE TABLE home ( id INT, name VARCHAR(50), city VARCHAR(50) );

CREATE TABLE orders ( order_id INT, home_id INT, amount DECIMAL(10, 2) ); INSERT INTO home (id, name, city) VALUES (1, 'Sam', 'London'), (2, 'Bavan', 'Chennai'), (3, 'Nivash', 'UAE');

INSERT INTO orders (order_id, home_id, amount) VALUES (1, 1, 500), (2, 1, 1500), (3, 2, 200), (4, 3, 800);
ALL
SELECT name FROM home WHERE id = ALL (SELECT home_id FROM orders WHERE amount > 100);
![image](https://github.com/user-attachments/assets/08dc7355-7d43-4cad-bcd9-994975d444bf)
ANY
SELECT name FROM home WHERE id = ANY (SELECT home_id FROM orders WHERE amount > 1000);
![image](https://github.com/user-attachments/assets/4eedc60d-b54f-4bc8-9771-b385e170929e)
![image](https://github.com/user-attachments/assets/7642ba16-62d7-43b1-86cf-ce952bf3614e)
EXPLANATION
ALL: Requires a match with all values returned by the subquery. ANY: Requires a match with at least one value returned by the subquery. EXISTS: Checks for the existence of any records in the subquery that satisfy the condition.

