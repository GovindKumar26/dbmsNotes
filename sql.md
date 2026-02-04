# SQL (Structured Query Language) - Complete Guide

## SQL Query Execution Order

### 📝 Writing Order (Syntax Order)

This is the **order you MUST write** SQL clauses when creating a query:

```
1️⃣  SELECT      - Choose columns to display
2️⃣  FROM        - Specify table(s)
3️⃣  JOIN        - Join other tables (optional)
4️⃣  WHERE       - Filter rows (optional)
5️⃣  GROUP BY    - Group rows (optional)
6️⃣  HAVING      - Filter groups (optional)
7️⃣  ORDER BY    - Sort results (optional)
8️⃣  LIMIT       - Limit number of rows (optional)
```

**Example with all clauses:**
```sql
SELECT department, COUNT(*) AS emp_count, AVG(salary) AS avg_sal  -- 1. SELECT
FROM employees                                                      -- 2. FROM
INNER JOIN departments ON employees.dept_id = departments.id       -- 3. JOIN
WHERE is_active = TRUE                                             -- 4. WHERE
GROUP BY department                                                -- 5. GROUP BY
HAVING COUNT(*) > 5                                                -- 6. HAVING
ORDER BY avg_sal DESC                                              -- 7. ORDER BY
LIMIT 10;                                                          -- 8. LIMIT
```

**❌ Wrong Order (Syntax Error):**
```sql
-- Cannot write WHERE after GROUP BY
SELECT department, COUNT(*)
FROM employees
GROUP BY department
WHERE is_active = TRUE;  -- ERROR! WHERE must come before GROUP BY
```

**✅ Correct Order:**
```sql
SELECT department, COUNT(*)
FROM employees
WHERE is_active = TRUE   -- WHERE before GROUP BY
GROUP BY department;
```

---

### ⚙️ Logical Execution Order

This is the **order SQL internally processes** your query (different from writing order!):

```
1️⃣  FROM        - Load table(s)
2️⃣  JOIN        - Combine tables
3️⃣  WHERE       - Filter rows
4️⃣  GROUP BY    - Group rows
5️⃣  HAVING      - Filter groups
6️⃣  SELECT      - Choose/calculate columns
7️⃣  DISTINCT    - Remove duplicates
8️⃣  ORDER BY    - Sort results
9️⃣  LIMIT       - Limit rows returned
```

---

### 📊 Side-by-Side Comparison

```
WRITING ORDER          →          EXECUTION ORDER
(How you type it)                 (How SQL processes it)
─────────────────                 ─────────────────────
1. SELECT                         1. FROM
2. FROM                           2. JOIN
3. JOIN                           3. WHERE
4. WHERE                          4. GROUP BY
5. GROUP BY                       5. HAVING
6. HAVING                         6. SELECT         ← Middle!
7. ORDER BY                       7. DISTINCT
8. LIMIT                          8. ORDER BY
                                  9. LIMIT
```

**Key Insight:** Even though you write `SELECT` first, SQL executes it in the **middle** of the process!

---

### 🎯 Why This Matters

#### Example 1: Why Aliases Don't Work in WHERE

```sql
-- ❌ ERROR
SELECT salary * 12 AS annual_salary
FROM employees
WHERE annual_salary > 100000;  -- Fails!

-- Why? Execution order:
-- 1. FROM employees          ← Load table
-- 2. WHERE annual_salary...  ← Try to use alias (doesn't exist yet!)
-- 3. SELECT salary * 12...   ← Alias created here (too late!)
```

**✅ Solution:**
```sql
-- Use expression in WHERE
SELECT salary * 12 AS annual_salary
FROM employees
WHERE salary * 12 > 100000;  -- Works!

-- Or use subquery
SELECT * FROM (
    SELECT salary * 12 AS annual_salary
    FROM employees
) AS temp
WHERE annual_salary > 100000;  -- Works!
```

#### Example 2: Why Aliases WORK in ORDER BY

```sql
-- ✅ WORKS
SELECT salary * 12 AS annual_salary
FROM employees
ORDER BY annual_salary DESC;  -- Works!

-- Why? Execution order:
-- 1. FROM employees
-- 2. SELECT salary * 12 AS annual_salary  ← Alias created
-- 3. ORDER BY annual_salary               ← Alias available now!
```

---

### 📋 Complete Query Clause Reference

| Clause | Writing Position | Execution Position | Optional? | Purpose |
|--------|------------------|-------------------|-----------|---------|
| `SELECT` | 1st | 6th | Required | Choose columns |
| `FROM` | 2nd | 1st | Required | Specify source table |
| `JOIN` | 3rd | 2nd | Optional | Combine tables |
| `WHERE` | 4th | 3rd | Optional | Filter rows |
| `GROUP BY` | 5th | 4th | Optional | Group rows |
| `HAVING` | 6th | 5th | Optional | Filter groups |
| `ORDER BY` | 7th | 8th | Optional | Sort results |
| `LIMIT` | 8th | 9th | Optional | Limit rows |

---

### 🔄 Logical Order of SQL Query Execution

Understanding the **logical order** in which SQL processes a query is crucial for writing efficient queries and debugging.

---

### Detailed Execution Order

#### 1️⃣ **FROM** (and JOIN)
```sql
FROM employees e
INNER JOIN departments d ON e.department_id = d.id
```
- **First step**: Identify source tables
- Load data from tables
- Perform joins to create working dataset
- Creates a **virtual table** with all possible row combinations

---

#### 2️⃣ **WHERE**
```sql
WHERE e.salary > 50000 AND e.is_active = TRUE
```
- **Filter rows** before grouping
- Applied to individual rows
- Cannot use aggregate functions (COUNT, SUM, AVG)
- Cannot use column aliases from SELECT
- Reduces dataset size early (performance benefit)

**❌ Invalid:**
```sql
SELECT salary * 12 AS annual_salary
FROM employees
WHERE annual_salary > 100000;  -- ERROR: alias not available yet
```

**✅ Correct:**
```sql
SELECT salary * 12 AS annual_salary
FROM employees
WHERE salary * 12 > 100000;  -- Use expression directly
```

---

#### 3️⃣ **GROUP BY**
```sql
GROUP BY department, YEAR(hire_date)
```
- **Aggregate rows** into groups
- Groups rows with same values
- Each group becomes one row in result
- After this, can only reference:
  - Grouped columns
  - Aggregate functions (COUNT, SUM, AVG, MIN, MAX)

---

#### 4️⃣ **HAVING**
```sql
HAVING COUNT(*) > 5 AND AVG(salary) > 70000
```
- **Filter groups** (after GROUP BY)
- Applied to aggregated data
- Can use aggregate functions
- Cannot reference aliases from SELECT

**WHERE vs HAVING:**
```sql
SELECT department, AVG(salary) AS avg_sal
FROM employees
WHERE is_active = TRUE        -- Filter rows (before grouping)
GROUP BY department
HAVING AVG(salary) > 70000;   -- Filter groups (after grouping)
```

---

#### 5️⃣ **SELECT**
```sql
SELECT 
    department,
    COUNT(*) AS employee_count,
    AVG(salary) AS avg_salary
```
- **Choose columns** to return
- Apply calculations and functions
- Create column aliases
- Aliases are now available for ORDER BY

---

#### 6️⃣ **DISTINCT**
```sql
SELECT DISTINCT department
FROM employees;
```
- **Remove duplicate rows** from result set
- Applied after SELECT
- Compares all selected columns

---

#### 7️⃣ **ORDER BY**
```sql
ORDER BY avg_salary DESC, department ASC
```
- **Sort the final result** set
- Can use column aliases from SELECT
- Can reference columns not in SELECT
- Applied to final dataset

**✅ Can use alias:**
```sql
SELECT salary * 12 AS annual_salary
FROM employees
ORDER BY annual_salary DESC;  -- Valid: alias available now
```

---

#### 8️⃣ **LIMIT** / **OFFSET**
```sql
LIMIT 10 OFFSET 20
```
- **Restrict number of rows** returned
- Applied last
- Used for pagination
- OFFSET skips rows

---

### Complete Example with Execution Order

```sql
-- Query as written:
SELECT 
    department,
    COUNT(*) AS emp_count,
    AVG(salary) AS avg_salary
FROM employees
WHERE is_active = TRUE
GROUP BY department
HAVING COUNT(*) >= 5
ORDER BY avg_salary DESC
LIMIT 3;

-- Execution order:
-- Step 1: FROM employees
--         Load employees table
-- 
-- Step 2: WHERE is_active = TRUE
--         Filter: Keep only active employees
--         (Reduced from 100 to 80 rows)
--
-- Step 3: GROUP BY department
--         Group remaining 80 rows by department
--         (Creates 10 department groups)
--
-- Step 4: HAVING COUNT(*) >= 5
--         Filter groups: Keep departments with 5+ employees
--         (Reduced from 10 to 6 groups)
--
-- Step 5: SELECT department, COUNT(*), AVG(salary)
--         Calculate aggregates for each group
--         Create result columns
--
-- Step 6: (DISTINCT - not used in this query)
--
-- Step 7: ORDER BY avg_salary DESC
--         Sort 6 groups by average salary
--
-- Step 8: LIMIT 3
--         Return only top 3 rows
--         Final result: 3 rows
```

---

### Practical Implications

#### 1. **Column Aliases in WHERE vs ORDER BY**

```sql
-- ❌ ERROR: Cannot use alias in WHERE
SELECT salary * 12 AS annual_salary
FROM employees
WHERE annual_salary > 100000;  -- Fails: SELECT not executed yet

-- ✅ CORRECT: Use expression in WHERE
SELECT salary * 12 AS annual_salary
FROM employees
WHERE salary * 12 > 100000;

-- ✅ CORRECT: Use alias in ORDER BY
SELECT salary * 12 AS annual_salary
FROM employees
WHERE salary > 8333.33
ORDER BY annual_salary DESC;  -- Works: SELECT already executed
```

---

#### 2. **WHERE vs HAVING**

```sql
-- ❌ WRONG: Aggregate in WHERE
SELECT department, AVG(salary)
FROM employees
WHERE AVG(salary) > 70000      -- ERROR: Aggregates not available yet
GROUP BY department;

-- ✅ CORRECT: Aggregate in HAVING
SELECT department, AVG(salary)
FROM employees
GROUP BY department
HAVING AVG(salary) > 70000;    -- Works: After grouping

-- ✅ BEST: Filter early with WHERE, then HAVING
SELECT department, AVG(salary) AS avg_sal
FROM employees
WHERE is_active = TRUE         -- Filter rows early (performance)
GROUP BY department
HAVING AVG(salary) > 70000;    -- Filter groups after
```

---

#### 3. **Performance Optimization**

```sql
-- 🐌 SLOW: Filter after grouping
SELECT department, COUNT(*) AS emp_count
FROM employees
GROUP BY department
HAVING department IN ('IT', 'Sales');  -- Processes all departments first

-- ⚡ FAST: Filter before grouping
SELECT department, COUNT(*) AS emp_count
FROM employees
WHERE department IN ('IT', 'Sales')   -- Reduces data early
GROUP BY department;

-- Rule: Use WHERE to filter as early as possible
```

---

#### 4. **Subquery Execution**

```sql
SELECT name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);  -- Subquery runs first

-- Execution:
-- 1. Execute subquery: SELECT AVG(salary) FROM employees
--    Result: 65000
-- 2. Main query becomes: SELECT name, salary FROM employees WHERE salary > 65000
```

---

### Join Execution Order

```sql
SELECT *
FROM table1 t1
INNER JOIN table2 t2 ON t1.id = t2.t1_id
LEFT JOIN table3 t3 ON t2.id = t3.t2_id
WHERE t1.status = 'active';

-- Execution:
-- 1. FROM table1 t1
-- 2. INNER JOIN table2 (creates intermediate result)
-- 3. LEFT JOIN table3 (adds to intermediate result)
-- 4. WHERE t1.status = 'active' (filters final joined result)
```

**Join Order Matters:**
```sql
-- These produce different results:
A LEFT JOIN B        -- All A rows + matching B rows
A RIGHT JOIN B       -- All B rows + matching A rows
```

---

### Complete Execution Flow Diagram

```
┌──────────────────────────────────────────────────────┐
│                   SQL QUERY                          │
│ SELECT d.name, COUNT(*) AS cnt                       │
│ FROM departments d                                   │
│ LEFT JOIN employees e ON d.id = e.department_id     │
│ WHERE e.is_active = TRUE                             │
│ GROUP BY d.name                                      │
│ HAVING COUNT(*) > 5                                  │
│ ORDER BY cnt DESC                                    │
│ LIMIT 10                                             │
└──────────────────────────────────────────────────────┘
                          ↓
┌──────────────────────────────────────────────────────┐
│ Step 1: FROM departments d                           │
│         Load departments table                       │
└──────────────────────────────────────────────────────┘
                          ↓
┌──────────────────────────────────────────────────────┐
│ Step 2: LEFT JOIN employees e                        │
│         Join with employees table                    │
│         Result: Combined dataset                     │
└──────────────────────────────────────────────────────┘
                          ↓
┌──────────────────────────────────────────────────────┐
│ Step 3: WHERE e.is_active = TRUE                     │
│         Filter rows: Keep only active employees      │
│         Rows: 1000 → 800                             │
└──────────────────────────────────────────────────────┘
                          ↓
┌──────────────────────────────────────────────────────┐
│ Step 4: GROUP BY d.name                              │
│         Group by department name                     │
│         Rows: 800 → 15 groups                        │
└──────────────────────────────────────────────────────┘
                          ↓
┌──────────────────────────────────────────────────────┐
│ Step 5: HAVING COUNT(*) > 5                          │
│         Filter groups: Keep departments with 5+ emp  │
│         Groups: 15 → 8                               │
└──────────────────────────────────────────────────────┘
                          ↓
┌──────────────────────────────────────────────────────┐
│ Step 6: SELECT d.name, COUNT(*) AS cnt               │
│         Calculate COUNT for each group               │
│         Create result columns                        │
└──────────────────────────────────────────────────────┘
                          ↓
┌──────────────────────────────────────────────────────┐
│ Step 7: ORDER BY cnt DESC                            │
│         Sort by employee count (descending)          │
└──────────────────────────────────────────────────────┘
                          ↓
┌──────────────────────────────────────────────────────┐
│ Step 8: LIMIT 10                                     │
│         Return top 10 rows                           │
│         Final result: 8 rows (less than limit)       │
└──────────────────────────────────────────────────────┘
```

---

### Key Takeaways

1. ✅ **WHERE filters rows** (before grouping) → Use for individual row conditions
2. ✅ **HAVING filters groups** (after grouping) → Use for aggregate conditions
3. ✅ **SELECT executes in the middle** → Aliases not available in WHERE/GROUP BY/HAVING
4. ✅ **ORDER BY sees aliases** → Can use column aliases from SELECT
5. ✅ **Filter early for performance** → Use WHERE instead of HAVING when possible
6. ✅ **LIMIT runs last** → Applied to final sorted result

**Remember:** SQL is **declarative** (you say WHAT you want), but understanding the **execution order** helps you write better queries!

---

## Table of Contents
1. [Introduction to SQL](#introduction-to-sql)
2. [SQL Basics](#sql-basics)
3. [Data Types](#data-types)
4. [DDL - Data Definition Language](#ddl---data-definition-language)
5. [DML - Data Manipulation Language](#dml---data-manipulation-language)
6. [DQL - Data Query Language](#dql---data-query-language)
7. [DCL - Data Control Language](#dcl---data-control-language)
8. [TCL - Transaction Control Language](#tcl---transaction-control-language)
9. [SQL Constraints](#sql-constraints)
10. [SQL Joins](#sql-joins)
11. [SQL Functions](#sql-functions)
12. [Subqueries](#subqueries)
13. [Views](#views)
14. [Indexes](#indexes)
15. [Stored Procedures](#stored-procedures)
16. [Triggers](#triggers)
17. [Advanced SQL](#advanced-sql)

---

## Introduction to SQL

### What is SQL?

**SQL (Structured Query Language)** is a standard language for:
- 📊 Managing and manipulating relational databases
- 🔍 Querying data
- 🛠️ Creating and modifying database structures
- 🔐 Controlling access to data

**Key Points:**
- Developed in the 1970s at IBM
- Became ANSI standard in 1986, ISO standard in 1987
- Used by all major relational database systems
- Declarative language (you specify WHAT, not HOW)

---

### SQL Database Systems

Popular databases that use SQL:
- **MySQL** - Open source, widely used for web applications
- **PostgreSQL** - Advanced open source, powerful features
- **Oracle** - Enterprise-level, feature-rich
- **Microsoft SQL Server** - Windows ecosystem integration
- **SQLite** - Lightweight, embedded database
- **MariaDB** - MySQL fork, fully compatible

---

### SQL Categories

SQL commands are divided into 5 categories:

| Category | Full Name | Purpose | Commands |
|----------|-----------|---------|----------|
| **DDL** | Data Definition Language | Define database structure | CREATE, ALTER, DROP, TRUNCATE |
| **DML** | Data Manipulation Language | Manipulate data | INSERT, UPDATE, DELETE |
| **DQL** | Data Query Language | Query data | SELECT |
| **DCL** | Data Control Language | Control access | GRANT, REVOKE |
| **TCL** | Transaction Control Language | Manage transactions | COMMIT, ROLLBACK, SAVEPOINT |

---

## SQL Basics

### SQL Syntax Rules

1. **Case Insensitivity**: SQL keywords are NOT case-sensitive
   ```sql
   SELECT * FROM users;  -- Same as
   select * from users;  -- Same as
   SeLeCt * FrOm UsErS;  -- Same as
   ```
   **Convention**: Use UPPERCASE for keywords, lowercase for table/column names

2. **Semicolon**: Statements end with semicolon (`;`)
   ```sql
   SELECT * FROM users;
   INSERT INTO users (name) VALUES ('Alice');
   ```

3. **Comments**:
   ```sql
   -- Single line comment
   
   /* Multi-line
      comment */
   
   SELECT * FROM users; -- Inline comment
   ```

4. **Whitespace**: Ignored (use for readability)
   ```sql
   -- All valid:
   SELECT * FROM users;
   
   SELECT *
   FROM users;
   
   SELECT
       *
   FROM
       users;
   ```

---

### Database Operations

#### Create Database
```sql
CREATE DATABASE company_db;

-- With character set
CREATE DATABASE company_db
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
```

#### Use Database
```sql
USE company_db;
```

#### Show Databases
```sql
SHOW DATABASES;

-- Output:
-- +--------------------+
-- | Database           |
-- +--------------------+
-- | company_db         |
-- | information_schema |
-- | mysql              |
-- +--------------------+
```

#### Drop Database
```sql
DROP DATABASE company_db;

-- Safe drop (no error if not exists)
DROP DATABASE IF EXISTS company_db;
```

---

## Data Types

### Numeric Types

#### Integer Types

| Type | Bytes | Min Value | Max Value | Use Case |
|------|-------|-----------|-----------|----------|
| `TINYINT` | 1 | -128 | 127 | Age, small counts |
| `SMALLINT` | 2 | -32,768 | 32,767 | Medium counts |
| `MEDIUMINT` | 3 | -8,388,608 | 8,388,607 | Larger counts |
| `INT` | 4 | -2.1B | 2.1B | General purpose |
| `BIGINT` | 8 | -9.2E18 | 9.2E18 | Very large numbers |

**Unsigned**: Add `UNSIGNED` to double positive range
```sql
age TINYINT UNSIGNED,  -- Range: 0 to 255
```

#### Decimal Types

```sql
-- DECIMAL(precision, scale)
-- precision = total digits
-- scale = digits after decimal

salary DECIMAL(10, 2),  -- Max: 99999999.99
price DECIMAL(6, 2),    -- Max: 9999.99
```

**Other decimal types:**
- `FLOAT` - 4 bytes, approximate (7 decimal digits precision)
- `DOUBLE` - 8 bytes, approximate (15 decimal digits precision)

**⚠️ Important:** Use `DECIMAL` for money (exact), `FLOAT`/`DOUBLE` for scientific data

---

### String Types

#### Fixed vs Variable Length

```sql
-- CHAR(n) - Fixed length (faster, wastes space)
country_code CHAR(2),        -- Always 2 chars: 'US', 'UK'
status CHAR(1),              -- 'A' or 'I'

-- VARCHAR(n) - Variable length (flexible, saves space)
name VARCHAR(100),           -- Up to 100 chars
email VARCHAR(255),          -- Up to 255 chars
```

#### Text Types

```sql
-- For longer text
description TEXT,            -- Up to 65,535 chars
article MEDIUMTEXT,          -- Up to 16MB
biography LONGTEXT,          -- Up to 4GB
```

**Comparison:**
| Type | Max Length | Use Case |
|------|------------|----------|
| `VARCHAR(255)` | 255 chars | Names, emails |
| `TEXT` | 65,535 chars | Comments, descriptions |
| `MEDIUMTEXT` | 16MB | Articles, posts |
| `LONGTEXT` | 4GB | Books, large documents |

---

### Date and Time Types

```sql
-- DATE - YYYY-MM-DD
birth_date DATE,             -- '1990-05-15'

-- TIME - HH:MM:SS
work_start TIME,             -- '09:00:00'

-- DATETIME - YYYY-MM-DD HH:MM:SS
created_at DATETIME,         -- '2025-11-13 14:30:00'

-- TIMESTAMP - Like DATETIME but timezone-aware
updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

-- YEAR - YYYY
graduation_year YEAR,        -- 2025
```

**DATETIME vs TIMESTAMP:**
- `DATETIME`: 1000-01-01 to 9999-12-31, no timezone
- `TIMESTAMP`: 1970-01-01 to 2038-01-19, uses timezone
- Use `TIMESTAMP` for automatic tracking (created_at, updated_at)

---

### Other Types

```sql
-- BOOLEAN (stored as TINYINT: 0=false, 1=true)
is_active BOOLEAN,           -- or BOOL
is_verified BOOL DEFAULT FALSE,

-- ENUM - Choose one from list
status ENUM('pending', 'approved', 'rejected'),
gender ENUM('M', 'F', 'Other'),

-- SET - Choose multiple from list
permissions SET('read', 'write', 'delete'),
-- Can store: 'read', 'read,write', 'read,write,delete'

-- JSON (MySQL 5.7+, PostgreSQL 9.2+)
metadata JSON,
settings JSON,
```

---

## DDL - Data Definition Language

### CREATE TABLE

#### Basic Syntax
```sql
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE,
    age INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### Complete Example
```sql
CREATE TABLE employees (
    -- Primary key with auto-increment
    employee_id INT PRIMARY KEY AUTO_INCREMENT, 
    
    -- Basic info
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    phone VARCHAR(20),
    
    -- Employment details
    hire_date DATE NOT NULL,
    salary DECIMAL(10, 2) DEFAULT 50000.00,
    department VARCHAR(50) DEFAULT 'General',
    
    -- Status
    is_active BOOLEAN DEFAULT TRUE,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    -- Constraints
    CHECK (salary > 0),
    CHECK (age >= 18)
);
```

#### Create Table From Another Table
```sql
-- Copy structure and data
CREATE TABLE employees_backup AS
SELECT * FROM employees;

-- Copy structure only
CREATE TABLE employees_template AS
SELECT * FROM employees WHERE 1=0;
```

---

### ALTER TABLE

#### Add Column
```sql
ALTER TABLE employees
ADD COLUMN middle_name VARCHAR(50);

-- Add with constraint
ALTER TABLE employees
ADD COLUMN manager_id INT,
ADD FOREIGN KEY (manager_id) REFERENCES employees(employee_id);
```

#### Modify Column
```sql
-- Change data type
ALTER TABLE employees
MODIFY COLUMN salary DECIMAL(12, 2);

-- Change column definition
ALTER TABLE employees
CHANGE COLUMN phone phone_number VARCHAR(15);
```

#### Drop Column
```sql
ALTER TABLE employees
DROP COLUMN middle_name;
```

#### Rename Table
```sql
ALTER TABLE employees
RENAME TO staff;

-- or
RENAME TABLE staff TO employees;
```

#### Add/Drop Constraints
```sql
-- Add primary key
ALTER TABLE employees
ADD PRIMARY KEY (employee_id);

-- Add foreign key
ALTER TABLE employees
ADD CONSTRAINT fk_department
FOREIGN KEY (department_id) REFERENCES departments(id);

-- Drop foreign key
ALTER TABLE employees
DROP FOREIGN KEY fk_department;

-- Add unique constraint
ALTER TABLE employees
ADD UNIQUE (email);

-- Drop index
ALTER TABLE employees
DROP INDEX email;
```

---

### DROP TABLE

```sql
-- Drop table
DROP TABLE employees;

-- Safe drop (no error if not exists)
DROP TABLE IF EXISTS employees;

-- Drop multiple tables
DROP TABLE employees, departments, projects;
```

---

### TRUNCATE TABLE

```sql
-- Remove all rows (faster than DELETE, resets AUTO_INCREMENT)
TRUNCATE TABLE employees;
```

**TRUNCATE vs DELETE:**
| Feature | TRUNCATE | DELETE |
|---------|----------|--------|
| Speed | Fast | Slower |
| WHERE clause | No | Yes |
| Rollback | Cannot rollback (some DBs) | Can rollback |
| Triggers | Doesn't fire triggers | Fires triggers |
| Auto-increment | Resets to 1 | Doesn't reset |

---

## DML - Data Manipulation Language

### INSERT

#### Insert Single Row
```sql
INSERT INTO employees (first_name, last_name, email, salary)
VALUES ('John', 'Doe', 'john@example.com', 75000);
```

#### Insert Multiple Rows
```sql
INSERT INTO employees (first_name, last_name, email, salary)
VALUES 
    ('Alice', 'Smith', 'alice@example.com', 80000),
    ('Bob', 'Johnson', 'bob@example.com', 70000),
    ('Carol', 'Williams', 'carol@example.com', 85000);
```

#### Insert with All Columns (No Column List)
```sql
-- Must provide values for ALL columns in order
INSERT INTO employees
VALUES (NULL, 'John', 'Doe', 'john@example.com', '555-1234', 
        '2025-01-15', 75000, 'IT', TRUE, NOW(), NOW());
```

#### Insert from SELECT
```sql
INSERT INTO employees_backup
SELECT * FROM employees
WHERE department = 'IT';
```

#### Insert or Update (ON DUPLICATE KEY)
```sql
-- MySQL
INSERT INTO employees (email, first_name, last_name)
VALUES ('john@example.com', 'John', 'Doe')
ON DUPLICATE KEY UPDATE
    first_name = VALUES(first_name),
    last_name = VALUES(last_name);

-- PostgreSQL
INSERT INTO employees (email, first_name, last_name)
VALUES ('john@example.com', 'John', 'Doe')
ON CONFLICT (email) DO UPDATE SET
    first_name = EXCLUDED.first_name,
    last_name = EXCLUDED.last_name;
```

---

### UPDATE

#### Update Single Column
```sql
UPDATE employees
SET salary = 80000
WHERE employee_id = 1;
```

#### Update Multiple Columns
```sql
UPDATE employees
SET 
    salary = 85000,
    department = 'Engineering',
    updated_at = NOW()
WHERE employee_id = 1;
```

#### Update with Calculation
```sql
-- Give 10% raise to all employees
UPDATE employees
SET salary = salary * 1.10;

-- Give 5% raise to IT department
UPDATE employees
SET salary = salary * 1.05
WHERE department = 'IT';
```

#### Update from Another Table
```sql
-- Update salary based on another table
UPDATE employees e
INNER JOIN salary_adjustments sa ON e.employee_id = sa.employee_id
SET e.salary = e.salary + sa.adjustment_amount;
```

#### Update with CASE
```sql
UPDATE employees
SET salary = CASE
    WHEN department = 'IT' THEN salary * 1.10
    WHEN department = 'Sales' THEN salary * 1.15
    WHEN department = 'HR' THEN salary * 1.05
    ELSE salary
END;
```

---

### DELETE

#### Delete Specific Rows
```sql
DELETE FROM employees
WHERE employee_id = 1;
```

#### Delete with Condition
```sql
-- Delete inactive employees
DELETE FROM employees
WHERE is_active = FALSE;

-- Delete employees hired before 2020
DELETE FROM employees
WHERE hire_date < '2020-01-01';
```

#### Delete All Rows
```sql
-- Delete all (slow, can rollback)
DELETE FROM employees;

-- Faster alternative (cannot rollback easily)
TRUNCATE TABLE employees;
```

#### Delete with JOIN
```sql
-- Delete employees in closed departments
DELETE e
FROM employees e
INNER JOIN departments d ON e.department_id = d.id
WHERE d.status = 'closed';
```

---

## DQL - Data Query Language

### SELECT - Basic

#### Select All Columns
```sql
SELECT * FROM employees;
```

#### Select Specific Columns
```sql
SELECT first_name, last_name, email
FROM employees;
```

#### Select with Alias
```sql
SELECT 
    first_name AS 'First Name',
    last_name AS 'Last Name',
    salary AS 'Annual Salary'
FROM employees;

-- Column alias without AS
SELECT 
    first_name fname,
    last_name lname
FROM employees;

-- Table alias
SELECT e.first_name, e.last_name
FROM employees AS e;
```

#### Select with Calculations
```sql
SELECT 
    first_name,
    salary,
    salary * 12 AS annual_salary,
    salary * 0.20 AS tax
FROM employees;
```

#### Select DISTINCT
```sql
-- Get unique departments
SELECT DISTINCT department
FROM employees;

-- Get unique combinations
SELECT DISTINCT department, salary
FROM employees;
```

---

### WHERE Clause

#### Basic Conditions
```sql
-- Equal to
SELECT * FROM employees WHERE department = 'IT';

-- Not equal to
SELECT * FROM employees WHERE department != 'IT';
-- or
SELECT * FROM employees WHERE department <> 'IT';

-- Greater than
SELECT * FROM employees WHERE salary > 70000;

-- Less than or equal
SELECT * FROM employees WHERE age <= 30;
```

#### Multiple Conditions

```sql
-- AND
SELECT * FROM employees
WHERE department = 'IT' AND salary > 70000;

-- OR
SELECT * FROM employees
WHERE department = 'IT' OR department = 'Sales';

-- Combined
SELECT * FROM employees
WHERE (department = 'IT' OR department = 'Sales')
  AND salary > 70000;
```

#### BETWEEN
```sql
SELECT * FROM employees
WHERE salary BETWEEN 60000 AND 80000;

-- Same as:
SELECT * FROM employees
WHERE salary >= 60000 AND salary <= 80000;

-- Date range
SELECT * FROM employees
WHERE hire_date BETWEEN '2020-01-01' AND '2025-12-31';
```

#### IN
```sql
SELECT * FROM employees
WHERE department IN ('IT', 'Sales', 'Marketing');

-- Same as:
SELECT * FROM employees
WHERE department = 'IT' 
   OR department = 'Sales' 
   OR department = 'Marketing';

-- NOT IN
SELECT * FROM employees
WHERE department NOT IN ('IT', 'Sales');
```

#### LIKE (Pattern Matching)
```sql
-- Starts with 'A'
SELECT * FROM employees
WHERE first_name LIKE 'A%';

-- Ends with 'son'
SELECT * FROM employees
WHERE last_name LIKE '%son';

-- Contains 'an'
SELECT * FROM employees
WHERE first_name LIKE '%an%';

-- Second letter is 'o'
SELECT * FROM employees
WHERE first_name LIKE '_o%';

-- Exactly 5 characters
SELECT * FROM employees
WHERE first_name LIKE '_____';
```

**Wildcards:**
- `%` - Matches any sequence of characters
- `_` - Matches exactly one character

#### IS NULL / IS NOT NULL
```sql
-- Find employees without phone number
SELECT * FROM employees
WHERE phone IS NULL;

-- Find employees with phone number
SELECT * FROM employees
WHERE phone IS NOT NULL;

-- ⚠️ Cannot use = or != with NULL
-- Wrong: WHERE phone = NULL
-- Correct: WHERE phone IS NULL
```

---

### ORDER BY

#### Sort Ascending (Default)
```sql
SELECT * FROM employees
ORDER BY salary;

-- Explicit ASC
SELECT * FROM employees
ORDER BY salary ASC;
```

#### Sort Descending
```sql
SELECT * FROM employees
ORDER BY salary DESC;
```

#### Multiple Columns
```sql
-- Sort by department, then by salary (highest first)
SELECT * FROM employees
ORDER BY department ASC, salary DESC;
```

#### Sort by Expression
```sql
SELECT first_name, last_name, salary
FROM employees
ORDER BY salary * 12 DESC;  -- Annual salary
```

#### Sort by Column Position
```sql
-- Order by 3rd column (salary)
SELECT first_name, last_name, salary
FROM employees
ORDER BY 3 DESC;
```

---

### LIMIT and OFFSET

#### LIMIT (Get First N Rows)
```sql
-- Get top 5 highest paid employees
SELECT * FROM employees
ORDER BY salary DESC
LIMIT 5;
```

#### LIMIT with OFFSET
```sql
-- Skip first 10, get next 5 (pagination)
SELECT * FROM employees
ORDER BY employee_id
LIMIT 5 OFFSET 10;

-- Alternative syntax (MySQL)
SELECT * FROM employees
ORDER BY employee_id
LIMIT 10, 5;  -- LIMIT offset, count
```

#### Pagination Example
```sql
-- Page 1 (rows 1-10)
SELECT * FROM employees LIMIT 10 OFFSET 0;

-- Page 2 (rows 11-20)
SELECT * FROM employees LIMIT 10 OFFSET 10;

-- Page 3 (rows 21-30)
SELECT * FROM employees LIMIT 10 OFFSET 20;

-- Formula: OFFSET = (page_number - 1) * page_size
```

---

### GROUP BY

#### Basic Grouping
```sql
-- Count employees by department
SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department;

-- Output:
-- +--------------+----------------+
-- | department   | employee_count |
-- +--------------+----------------+
-- | IT           |             15 |
-- | Sales        |             10 |
-- | HR           |              5 |
-- +--------------+----------------+
```

#### Multiple Aggregate Functions
```sql
SELECT 
    department,
    COUNT(*) AS total_employees,
    AVG(salary) AS avg_salary,
    MIN(salary) AS min_salary,
    MAX(salary) AS max_salary,
    SUM(salary) AS total_salary
FROM employees
GROUP BY department;
```

#### Group by Multiple Columns
```sql
SELECT 
    department,
    YEAR(hire_date) AS hire_year,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department, YEAR(hire_date);
```

---

### HAVING

**HAVING** filters groups (use with GROUP BY)
**WHERE** filters rows (before grouping)

```sql
-- Find departments with more than 10 employees
SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department
HAVING COUNT(*) > 10;

-- WHERE before grouping, HAVING after
SELECT department, AVG(salary) AS avg_salary
FROM employees
WHERE is_active = TRUE          -- Filter rows first
GROUP BY department
HAVING AVG(salary) > 70000;     -- Filter groups after
```

**Execution Order:**
```
1. FROM
2. WHERE    ← Filter rows
3. GROUP BY ← Group rows
4. HAVING   ← Filter groups
5. SELECT   ← Choose columns
6. ORDER BY ← Sort results
7. LIMIT    ← Limit results
```

---

## SQL Constraints

### PRIMARY KEY

```sql
-- Single column primary key
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100)
);

-- Alternative syntax
CREATE TABLE users (
    id INT AUTO_INCREMENT,
    name VARCHAR(100),
    PRIMARY KEY (id)
);

-- Composite primary key (multiple columns)
CREATE TABLE order_items (
    order_id INT,
    product_id INT,
    quantity INT,
    PRIMARY KEY (order_id, product_id)
);
```

---

### FOREIGN KEY

```sql
CREATE TABLE departments (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100)
);

CREATE TABLE employees (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    department_id INT,
    
    -- Foreign key constraint
    FOREIGN KEY (department_id) REFERENCES departments(id)
);

-- With ON DELETE and ON UPDATE options
CREATE TABLE employees (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    department_id INT,
    
    FOREIGN KEY (department_id) REFERENCES departments(id)
        ON DELETE CASCADE      -- Delete employee if department deleted
        ON UPDATE CASCADE      -- Update employee if department id changes
);
```

**Foreign Key Actions:**
| Action | Effect |
|--------|--------|
| `CASCADE` | Delete/update child rows when parent deleted/updated |
| `SET NULL` | Set child foreign key to NULL |
| `RESTRICT` | Prevent parent deletion if children exist (default) |
| `NO ACTION` | Same as RESTRICT |
| `SET DEFAULT` | Set to default value |

```sql
-- Examples of different actions
FOREIGN KEY (department_id) REFERENCES departments(id)
    ON DELETE CASCADE      -- If dept deleted, delete employees
    
FOREIGN KEY (manager_id) REFERENCES employees(id)
    ON DELETE SET NULL     -- If manager deleted, set manager_id to NULL
    
FOREIGN KEY (company_id) REFERENCES companies(id)
    ON DELETE RESTRICT     -- Cannot delete company if employees exist
```

---

### UNIQUE

```sql
-- Single column unique
CREATE TABLE users (
    id INT PRIMARY KEY,
    email VARCHAR(255) UNIQUE,
    username VARCHAR(50) UNIQUE
);

-- Named unique constraint
CREATE TABLE users (
    id INT PRIMARY KEY,
    email VARCHAR(255),
    CONSTRAINT uq_email UNIQUE (email)
);

-- Composite unique (combination must be unique)
CREATE TABLE enrollments (
    student_id INT,
    course_id INT,
    UNIQUE (student_id, course_id)  -- Same student can't enroll in same course twice
);
```

---

### NOT NULL

```sql
CREATE TABLE employees (
    id INT PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(255) NOT NULL,
    phone VARCHAR(20)  -- Can be NULL
);
```

---

### DEFAULT

```sql
CREATE TABLE employees (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    status VARCHAR(20) DEFAULT 'active',
    salary DECIMAL(10,2) DEFAULT 50000.00,
    hire_date DATE DEFAULT (CURRENT_DATE),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

### CHECK

```sql
CREATE TABLE employees (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    age INT CHECK (age >= 18),
    salary DECIMAL(10,2) CHECK (salary > 0),
    email VARCHAR(255) CHECK (email LIKE '%@%'),
    
    -- Named check constraint
    CONSTRAINT chk_age_range CHECK (age BETWEEN 18 AND 65)
);

-- Multiple conditions
CREATE TABLE products (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    price DECIMAL(10,2),
    discount_price DECIMAL(10,2),
    
    CHECK (price > 0),
    CHECK (discount_price < price OR discount_price IS NULL)
);
```

---

### AUTO_INCREMENT

```sql
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100)
);

-- Start from specific number
ALTER TABLE users AUTO_INCREMENT = 1000;

-- Insert without specifying id
INSERT INTO users (name) VALUES ('Alice');  -- id = 1
INSERT INTO users (name) VALUES ('Bob');    -- id = 2
```

---

## SQL Joins

### Sample Tables

```sql
-- Employees table
CREATE TABLE employees (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    department_id INT,
    salary DECIMAL(10,2)
);

INSERT INTO employees VALUES
(1, 'Alice', 1, 70000),
(2, 'Bob', 2, 80000),
(3, 'Carol', 1, 75000),
(4, 'David', NULL, 65000),  -- No department
(5, 'Eve', 3, 90000);

-- Departments table
CREATE TABLE departments (
    id INT PRIMARY KEY,
    name VARCHAR(100)
);

INSERT INTO departments VALUES
(1, 'IT'),
(2, 'Sales'),
(3, 'HR'),
(4, 'Marketing');  -- No employees
```

---

### INNER JOIN

Returns only matching rows from both tables.

```sql
SELECT 
    e.name AS employee_name,
    d.name AS department_name,
    e.salary
FROM employees e
INNER JOIN departments d ON e.department_id = d.id;

-- Output:
-- +---------------+-----------------+--------+
-- | employee_name | department_name | salary |
-- +---------------+-----------------+--------+
-- | Alice         | IT              |  70000 |
-- | Bob           | Sales           |  80000 |
-- | Carol         | IT              |  75000 |
-- | Eve           | HR              |  90000 |
-- +---------------+-----------------+--------+
-- David (no dept) and Marketing (no employees) not included
```

**Visual:**
```
Employees         Departments
┌──────┐         ┌──────┐
│ A  1 │ ──────→ │ 1 IT │
│ B  2 │ ──────→ │ 2 Sales│
│ C  1 │ ──────→ │ 1 IT │
│ D NULL│         │ 4 Marketing│
│ E  3 │ ──────→ │ 3 HR │
└──────┘         └──────┘
         INNER JOIN
         Only matches
```

---

### LEFT JOIN (LEFT OUTER JOIN)

Returns all rows from left table, matching rows from right table.

```sql
SELECT 
    e.name AS employee_name,
    d.name AS department_name,
    e.salary
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id;

-- Output:
-- +---------------+-----------------+--------+
-- | employee_name | department_name | salary |
-- +---------------+-----------------+--------+
-- | Alice         | IT              |  70000 |
-- | Bob           | Sales           |  80000 |
-- | Carol         | IT              |  75000 |
-- | David         | NULL            |  65000 |  ← Included even though no dept
-- | Eve           | HR              |  90000 |
-- +---------------+-----------------+--------+
```

**Visual:**
```
Employees         Departments
┌──────┐         ┌──────┐
│ A  1 │ ──────→ │ 1 IT │
│ B  2 │ ──────→ │ 2 Sales│
│ C  1 │ ──────→ │ 1 IT │
│ D NULL│ ─────X  │ 4 Marketing│
│ E  3 │ ──────→ │ 3 HR │
└──────┘         └──────┘
       LEFT JOIN
     All from left + matches
```

**Find employees without department:**
```sql
SELECT e.*
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id
WHERE d.id IS NULL;
```

---

### RIGHT JOIN (RIGHT OUTER JOIN)

Returns all rows from right table, matching rows from left table.

```sql
SELECT 
    e.name AS employee_name,
    d.name AS department_name
FROM employees e
RIGHT JOIN departments d ON e.department_id = d.id;

-- Output:
-- +---------------+-----------------+
-- | employee_name | department_name |
-- +---------------+-----------------+
-- | Alice         | IT              |
-- | Carol         | IT              |
-- | Bob           | Sales           |
-- | Eve           | HR              |
-- | NULL          | Marketing       |  ← Included even though no employees
-- +---------------+-----------------+
```

**Find departments without employees:**
```sql
SELECT d.*
FROM employees e
RIGHT JOIN departments d ON e.department_id = d.id
WHERE e.id IS NULL;
```

---

### FULL OUTER JOIN

Returns all rows from both tables (union of LEFT and RIGHT JOIN).

```sql
-- MySQL doesn't support FULL OUTER JOIN directly
-- Workaround: UNION of LEFT and RIGHT JOIN

SELECT 
    e.name AS employee_name,
    d.name AS department_name
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id

UNION

SELECT 
    e.name AS employee_name,
    d.name AS department_name
FROM employees e
RIGHT JOIN departments d ON e.department_id = d.id;

-- PostgreSQL supports FULL OUTER JOIN:
SELECT 
    e.name AS employee_name,
    d.name AS department_name
FROM employees e
FULL OUTER JOIN departments d ON e.department_id = d.id;
```

---

### CROSS JOIN

Cartesian product (every row from table1 combined with every row from table2).

```sql
SELECT 
    e.name AS employee_name,
    d.name AS department_name
FROM employees e
CROSS JOIN departments d;

-- If 5 employees and 4 departments: 5 × 4 = 20 rows
```

**Use case:** Generate all combinations
```sql
-- All possible shirt sizes and colors
SELECT s.size, c.color
FROM sizes s
CROSS JOIN colors c;
```

---

### SELF JOIN

Join table with itself.

```sql
-- Find employees and their managers
CREATE TABLE employees (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    manager_id INT
);

SELECT 
    e.name AS employee,
    m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;

-- Output:
-- +----------+---------+
-- | employee | manager |
-- +----------+---------+
-- | Alice    | Bob     |
-- | Bob      | NULL    |  (CEO has no manager)
-- | Carol    | Bob     |
-- +----------+---------+
```

**Find employees in same department:**
```sql
SELECT 
    e1.name AS employee1,
    e2.name AS employee2,
    e1.department_id
FROM employees e1
INNER JOIN employees e2 ON e1.department_id = e2.department_id
WHERE e1.id < e2.id;  -- Avoid duplicates (Alice-Bob same as Bob-Alice)
```

---

### Multiple Joins

```sql
-- Join 3 tables
SELECT 
    e.name AS employee,
    d.name AS department,
    p.name AS project
FROM employees e
INNER JOIN departments d ON e.department_id = d.id
INNER JOIN projects p ON e.id = p.employee_id;

-- Mix different join types
SELECT 
    e.name AS employee,
    d.name AS department,
    p.name AS project
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id
LEFT JOIN projects p ON e.id = p.employee_id;
```

---

## SQL Functions

### Aggregate Functions

#### COUNT
```sql
-- Count all rows
SELECT COUNT(*) FROM employees;

-- Count non-NULL values
SELECT COUNT(phone) FROM employees;

-- Count distinct
SELECT COUNT(DISTINCT department) FROM employees;

-- Count with condition
SELECT COUNT(*) FROM employees WHERE salary > 70000;
```

#### SUM
```sql
-- Total salary
SELECT SUM(salary) FROM employees;

-- Sum by department
SELECT department, SUM(salary) AS total_salary
FROM employees
GROUP BY department;
```

#### AVG
```sql
-- Average salary
SELECT AVG(salary) FROM employees;

-- Average by department
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department;

-- Average of specific values
SELECT AVG(salary) FROM employees WHERE department = 'IT';
```

#### MIN and MAX
```sql
-- Minimum and maximum salary
SELECT MIN(salary), MAX(salary) FROM employees;

-- Oldest and newest hire dates
SELECT MIN(hire_date), MAX(hire_date) FROM employees;

-- By department
SELECT 
    department,
    MIN(salary) AS min_salary,
    MAX(salary) AS max_salary
FROM employees
GROUP BY department;
```

---

### String Functions

#### CONCAT
```sql
-- Concatenate strings
SELECT CONCAT(first_name, ' ', last_name) AS full_name
FROM employees;

-- With NULL handling
SELECT CONCAT_WS(' ', first_name, middle_name, last_name) AS full_name
FROM employees;
-- CONCAT_WS ignores NULL values
```

#### SUBSTRING
```sql
-- Get first 3 characters
SELECT SUBSTRING(name, 1, 3) FROM employees;

-- From position 5 to end
SELECT SUBSTRING(email, 5) FROM employees;

-- Extract domain from email
SELECT SUBSTRING(email, POSITION('@' IN email) + 1) AS domain
FROM employees;
```

#### UPPER and LOWER
```sql
-- Convert to uppercase
SELECT UPPER(first_name) FROM employees;

-- Convert to lowercase
SELECT LOWER(email) FROM employees;
```

#### LENGTH
```sql
-- String length
SELECT name, LENGTH(name) AS name_length
FROM employees;

-- Find long names
SELECT * FROM employees
WHERE LENGTH(name) > 10;
```

#### TRIM, LTRIM, RTRIM
```sql
-- Remove spaces from both sides
SELECT TRIM('  Hello  ');  -- 'Hello'

-- Remove from left
SELECT LTRIM('  Hello');   -- 'Hello'

-- Remove from right
SELECT RTRIM('Hello  ');   -- 'Hello'

-- Remove specific character
SELECT TRIM('x' FROM 'xxxHelloxxx');  -- 'Hello'
```

#### REPLACE
```sql
-- Replace substring
SELECT REPLACE(email, '@gmail.com', '@company.com')
FROM employees;

-- Remove characters
SELECT REPLACE(phone, '-', '') AS clean_phone
FROM employees;
```

---

### Numeric Functions

#### ROUND, CEILING, FLOOR
```sql
-- Round to nearest integer
SELECT ROUND(salary / 12, 2) AS monthly_salary
FROM employees;

-- Round up
SELECT CEILING(price) FROM products;  -- 10.1 → 11

-- Round down
SELECT FLOOR(price) FROM products;    -- 10.9 → 10
```

#### ABS
```sql
-- Absolute value
SELECT ABS(-100);  -- 100
SELECT ABS(balance) FROM accounts;
```

#### POWER, SQRT
```sql
-- Power
SELECT POWER(2, 3);  -- 2³ = 8

-- Square root
SELECT SQRT(16);     -- 4
```

#### MOD
```sql
-- Modulo (remainder)
SELECT MOD(10, 3);   -- 1

-- Find even numbers
SELECT * FROM employees
WHERE MOD(id, 2) = 0;
```

---

### Date Functions

#### CURRENT_DATE, CURRENT_TIME, NOW
```sql
-- Current date
SELECT CURRENT_DATE;   -- 2025-11-13

-- Current time
SELECT CURRENT_TIME;   -- 14:30:45

-- Current date and time
SELECT NOW();          -- 2025-11-13 14:30:45
```

#### DATE_ADD, DATE_SUB
```sql
-- Add 7 days
SELECT DATE_ADD(CURRENT_DATE, INTERVAL 7 DAY);

-- Add 1 month
SELECT DATE_ADD(hire_date, INTERVAL 1 MONTH)
FROM employees;

-- Subtract 1 year
SELECT DATE_SUB(CURRENT_DATE, INTERVAL 1 YEAR);
```

#### DATEDIFF
```sql
-- Days between dates
SELECT DATEDIFF(CURRENT_DATE, hire_date) AS days_employed
FROM employees;

-- Years of service
SELECT 
    name,
    DATEDIFF(CURRENT_DATE, hire_date) / 365 AS years_employed
FROM employees;
```

#### DATE_FORMAT
```sql
-- Format date
SELECT DATE_FORMAT(NOW(), '%Y-%m-%d');           -- 2025-11-13
SELECT DATE_FORMAT(NOW(), '%M %d, %Y');          -- November 13, 2025
SELECT DATE_FORMAT(NOW(), '%W, %M %d, %Y');      -- Wednesday, November 13, 2025
SELECT DATE_FORMAT(NOW(), '%h:%i %p');           -- 02:30 PM

-- Common formats:
-- %Y = 4-digit year (2025)
-- %y = 2-digit year (25)
-- %M = Month name (November)
-- %m = Month number (11)
-- %d = Day (13)
-- %W = Weekday name (Wednesday)
-- %H = Hour 24h (14)
-- %h = Hour 12h (02)
-- %i = Minutes (30)
-- %s = Seconds (45)
-- %p = AM/PM
```

#### EXTRACT
```sql
-- Extract year
SELECT EXTRACT(YEAR FROM hire_date) AS hire_year
FROM employees;

-- Extract month
SELECT EXTRACT(MONTH FROM hire_date) AS hire_month
FROM employees;

-- Group by year
SELECT 
    EXTRACT(YEAR FROM hire_date) AS year,
    COUNT(*) AS hires
FROM employees
GROUP BY EXTRACT(YEAR FROM hire_date);
```

---

### Conditional Functions

#### IF
```sql
-- MySQL
SELECT 
    name,
    salary,
    IF(salary > 70000, 'High', 'Low') AS salary_level
FROM employees;
```

#### CASE
```sql
-- Simple CASE
SELECT 
    name,
    salary,
    CASE
        WHEN salary > 90000 THEN 'Very High'
        WHEN salary > 70000 THEN 'High'
        WHEN salary > 50000 THEN 'Medium'
        ELSE 'Low'
    END AS salary_category
FROM employees;

-- CASE with multiple conditions
SELECT 
    name,
    CASE
        WHEN salary > 80000 AND department = 'IT' THEN 'Senior Developer'
        WHEN salary > 60000 AND department = 'IT' THEN 'Developer'
        WHEN department = 'Sales' THEN 'Sales Representative'
        ELSE 'Employee'
    END AS position
FROM employees;
```

#### COALESCE
```sql
-- Return first non-NULL value
SELECT 
    name,
    COALESCE(phone, email, 'No contact') AS contact
FROM employees;

-- Default value for NULL
SELECT 
    name,
    COALESCE(middle_name, 'N/A') AS middle_name
FROM employees;
```

#### NULLIF
```sql
-- Return NULL if values are equal
SELECT NULLIF(10, 10);  -- NULL
SELECT NULLIF(10, 20);  -- 10

-- Avoid division by zero
SELECT 
    total_sales / NULLIF(num_orders, 0) AS avg_order_value
FROM sales_summary;
```

---

## Subqueries

### Subquery in WHERE

```sql
-- Find employees earning more than average
SELECT * FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);

-- Employees in IT department
SELECT * FROM employees
WHERE department_id = (SELECT id FROM departments WHERE name = 'IT');

-- With IN (multiple values)
SELECT * FROM employees
WHERE department_id IN (
    SELECT id FROM departments 
    WHERE name IN ('IT', 'Sales')
);
```

---

### Subquery in SELECT

```sql
-- Show salary difference from average
SELECT 
    name,
    salary,
    (SELECT AVG(salary) FROM employees) AS avg_salary,
    salary - (SELECT AVG(salary) FROM employees) AS difference
FROM employees;

-- Count departments
SELECT 
    name,
    (SELECT COUNT(*) FROM departments) AS total_departments
FROM employees;
```

---

### Subquery in FROM (Derived Table)

```sql
-- Query on aggregated data
SELECT dept, max_salary
FROM (
    SELECT 
        department AS dept,
        MAX(salary) AS max_salary
    FROM employees
    GROUP BY department
) AS dept_salaries
WHERE max_salary > 80000;

-- Multiple levels
SELECT AVG(dept_avg) AS company_avg
FROM (
    SELECT department, AVG(salary) AS dept_avg
    FROM employees
    GROUP BY department
) AS department_averages;
```

---

### Correlated Subquery

Subquery references outer query.

```sql
-- Find employees earning more than their department average
SELECT e1.name, e1.salary, e1.department
FROM employees e1
WHERE salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department = e1.department
);

-- Find departments with above-average employee count
SELECT d.name
FROM departments d
WHERE (
    SELECT COUNT(*)
    FROM employees e
    WHERE e.department_id = d.id
) > (
    SELECT COUNT(*) / (SELECT COUNT(*) FROM departments)
    FROM employees
);
```

---

### EXISTS and NOT EXISTS

```sql
-- Departments with employees
SELECT d.name
FROM departments d
WHERE EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.department_id = d.id
);

-- Departments without employees
SELECT d.name
FROM departments d
WHERE NOT EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.department_id = d.id
);

-- Employees with projects
SELECT e.name
FROM employees e
WHERE EXISTS (
    SELECT 1
    FROM projects p
    WHERE p.employee_id = e.id
);
```

---

### ALL and ANY

```sql
-- Salary greater than ALL employees in Sales
SELECT * FROM employees
WHERE salary > ALL (
    SELECT salary
    FROM employees
    WHERE department = 'Sales'
);

-- Salary greater than ANY employee in Sales
SELECT * FROM employees
WHERE salary > ANY (
    SELECT salary
    FROM employees
    WHERE department = 'Sales'
);

-- Same as:
SELECT * FROM employees
WHERE salary > (SELECT MIN(salary) FROM employees WHERE department = 'Sales');
```

---

## Views

### Create View

```sql
-- Simple view
CREATE VIEW active_employees AS
SELECT id, name, email, salary
FROM employees
WHERE is_active = TRUE;

-- Use view like a table
SELECT * FROM active_employees;
```

#### Complex View
```sql
CREATE VIEW employee_details AS
SELECT 
    e.id,
    e.name,
    e.salary,
    d.name AS department,
    m.name AS manager
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id
LEFT JOIN employees m ON e.manager_id = m.id;

-- Query the view
SELECT * FROM employee_details
WHERE salary > 70000;
```

---

### Update View

```sql
-- Replace view
CREATE OR REPLACE VIEW active_employees AS
SELECT id, name, email, salary, department
FROM employees
WHERE is_active = TRUE;

-- Alter view (some databases)
ALTER VIEW active_employees AS
SELECT id, name, email
FROM employees
WHERE is_active = TRUE;
```

---

### Drop View

```sql
DROP VIEW active_employees;

-- Safe drop
DROP VIEW IF EXISTS active_employees;
```

---

### Updateable Views

Some views allow INSERT, UPDATE, DELETE.

**Requirements:**
- No DISTINCT, GROUP BY, HAVING
- No aggregate functions
- No UNION
- FROM clause has only one table

```sql
-- Updateable view
CREATE VIEW it_employees AS
SELECT id, name, email, salary
FROM employees
WHERE department = 'IT';

-- Can update through view
UPDATE it_employees
SET salary = salary * 1.10
WHERE id = 1;

-- Data is updated in base table (employees)
```

---

## Indexes

### What is an Index?

**Index** = Data structure that improves query performance
- Like a book index: quickly find pages without reading entire book
- Speeds up SELECT queries
- Slows down INSERT, UPDATE, DELETE (index must be updated)

---

### Create Index

```sql
-- Single column index
CREATE INDEX idx_email ON employees(email);

-- Multiple column index (composite)
CREATE INDEX idx_dept_salary ON employees(department, salary);

-- Unique index
CREATE UNIQUE INDEX idx_email_unique ON employees(email);
```

---

### Show Indexes

```sql
-- MySQL
SHOW INDEXES FROM employees;

-- PostgreSQL
\d employees
```

---

### Drop Index

```sql
-- MySQL
DROP INDEX idx_email ON employees;

-- PostgreSQL
DROP INDEX idx_email;
```

---

### When to Use Indexes

✅ **Create index when:**
- Column frequently used in WHERE
- Column used in JOIN
- Column used in ORDER BY
- Column has many unique values (high cardinality)
- Table is large

❌ **Don't create index when:**
- Table is small
- Column frequently updated
- Column has few unique values (low cardinality)
  - Example: gender (M/F), boolean columns

```sql
-- Good: Email is unique, used in WHERE
CREATE INDEX idx_email ON employees(email);

-- Good: Often filter by department
CREATE INDEX idx_department ON employees(department);

-- Bad: Few unique values
-- Don't create index on gender, is_active
```

---

## Stored Procedures

### Create Procedure

```sql
-- MySQL
DELIMITER //

CREATE PROCEDURE GetEmployeesByDept(IN dept_name VARCHAR(100))
BEGIN
    SELECT * FROM employees e
    INNER JOIN departments d ON e.department_id = d.id
    WHERE d.name = dept_name;
END //

DELIMITER ;

-- Call procedure
CALL GetEmployeesByDept('IT');
```

#### Procedure with OUT Parameter

```sql
DELIMITER //

CREATE PROCEDURE GetEmployeeCount(
    IN dept_name VARCHAR(100),
    OUT emp_count INT
)
BEGIN
    SELECT COUNT(*) INTO emp_count
    FROM employees e
    INNER JOIN departments d ON e.department_id = d.id
    WHERE d.name = dept_name;
END //

DELIMITER ;

-- Call with OUT parameter
CALL GetEmployeeCount('IT', @count);
SELECT @count;
```

---

### Drop Procedure

```sql
DROP PROCEDURE IF EXISTS GetEmployeesByDept;
```

---

## Triggers

### What is a Trigger?

**Trigger** = Automatic action executed when event occurs on table
- Events: INSERT, UPDATE, DELETE
- Timing: BEFORE or AFTER event

---

### Create Trigger

#### BEFORE INSERT Trigger
```sql
-- Auto-set created_at timestamp
DELIMITER //

CREATE TRIGGER before_employee_insert
BEFORE INSERT ON employees
FOR EACH ROW
BEGIN
    SET NEW.created_at = NOW();
END //

DELIMITER ;
```

#### AFTER UPDATE Trigger
```sql
-- Log salary changes
CREATE TABLE salary_changes (
    id INT PRIMARY KEY AUTO_INCREMENT,
    employee_id INT,
    old_salary DECIMAL(10,2),
    new_salary DECIMAL(10,2),
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

DELIMITER //

CREATE TRIGGER after_salary_update
AFTER UPDATE ON employees
FOR EACH ROW
BEGIN
    IF OLD.salary != NEW.salary THEN
        INSERT INTO salary_changes (employee_id, old_salary, new_salary)
        VALUES (OLD.id, OLD.salary, NEW.salary);
    END IF;
END //

DELIMITER ;
```

#### BEFORE DELETE Trigger
```sql
-- Prevent deletion of active employees
DELIMITER //

CREATE TRIGGER before_employee_delete
BEFORE DELETE ON employees
FOR EACH ROW
BEGIN
    IF OLD.is_active = TRUE THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Cannot delete active employee';
    END IF;
END //

DELIMITER ;
```

---

### Show Triggers

```sql
SHOW TRIGGERS;

-- From specific table
SHOW TRIGGERS FROM employees;
```

---

### Drop Trigger

```sql
DROP TRIGGER IF EXISTS before_employee_insert;
```

---

## Advanced SQL

### Window Functions (Analytic Functions)

#### ROW_NUMBER
```sql
-- Assign row number
SELECT 
    name,
    salary,
    ROW_NUMBER() OVER (ORDER BY salary DESC) AS salary_rank
FROM employees;

-- Row number per department
SELECT 
    name,
    department,
    salary,
    ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC) AS dept_rank
FROM employees;
```

#### RANK and DENSE_RANK
```sql
-- RANK: Gaps after ties (1, 2, 2, 4)
-- DENSE_RANK: No gaps (1, 2, 2, 3)

SELECT 
    name,
    salary,
    RANK() OVER (ORDER BY salary DESC) AS salary_rank,
    DENSE_RANK() OVER (ORDER BY salary DESC) AS dense_rank
FROM employees;
```

#### LAG and LEAD
```sql
-- Compare with previous row (LAG)
SELECT 
    name,
    salary,
    LAG(salary) OVER (ORDER BY salary) AS prev_salary,
    salary - LAG(salary) OVER (ORDER BY salary) AS difference
FROM employees;

-- Compare with next row (LEAD)
SELECT 
    name,
    salary,
    LEAD(salary) OVER (ORDER BY salary) AS next_salary
FROM employees;
```

---

### Common Table Expressions (CTE)

```sql
-- WITH clause
WITH high_earners AS (
    SELECT * FROM employees
    WHERE salary > 80000
)
SELECT * FROM high_earners
WHERE department = 'IT';

-- Multiple CTEs
WITH 
dept_avg AS (
    SELECT department, AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department
),
company_avg AS (
    SELECT AVG(salary) AS avg_salary
    FROM employees
)
SELECT d.department, d.avg_salary, c.avg_salary AS company_avg
FROM dept_avg d
CROSS JOIN company_avg c
WHERE d.avg_salary > c.avg_salary;
```

#### Recursive CTE
```sql
-- Employee hierarchy (org chart)
WITH RECURSIVE emp_hierarchy AS (
    -- Anchor: Start with CEO (no manager)
    SELECT id, name, manager_id, 1 AS level
    FROM employees
    WHERE manager_id IS NULL
    
    UNION ALL
    
    -- Recursive: Get subordinates
    SELECT e.id, e.name, e.manager_id, eh.level + 1
    FROM employees e
    INNER JOIN emp_hierarchy eh ON e.manager_id = eh.id
)
SELECT * FROM emp_hierarchy
ORDER BY level, name;
```

---

### UNION, UNION ALL, INTERSECT, EXCEPT

#### UNION (Remove Duplicates)
```sql
-- Combine two result sets
SELECT name FROM employees WHERE department = 'IT'
UNION
SELECT name FROM employees WHERE salary > 80000;
```

#### UNION ALL (Keep Duplicates)
```sql
-- Faster than UNION (no duplicate removal)
SELECT name FROM employees WHERE department = 'IT'
UNION ALL
SELECT name FROM employees WHERE salary > 80000;
```

#### INTERSECT (Common Rows)
```sql
-- PostgreSQL, SQL Server
SELECT name FROM employees WHERE department = 'IT'
INTERSECT
SELECT name FROM employees WHERE salary > 80000;

-- MySQL workaround (no INTERSECT):
SELECT DISTINCT name FROM employees
WHERE department = 'IT' AND salary > 80000;
```

#### EXCEPT (Difference)
```sql
-- PostgreSQL, SQL Server
SELECT name FROM employees WHERE department = 'IT'
EXCEPT
SELECT name FROM employees WHERE salary > 80000;

-- MySQL workaround (no EXCEPT):
SELECT name FROM employees WHERE department = 'IT'
AND name NOT IN (SELECT name FROM employees WHERE salary > 80000);
```

---

### Pivot and Unpivot

#### Pivot (Rows to Columns)
```sql
-- Count employees by department and year
SELECT 
    department,
    SUM(CASE WHEN YEAR(hire_date) = 2023 THEN 1 ELSE 0 END) AS '2023',
    SUM(CASE WHEN YEAR(hire_date) = 2024 THEN 1 ELSE 0 END) AS '2024',
    SUM(CASE WHEN YEAR(hire_date) = 2025 THEN 1 ELSE 0 END) AS '2025'
FROM employees
GROUP BY department;
```

---

### ACID Properties

**ACID** ensures reliable transactions:

1. **Atomicity**: All or nothing
   ```sql
   BEGIN TRANSACTION;
   UPDATE accounts SET balance = balance - 100 WHERE id = 1;
   UPDATE accounts SET balance = balance + 100 WHERE id = 2;
   COMMIT;  -- Both succeed or both fail
   ```

2. **Consistency**: Database rules maintained
   ```sql
   -- Check constraint ensures rules
   CHECK (balance >= 0)
   ```

3. **Isolation**: Transactions don't interfere
   ```sql
   SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
   ```

4. **Durability**: Committed changes persist
   ```sql
   COMMIT;  -- Changes saved to disk
   ```

---

### Transaction Isolation Levels

```sql
-- Read Uncommitted (lowest isolation, dirty reads possible)
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;

-- Read Committed (default in most databases)
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- Repeatable Read (default in MySQL)
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

-- Serializable (highest isolation, slowest)
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

---

## Best Practices

### 1. Query Optimization

✅ **Do:**
- Use specific columns instead of `SELECT *`
- Use indexes on frequently queried columns
- Use `LIMIT` to restrict result set
- Use `EXPLAIN` to analyze query performance

```sql
-- Good
SELECT id, name, email FROM users WHERE email = 'test@example.com';

-- Bad
SELECT * FROM users WHERE email = 'test@example.com';
```

❌ **Avoid:**
- `SELECT *` (retrieves unnecessary data)
- Functions on indexed columns in WHERE (disables index)
- `OR` in WHERE (use `IN` instead)
- `LIKE '%keyword%'` (full table scan)

```sql
-- Bad: Function on indexed column
SELECT * FROM employees WHERE YEAR(hire_date) = 2025;

-- Good: Use range
SELECT * FROM employees 
WHERE hire_date >= '2025-01-01' AND hire_date < '2026-01-01';
```

---

### 2. Naming Conventions

✅ **Tables:**
- Plural nouns: `employees`, `departments`, `orders`
- Lowercase with underscores: `order_items`, `user_profiles`

✅ **Columns:**
- Descriptive names: `first_name`, `created_at`, `is_active`
- Avoid abbreviations: `description` not `desc`
- Boolean prefix: `is_`, `has_`, `can_`

✅ **Primary Keys:**
- `id` or `table_name_id`: `id`, `employee_id`

✅ **Foreign Keys:**
- Reference table + `_id`: `department_id`, `user_id`

---

### 3. Security

✅ **Use prepared statements** (prevent SQL injection)
```python
# Python example
cursor.execute("SELECT * FROM users WHERE email = %s", (email,))

# NOT this:
cursor.execute(f"SELECT * FROM users WHERE email = '{email}'")
```

✅ **Principle of least privilege**
```sql
-- Grant only needed permissions
GRANT SELECT ON database.table TO 'user'@'localhost';

-- NOT this:
GRANT ALL PRIVILEGES ON *.* TO 'user'@'localhost';
```

---

## Common SQL Interview Questions

### 1. Find Nth Highest Salary

```sql
-- 2nd highest salary
SELECT MAX(salary) FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);

-- Using LIMIT OFFSET
SELECT salary FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;  -- OFFSET 1 = 2nd row

-- Using window function
SELECT DISTINCT salary
FROM (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rank
    FROM employees
) AS ranked
WHERE rank = 2;
```

---

### 2. Find Duplicate Records

```sql
-- Find duplicate emails
SELECT email, COUNT(*) AS count
FROM users
GROUP BY email
HAVING COUNT(*) > 1;

-- Get actual duplicate rows
SELECT * FROM users
WHERE email IN (
    SELECT email FROM users
    GROUP BY email
    HAVING COUNT(*) > 1
);
```

---

### 3. Delete Duplicate Records

```sql
-- Keep one, delete others
DELETE e1 FROM employees e1
INNER JOIN employees e2
WHERE e1.id > e2.id
  AND e1.email = e2.email;
```

---

### 4. Find Employees Without Department

```sql
-- Using LEFT JOIN
SELECT e.*
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id
WHERE d.id IS NULL;

-- Using NOT IN
SELECT * FROM employees
WHERE department_id NOT IN (SELECT id FROM departments);

-- Using NOT EXISTS
SELECT * FROM employees e
WHERE NOT EXISTS (
    SELECT 1 FROM departments d
    WHERE d.id = e.department_id
);
```

---

### 5. Find Employees Earning More Than Manager

```sql
SELECT e.name AS employee, m.name AS manager
FROM employees e
INNER JOIN employees m ON e.manager_id = m.id
WHERE e.salary > m.salary;
```

---

## Key Takeaways

1. **SQL is declarative**: You specify WHAT you want, not HOW to get it
2. **Master the basics**: SELECT, WHERE, JOIN, GROUP BY are 90% of queries
3. **Use indexes wisely**: Speed up reads, slow down writes
4. **Normalize your data**: Reduce redundancy, improve integrity
5. **Always use prepared statements**: Prevent SQL injection
6. **Test your queries**: Use EXPLAIN to understand performance
7. **Think in sets**: SQL operates on sets of data, not individual rows
8. **Practice, practice, practice**: SQL mastery comes from experience

---

**Remember:** The best way to learn SQL is to write queries. Start with simple SELECT statements and gradually work up to complex joins and subqueries. Use sample databases like `sakila` or `world` to practice!

🎯 **Happy Querying!**
