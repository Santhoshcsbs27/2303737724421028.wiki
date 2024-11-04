CREATE TABLE departments ( dept_id INT PRIMARY KEY, dept_name VARCHAR(50) );

INSERT INTO departments (dept_id, dept_name) VALUES (1, 'Testing'), (2, 'Finance'), (3, 'Engineering'), (4, 'Finance'), (5, 'Marketing'), (6, 'Marketing'); select * from departments;

OUTPUT :
        
![Screenshot (34)](https://github.com/user-attachments/assets/33d345bb-1f2b-4aff-95c4-398e0cca2fc1)


DISTINCT
SELECT DISTINCT dept_name FROM department;

OUTPUT:

![Screenshot (36)](https://github.com/user-attachments/assets/7d0a2baa-475d-4e5a-be82-4e9eb466d9c6)


ORDER BY
SELECT * FROM departments ORDER BY dept_name ASC;

OUTPUT:

![Screenshot (38)](https://github.com/user-attachments/assets/af837003-59b9-411e-9e3e-5fbde409d020)


       