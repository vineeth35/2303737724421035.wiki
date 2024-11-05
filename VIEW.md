CREATE TABLE home ( id INT, column1 VARCHAR(50), column2 VARCHAR(50), status VARCHAR(10) );

INSERT INTO home (id, column1, column2, status) VALUES (1, 'RAM', 'Tokyo', 'active'), (2, 'Ravi', 'Italy', 'active'), (3, 'Logesh', 'South africa', 'inactive');

SELECT * FROM home;


![image](https://github.com/user-attachments/assets/94369daf-74c4-465f-a01e-71ca3b1a72d1)


VIEW

CREATE VIEW active_home_view AS SELECT id, column1, column2 FROM home WHERE status = 'active'; SELECT * FROM active_home_view;

![image](https://github.com/user-attachments/assets/5f2adc1e-e2ec-4e01-8b3d-27156ecd74a4)


EXPLANATION

A view is a saved SQL query that presents data from one or more tables as a virtual table, allowing simplified access to specific data without storing it physically.use DROP to delete the view of the table.