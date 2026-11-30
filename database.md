# Database Concepts --- Complete Notes

## Table of Contents

1.  Primary Keys and Foreign Keys
2.  Constraints
3.  Relationships
4.  Normalization
5.  Indexes
6.  Transactions
7.  ACID Properties
8.  E-commerce Database Design
9.  Interview Questions
10. Practical Learning Roadmap

------------------------------------------------------------------------

# 1. Primary Keys and Foreign Keys

## 1.1 Primary Key

A **Primary Key (PK)** is a column or combination of columns that
uniquely identifies every row in a table.

Example:

    user_id (PK) name    email
  -------------- ------- ------------------
             101 Rahul   rahul@gmail.com
             102 Amit    amit@gmail.com
             103 Priya   priya@gmail.com
             104 Rahul   rahul2@gmail.com

Names are not necessarily unique, so `user_id` is a better identifier.

### Rules

-   Every primary-key value must be unique.
-   A primary key cannot contain `NULL`.
-   A table has one primary-key constraint, but that constraint may
    contain multiple columns.
-   A primary key should ideally be stable.
-   A primary key can be referenced by foreign keys in other tables.

### SQL example

``` sql
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100)
);
```

These inserts are valid:

``` sql
INSERT INTO users VALUES (101, 'Rahul', 'rahul@gmail.com');
INSERT INTO users VALUES (102, 'Amit', 'amit@gmail.com');
```

This fails because `101` already exists:

``` sql
INSERT INTO users VALUES (101, 'Priya', 'priya@gmail.com');
```

This fails because a primary key cannot be NULL:

``` sql
INSERT INTO users VALUES (NULL, 'Priya', 'priya@gmail.com');
```

### Auto-generated primary keys

MySQL:

``` sql
CREATE TABLE users (
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100)
);
```

Insert without specifying the ID:

``` sql
INSERT INTO users (name, email)
VALUES ('Rahul', 'rahul@gmail.com');
```

The database generates the ID automatically.

PostgreSQL commonly uses identity columns:

``` sql
CREATE TABLE users (
    user_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100)
);
```

## 1.2 Types of Primary Keys

### Simple Primary Key

A key consisting of one column:

``` sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    name VARCHAR(100)
);
```

### Composite Primary Key

A key consisting of two or more columns.

Suppose a student can enroll in several courses, but cannot enroll in
the same course twice:

``` sql
CREATE TABLE enrollments (
    student_id INT,
    course_id INT,
    enrollment_date DATE,
    PRIMARY KEY (student_id, course_id)
);
```

The pair `(student_id, course_id)` must be unique.

    student_id   course_id Result
  ------------ ----------- -----------------------
           101         501 Allowed
           101         502 Allowed
           102         501 Allowed
           101         501 Rejected as duplicate

## 1.3 Foreign Key

A **Foreign Key (FK)** is a column or set of columns that references a
primary key or another eligible unique key in another table.

It establishes a relationship and enforces referential integrity.

Example:

**users**

    user_id (PK) name
  -------------- -------
             101 Rahul
             102 Amit
             103 Priya

**orders**

    order_id (PK)   user_id (FK)   amount
  --------------- -------------- --------
                1            101      500
                2            102     1000
                3            101      700

`orders.user_id` references `users.user_id`.

``` sql
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    user_id INT,
    amount DECIMAL(10,2),
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);
```

A row in `orders` with `user_id = 999` is rejected if user 999 does not
exist.

### Referential Integrity

Referential integrity ensures that references between related tables
remain valid. For example, an order cannot reference a nonexistent user.

### Foreign-key actions

**ON DELETE CASCADE**: deleting a parent row also deletes matching child
rows.

``` sql
FOREIGN KEY (user_id)
REFERENCES users(user_id)
ON DELETE CASCADE
```

Use carefully because it can delete many dependent records.

**ON DELETE SET NULL**: sets the child foreign-key value to `NULL` when
the parent is deleted. The column must permit NULL.

``` sql
FOREIGN KEY (user_id)
REFERENCES users(user_id)
ON DELETE SET NULL
```

**ON DELETE RESTRICT**: prevents deletion of a parent while dependent
child rows exist.

``` sql
FOREIGN KEY (user_id)
REFERENCES users(user_id)
ON DELETE RESTRICT
```

**ON DELETE SET DEFAULT**: sets the foreign key to its default value
where supported by the database.

Similar actions can be specified for updates using `ON UPDATE`.

## 1.4 Primary Key vs Foreign Key

  -----------------------------------------------------------------------
  Primary Key                         Foreign Key
  ----------------------------------- -----------------------------------
  Uniquely identifies a row           References a key in another table

  Cannot be NULL                      Can be NULL unless restricted

  Must be unique                      Duplicate values are normally
                                      allowed

  One PK constraint per table         A table can have multiple FK
                                      constraints

  Enforces entity identity            Enforces referential integrity
  -----------------------------------------------------------------------

**Interview answer:** A primary key uniquely identifies each record in a
table. A foreign key establishes a relationship by referencing a primary
key or eligible unique key in another table. Primary keys support entity
integrity; foreign keys support referential integrity.

------------------------------------------------------------------------

# 2. Constraints

## 2.1 What are Constraints?

Constraints are rules applied to columns or tables to ensure that only
valid data is stored.

They protect data quality even when multiple applications access the
same database.

The six commonly discussed constraints are: 1. `NOT NULL` 2. `UNIQUE` 3.
`PRIMARY KEY` 4. `FOREIGN KEY` 5. `CHECK` 6. `DEFAULT`

## 2.2 NOT NULL

Prevents a column from containing NULL.

``` sql
CREATE TABLE users (
    user_id INT,
    name VARCHAR(100) NOT NULL
);
```

This is valid:

``` sql
INSERT INTO users VALUES (1, 'Rahul');
```

This fails:

``` sql
INSERT INTO users VALUES (2, NULL);
```

## 2.3 UNIQUE

Requires values in a column or combination of columns to be unique.

``` sql
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    email VARCHAR(100) UNIQUE
);
```

Two rows cannot have the same non-NULL email. The handling of multiple
NULL values in a UNIQUE column differs between database systems.

## 2.4 PRIMARY KEY

Combines uniqueness and non-nullability.

``` sql
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    name VARCHAR(100)
);
```

## 2.5 FOREIGN KEY

Requires a foreign-key value to match an eligible key in the referenced
table, unless the foreign-key value is NULL and the column permits it.

``` sql
FOREIGN KEY (user_id) REFERENCES users(user_id)
```

## 2.6 CHECK

Requires a value to satisfy a Boolean condition.

``` sql
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    name VARCHAR(100),
    age INT CHECK (age >= 18)
);
```

A row with age 25 is valid; age 15 is rejected.

Another example:

``` sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    salary DECIMAL(10,2) CHECK (salary > 0)
);
```

## 2.7 DEFAULT

Supplies a value when an INSERT omits the column.

``` sql
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    name VARCHAR(100),
    status VARCHAR(20) DEFAULT 'ACTIVE'
);
```

``` sql
INSERT INTO users (user_id, name)
VALUES (1, 'Rahul');
```

The status becomes `ACTIVE`. Explicitly inserting NULL does not normally
invoke the default.

## 2.8 Combining constraints

``` sql
CREATE TABLE users (
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    age INT CHECK (age >= 18),
    status VARCHAR(20) DEFAULT 'ACTIVE'
);
```

This ensures: - Every user has a generated unique ID. - Name cannot be
NULL. - Email must be present and unique. - Age must be at least 18. -
Status defaults to ACTIVE when omitted.

## 2.9 Adding and removing constraints

Add a unique constraint:

``` sql
ALTER TABLE users
ADD CONSTRAINT unique_email UNIQUE(email);
```

Add a check constraint:

``` sql
ALTER TABLE users
ADD CONSTRAINT check_age CHECK(age >= 18);
```

Remove a constraint (syntax varies):

``` sql
ALTER TABLE users
DROP CONSTRAINT check_age;
```

MySQL also supports:

``` sql
ALTER TABLE users
DROP CHECK check_age;
```

------------------------------------------------------------------------

# 3. Relationships

A relationship describes how records in one table are associated with
records in another table.

The three main relationship types are one-to-one, one-to-many, and
many-to-many.

## 3.1 One-to-One (1:1)

One row in table A is associated with at most one row in table B, and
vice versa.

Example: a user and their profile.

``` sql
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE user_profiles (
    profile_id INT PRIMARY KEY,
    user_id INT UNIQUE,
    address VARCHAR(200),
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);
```

The `UNIQUE` constraint on `user_id` prevents multiple profiles from
referencing the same user. The foreign key alone would not enforce
one-to-one cardinality.

If every user must have a profile, that additional requirement must also
be enforced through the schema or application design.

Examples: - User and profile - Employee and employee details - Person
and passport - Account and account settings

## 3.2 One-to-Many (1:N)

One row in table A can be associated with many rows in table B. Each row
in B belongs to one row in A.

Example: one user can place many orders.

``` sql
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    user_id INT,
    amount DECIMAL(10,2),
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);
```

The foreign key is on the many side (`orders`) because each order
identifies its owning user.

Examples: - Customer → Orders - Department → Employees - Category →
Products - Author → Books - Country → States

## 3.3 Many-to-Many (M:N)

Many rows in table A can be associated with many rows in table B.

Example: - One student can enroll in multiple courses. - One course can
contain multiple students.

A relational database normally implements this using a **junction
table**, also called a bridge, mapping, or associative table.

``` sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE courses (
    course_id INT PRIMARY KEY,
    course_name VARCHAR(100)
);

CREATE TABLE enrollments (
    student_id INT,
    course_id INT,
    PRIMARY KEY (student_id, course_id),
    FOREIGN KEY (student_id) REFERENCES students(student_id),
    FOREIGN KEY (course_id) REFERENCES courses(course_id)
);
```

The composite primary key prevents the same student-course pair from
appearing twice.

Examples: - Students ↔ Courses - Users ↔ Roles - Products ↔ Categories -
Movies ↔ Actors - Posts ↔ Tags

## 3.4 Relationship summary

  Relationship   Meaning                         Example
  -------------- ------------------------------- --------------------
  One-to-One     One row maps to at most one     User → Profile
  One-to-Many    One row maps to multiple        User → Orders
  Many-to-Many   Multiple rows map to multiple   Students ↔ Courses

**Interview answer:** A many-to-many relationship is implemented with a
junction table containing foreign keys to both parent tables. A
composite primary key or unique constraint commonly prevents duplicate
associations.

------------------------------------------------------------------------

# 4. Normalization

## 4.1 What is Normalization?

Normalization is the process of organizing tables to reduce unnecessary
duplication and avoid data anomalies.

It helps improve data consistency and maintainability.

Consider this poorly structured order table:

    order_id customer_name   customer_email    product      price
  ---------- --------------- ----------------- ---------- -------
           1 Rahul           rahul@gmail.com   Laptop       50000
           2 Rahul           rahul@gmail.com   Mouse          500
           3 Amit            amit@gmail.com    Keyboard      1000
           4 Rahul           rahul@gmail.com   Monitor      10000

Problems:

### Data redundancy

Rahul's name and email are repeated across multiple orders.

### Update anomaly

If Rahul changes his email, multiple rows must be updated. Missing one
row produces inconsistent data.

### Insertion anomaly

A customer who has not placed an order cannot naturally be inserted into
a table that requires order information.

### Deletion anomaly

Deleting Amit's only order may also delete the only stored copy of
Amit's customer information.

Normalization separates facts into appropriate tables.

## 4.2 First Normal Form (1NF)

**Rule:** Each cell should contain one atomic value for the intended
data model, and rows should be uniquely identifiable. There should be no
repeating groups.

Not in 1NF:

    student_id name    subjects
  ------------ ------- ------------------
             1 Rahul   Java, SQL, React
             2 Amit    Java, Python
             3 Priya   SQL, React

The `subjects` column stores multiple independent values in one cell.

A 1NF representation:

    student_id name    subject
  ------------ ------- ---------
             1 Rahul   Java
             1 Rahul   SQL
             1 Rahul   React
             2 Amit    Java
             2 Amit    Python
             3 Priya   SQL
             3 Priya   React

Avoid repeating columns such as `subject1`, `subject2`, and `subject3`.

Atomicity depends on the needs of the application. For example, an
address might be stored as one value or split into street, city, and
postal code depending on how it is queried.

## 4.3 Second Normal Form (2NF)

**Rule:** A table must be in 1NF, and every non-prime attribute must
depend on the whole of every candidate key, not just part of a composite
candidate key.

### Partial dependency

A partial dependency occurs when a non-key attribute depends on only
part of a composite candidate key.

Consider:

    student_id   course_id student_name   course_name
  ------------ ----------- -------------- -------------
             1         101 Rahul          Java
             1         102 Rahul          React
             2         101 Amit           Java
             3         103 Priya          SQL

Assume `(student_id, course_id)` is the candidate key.

Dependencies: - `student_id → student_name` -
`course_id → course_name` - `(student_id, course_id)` identifies an
enrollment.

`student_name` depends only on `student_id`; `course_name` depends only
on `course_id`. These are partial dependencies.

Decompose into:

**Students**

    student_id student_name
  ------------ --------------
             1 Rahul
             2 Amit
             3 Priya

**Courses**

    course_id course_name
  ----------- -------------
          101 Java
          102 React
          103 SQL

**Enrollments**

    student_id   course_id
  ------------ -----------
             1         101
             1         102
             2         101
             3         103

Now student facts, course facts, and enrollment facts are stored
separately.

A table with only single-column candidate keys cannot have a partial
dependency on part of such a key. If it is in 1NF, it therefore
satisfies 2NF.

## 4.4 Third Normal Form (3NF)

**Rule:** A table must be in 2NF, and non-key attributes must not have
inappropriate transitive dependencies on candidate keys. More formally,
for every non-trivial functional dependency X → A, X must be a superkey
or A must be a prime attribute.

Consider:

    employee_id employee_name     department_id department_name
  ------------- --------------- --------------- -----------------
              1 Rahul                       101 IT
              2 Amit                        102 HR
              3 Priya                       101 IT
              4 Raj                         103 Finance

Dependencies: - `employee_id → department_id` -
`department_id → department_name`

Therefore, department name is transitively dependent on employee ID
through department ID.

Decompose into:

**Departments**

    department_id department_name
  --------------- -----------------
              101 IT
              102 HR
              103 Finance

**Employees**

    employee_id employee_name     department_id
  ------------- --------------- ---------------
              1 Rahul                       101
              2 Amit                        102
              3 Priya                       101
              4 Raj                         103

SQL:

``` sql
CREATE TABLE departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(100)
);

CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(100),
    department_id INT,
    FOREIGN KEY (department_id)
        REFERENCES departments(department_id)
);
```

## 4.5 Boyce-Codd Normal Form (BCNF)

BCNF is stronger than 3NF.

**Rule:** For every non-trivial functional dependency `X → Y`, X must be
a superkey.

A superkey is a set of one or more attributes that uniquely identifies a
row.

Example business rules: - A student can study multiple subjects. - Each
instructor teaches only one subject. - A subject can have multiple
instructors.

Suppose a relation contains:

  student   subject   instructor
  --------- --------- ------------
  Rahul     Java      Amit
  Rahul     SQL       Priya
  Amit      Java      Amit
  Priya     React     Raj

The dependency is:

`instructor → subject`

If an instructor teaches multiple students, `instructor` alone does not
identify a row. It is not a superkey, so this dependency violates BCNF.

One decomposition is:

**Instructor_Subject**

  instructor   subject
  ------------ ---------
  Amit         Java
  Priya        SQL
  Raj          React

**Student_Instructor**

  student   instructor
  --------- ------------
  Rahul     Amit
  Rahul     Priya
  Amit      Amit
  Priya     Raj

BCNF decomposition should be designed carefully to preserve required
dependencies and relationships.

## 4.6 Normal forms summary

  Normal Form   Main rule
  ------------- --------------------------------------------------------------
  1NF           Atomic values; no repeating groups
  2NF           No partial dependency on a candidate key
  3NF           No inappropriate transitive dependency of non-key attributes
  BCNF          Every determinant of a non-trivial dependency is a superkey

Memory aid: - **1NF:** One value per cell. - **2NF:** Depend on the
whole candidate key. - **3NF:** Avoid transitive dependencies. -
**BCNF:** Every determinant must be a superkey.

## 4.7 Denormalization

Denormalization intentionally duplicates or combines data to improve
selected read workloads.

Example: an order item may store the product name and purchase price at
the time of purchase. This preserves historical order details even if
the product's current name or price changes.

Denormalization is a deliberate trade-off. It can improve reads but
creates additional consistency and update responsibilities.

**Interview answer:** Normalization organizes tables to reduce
redundancy and data anomalies. Common normal forms include 1NF, 2NF, and
3NF. Controlled denormalization may be used when read performance or
historical snapshots justify it.

------------------------------------------------------------------------

# 5. Indexes

## 5.1 What is an Index?

An index is a data structure that helps a database locate rows
efficiently without scanning the entire table in many cases.

Think of the index at the back of a book. Instead of reading every page
to find a topic, you look up the topic in the index and go to the
relevant page.

Suppose a users table has one million records:

``` sql
SELECT *
FROM users
WHERE email = 'raj@gmail.com';
```

Without a suitable index, the database may perform a full table scan,
potentially examining all rows.

Create an index:

``` sql
CREATE INDEX idx_users_email
ON users(email);
```

The database can use the index to locate matching rows more efficiently.

An index does not guarantee that the database will use it. The query
optimizer chooses a plan based on statistics, selectivity, query shape,
and estimated cost.

## 5.2 How indexes work internally

Many relational databases use B-Tree or B+ Tree structures for common
indexes.

These structures keep keys ordered and balanced, allowing efficient
lookup. Searching a balanced tree is typically described as
approximately `O(log n)`, while a full scan is approximately `O(n)`.

Actual performance also depends on disk I/O, caching, selectivity, row
width, and the chosen query plan.

A simplified search: 1. Start at the root of the tree. 2. Compare the
search value with the keys. 3. Follow the appropriate branch. 4. Reach
the relevant leaf entry. 5. Locate the corresponding row.

## 5.3 Types of indexes

### Primary-key index

A primary key normally has an associated unique index.

``` sql
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    name VARCHAR(100)
);
```

The physical organization depends on the database engine. In MySQL
InnoDB, the primary key is the clustered index.

### Unique index

Enforces uniqueness of indexed values.

``` sql
CREATE UNIQUE INDEX idx_email
ON users(email);
```

Useful for email addresses, usernames, or other fields that must be
unique.

### Composite index

An index involving multiple columns:

``` sql
CREATE INDEX idx_name_city
ON users(name, city);
```

This can help:

``` sql
SELECT *
FROM users
WHERE name = 'Rahul'
  AND city = 'Delhi';
```

**Leftmost prefix principle:** An index on `(name, city)` can generally
support lookups using `name` or both `name` and `city`. It generally
does not provide the same efficient leading-key lookup for `city` alone.

Column order matters. Design composite indexes around actual query
patterns.

### Clustered index

A clustered index determines how table records are organized around an
index key, depending on the database engine.

-   In MySQL InnoDB, the primary key is the clustered index.
-   SQL Server tables can have one clustered index.
-   PostgreSQL regular indexes do not automatically maintain physical
    row order. `CLUSTER` can reorder a table using an index, but
    subsequent updates do not continuously preserve that order.

### Non-clustered or secondary index

A separate index structure stores indexed values and references to table
records.

``` sql
CREATE INDEX idx_users_city
ON users(city);
```

A table can have multiple secondary indexes.

### Full-text index

Designed for text searching rather than ordinary exact-value lookups.

MySQL example:

``` sql
SELECT *
FROM articles
WHERE MATCH(title, content)
AGAINST ('Java database');
```

Useful for article, product-description, blog, and document search.

## 5.4 When should you create indexes?

Consider columns frequently used in: - `WHERE` filters - `JOIN`
conditions - `ORDER BY` - `GROUP BY`

Example:

``` sql
SELECT *
FROM orders
WHERE user_id = 101;
```

An index may help:

``` sql
CREATE INDEX idx_orders_user
ON orders(user_id);
```

## 5.5 Disadvantages of indexes

1.  **Storage:** Indexes consume additional disk space.
2.  **Insert overhead:** New rows require index maintenance.
3.  **Update overhead:** Updating indexed values can require index
    changes.
4.  **Delete overhead:** Corresponding index entries must be removed.
5.  **Too many indexes:** Excessive indexes can hurt write performance
    and increase maintenance.

## 5.6 Inspecting query plans

Use `EXPLAIN`:

``` sql
EXPLAIN
SELECT *
FROM users
WHERE email = 'raj@gmail.com';
```

It shows the query plan and possible index usage.

MySQL also supports `EXPLAIN ANALYZE`, which executes the query and
reports actual execution information.

**Interview question: Why not create indexes on every column?**

Indexes use storage and must be maintained when data changes. Too many
indexes can slow down INSERT, UPDATE, and DELETE operations. Create
indexes based on real query patterns and execution plans.

------------------------------------------------------------------------

# 6. Transactions

## 6.1 What is a Transaction?

A transaction is a group of database operations treated as one logical
unit of work.

The required operations should succeed together. If a required operation
fails, the application should roll back the uncommitted transaction.

## 6.2 Bank transfer example

Rahul has ₹10,000 and Amit has ₹2,000. Rahul transfers ₹5,000 to Amit.

Expected result: - Rahul: ₹5,000 - Amit: ₹7,000

Two operations are required: 1. Deduct ₹5,000 from Rahul. 2. Add ₹5,000
to Amit.

If the first succeeds but the second fails, the database must not leave
the transfer half-completed.

Transactions help coordinate both operations.

## 6.3 Transaction commands

### BEGIN / START TRANSACTION

Starts a transaction:

``` sql
START TRANSACTION;
```

Some databases also support:

``` sql
BEGIN;
```

### COMMIT

Commits the transaction's changes:

``` sql
COMMIT;
```

### ROLLBACK

Undoes uncommitted changes in the current transaction:

``` sql
ROLLBACK;
```

### SAVEPOINT

Creates a point inside a transaction to which the transaction can
partially roll back:

``` sql
START TRANSACTION;

UPDATE accounts
SET balance = balance - 5000
WHERE account_id = 101;

SAVEPOINT debit_done;

UPDATE accounts
SET balance = balance + 5000
WHERE account_id = 102;

ROLLBACK TO SAVEPOINT debit_done;

COMMIT;
```

This example intentionally leaves the debit in place while undoing the
credit. It demonstrates partial rollback, not a correct completed bank
transfer.

## 6.4 Bank transfer SQL example

``` sql
CREATE TABLE accounts (
    account_id INT PRIMARY KEY,
    name VARCHAR(100),
    balance DECIMAL(10,2)
);
```

``` sql
INSERT INTO accounts VALUES
(101, 'Rahul', 10000),
(102, 'Amit', 2000);
```

A simplified transfer:

``` sql
START TRANSACTION;

UPDATE accounts
SET balance = balance - 5000
WHERE account_id = 101
  AND balance >= 5000;

UPDATE accounts
SET balance = balance + 5000
WHERE account_id = 102;

COMMIT;
```

**Production considerations:** The application must verify that the
debit and credit each affected exactly one row. If either account is
missing or the debit cannot be made, it must roll back. It should handle
database errors, concurrency, and retry behavior appropriately. The
example illustrates transaction boundaries but omits that
application-side validation.

## 6.5 Explicit and implicit transactions

**Explicit transaction:** The developer controls the transaction
boundaries.

``` sql
START TRANSACTION;

UPDATE users
SET name = 'Rahul Kumar'
WHERE user_id = 101;

COMMIT;
```

**Autocommit behavior:** Some database clients and engines automatically
commit individual statements when autocommit is enabled. MySQL enables
autocommit by default. Explicit transactions temporarily group
statements into a transaction.

## 6.6 Where are transactions used?

-   Bank transfers
-   Payment processing
-   Order placement
-   Inventory management
-   Ticket booking
-   Updating multiple related tables

**Interview answer:** A transaction is a logical unit of database
operations. `START TRANSACTION` begins it, `COMMIT` saves the changes,
and `ROLLBACK` undoes uncommitted changes.

------------------------------------------------------------------------

# 7. ACID Properties

ACID describes four properties that support reliable transaction
processing:

-   **A --- Atomicity**
-   **C --- Consistency**
-   **I --- Isolation**
-   **D --- Durability**

## 7.1 Atomicity

**Meaning:** It ensure that all the transaction should be successful or none of them.

Memory aid: **All or Nothing.**

Bank transfer example:

``` sql
START TRANSACTION;

UPDATE accounts
SET balance = balance - 5000
WHERE account_id = 101;

UPDATE accounts
SET balance = balance + 5000
WHERE account_id = 102;

COMMIT;
```

If a required operation fails, the application should roll back rather
than commit a partial transfer.

``` sql
ROLLBACK;
```

Examples: - Bank transfers - Payment processing - Order placement -
Ticket booking

## 7.2 Consistency

**Meaning:** A transaction moves the database from one valid state to another valid state, where "valid" means all defined rules hold.

Memory aid: **The database must obey its rules.**

Suppose account balances cannot be negative:

``` sql
CREATE TABLE accounts (
    account_id INT PRIMARY KEY,
    balance DECIMAL(10,2) CHECK (balance >= 0)
);
```

A guarded debit:

``` sql
UPDATE accounts
SET balance = balance - 15000
WHERE account_id = 101
  AND balance >= 15000;
```

If no row is updated, the application should treat the debit as
unsuccessful and roll back the transaction.

Consistency depends on correctly defined constraints and correctly
implemented business logic.

Examples: - Account balances cannot be negative. - Email addresses must
be unique. - Orders must reference existing users. - Product stock must
not become negative.

## 7.3 Isolation

**Meaning:** It ensure that Concurrently running transactions behave as if they ran one after another (serially), so intermediate states are hidden from other transactions.
Memory aid: **Concurrent work should not produce incorrect
interference.**

### Ticket booking example

Suppose one seat remains. Two users try to book it at nearly the same
time. If both independently read that one seat is available, both may
attempt to book it.

A database lock can serialize access to the relevant row:

``` sql
START TRANSACTION;

SELECT available_seats
FROM flights
WHERE flight_id = 101
FOR UPDATE;

UPDATE flights
SET available_seats = available_seats - 1
WHERE flight_id = 101
  AND available_seats > 0;

COMMIT;
```

The application must verify that the update affected exactly one row
before committing. `FOR UPDATE` requests a row lock in databases that
support this syntax.

### Isolation levels

Four commonly discussed SQL isolation levels:

1.  Read Uncommitted
2.  Read Committed
3.  Repeatable Read
4.  Serializable

**Read Uncommitted**

May allow a transaction to read another transaction's uncommitted
changes. This permits dirty reads.

**Read Committed**

A transaction reads only committed data. It prevents dirty reads, but
the same row can change between two reads in one transaction. This is a
non-repeatable read.

**Repeatable Read**

Repeated reads of the same rows are kept consistent according to the
database's implementation. It prevents non-repeatable reads. Phantom
behavior depends on the database and the kind of query or locking used.

**Serializable**

The strictest standard isolation level. Concurrent transactions behave
as though they were executed serially. It can reduce concurrency and may
cause blocking or transaction retries.

### Isolation phenomena

-   **Dirty Read:** Reading data written by a transaction that has not
    committed.
-   **Non-Repeatable Read:** Reading the same row twice and getting
    different committed values because another transaction changed it.
-   **Phantom Read:** Re-running a range query and seeing a different
    set of rows because another transaction inserted or deleted matching
    rows.

### Standard isolation comparison

  -----------------------------------------------------------------------
  Isolation Level   Dirty Read        Non-Repeatable    Phantom Read
                                      Read              
  ----------------- ----------------- ----------------- -----------------
  Read Uncommitted  Possible          Possible          Possible

  Read Committed    Prevented         Possible          Possible

  Repeatable Read   Prevented         Prevented         Possible under
                                                        the SQL standard

  Serializable      Prevented         Prevented         Prevented
  -----------------------------------------------------------------------

Actual behavior varies by database engine. For example, MySQL InnoDB
uses MVCC; its default Repeatable Read implementation provides
additional phantom protection for many locking range queries.

## 7.4 Durability

**Meaning:** It give the guarantees that once a transaction is committed, its changes are permanently saved—even if the system crashes, loses power, or restarts immediately afterward.

Memory aid: **Committed means persisted.**

Database systems use mechanisms such as: - Write-Ahead Logging (WAL) -
Transaction logs - Redo logs - Persistent storage - Crash-recovery
mechanisms

For example, MySQL InnoDB uses redo logs to support crash recovery.

Examples: - Bank transactions - Payment confirmations - Order records -
Customer registration - Inventory updates

## 7.5 ACID summary

  -----------------------------------------------------------------------
  Property                Meaning                 Bank-transfer example
  ----------------------- ----------------------- -----------------------
  Atomicity               All required changes    Debit and credit are
                          succeed together        grouped

  Consistency             Rules remain satisfied  Balance cannot violate
                                                  constraints

  Isolation               Concurrent transactions Two transfers do not
                          are controlled          corrupt the result

  Durability              Committed changes       Transfer remains after
                          survive failures        a crash
  -----------------------------------------------------------------------

**Interview answer:** ACID represents four properties of database
transactions. Atomicity ensures all-or-nothing execution, Consistency
maintains database rules, Isolation controls concurrent transactions,
and Durability ensures committed changes survive failures according to
the database's durability guarantees.

------------------------------------------------------------------------

# 8. Putting the Concepts Together: E-commerce Database

Consider a small e-commerce application with four tables:

1.  Users
2.  Products
3.  Orders
4.  Order Items

Relationships: - One user can have many orders. - One order can have
many order items. - One product can appear in many order items. - Orders
and products therefore have a many-to-many relationship through
`order_items`.

## 8.1 Users table

``` sql
CREATE TABLE users (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL
);
```

## 8.2 Products table

``` sql
CREATE TABLE products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    price DECIMAL(10,2) CHECK (price >= 0),
    stock INT CHECK (stock >= 0)
);
```

## 8.3 Orders table

``` sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status VARCHAR(30) DEFAULT 'PENDING',
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);
```

## 8.4 Order items table

``` sql
CREATE TABLE order_items (
    item_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT CHECK (quantity > 0),
    purchase_price DECIMAL(10,2),
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id),
    UNIQUE (order_id, product_id)
);
```

The `purchase_price` stores the price at the time of purchase. This
preserves historical order information if the product's current price
changes.

## 8.5 Add indexes for common access patterns

``` sql
CREATE INDEX idx_orders_user
ON orders(user_id);

CREATE INDEX idx_order_items_product
ON order_items(product_id);
```

The foreign keys enforce valid references. Indexes on frequently queried
foreign-key columns can improve joins and lookups. Some database engines
automatically create certain indexes for constraints; others may require
explicit indexes.

## 8.6 How an order transaction works

A simplified order-placement workflow:

1.  Begin a transaction.
2.  Check and reserve/decrement product stock.
3.  Create an order.
4.  Insert order items with purchase-price snapshots.
5.  Verify all required operations succeeded.
6.  Commit.
7.  If any required operation fails, roll back.

This keeps related database changes together. A production
implementation must also handle concurrent stock updates, payment
integration, idempotency, and failures between the database and external
payment systems.

## 8.7 Where each concept appears

  Concept         E-commerce example
  --------------- ------------------------------------------------------
  Primary Key     Identifies each user, order, and product
  Foreign Key     Connects orders to users and order items to products
  Constraints     Prevents invalid prices and quantities
  Relationships   Connects users, orders, and products
  Normalization   Separates user, product, and order facts
  Indexes         Speeds up common searches and joins
  Transactions    Groups order and stock changes
  ACID            Supports reliable transaction processing

------------------------------------------------------------------------

# 9. SQL Interview Questions and Answers

### 1. What is the difference between Primary Key and Foreign Key?

A primary key uniquely identifies a row. A foreign key references an
eligible key in another table to establish referential integrity.

### 2. Can a Foreign Key contain duplicate values?

Yes. In a one-to-many relationship, multiple child rows can reference
the same parent row.

### 3. Can a table have multiple Primary Keys?

A table can have only one primary-key constraint, but that constraint
can consist of multiple columns (a composite primary key).

### 4. What is the difference between UNIQUE and PRIMARY KEY?

Both enforce uniqueness. A primary key also disallows NULL. The handling
of NULL values in UNIQUE constraints varies by database.

### 5. What is a Composite Primary Key?

A primary key made from two or more columns, where the combination
uniquely identifies a record.

### 6. What is a Junction Table?

An intermediate table that implements a many-to-many relationship using
foreign keys to both related tables.

### 7. What are insertion, update, and deletion anomalies?

Problems caused by poorly structured and redundant data: - Insertion
anomaly: difficulty inserting independent information. - Update anomaly:
inconsistent updates across repeated copies. - Deletion anomaly:
accidentally losing unrelated information when deleting a row.

### 8. What is the difference between 2NF and 3NF?

2NF removes partial dependencies on candidate keys. 3NF removes
inappropriate transitive dependencies of non-key attributes on candidate
keys.

### 9. What is the difference between Normalization and Denormalization?

Normalization reduces redundancy and anomalies. Denormalization
intentionally duplicates or combines data to improve selected read
workloads.

### 10. Why do we need indexes?

Indexes help the database locate rows efficiently, often avoiding a full
table scan, at the cost of storage and write maintenance.

### 11. Can indexes slow down a database?

Yes. INSERT, UPDATE, and DELETE operations may need to maintain indexes,
increasing write overhead.

### 12. What is a transaction?

A transaction is a logical unit of database operations that commits
together or has its uncommitted changes rolled back.

### 13. What is the difference between COMMIT and ROLLBACK?

COMMIT saves the transaction's changes. ROLLBACK undoes its uncommitted
changes.

### 14. What is a Dirty Read?

Reading data written by another transaction before that transaction
commits.

### 15. What is the difference between ACID and BASE?

ACID describes transaction reliability properties. BASE (Basically
Available, Soft state, Eventual consistency) is a design philosophy
often associated with distributed systems.

------------------------------------------------------------------------

# 10. Practical Learning Roadmap

Practice each item in a database such as MySQL or PostgreSQL.

-   [ ] Create a users table with a primary key and constraints.
-   [ ] Create an orders table with a foreign key.
-   [ ] Create a one-to-one user-profile relationship.
-   [ ] Create a one-to-many user-orders relationship.
-   [ ] Create a many-to-many student-course relationship.
-   [ ] Convert a poorly designed table into 1NF, 2NF, and 3NF.
-   [ ] Create indexes and compare query plans using `EXPLAIN`.
-   [ ] Perform `COMMIT` and `ROLLBACK` operations.
-   [ ] Practice a bank-transfer transaction.
-   [ ] Understand isolation levels and concurrent updates.

## Recommended next topic

Study SQL JOINs in depth: - INNER JOIN - LEFT JOIN - RIGHT JOIN - FULL
OUTER JOIN - SELF JOIN - CROSS JOIN

Use the same e-commerce tables to practice joining users, orders,
products, and order items.
