# 📦 Products Database — SQL Learning Guide

## 🔧 Create Table

```sql
CREATE TABLE products(
  product_id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  sku_code CHAR(8) UNIQUE NOT NULL,
  price NUMERIC(10,2) CHECK (price > 0),
  stock_quantity INT DEFAULT 0 CHECK (stock_quantity >= 0),
  is_available BOOLEAN DEFAULT TRUE,
  category TEXT NOT NULL,
  adden_on DATE DEFAULT CURRENT_DATE,
  last_update TIMESTAMP DEFAULT NOW()
);
```

## 📟 Insert Sample Data

```sql
INSERT INTO products (name, sku_code, price , stock_quantity, is_available, category)
VALUES
('Wireless Mouse', 'WM123456', 699.99, 50, TRUE, 'Electronics'),
('Bluetooth Speaker', 'BS234567', 1499.00, 30, TRUE, 'Electronics'),
('Laptop Stand', 'LS345678', 799.50, 20, TRUE, 'Accessories'),
('USB-C Hub', 'UC456789', 1299.99, 15, TRUE, 'Accessories'),
('Notebook', 'NB567890', 99.99, 100, TRUE, 'Stationery'),
('Pen Set', 'PS678901', 199.00, 200, TRUE, 'Stationery'),
('Coffee Mug', 'CM789012', 299.00, 75, TRUE, 'Home & Kitchen'),
('LED Desk Lamp', 'DL890123', 899.00, 40, TRUE, 'Home & Kitchen'),
('Yoga Mat', 'YM901234', 499.00, 25, TRUE, 'Fitness'),
('Water Bottle', 'WB012345', 349.00, 60, TRUE, 'Fitness');
```

---

## ✏️ Basic Clause Practice Questions

### Q1. Show the name and price of all products.

```sql
SELECT name, price FROM products;
```

### Q2. Show all products where the category is 'Electronics'.

```sql
SELECT * FROM products WHERE category = 'Electronics';
```

### Q3. Group products by category. Show each category once.

```sql
SELECT category FROM products GROUP BY category;
```

### Q4. Show categories that have more than 1 product.

```sql
SELECT category, COUNT(*) FROM products
GROUP BY category
HAVING COUNT(*) > 1;
```

### Q5. Show all products sorted by price in ascending order.

```sql
SELECT * FROM products ORDER BY price ASC;
```

### Q6. Show only the first 3 products from the table.

```sql
SELECT * FROM products LIMIT 3;
```

### Q7. Show product name as "Item\_Name" and price as "Item\_Price".

```sql
SELECT name AS Item_Name, price AS Item_Price FROM products;
```

### Q8. Show all the unique categories from the products table.

```sql
SELECT DISTINCT category FROM products;
```

---

## 🎓 Test 2 Questions

### Q1. Display the name and price of the cheapest product in the entire table.

```sql
SELECT name, price FROM products
WHERE price = (SELECT MIN(price) FROM products);
```

### Q2. Find the average price of products that belong to 'Home & Kitchen' or 'Fitness'.

```sql
SELECT category, AVG(price) AS avg_price
FROM products
WHERE category IN ('Home & Kitchen', 'Fitness')
GROUP BY category;
```

### Q3. Show product names and stock quantity where product is available, stock > 50, and price != 299.

```sql
SELECT name, stock_quantity FROM products
WHERE is_available = TRUE
AND stock_quantity > 50
AND price != 299.00;
```

### Q4. Find the most expensive product in each category.

```sql
SELECT category, MAX(price) AS max_price
FROM products
GROUP BY category;
```

### Q5. Show all unique categories in uppercase, sorted in descending order.

```sql
SELECT DISTINCT UPPER(category) AS category_upper
FROM products
ORDER BY category_upper DESC;
```

---

## 👩‍🎓 One-to-One Relationship: Students & Profiles

### Tables

```sql
CREATE TABLE students (
  student_id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL
);

CREATE TABLE student_profiles (
  student_id INT PRIMARY KEY,
  address TEXT,
  age INT,
  phone VARCHAR(15)
);
```

### Insert Data

```sql
INSERT INTO students (name)
VALUES
('Akarsh Vyas'), ('Simran Mehta'), ('Rohan Gupta');

INSERT INTO student_profiles (student_id, address, age, phone)
VALUES
(1, 'Delhi, India', 22, '9999999999'),
(2, 'Mumbai, India', 21, '8888888888'),
(3, 'Bangalore, India', 23, '7777777777');
```

### Foreign Key Constraint

```sql
ALTER TABLE student_profiles
ADD CONSTRAINT fk_student_id
FOREIGN KEY (student_id)
REFERENCES students(student_id);
```

### Join Query

```sql
SELECT s.student_id, s.name, sp.address, sp.age, sp.phone
FROM students s
JOIN student_profiles sp ON s.student_id = sp.student_id;
```

---

## 📈 One-to-Many Relationship: Students & Marks

### Tables & Data

```sql
CREATE TABLE students (
  student_id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL
);

CREATE TABLE marks (
  mark_id SERIAL PRIMARY KEY,
  student_id INT,
  subject VARCHAR(50),
  marks INT,
  FOREIGN KEY (student_id) REFERENCES students(student_id)
);

INSERT INTO students (name)
VALUES ('Akarsh Vyas'), ('Simran Mehta'), ('Rohan Gupta');

INSERT INTO marks (student_id, subject, marks)
VALUES
(1, 'English', 85), (1, 'Math', 89), (1, 'Science', 92),
(2, 'English', 80), (2, 'Math', 75), (2, 'Science', 78),
(3, 'English', 72), (3, 'Math', 70), (3, 'Science', 74);
```

---

## 📆 One-to-Many: Products & Orders. (Files are attached in Github)

### Tables

```sql
CREATE TABLE products (
  product_id INT PRIMARY KEY,
  product_name VARCHAR(100),
  category TEXT,
  price NUMERIC(10,2),
  stock_quantity INT,
  is_available BOOLEAN,
  added_on DATE
);

CREATE TABLE orders (
  order_id INT PRIMARY KEY,
  product_id INT,
  quantity INT,
  order_date DATE,
  customer_name VARCHAR(50),
  payment_method VARCHAR(50),
  CONSTRAINT fk_product FOREIGN KEY (product_id)
  REFERENCES products(product_id) ON DELETE CASCADE
);
```

### Sample Queries

#### Q1. Show each order along with the product name and price

```sql
SELECT o.order_id, o.customer_name, p.product_name, p.price
FROM orders o
JOIN products p ON o.product_id = p.product_id;
```

#### Q2. Show all products even if they were never ordered

```sql
SELECT p.product_name, o.order_id
FROM products p
LEFT JOIN orders o ON p.product_id = o.product_id;
```

#### Q3. Show orders for only 'Electronics' category

```sql
SELECT o.order_id, p.product_name, p.category
FROM orders o
JOIN products p ON o.product_id = p.product_id
WHERE p.category = 'Electronics';
```

#### Q4. List all orders sorted by product price (high to low)

```sql
SELECT o.order_id, p.product_name, p.price
FROM orders o
JOIN products p ON o.product_id = p.product_id
ORDER BY p.price DESC;
```

#### Q5. Show number of orders placed for each product

```sql
SELECT p.product_name, COUNT(o.order_id) AS total_orders
FROM products p
LEFT JOIN orders o ON p.product_id = o.product_id
GROUP BY p.product_name;
```

#### Q6. Show total revenue earned per product

```sql
SELECT p.product_name, SUM(o.quantity * p.price) AS revenue
FROM products p
JOIN orders o ON p.product_id = o.product_id
GROUP BY p.product_name;
```

#### Q7. Show products where total order revenue > ₹2000

```sql
SELECT p.product_name, SUM(o.quantity * p.price) AS total_revenue
FROM products p
JOIN orders o ON p.product_id = o.product_id
GROUP BY p.product_name
HAVING SUM(o.quantity * p.price) > 2000;
```

#### Q8. Show unique customers who ordered 'Fitness' products

```sql
SELECT DISTINCT o.customer_name
FROM orders o
JOIN products p ON o.product_id = p.product_id
WHERE p.category = 'Fitness';
```

---

## 🌐 Many-to-Many: Students & Courses

### Tables & Sample Data

```sql
CREATE TABLE students (
  student_id INT PRIMARY KEY,
  student_name VARCHAR(100)
);

CREATE TABLE courses (
  course_id INT PRIMARY KEY,
  course_name VARCHAR(100)
);

CREATE TABLE student_courses (
  student_id INT,
  course_id INT,
  PRIMARY KEY (student_id, course_id),
  FOREIGN KEY (student_id) REFERENCES students(student_id),
  FOREIGN KEY (course_id) REFERENCES courses(course_id)
);

-- Sample Mapping
INSERT INTO student_courses (student_id, course_id) VALUES
(1, 101), (1, 102), (2, 101), (2, 103), (3, 102);
```

### Queries

#### Q1. Show student and course names

```sql
SELECT s.student_name, c.course_name
FROM student_courses sc
JOIN students s ON sc.student_id = s.student_id
JOIN courses c ON sc.course_id = c.course_id;
```

#### Q2. List all courses taken by 'Simran'

```sql
SELECT c.course_name
FROM student_courses sc
JOIN students s ON sc.student_id = s.student_id
JOIN courses c ON sc.course_id = c.course_id
WHERE s.student_name = 'Simran';
```

---

## 📄 Views

### View 1: Available Fitness Products

```sql
CREATE VIEW available_fitness_products AS
SELECT product_id, name, price, stock_quantity
FROM products
WHERE category = 'Fitness' AND is_available = TRUE;
```

### View 2: Low Stock Products

```sql
CREATE VIEW low_stock_products AS
SELECT name, category, stock_quantity
FROM products
WHERE stock_quantity < 30;
```

---

## ⚖️ Stored Procedure

### Add Product Procedure

```sql
CREATE PROCEDURE add_product(
    p_name VARCHAR,
    p_sku CHAR(8),
    p_price NUMERIC,
    p_qty INT,
    p_category TEXT
)
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO products(name, sku_code, price, stock_quantity, category)
    VALUES (p_name, p_sku, p_price, p_qty, p_category);

    RAISE NOTICE 'Product added successfully!';
END;
$$;
```


# 📘 SQL JOIN Cheat Sheet

## 🧠 Basic Tables
Assume:
- `TableA (a)`
- `TableB (b)`

---

## 🔥 1. INNER JOIN
👉 Only matching records

```sql
SELECT *
FROM TableA a
INNER JOIN TableB b
ON a.id = b.id;
```

---

## 🔥 2. LEFT JOIN (LEFT OUTER JOIN)
👉 All records from left + matching from right

```sql
SELECT *
FROM TableA a
LEFT JOIN TableB b
ON a.id = b.id;
```

---

## 🔥 3. RIGHT JOIN (RIGHT OUTER JOIN)
👉 All records from right + matching from left

```sql
SELECT *
FROM TableA a
RIGHT JOIN TableB b
ON a.id = b.id;
```

---

## 🔥 4. FULL JOIN (FULL OUTER JOIN)
👉 All records from both tables

```sql
SELECT *
FROM TableA a
FULL JOIN TableB b
ON a.id = b.id;
```

---

## 🔥 5. CROSS JOIN
👉 All combinations (Cartesian product)

```sql
SELECT *
FROM TableA a
CROSS JOIN TableB b;
```

---

## 🔥 6. SELF JOIN
👉 Table joined with itself

```sql
SELECT a.name AS employee,
       b.name AS manager
FROM Employee a
JOIN Employee b
ON a.manager_id = b.emp_id;
```

---

## 🔥 7. NATURAL JOIN (Rarely Used)
👉 Automatically joins columns with same names

```sql
SELECT *
FROM TableA
NATURAL JOIN TableB;
```

---

## 🎯 Memory Trick

| JOIN  | Meaning           |
|-------|------------------|
| INNER | Match only       |
| LEFT  | All left         |
| RIGHT | All right        |
| FULL  | Everything       |
| CROSS | All combinations |
| SELF  | Same table       |

---

## ⚡ Core Pattern (Most Important)

```sql
SELECT columns
FROM table1
JOIN table2
ON condition;
```

---

## 🚀 Tip
- Always use aliases (`a`, `b`) for clarity
- Always write `ON condition`
- Practice with real tables for better understanding


# 📘 SQL Window Functions Cheat Sheet

## 🧠 What is Window Function?

👉 Window function = perform calculation on a set of rows  
👉 WITHOUT grouping (unlike GROUP BY)

👉 Syntax:
```sql
FUNCTION() OVER (PARTITION BY column ORDER BY column)
```

---

## 🔥 1. ROW_NUMBER()

👉 Gives **unique number** to each row

```sql
SELECT name, salary,
ROW_NUMBER() OVER (ORDER BY salary DESC) AS row_num
FROM Employee;
```

✅ No duplicates  
✅ Always unique (1,2,3,4...)

---

## 🔥 2. RANK()

👉 Same rank for same values  
👉 Skips next rank

```sql
SELECT name, salary,
RANK() OVER (ORDER BY salary DESC) AS rank
FROM Employee;
```

📊 Example:
| Salary | Rank |
|--------|------|
| 100    | 1    |
| 100    | 1    |
| 90     | 3    |

---

## 🔥 3. DENSE_RANK()

👉 Same rank for same values  
👉 NO skipping

```sql
SELECT name, salary,
DENSE_RANK() OVER (ORDER BY salary DESC) AS dense_rank
FROM Employee;
```

📊 Example:
| Salary | Rank |
|--------|------|
| 100    | 1    |
| 100    | 1    |
| 90     | 2    |

---

## 🔥 4. LEAD()

👉 Get next row value

```sql
SELECT name, salary,
LEAD(salary) OVER (ORDER BY salary) AS next_salary
FROM Employee;
```

---

## 🔥 5. LAG()

👉 Get previous row value

```sql
SELECT name, salary,
LAG(salary) OVER (ORDER BY salary) AS prev_salary
FROM Employee;
```

---

## 🧩 PARTITION BY (Important)

👉 Works like GROUP BY but does NOT collapse rows

```sql
SELECT department, name, salary,
ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC) AS rn
FROM Employee;
```

👉 Separate ranking for each department

---

## 🎯 Memory Trick

| Function     | Meaning              |
|--------------|----------------------|
| ROW_NUMBER   | Unique number        |
| RANK         | Skip rank            |
| DENSE_RANK   | No skip              |
| LEAD         | Next row             |
| LAG          | Previous row         |

---

## ⚡ Interview Tips

- Use ROW_NUMBER → Top N problems  
- Use RANK → Competition ranking  
- Use DENSE_RANK → Continuous ranking  
- Use LEAD/LAG → Compare rows  

---

## 🚀 Example (Top 2 Salary)

```sql
SELECT *
FROM (
    SELECT name, salary,
    ROW_NUMBER() OVER (ORDER BY salary DESC) AS rn
    FROM Employee
) t
WHERE rn <= 2;
```


# 📘 SQL CTE (Common Table Expression) - WITH Clause

## 🧠 What is CTE?

👉 CTE = temporary result set  
👉 Defined using `WITH` keyword  
👉 Used to make query **readable & reusable**

---

## 🔥 Basic Syntax

```sql
WITH cte_name AS (
    SELECT columns
    FROM table
    WHERE condition
)
SELECT *
FROM cte_name;
```

---

## 🔥 Example 1 (Simple CTE)

```sql
WITH high_salary AS (
    SELECT name, salary
    FROM Employee
    WHERE salary > 50000
)
SELECT *
FROM high_salary;
```

---

## 🔥 Example 2 (CTE with JOIN)

```sql
WITH emp_dept AS (
    SELECT e.name, d.department
    FROM Employee e
    JOIN Department d
    ON e.dept_id = d.id
)
SELECT *
FROM emp_dept;
```

---

## 🔥 Example 3 (CTE with Window Function)

```sql
WITH ranked_emp AS (
    SELECT name, salary,
    ROW_NUMBER() OVER (ORDER BY salary DESC) AS rn
    FROM Employee
)
SELECT *
FROM ranked_emp
WHERE rn <= 3;
```

---

## 🔥 Multiple CTEs

```sql
WITH cte1 AS (
    SELECT * FROM TableA
),
cte2 AS (
    SELECT * FROM TableB
)
SELECT *
FROM cte1
JOIN cte2
ON cte1.id = cte2.id;
```

---

## 🔥 Recursive CTE (Important 🔥)

👉 Used for hierarchy (tree, manager, etc.)

```sql
WITH RECURSIVE emp_hierarchy AS (
    SELECT emp_id, name, manager_id
    FROM Employee
    WHERE manager_id IS NULL

    UNION ALL

    SELECT e.emp_id, e.name, e.manager_id
    FROM Employee e
    JOIN emp_hierarchy eh
    ON e.manager_id = eh.emp_id
)
SELECT *
FROM emp_hierarchy;
```

---

## 🎯 Why use CTE?

- Makes query **clean**
- Reusable logic
- Good for **complex queries**
- Better than subqueries (readability)

---

## ⚡ CTE vs Subquery

| Feature     | CTE         | Subquery     |
|------------|------------|--------------|
| Readability | ✅ High     | ❌ Low        |
| Reusable    | ✅ Yes      | ❌ No         |
| Complexity  | ✅ Easy     | ❌ Hard       |

---

## 🚀 Interview Tips

- Use CTE for **complex logic**
- Combine with **Window Functions**
- Use recursive CTE for **tree problems**
- Very common in SQL interviews 🔥

---

## 🧩 Memory Trick

👉 WITH → Define  
👉 SELECT → Use  

---

## ⚡ One-Line Definition

**CTE is a temporary named result set defined using WITH clause for simplifying complex queries.**

# 📘 SQL CASE Statement Cheat Sheet

## 🧠 What is CASE?

👉 CASE = conditional logic in SQL (like if-else)

---

## 🔥 Basic Syntax

```sql
SELECT column,
CASE
    WHEN condition1 THEN result1
    WHEN condition2 THEN result2
    ELSE result
END AS alias_name
FROM table;
```

---

## 🔥 Example 1 (Simple CASE)

```sql
SELECT name, salary,
CASE
    WHEN salary > 50000 THEN 'High'
    WHEN salary >= 30000 THEN 'Medium'
    ELSE 'Low'
END AS salary_category
FROM Employee;
```

---

## 🔥 Example 2 (CASE in WHERE)

```sql
SELECT *
FROM Employee
WHERE
CASE
    WHEN department = 'IT' THEN salary > 40000
    ELSE salary > 30000
END;
```

---

## 🔥 Example 3 (CASE in ORDER BY)

```sql
SELECT name, department
FROM Employee
ORDER BY
CASE
    WHEN department = 'IT' THEN 1
    WHEN department = 'HR' THEN 2
    ELSE 3
END;
```

---

## 🔥 Example 4 (CASE with Aggregate)

```sql
SELECT
SUM(CASE WHEN department = 'IT' THEN 1 ELSE 0 END) AS IT_Count,
SUM(CASE WHEN department = 'HR' THEN 1 ELSE 0 END) AS HR_Count
FROM Employee;
```

---

## 🔥 Example 5 (CASE with UPDATE)

```sql
UPDATE Employee
SET salary =
CASE
    WHEN department = 'IT' THEN salary * 1.10
    ELSE salary * 1.05
END;
```

---

## 🧩 Types of CASE

### 1. Simple CASE
```sql
CASE column
    WHEN value1 THEN result1
    WHEN value2 THEN result2
END
```

### 2. Searched CASE (Most Used)
```sql
CASE
    WHEN condition THEN result
END
```

---

## 🎯 Memory Trick

👉 CASE = IF-ELSE in SQL  

---

## ⚡ Important Points

- Must end with `END`
- `ELSE` is optional (default = NULL)
- Can be used in:
  - SELECT ✅
  - WHERE ✅
  - ORDER BY ✅
  - UPDATE ✅

---

## 🚀 Interview Tips

- Use CASE for **conditional columns**
- Combine with **SUM / COUNT** for analytics
- Very common in dashboards & reports

---

## ⚡ One-Line Definition

**CASE is used to apply conditional logic in SQL similar to if-else statements.**


# 📘 SQL Complex Query Building Cheat Sheet

## 🧠 What is Complex Query?

👉 Query that combines:
- JOIN
- CTE
- Window Functions
- CASE
- Aggregation

👉 Used in real-world analytics & interviews

---

## 🔥 Step-by-Step Approach (Most Important 🚀)

### ✅ Step 1: Understand Problem
- What output needed?
- Columns?
- Conditions?

---

### ✅ Step 2: Start with Base Query

```sql
SELECT *
FROM table;
```

---

### ✅ Step 3: Add JOIN (if multiple tables)

```sql
FROM Employee e
JOIN Department d
ON e.dept_id = d.id
```

---

### ✅ Step 4: Add Filtering (WHERE)

```sql
WHERE salary > 30000
```

---

### ✅ Step 5: Add Aggregation (GROUP BY)

```sql
SELECT department, COUNT(*)
FROM Employee
GROUP BY department;
```

---

### ✅ Step 6: Add Window Function (if needed)

```sql
ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC)
```

---

### ✅ Step 7: Use CTE for Clean Code

```sql
WITH temp AS (
    SELECT ...
)
SELECT * FROM temp;
```

---

### ✅ Step 8: Add CASE for Logic

```sql
CASE
    WHEN salary > 50000 THEN 'High'
    ELSE 'Low'
END
```

---

## 🔥 Full Example (Important 🔥)

👉 Problem: Top 2 highest salary employees from each department

```sql
WITH ranked_emp AS (
    SELECT e.name, d.department, e.salary,
    ROW_NUMBER() OVER (PARTITION BY d.department ORDER BY e.salary DESC) AS rn
    FROM Employee e
    JOIN Department d
    ON e.dept_id = d.id
)
SELECT name, department, salary
FROM ranked_emp
WHERE rn <= 2;
```

---

## 🔥 Example 2 (CASE + Aggregation)

👉 Count employees by salary category

```sql
SELECT
CASE
    WHEN salary > 50000 THEN 'High'
    WHEN salary >= 30000 THEN 'Medium'
    ELSE 'Low'
END AS category,
COUNT(*) AS total
FROM Employee
GROUP BY category;
```

---

## 🎯 Query Building Flow (Memory Trick)

👉 FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY

---

## ⚡ Golden Tips

- Break query using CTE
- Don’t write everything in one go
- Test step by step
- Use aliases (e, d, etc.)
- Combine concepts smartly

---

## 🚀 Interview Strategy

- Start simple
- Build layer by layer
- Explain your logic clearly
- Use CTE for readability

---

## 🧩 One-Line Definition

**Complex query is built by combining multiple SQL concepts step-by-step to solve real-world problems.**
