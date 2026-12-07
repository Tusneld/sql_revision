USE MyDatabase
-- Rerieve All Customer Data
SELECT *
FROM customers

-- Retrieve All Order Data
SELECT *
FROM orders

-- Retrieve each customer's name, country and score
SELECT 
	first_name,
	country,
	score
FROM customers

--WHERE - Filters your data based on a condition
-- Used ti filter the data before aggregation
-- Retrieve customers with a score not equal to 0
SELECT *
FROM customers
WHERE score != 0

-- Retrieve customers from Germany
SELECT *
FROM customers
WHERE country = 'Germany'

SELECT 
	first_name, 
	country
FROM customers
WHERE country = 'Germany'

-- ORDER BY - Used to sort the data either ASC(lowest -> Hightest)  or DESC( Highest -> Lowest)
-- Retrieve all customers and sort the results by the highest score first
SELECT * 
FROM customers
ORDER BY score DESC

-- Retrieve all customers and sort the results by the lowest score first
SELECT * 
FROM customers
ORDER BY score ASC

-- NESTED SORTING
-- Retrieve all customers and sort the results by the country and then by the highest score
SELECT *
FROM customers
ORDER BY country ASC, Score DESC

/* GROUP BY - Aggregate the data, combines row with the same values. 
- Aggregates a column by another column.e.g., Find the Total Score by country
- Find the total score for each country
- GROUP BY RULE: All columns in the SELECT must be either aggregated or included in the GROUP BY 
- NB: The results of GROUP BY determined by the unique values of the group columns
*/
SELECT 
	country, 
	SUM(score) AS total_score
FROM customers 
GROUP BY country

-- Find the total score and total number of customers for each country
SELECT 
	country, 
	SUM(score) AS total_score,
	COUNT(id) AS total_customers
FROM customers 
GROUP BY country

/* 
- HAVING CLAUSE - Filter aggregated data( used to filter your data AFTER aggregation)
- Can be used only with GROUP BY
*/
SELECT 
	country, 
	SUM(score) AS total_score,
	COUNT(id) AS total_customers
FROM customers 
GROUP BY country

/*
Find the average score for each country considering only customers with a score not equal to 0
And return only those countries with an average score greater than 430
*/
SELECT
	country,
	AVG(score) AS avg_score
FROM  customers
WHERE score != 0 
GROUP BY country
HAVING AVG(score) > 430

/*
=============================================================
DISTINCT
=============================================================
- Removes Duplicates (repeated values)
- Return Unique list of all countries

WARNING:
        Don't use DISTINCT unless it's necessary; it can slow down your query
*/
SELECT DISTINCT
	country
FROM customers

/*
=============================================================
TOP (LIMIT)
=============================================================
- Restrict the number of rows returned
- Retrieve only 3 customers
*/
SELECT  TOP 3 *
FROM customers

-- Retrieve the TOP 3 Customers with the Highest Scores
SELECT  TOP 3 *
FROM customers
ORDER BY score DESC

-- Retrieve the Lowest 2 Customers based on the Score
SELECT  TOP 2 *
FROM customers
ORDER BY score ASC

-- Get the Two Most Recent Orders
SELECT  TOP 2 *
FROM orders
ORDER BY order_date DESC

/*
=============================================================
DDL - Data Definition Language
=============================================================
Create a new table called persons
with columns: id, person_name, birth_date, and phone */
 CREATE TABLE persons (
 id INT NOT NULL,
 person_name VARCHAR(50) NOT NULL,
 birth_date DATE,
 phone VARCHAR(50) NOT NULL,
 CONSTRAINT pk_persons PRIMARY KEY (id)
 )

-- Add a new column called email to the persons table
-- NB: The new collumns are appended at the end of table by default
ALTER TABLE persons 
ADD email VARCHAR(50) NOT NULL

SELECT * FROM persons

-- Remove the column phone from the persons table
ALTER TABLE persons 
DROP COLUMN phone


SELECT * FROM persons

-- Delete the table persons from the database 
DROP TABLE persons

/*
=============================================================
DML - Data Manipulation Language
=============================================================
- Modify (manipualte) your data
- Columns not included in INSERT  become NULL (unless a default or constraint exists)
- You can skip the columns if you insert values for every column.
- Always list columns explicitly for clarity and maintainability
*/
INSERT INTO customers (id, first_name, country, score)
VALUES 
	
	(8, 'USA', 'Max', NULL),
	(9, 'Andreas', 'Germany', NULL),
	(10, 'Sahra', NULL, NULL)

/*
=============================================================
UPDATE
=============================================================
- Without a WHERE,all rows will be updated!
- Change the score of customer 6 to 0
- NB: Checks with SELECT before running UPDATE to avoid updating the wrong data.
- NB: Always use WHERE to avoid UPDATING all rows unintentionally.
*/
UPDATE customers
SET score = 0
WHERE id = 6


SELECT * FROM customers

-- Change the score of customer with ID 10 to 0 and update the country to 'UK'
UPDATE customers
SET score = 0,
    country = 'UK'
WHERE id = 10

SELECT * FROM customers

-- Update all customers with a NULL score by setting their score to 0
UPDATE customers
SET score = 0
WHERE score IS NULL

SELECT * FROM customers

/*
=============================================================
DELETE
=============================================================
- NB: Always use WHERE to avoid DELETING all rows unintentionally
- Without a WHERE, All rows will be updated!
- BEST PRACTICE: Checks with SELECT before runnning DELETE to avoid deleting the wrong data
- Delete all customers with an ID greater than 5
*/
DELETE FROM customers
WHERE id > 5
-- Checks with SELECT before runnning DELETE to avoid deleting the wrong data
SELECT *
FROM customers
WHERE id > 5

-- Delete all data from table persons
-- TRUNCATE : Clear the whole table at once without checking or logging
TRUNCATE TABLE persons

/*
=============================================================
FILTER DATA
=============================================================
- WHERE operators: comparisons operators(=, <>, =!, >, >=, <. <=), 
- Logical operators (AND, OR, NOT), Range operator (BETWEEN),
- Membership operators (IN, NOT IN_ and Search operator (LIKE)
*/

/*
=============================================================
COMPARISONS OPERATORS
=============================================================
- Compare two things!
- (=) chech if two value are equal
- e.g. Retrieve all customers from Germany
*/
SELECT *
FROM customers
WHERE country = 'Germany'

-- (<> !=) checks if two values are not equal
-- Retrieve all customers who are not from Germany
SELECT *
FROM customers
WHERE country != 'Germany'

SELECT *
FROM customers
WHERE country <> 'Germany'

-- (>) checks if a value is greater then another value.
-- Retrieve all customers with a score greater than 500

SELECT *
FROM customers
WHERE score > 500

-- (>=) checks if a value is greater than or equal to another value
-- Retrieve all customers with a score of 500 or more 
SELECT *
FROM customers
WHERE score >= 500

-- (<) checks if a value is less than another value
-- Retrieve all customers with a score less than 500
SELECT *
FROM customers
WHERE score < 500

-- (<=) checks if a value is less than or equall to another value
-- Retrieve all customer with a score of 500 or less
SELECT *
FROM customers
WHERE score <= 500

/*
=============================================================
LOGICAL OPERATORS
=============================================================
- (AND) All conditions must be TRUE
- Retrieve all customers who are from the USA AND have a 
score greater than 500
- (OR) At least one condition must be TRUE
- Retrieve all customers who are either from the USA OR have a score greater than 500
- (NOT) (Reverse) Excludes matching values
- Retrieve all customers with a score NOT less than 500
*/
SELECT *
FROM customers
WHERE country = 'USA' AND score > 500
	
-- (OR) At least one condition must be TRUE
-- Retrieve all customers who are either from the USA OR have a score greater than 500
SELECT *
FROM customers
WHERE country = 'USA' OR score > 500

-- (NOT) (Reverse) Excludes matching values
-- Retrieve all customers with a score NOT less than 500
SELECT *
FROM customers
WHERE NOT score < 500

/*
============================================================
RANGE OPERATOR
=============================================================
- (BETWEEN) checks if a value within a range
- Retrieve all customers whose score falls in the range between 100 and 500
*/
SELECT *
FROM customers
WHERE score BETWEEN 100 AND 500

-- TIP: Explicit comparisons clearly show that both boundaries are included
SELECT *
FROM customers
WHERE score >= 100 AND score <= 500

/*
============================================================
MEMBERSHIP OPERATOR 
=============================================================
- (IN) Checks if value exists in a list
*/
-- Retrieve all customers from either Germany OR USA
SELECT *
FROM customers
WHERE country = 'Germany' OR country = 'USA'
-- TIP: Use IN instead of OR for multiple values on the same column to simplify SQL
SELECT *
FROM customers
WHERE country IN ('Germany', 'USA') 

/*
============================================================
SEARCH OPERATOR 
=============================================================
- (LIKE) search for pattern in text
- % means Anything(o, 1, many etc)
_ (_) means Exactly 1
- (M%) means the first character must be M
- (%in) means the last two character must be (in)
- (%r%) means if there is (r) anywhere whether its at the begining, end in the middle it satify the condtion(operator)
- (__b%) means there should be a character at postion 1, 2 and the third position must be (b)
*/

-- Find all customers whose first name starts with 'M'
SELECT *
FROM customers
WHERE first_name LIKE 'M%'

-- Find all customers whose first name end with 'n'
SELECT *
FROM customers
WHERE first_name LIKE '%n'

-- Find all customers whose first name contains 'r'
SELECT *
FROM customers
WHERE first_name LIKE '%r%'

-- Find all customers whose first name has 'r' in the 3rd position.
SELECT *
FROM customers
WHERE first_name LIKE '__r%'

/*
============================================================
COMBINING DATA : joins and SET operators
=============================================================
- SET operator combines rows beneath each other, while JOINS combine columns side by side
- JOINS types (key column) - Inner Join, Full Join, Left Join, Right Join
- SET types(same columns) - Union, Union All, Except(Minus) and Intersect

WHEN TO USE SQL JOINS
  - Recombine data
  - Data enrichment 'Getting extra data'
  - Check for existence 'Filtering'
*/

/*
============================================================
INNER JOIN 
=============================================================
 - Return only matching rows from both tables
*/
-- Get all customers along with their orders, but only for customers who have placed an order
-- COLUMN AMBIGUITY : Add the table name before the column avoid confusion in joins with same-named columns
SELECT  
	customers.id,
	customers.first_name,
	orders.order_id,
	orders.sales
FROM customers
INNER JOIN orders
ON customers.id = orders.customer_id

SELECT 
	c.id,
	c.first_name,
	o.order_id,
	o.sales
FROM customers AS c
INNER JOIN orders AS o
ON c.id = o.customer_id

/*
============================================================
LEFT JOIN
=============================================================
 - Returns all rows from left and only matching from right
*/
--  Get all customers along with their orders, including those without orders.
SELECT 
	c.id,
	c.first_name,
	o.order_id,
	o.sales
FROM customers AS c
LEFT JOIN orders AS o
ON c.id = o.customer_id

/*
============================================================
RIGHT JOIN
=============================================================
 - Returns all rows from right and ony matching from left
*/
-- Get all customers along with their orders, including orders without matching customers
SELECT 
	c.id,
	c.first_name,
	o.order_id,
	o.sales
FROM customers AS c
RIGHT JOIN  orders AS o
ON c.id = o.customer_id

/*
============================================================
FULL JOIN
=============================================================
 - Returns all rows from both tables.
*/
-- Get all customers and all orders, even if there's no match.
SELECT 
	c.id,
	c.first_name,
	o.order_id,
	o.sales
FROM customers AS c
 FULL JOIN orders AS o
ON c.id = o.customer_id

/*
============================================================
ADVANCED JOIN - LEFT ANTI JOIN
=============================================================
 - Returns all row from left that has no match in right table
 - It is used when you are Checking for Existence 'Filtering'.
*/
-- Get all customers who have't place any order
SELECT *
FROM customers AS c
LEFT JOIN orders AS o 
ON c.id = o.customer_id
WHERE o.customer_id IS NULL

-- Get all orders without matching customers
SELECT * 
FROM customers AS c
RIGHT JOIN orders AS o 
ON c.id = o.customer_id
WHERE c.id IS NULL

-- Using the left join
-- Get all orders without matching customers
SELECT *
FROM orders AS o
LEFT JOIN customers AS c
ON o.customer_id = c.id
WHERE c.id IS NULL;

/*
============================================================
ADVANCED JOIN - RIGHT ANTI JOIN
=============================================================
 - Returns rows from right that has no match in left table
*/
-- Get all orders without marching customers.
SELECT *
FROM customers AS c
RIGHT JOIN orders AS o
ON c.id = o.customer_id 
WHERE c.id IS NULL;
