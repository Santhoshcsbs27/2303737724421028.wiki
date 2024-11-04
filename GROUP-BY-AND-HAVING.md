CREATE TABLE SalesData ( sale_id INT PRIMARY KEY, product_name VARCHAR(100), sale_amount DECIMAL(10, 2), sale_date DATE ); INSERT INTO SalesData (sale_id, product_name, sale_amount, sale_date) VALUES (1, 'Televison', 2540.00, '2024-11-02'), (2, 'Phone', 3400.00, '2024-11-01'), (3, 'Laptop', 1100.00, '2024-10-31'), (4, 'Tablet', 930.00, '2024-10-30'), (5, 'Airpods', 3000.00, '2024-10-29'); SELECT * FROM SalesData; 

OUTPUT:

![Screenshot (43)](https://github.com/user-attachments/assets/750ce102-7f9b-4c9a-b4c0-bfebe2a710b6)

GROUP BY
CREATE TABLE SalesData ( sale_id INT PRIMARY KEY, product_name VARCHAR(100), sale_amount DECIMAL(10, 2), sale_date DATE ); INSERT INTO SalesData (sale_id, product_name, sale_amount, sale_date) VALUES (1, 'Televison', 2540.00, '2024-11-02'), (2, 'Phone', 3400.00, '2024-11-01'), (3, 'Laptop', 1100.00, '2024-10-31'), (4, 'Tablet', 930.00, '2024-10-30'), (5, 'Airpods', 3000.00, '2024-10-29');SELECT product_name, COUNT(*) AS total_sales FROM SalesData GROUP BY product_name;

OUTPUT:
![Screenshot (45)](https://github.com/user-attachments/assets/ef49c323-f1d6-41cc-afb0-f29b00d8b3b2)

HAVING
CREATE TABLE SalesData ( sale_id INT PRIMARY KEY, product_name VARCHAR(100), sale_amount DECIMAL(10, 2), sale_date DATE ); INSERT INTO SalesData (sale_id, product_name, sale_amount, sale_date) VALUES (1, 'Televison', 2540.00, '2024-11-02'), (2, 'Phone', 3400.00, '2024-11-01'), (3, 'Laptop', 1100.00, '2024-10-31'), (4, 'Tablet', 930.00, '2024-10-30'), (5, 'Airpods', 3000.00, '2024-10-29');SELECT product_name, SUM(sale_amount) AS total_amount FROM SalesData GROUP BY product_name HAVING SUM(sale_amount) > 1000;

OUTPUT:

![Screenshot (47)](https://github.com/user-attachments/assets/f5c1dc01-8c72-4f5c-b1c3-703c6f43d24d)
