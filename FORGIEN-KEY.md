CREATE TABLE project ( project_id INT PRIMARY KEY , project_name VARCHAR(50) NOT NULL, start_date DATE, end_date DATE );

CREATE TABLE EMP ( emp_id INT PRIMARY KEY , emp_name VARCHAR(30) NOT NULL, job_title VARCHAR(20) DEFAULT 'unassigned', project_id INT, FOREIGN KEY (project_id) REFERENCES project(project_id) );

INSERT INTO project (project_id,project_name, start_date, end_date) VALUES (1,'App Development', '2024-06-01', '2024-12-30'), (2,'Software Development', '2024-05-19', '2024-11-19');

INSERT INTO ab (emp_id,emp_name, job_title, project_id) VALUES (1,'Harish', 'Developer', 1), (2,'Mokesh', 'Manager', 2);

SELECT * FROM project;

SELECT * FROM EMP;

OUTPUT:

![Screenshot (40)](https://github.com/user-attachments/assets/4784e349-2373-45b1-8933-c5c5a89c5e9c)
![Screenshot (41)](https://github.com/user-attachments/assets/c2ea2e12-6964-489c-ae1d-581e47e9f237)
