# day7_sql.exercises
## 1.Basic Select (20 questions.)

# 1.Select all the columns from the Customers table.

SELECT * 
FROM customers;

# 2. Select only the CustomerName column from Customers

SELECT CustomerName FROM Customers;

# 3. Select distinct Country from the Customers table.

SELECT DISTINCT Country FROM Customers;

# 4. Select the City column from the Customers table

SELECT City FROM Customers;

# 5. Select all Products where the Price is greater than 50.

SELECT*FROM Products WHERE Price>50;

# 6. Select all Orders where the Order ID is exactly 10248.

SELECT * FROM Orders WHERE OrderID=10248;

# 7. Select all Customers who live in 'Germany'.

SELECT * FROM Customers WHERE Country='Germany';

# 8. Select all Employees who were hired after the year 1993.

?

# 9. Select all Products where the Category ID is 1.

SELECT * FROM Products WHERE CategoryID=1;

# 10. Select the top 5 Customers.

SELECT TOP 5 * FROM Customers;

# 11. Select the first 10 Products.

SELECT TOP 10 *
FROM Products;

# 12. Select unique Cities from the Customers table.

SELECT DISTINCT City FROM Customers;

# 13. Select all Orders where  the ShipName is 'United Packages'.

? SELECT *
FROM Orders
WHERE ShipName = 'United Packages';

# 14. Select all Customers whose CustomerID starts with the letter 'A'.

SELECT *
FROM Customers
WHERE CustomerID LIKE 'A%';

# 15. Select all Products with a price between 10 and 20.

SELECT *
FROM Products
WHERE Price BETWEEN 10 AND 20;

# 16. Select all Orders where the OrderDate is NULL.

SELECT *
FROM Orders
WHERE OrderDate IS NULL;

# 17. Select all Employees whose LastName is 'Davolio'.

SELECT *
FROM Employees
WHERE LastName = 'Davolio';

# 18. Select all Products that are NOT in category 2.

SELECT *
FROM Products
WHERE CategoryID <> 2;

# 19. Select all Customers living in either 'Germany' or 'France'.

SELECT *
FROM Customers
WHERE Country IN ('Germany', 'France');

# 20. Select all Customers who are NOT from the 'UK'.

SELECT *
FROM Customers
WHERE Country <> 'UK';

## 2.WHERE + Operators (20 Questions)

# 1. Use LIKE to find all Customers whose names start with 'B'.

SELECT *
FROM Customers
WHERE CustomerName LIKE 'B%';

# 2. Find all Customers whose names end with the letter 's'.

SELECT *
FROM Customers
WHERE CustomerName LIKE '%s';

# 3. Find all Customers whose names contain the string 'on'.

SELECT *
FROM Customers
WHERE CustomerName LIKE '%on%';

# 4. Use IN to select customers from multiple countries (e.g., 'Germany', 'France', 'UK').

SELECT *
FROM Customers
WHERE Country IN ('Germany', 'France', 'UK');

# 5. Use BETWEEN to find products within a specific price range.

SELECT *
FROM Products
WHERE Price BETWEEN 50 AND 100;

# 6. Use NOT BETWEEN to find products outside a specific price range.

SELECT *
FROM Products
WHERE Price NOT BETWEEN 50 AND 100;

# 7. Use the AND operator to combine two conditions.

SELECT *
FROM Products
WHERE CategoryID = 2
  AND Price BETWEEN 50 AND 100;

# 8. Use the OR operator to combine two conditions.

SELECT *
FROM Products
WHERE CategoryID = 2
   OR Price > 100;

# 9. Use the NOT operator to exclude a condition.

SELECT *
FROM Products
WHERE NOT CategoryID = 2;

# 10. Use IS NULL to find records with missing values.

SELECT * FROM OrderDetails where Quantity is not null;

# 11. Use IS NOT NULL to find records that have values.

SELECT *
FROM customers
WHERE CustomerName IS NOT NULL;

# 12. Use the >= (Greater than or equal to) operator to filter data.

SELECT *
FROM customers
WHERE CustomerID>= 50;

# 13. Use the <> (Not equal) operator to filter data.

SELECT *
FROM Customers
WHERE ContactName <> '%B%';

# 14. Find all Orders placed between two specific dates.

SELECT *
FROM orders
WHERE OrderDate BETWEEN '2026-02-01' AND '2026-02-28';

# 15. Find all Products where the price is > 100 AND CategoryID is 2.

SELECT *
FROM products
WHERE price > 100 AND CategoryID = 2;

# 16.Find all Customers from 'London' OR 'Paris'.

SELECT *
FROM customers
WHERE city = 'London' OR city = 'Paris';

# 17. Find all Employees who are NOT from the 'USA'.

SELECT *
FROM employees
WHERE LastName <> 'Fuller';

# 18. Find all Orders shipped after a specific date.

SELECT *
FROM orders
WHERE OrderDate > '1996-08-01';

# 19. Find all Products where the price is NOT between 20 and 50.

SELECT *
FROM products
WHERE price NOT BETWEEN 20 AND 50;

# 20. Combine LIKE and AND in a single query to filter specific names and locations.


SELECT *
FROM customers
WHERE CustomerName LIKE '%Bon app%' AND City = 'Marseille';

## 3. ORDER BY + LIMIT (10 Questions)

# 1. 
