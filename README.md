SQL TASK
Creating ecommerce database using sql  
Creating the Database
-- Create the ecommerce database
CREATE DATABASE ecommerce;

-- Select the ecommerce database
USE ecommerce;
Creating the Table’s 
•	Customer table 
•	Product table
•	Order table
Customer Table 
--  customer information
CREATE TABLE customers (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100),
    address VARCHAR(255)
);

Product Table 
product information
CREATE TABLE products (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    price DECIMAL(10,2),
    description VARCHAR(255) 
);


Order table
order information
CREATE TABLE orders (
    id INT AUTO_INCREMENT PRIMARY KEY,
    customer_id INT,
    order_date DATE,
    total_amount DECIMAL(10,2),
    FOREIGN KEY (customer_id) REFERENCES customers(id)
);

Insert Sample Data
sample customers

INSERT INTO customers (name, email, address) VALUES
('sowmi', 'sowmi@email.com', 'chennai'),
(‘preethi', 'pree@email.com', 'chengalpat'),
('jagan', 'jack@email.com', 'kachipuram');


sample products
INSERT INTO products (name, price, description) VALUES
('Product A', 50.00, 'Description A'),
('Product B', 75.00, 'Description B'),
('Product C', 40.00, 'Description C'),
('Product D', 120.00, 'Description D');




sample orders
INSERT INTO orders (customer_id, order_date, total_amount) VALUES
(1, CURDATE() - INTERVAL 10 DAY, 150.00),
(2, CURDATE() - INTERVAL 40 DAY, 200.00),
(1, CURDATE() - INTERVAL 5 DAY, 300.00),
(3, CURDATE() - INTERVAL 15 DAY, 90.00);



1.Retrieve all customers who placed an order in the last 30 days
Get customers who placed orders in the last 30 days
SELECT DISTINCT c.*
FROM customers c
JOIN orders o ON c.id = o.customer_id
WHERE o.order_date >= CURDATE() - INTERVAL 30 DAY;

2.Total amount of all orders placed by each customer
Get total order amount per customer
SELECT c.name, SUM(o.total_amount) AS total_spent
FROM customers c
JOIN orders o ON c.id = o.customer_id
GROUP BY c.id;
3.Update the price of Product C to 45.00
Update price of Product C
UPDATE products
SET price = 45.00
WHERE name = 'Product C';



4.Add a new column discount to products table
-- Add discount column
ALTER TABLE products
ADD discount DECIMAL(5,2) DEFAULT 0.00;

5.Retrieve the top 3 products with the highest price.
Retrieve top 3 most expensive products
SELECT *
FROM products
ORDER BY price DESC
LIMIT 3;
6. Retrieve names of customers who have ordered Product A
SELECT DISTINCT c.name
FROM customers c
JOIN orders o ON c.id = o.customer_id
JOIN order_items oi ON o.id = oi.order_id
JOIN products p ON oi.product_id = p.id
WHERE p.name = 'Product A';

7.Join the orders and customers tables to retrieve the customer's name and order date for each order.
-- Join customers and orders
SELECT c.name, o.order_date
FROM customers c
JOIN orders o ON c.id = o.customer_id;

8. Retrieve the orders with a total amount greater than 150.00
Retrieve orders above 150
SELECT *
FROM orders
WHERE total_amount > 150.00;
9.Normalize the database by creating a separate table for order items and updating the orders table to reference the order_items table.
-- Table to store products per order (normalization)
CREATE TABLE order_items (
    id INT AUTO_INCREMENT PRIMARY KEY,
    order_id INT,
    product_id INT,
    quantity INT,
    FOREIGN KEY (order_id) REFERENCES orders(id),
    FOREIGN KEY (product_id) REFERENCES products(id)
);
-- Insert order item data
INSERT INTO order_items (order_id, product_id, quantity) VALUES
(1, 1, 2),
(1, 2, 1),
(2, 3, 3),
(3, 1, 1),
(3, 4, 2);

10. Retrieve the average total of all orders.
--Calculate average order total
SELECT AVG(total_amount) AS average_order_value
FROM orders;
