CREATE TABLE home ( id INT, column1 VARCHAR(50), column2 VARCHAR(50), status VARCHAR(10) );

INSERT INTO home (id, column1, column2, status) VALUES (1, 'Sai', 'France', 'active'), (2, 'Sharvesh', 'New york', 'inactive'), (3, 'Tamil', 'Italy', 'active');

SELECT * FROM home;

![image](https://github.com/user-attachments/assets/b07dce21-5fdb-48c9-9575-086552f5018c)

VIEW

CREATE VIEW active_home_view AS SELECT id, column1, column2 FROM home WHERE status = 'active'; SELECT * FROM active_home_view;

![image](https://github.com/user-attachments/assets/078d7dd2-5c09-475d-bf7c-97444ec44ca8)

EXPLANATION

A view is a saved SQL query that presents data from one or more tables as a virtual table, allowing simplified access to specific data without storing it physically.use DROP to delete the view of the table.