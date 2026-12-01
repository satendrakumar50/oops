# Advanced SQL Concepts -- Complete Notes

**Database dialect:** MySQL 8.0+\
**Topics:** Subqueries, Nested Queries, CTEs, UNION, CASE, Window
Functions, ROW_NUMBER, RANK, DENSE_RANK, PARTITION BY, LAG, LEAD,
FIRST_VALUE, and window frames.

------------------------------------------------------------------------

## 1. Sample Database

The examples use these tables.

### Employee

    id name       salary   department_id   manager_id
  ---- -------- -------- --------------- ------------
     1 Rahul       50000             101         NULL
     2 Amit        60000             101            1
     3 Priya       70000             102            1
     4 Neha        80000             102            3
     5 Karan       45000             103            1
     6 Sneha       90000             101            2
     7 Rohan       60000             103            5
     8 Anjali      75000             102            3

### Department

    department_id department_name
  --------------- -----------------
              101 IT
              102 HR
              103 Finance

The total salary is **530,000**, and the average salary is **66,250**.

------------------------------------------------------------------------

# 2. Subqueries

## What is a subquery?

A subquery is a SQL query written inside another SQL query. The inner
query provides a result that the outer query uses.

### General syntax

``` sql
SELECT column_name
FROM table_name
WHERE column_name = (
    SELECT column_name
    FROM another_table
    WHERE condition
);
```

### Example 1: Employees earning more than the company average

``` sql
SELECT name, salary
FROM Employee
WHERE salary > (
    SELECT AVG(salary)
    FROM Employee
);
```

The inner query calculates the average salary (66,250). The outer query
returns employees whose salaries exceed that value.

Expected employees: Priya, Neha, Sneha, and Anjali.

### Example 2: Employees working in the IT department

``` sql
SELECT name, salary
FROM Employee
WHERE department_id = (
    SELECT department_id
    FROM Department
    WHERE department_name = 'IT'
);
```

The inner query returns department ID `101`. The outer query finds
employees in that department.

## 2.1 Types of subqueries

### A. Single-row subquery

Returns one row (often one value).

``` sql
SELECT name, salary
FROM Employee
WHERE salary > (
    SELECT AVG(salary)
    FROM Employee
);
```

Common comparison operators include `=`, `>`, `<`, `>=`, `<=`, and `<>`.

### B. Multiple-row subquery

Returns multiple rows. Use operators such as `IN`, `NOT IN`, `ANY`,
`ALL`, or `EXISTS`, depending on the requirement.

``` sql
SELECT name, department_id
FROM Employee
WHERE department_id IN (
    SELECT department_id
    FROM Employee
    WHERE salary > 75000
);
```

This finds employees whose department has at least one employee earning
more than 75,000.

**NULL caution:** `NOT IN` can behave unexpectedly if the subquery
returns `NULL`. `NOT EXISTS` is often safer for anti-matching queries.

### C. Multiple-column subquery

Returns more than one column. The outer comparison must have a
compatible number of columns.

``` sql
SELECT *
FROM Employee
WHERE (department_id, salary) IN (
    SELECT department_id, MAX(salary)
    FROM Employee
    GROUP BY department_id
);
```

This returns the highest-paid employee (or tied employees) in each
department.

### D. Correlated subquery

A correlated subquery refers to a column from the outer query.

Example: employees earning more than the average salary of their own
department.

``` sql
SELECT e1.name, e1.salary, e1.department_id
FROM Employee AS e1
WHERE e1.salary > (
    SELECT AVG(e2.salary)
    FROM Employee AS e2
    WHERE e2.department_id = e1.department_id
);
```

Conceptually, the inner query calculates the average for the department
of the current outer employee. The optimizer may transform how the
database executes it.

------------------------------------------------------------------------

# 3. Nested Queries

A nested query is a query containing another query. In everyday SQL
usage, *nested query* and *subquery* are often used interchangeably.

### Example: Employees earning more than the average salary of the IT department

``` sql
SELECT name, salary
FROM Employee
WHERE salary > (
    SELECT AVG(salary)
    FROM Employee
    WHERE department_id = (
        SELECT department_id
        FROM Department
        WHERE department_name = 'IT'
    )
);
```

There are three query levels:

1.  Innermost query: finds the IT department ID.
2.  Middle query: calculates the average IT salary.
3.  Outer query: finds employees earning more than that average.

Use nested queries when one query's result is needed by another. For
complicated logic, a CTE can make the query easier to read.

------------------------------------------------------------------------

# 4. CTEs (Common Table Expressions)

A CTE is a named result set defined with `WITH`. It can be referenced by
the main statement and exists only for that statement.

### General syntax

``` sql
WITH cte_name AS (
    SELECT column1, column2
    FROM table_name
    WHERE condition
)
SELECT *
FROM cte_name;
```

### Example 1: Employees earning more than the company average

``` sql
WITH AverageSalary AS (
    SELECT AVG(salary) AS avg_salary
    FROM Employee
)
SELECT e.name, e.salary
FROM Employee AS e
CROSS JOIN AverageSalary AS a
WHERE e.salary > a.avg_salary;
```

The CTE calculates the average once as a named result set. The main
query compares each employee's salary with it.

### Example 2: Highest-paid employee(s) in each department

``` sql
WITH DepartmentSalary AS (
    SELECT
        department_id,
        MAX(salary) AS max_salary
    FROM Employee
    GROUP BY department_id
)
SELECT
    e.name,
    e.salary,
    e.department_id
FROM Employee AS e
JOIN DepartmentSalary AS d
    ON e.department_id = d.department_id
   AND e.salary = d.max_salary;
```

This returns all employees tied for the maximum salary in their
department.

### Multiple CTEs

Separate CTE definitions with commas.

``` sql
WITH DepartmentAverage AS (
    SELECT
        department_id,
        AVG(salary) AS avg_salary
    FROM Employee
    GROUP BY department_id
),
HighSalaryEmployees AS (
    SELECT
        e.name,
        e.salary,
        e.department_id
    FROM Employee AS e
    JOIN DepartmentAverage AS d
        ON e.department_id = d.department_id
    WHERE e.salary > d.avg_salary
)
SELECT *
FROM HighSalaryEmployees;
```

### Recursive CTE

A recursive CTE refers to itself. It is useful for hierarchies, trees,
and sequences.

Example: generate numbers from 1 through 5.

``` sql
WITH RECURSIVE Numbers AS (
    SELECT 1 AS num

    UNION ALL

    SELECT num + 1
    FROM Numbers
    WHERE num < 5
)
SELECT *
FROM Numbers;
```

How it works:

1.  The anchor query produces `1`.
2.  The recursive query adds one to the previous result.
3.  It continues until the recursive condition no longer produces
    another row.

A CTE is not necessarily stored as a physical or in-memory table.
Materialization and optimization depend on the database engine.

------------------------------------------------------------------------

# 5. UNION and UNION ALL

Both combine the results of multiple `SELECT` statements vertically (by
adding rows).

## UNION

`UNION` removes duplicate result rows.

``` sql
SELECT name FROM CurrentEmployees
UNION
SELECT name FROM FormerEmployees;
```

If both tables contain `Priya`, the combined result contains `Priya`
once.

## UNION ALL

`UNION ALL` keeps duplicate rows.

``` sql
SELECT name FROM CurrentEmployees
UNION ALL
SELECT name FROM FormerEmployees;
```

If both tables contain `Priya`, the combined result contains both
occurrences.

## Difference

  -----------------------------------------------------------------------
  UNION                               UNION ALL
  ----------------------------------- -----------------------------------
  Removes duplicate rows              Keeps duplicate rows

  Performs duplicate elimination      Does not perform duplicate
                                      elimination

  Often requires more processing      Often faster when duplicates should
                                      be retained
  -----------------------------------------------------------------------

### Rules

1.  Each `SELECT` must return the same number of columns.
2.  Corresponding columns must have compatible data types.
3.  Result column names are generally taken from the first `SELECT`.
4.  Put a final `ORDER BY` after the last query.

``` sql
SELECT name FROM CurrentEmployees
UNION ALL
SELECT name FROM FormerEmployees
ORDER BY name;
```

**Remember:** `JOIN` combines columns from related tables; `UNION`
combines rows from compatible query results.

------------------------------------------------------------------------

# 6. CASE Statements

`CASE` adds conditional logic to SQL. It is similar to
`if / else if / else` in Java.

### General syntax

``` sql
CASE
    WHEN condition1 THEN result1
    WHEN condition2 THEN result2
    ELSE default_result
END
```

Conditions are checked from top to bottom. The result for the first
matching condition is returned. If no condition matches and there is no
`ELSE`, the result is `NULL`.

## Example 1: Categorize employees by salary

``` sql
SELECT
    name,
    salary,
    CASE
        WHEN salary >= 80000 THEN 'High Salary'
        WHEN salary >= 60000 THEN 'Medium Salary'
        ELSE 'Low Salary'
    END AS salary_category
FROM Employee;
```

Order matters: the first matching condition wins.

## Example 2: Map department IDs to department names

This is a simple `CASE` expression.

``` sql
SELECT
    name,
    CASE department_id
        WHEN 101 THEN 'IT'
        WHEN 102 THEN 'HR'
        WHEN 103 THEN 'Finance'
        ELSE 'Unknown'
    END AS department_name
FROM Employee;
```

## Example 3: Conditional UPDATE

``` sql
UPDATE Employee
SET salary =
    CASE
        WHEN salary < 50000 THEN salary + 5000
        WHEN salary < 70000 THEN salary + 3000
        ELSE salary + 1000
    END;
```

**Warning:** This updates every row because there is no `WHERE` clause.
Use a `WHERE` clause if only selected employees should be updated.

## Example 4: CASE with GROUP BY

``` sql
SELECT
    CASE
        WHEN salary >= 80000 THEN 'High'
        WHEN salary >= 60000 THEN 'Medium'
        ELSE 'Low'
    END AS salary_category,
    COUNT(*) AS total_employees
FROM Employee
GROUP BY
    CASE
        WHEN salary >= 80000 THEN 'High'
        WHEN salary >= 60000 THEN 'Medium'
        ELSE 'Low'
    END;
```

## Simple CASE vs searched CASE

-   Simple CASE compares one expression with specific values.
-   Searched CASE evaluates one or more conditions.

------------------------------------------------------------------------

# 7. Window Functions

A window function calculates a value across a set of related rows while
retaining the individual rows in the result.

This is different from `GROUP BY`, which normally returns one row per
group.

## GROUP BY example

``` sql
SELECT
    department_id,
    SUM(salary) AS total_salary
FROM Employee
GROUP BY department_id;
```

This returns one row per department.

## Window function example

``` sql
SELECT
    name,
    department_id,
    salary,
    SUM(salary) OVER () AS company_total_salary
FROM Employee;
```

Every employee remains in the output, with the company total repeated on
each row.

The company total in the sample data is `530000`.

## General syntax

``` sql
SELECT
    column_name,
    WINDOW_FUNCTION() OVER (
        PARTITION BY column_name
        ORDER BY column_name
    )
FROM table_name;
```

-   `OVER()` defines the window used by the function.
-   `PARTITION BY` divides rows into separate windows.
-   `ORDER BY` defines the order within each window.
-   The window function performs the calculation.

Common window functions include `ROW_NUMBER`, `RANK`, `DENSE_RANK`,
`SUM`, `AVG`, `LAG`, `LEAD`, and `FIRST_VALUE`.

------------------------------------------------------------------------

# 8. ROW_NUMBER()

`ROW_NUMBER()` assigns a unique sequential number to each row in a
window, starting at 1.

``` sql
SELECT
    name,
    salary,
    ROW_NUMBER() OVER (
        ORDER BY salary DESC, id ASC
    ) AS row_num
FROM Employee;
```

The `id` tie-breaker makes the ordering deterministic when salaries are
equal.

## Example: Find the second row by salary order

``` sql
WITH RankedEmployees AS (
    SELECT
        name,
        salary,
        ROW_NUMBER() OVER (
            ORDER BY salary DESC, id ASC
        ) AS rn
    FROM Employee
)
SELECT name, salary
FROM RankedEmployees
WHERE rn = 2;
```

`ROW_NUMBER()` is useful when you need exactly one row at each position,
such as selecting one latest record per customer (with an appropriate
ordering).

------------------------------------------------------------------------

# 9. RANK()

`RANK()` gives equal values the same rank. It skips subsequent rank
numbers after ties.

``` sql
SELECT
    name,
    salary,
    RANK() OVER (
        ORDER BY salary DESC
    ) AS salary_rank
FROM Employee;
```

For salaries `90000, 80000, 80000, 70000`, the ranks are `1, 2, 2, 4`.

------------------------------------------------------------------------

# 10. DENSE_RANK()

`DENSE_RANK()` also gives equal values the same rank, but it does not
skip rank numbers.

``` sql
SELECT
    name,
    salary,
    DENSE_RANK() OVER (
        ORDER BY salary DESC
    ) AS salary_rank
FROM Employee;
```

For salaries `90000, 80000, 80000, 70000`, the dense ranks are
`1, 2, 2, 3`.

## ROW_NUMBER vs RANK vs DENSE_RANK

    Salary   ROW_NUMBER   RANK   DENSE_RANK
  -------- ------------ ------ ------------
     90000            1      1            1
     80000            2      2            2
     80000            3      2            2
     70000            4      4            3
     60000            5      5            4

-   `ROW_NUMBER`: unique sequential number for each row.
-   `RANK`: ties share a rank; later ranks have gaps.
-   `DENSE_RANK`: ties share a rank; later ranks have no gaps.

## Example: Second-highest distinct salary

``` sql
WITH RankedSalary AS (
    SELECT
        salary,
        DENSE_RANK() OVER (
            ORDER BY salary DESC
        ) AS salary_rank
    FROM Employee
)
SELECT DISTINCT salary
FROM RankedSalary
WHERE salary_rank = 2;
```

Use `DENSE_RANK` when the requirement refers to the second-highest
**distinct** salary. Use `ROW_NUMBER` when the requirement is the second
row after applying a deterministic sort.

------------------------------------------------------------------------

# 11. PARTITION BY

`PARTITION BY` divides rows into groups for a window calculation without
collapsing the individual rows.

## Example 1: Department-wise average salary

``` sql
SELECT
    name,
    department_id,
    salary,
    AVG(salary) OVER (
        PARTITION BY department_id
    ) AS department_avg_salary
FROM Employee;
```

Every employee is returned, alongside the average salary for their
department.

## Example 2: Row numbers within each department

``` sql
SELECT
    name,
    department_id,
    salary,
    ROW_NUMBER() OVER (
        PARTITION BY department_id
        ORDER BY salary DESC, id ASC
    ) AS row_num
FROM Employee;
```

The numbering starts again at 1 for each department.

## Example 3: Highest-paid employee in each department

``` sql
WITH RankedEmployees AS (
    SELECT
        name,
        salary,
        department_id,
        ROW_NUMBER() OVER (
            PARTITION BY department_id
            ORDER BY salary DESC, id ASC
        ) AS rn
    FROM Employee
)
SELECT
    name,
    salary,
    department_id
FROM RankedEmployees
WHERE rn = 1;
```

This returns exactly one employee per department. The `id` tie-breaker
decides which employee is selected if the highest salary is tied.

To return **all** employees tied for the highest salary, use `RANK()`
instead:

``` sql
WITH RankedEmployees AS (
    SELECT
        name,
        salary,
        department_id,
        RANK() OVER (
            PARTITION BY department_id
            ORDER BY salary DESC
        ) AS salary_rank
    FROM Employee
)
SELECT name, salary, department_id
FROM RankedEmployees
WHERE salary_rank = 1;
```

------------------------------------------------------------------------

# 12. GROUP BY vs PARTITION BY

  -----------------------------------------------------------------------
  GROUP BY                            PARTITION BY
  ----------------------------------- -----------------------------------
  Groups rows for aggregate           Defines groups inside a window
  calculations                        

  Usually reduces output to one row   Retains individual rows
  per group                           

  Used with aggregate queries         Used inside `OVER()`
  -----------------------------------------------------------------------

### GROUP BY

``` sql
SELECT department_id, AVG(salary) AS avg_salary
FROM Employee
GROUP BY department_id;
```

### PARTITION BY

``` sql
SELECT
    name,
    department_id,
    AVG(salary) OVER (
        PARTITION BY department_id
    ) AS avg_salary
FROM Employee;
```

The first query returns one row per department. The second returns every
employee with their department average.

------------------------------------------------------------------------

# 13. LAG()

`LAG()` retrieves a value from a previous row in the window ordering.

``` sql
SELECT
    name,
    salary,
    LAG(salary) OVER (
        ORDER BY salary, id
    ) AS previous_salary
FROM Employee;
```

The first row has no previous row, so the result is `NULL`.

You can specify an offset and a default value:

``` sql
LAG(salary, 1, 0) OVER (
    ORDER BY salary, id
)
```

Arguments:

1.  Expression to retrieve.
2.  Number of rows to look back (default is 1).
3.  Default value when there is no such preceding row (default is
    `NULL`).

------------------------------------------------------------------------

# 14. LEAD()

`LEAD()` retrieves a value from a following row in the window ordering.

``` sql
SELECT
    name,
    salary,
    LEAD(salary) OVER (
        ORDER BY salary, id
    ) AS next_salary
FROM Employee;
```

The last row has no following row, so the result is `NULL`.

### LAG vs LEAD

  LAG                       LEAD
  ------------------------- --------------------------
  Looks at a previous row   Looks at a following row
  Looks backward            Looks forward

------------------------------------------------------------------------

# 15. FIRST_VALUE()

`FIRST_VALUE()` returns the first value in the current window frame
according to the window ordering.

Example: show the highest salary in each department.

``` sql
SELECT
    name,
    department_id,
    salary,
    FIRST_VALUE(salary) OVER (
        PARTITION BY department_id
        ORDER BY salary DESC
    ) AS highest_salary
FROM Employee;
```

Each employee receives the highest salary of their department in the
additional column.

------------------------------------------------------------------------

# 16. Window Frames and Running Totals

A window frame specifies which rows around the current row are included
in a window calculation.

### Running total

``` sql
SELECT
    name,
    salary,
    SUM(salary) OVER (
        ORDER BY salary, id
        ROWS BETWEEN UNBOUNDED PRECEDING
                 AND CURRENT ROW
    ) AS running_total
FROM Employee;
```

-   `ROWS`: defines the frame using physical rows.
-   `UNBOUNDED PRECEDING`: starts at the first row in the partition.
-   `CURRENT ROW`: ends at the current row.

Common frame boundaries:

-   `UNBOUNDED PRECEDING`: from the beginning of the partition.
-   `n PRECEDING`: a specified number of rows before the current row.
-   `CURRENT ROW`: the current row.
-   `n FOLLOWING`: a specified number of rows after the current row.
-   `UNBOUNDED FOLLOWING`: through the end of the partition.

An explicit `ROWS` frame is useful for predictable row-by-row running
totals, especially when sort values can tie.

------------------------------------------------------------------------

# 17. SQL Logical Query Processing Order

A simplified logical processing order for a SELECT query is:

1.  `FROM`
2.  `JOIN` and `ON`
3.  `WHERE`
4.  `GROUP BY`
5.  `HAVING`
6.  `SELECT` (including window-function expressions)
7.  `DISTINCT`
8.  `ORDER BY`
9.  `LIMIT`

This explains why a window-function alias generally cannot be used in
the `WHERE` clause at the same query level.

### Incorrect

``` sql
SELECT
    name,
    ROW_NUMBER() OVER (ORDER BY salary DESC) AS rn
FROM Employee
WHERE rn = 1;
```

### Correct: use a CTE

``` sql
WITH RankedEmployees AS (
    SELECT
        name,
        salary,
        ROW_NUMBER() OVER (
            ORDER BY salary DESC, id ASC
        ) AS rn
    FROM Employee
)
SELECT *
FROM RankedEmployees
WHERE rn = 1;
```

------------------------------------------------------------------------

# 18. Common SQL Interview Problems

  -----------------------------------------------------------------------
  Problem                             Useful concepts
  ----------------------------------- -----------------------------------
  Employees earning more than company Subquery
  average                             

  Second-highest distinct salary      DENSE_RANK

  Highest-paid employee per           PARTITION BY + ROW_NUMBER
  department                          

  Combine results and retain          UNION ALL
  duplicates                          

  Categorize employees by salary      CASE

  Employees earning more than         Correlated subquery or AVG() OVER
  department average                  

  Ranking with gaps for ties          RANK

  Previous row's salary               LAG

  Next row's salary                   LEAD

  Running salary total                SUM() OVER

  Top 3 employees in each department  DENSE_RANK or ROW_NUMBER

  Find duplicate values               GROUP BY + HAVING

  Employees earning more than their   Self JOIN
  manager                             
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 19. Practice Questions

Try writing the SQL query for each question before checking a solution.

1.  Find employees whose salary is greater than the company's average
    salary.
2.  Find the second-highest distinct salary.
3.  Find the highest-paid employee in every department.
4.  Combine two employee tables and retain duplicate records.
5.  Classify employees as High, Medium, or Low salary.
6.  Find employees earning more than their department's average salary.
7.  Assign equal ranks to employees with equal salaries, skipping the
    next rank.
8.  Find the previous employee's salary in salary order.
9.  Find the top three employees in each department.
10. Calculate a running total of salaries ordered by salary.

------------------------------------------------------------------------

# 20. Quick Revision Cheat Sheet

  -----------------------------------------------------------------------
  Concept                             Remember
  ----------------------------------- -----------------------------------
  Subquery                            Query inside another query

  Nested query                        Query nested inside another query

  Correlated subquery                 Inner query references the outer
                                      query

  CTE                                 Named result set declared with
                                      `WITH`

  Recursive CTE                       CTE that refers to itself

  UNION                               Combines rows and removes
                                      duplicates

  UNION ALL                           Combines rows and keeps duplicates

  CASE                                Conditional logic like if-else

  Window function                     Calculates across related rows
                                      without collapsing them

  ROW_NUMBER                          Unique sequential numbering

  RANK                                Ranking with gaps after ties

  DENSE_RANK                          Ranking without gaps after ties

  PARTITION BY                        Divides rows into separate
                                      calculation groups

  LAG                                 Gets a previous row's value

  LEAD                                Gets a following row's value

  FIRST_VALUE                         Gets the first value in the window
                                      frame

  Window frame                        Defines which rows participate in a
                                      window calculation
  -----------------------------------------------------------------------

## Recommended learning order

1.  Subqueries and correlated subqueries.
2.  Nested queries.
3.  CTEs and recursive CTEs.
4.  CASE statements.
5.  UNION and UNION ALL.
6.  Window-function fundamentals.
7.  ROW_NUMBER, RANK, and DENSE_RANK.
8.  PARTITION BY.
9.  LAG, LEAD, and FIRST_VALUE.
10. Window frames and running totals.

**Study tip:** Do not just memorize syntax. Run each query, inspect the
output, change the sample data, and observe how the result changes. This
is one of the best ways to prepare for SQL interviews and LeetCode SQL
problems.
