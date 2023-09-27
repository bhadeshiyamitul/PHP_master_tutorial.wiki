## MySQL And Database Management 

Get started with MySQL Queries from [https://www.javatpoint.com/mysql-queries](https://www.javatpoint.com/mysql-queries) 

Please cover below points and also do practice on the PHPMyAdmin

1) MySQL Data Types (https://www.javatpoint.com/mysql-data-types)
- Three types of Mysql data types
  - **Numeric Types:**
     - **TINYINT:** Very small integers, typically with a length of 1 byte (8 bits).
     - **SMALLINT:** Small integers, usually with a length of 2 bytes (16 bits).
     - **MEDIUMINT:** Medium-sized integers, commonly stored in 3 bytes (24 bits).
     - **INT or INTEGER:** Standard integer data type, usually stored in 4 bytes (32 bits).
     - **BIGINT:** Large integers, typically stored in 8 bytes (64 bits).
     - **FLOAT:** Floating-point numbers with varying lengths depending on precision (e.g., FLOAT(4,2) means 4 total digits with 2 decimal places).
     - **DOUBLE:** Double-precision floating-point numbers, commonly stored in 8 bytes.
     - **DECIMAL or NUMERIC:** Exact numeric data type with a user-defined length and scale (e.g., DECIMAL(10,2) means 10 digits with 2 decimal places).
     - **BOOL or BOOLEAN:** Represents boolean values, typically stored as 1 byte (8 bits).

  - **Date and Time Types:**
     - **DATE:** Stores dates in 'YYYY-MM-DD' format, typically 10 characters.
     - **TIME:** Stores time values in 'HH:MM:SS' format, also typically 8 to 12 characters.
     - **DATETIME:** Combines date and time in 'YYYY-MM-DD HH:MM:SS' format, typically 19 characters.

  - **String Types:**
     - **VARCHAR:** Variable-length character strings with a maximum length specified (e.g., VARCHAR(255)).
     - **CHAR:** Fixed-length character strings with a defined length (e.g., CHAR(10)).
     - **TEXT:** Stores large amounts of text data, varying lengths.
     - **ENUM:** Stores one of a predefined set of values, with a maximum length equal to the longest enumerated value.
     - **SET:** Similar to ENUM but allows multiple values to be selected, length varies.
     - **BINARY:** Fixed-length binary data, specified length.
     - **VARBINARY:** Variable-length binary data, specified maximum length.
     - **JSON:** Stores JSON data for semi-structured information, length varies.
     - **GEOMETRY:** Stores spatial data for geographic information systems (GIS), length varies.

2) MySQL Database (https://www.javatpoint.com/mysql-create-database)
- MySQL is an open-source relational database management system (RDBMS) that efficiently stores, manages, and retrieves structured data. It uses SQL 
  (Structured Query Language) for data manipulation, provides robust data security, supports various storage engines, and is widely used for web 
  applications, business systems, and more due to its reliability and scalability.
 

3) MySQL Connect
- First, we need to make connection between PHP & MySQL Server. Then, PHP will be able to interact with MySQL database and access data.
- **PHP-MySQL connection using MySQLi functions:**
   - MySQLi stands for MySQL improved. The MySQLi extension was introduced with PHP version 5.0.0. We will interact with MySQL using various PHP 
     functions starting with “mysqli_”.
   - **Syntax**
     - mysqli_connect('server','username','password','database');

4) Table & Views (https://www.javatpoint.com/mysql-create-table)
   - **Create a Table:**
   - To create a new table in a database, you can use the CREATE TABLE statement. Here's the 
      - **Syntax** <br>
         `CREATE TABLE table_name (` <br>
            `column1 datatype,` <br>
            `column2 datatype,` <br>
            `...` <br>
            `columnN datatype` <br>
         `);`<br>

   - **Alter a Table:**
   - You can use the ALTER TABLE statement to modify an existing table. For example, to add a new column: 
      - **Syntax** <br>
         `ALTER TABLE table_name` <br>
         `ADD column_name datatype;` <br>

   - **Show Tables:**
   - To list all the tables in a database, you can use various methods depending on the database system. For MySQL, you can use:
      - **Syntax** <br>
         `SHOW TABLES;` <br>

   - **Rename a Table:**
   - To rename an existing table, you can use the RENAME TABLE statement. Here's the syntax:
      - **Syntax** <br>
         `RENAME TABLE old_table_name TO new_table_name;` <br>

   - **Truncate a Table:**
   - The TRUNCATE TABLE statement is used to remove all rows from an existing table while keeping the table structure intact. Be cautious, as it deletes 
      all data in the table.
      - **Syntax** <br>
         `TRUNCATE TABLE table_name;` <br>

   - **Describe a Table:**
   - To retrieve information about the structure of a table, including its columns and data types, you can use the DESCRIBE or DESC statement. The syntax varies by database system:
      - **Syntax** <br>
         `DESCRIBE table_name;` <br>

   - **Drop a Table:**
   - The DROP TABLE statement deletes an existing table along with all its data. Be extremely cautious when using this command, as it is irreversible.
      - **Syntax** <br>
         `DROP TABLE table_name;` <br>

   - **Add a Column:**
   - To add a new column to an existing table, you can use the ALTER TABLE statement with the ADD COLUMN clause.
      - **Syntax** <br>
         `ALTER TABLE table_name ADD COLUMN new_column_name datatype;` <br>

   - **Delete a Column:**
   - To delete an existing column from a table, you can also use the ALTER TABLE statement.
      - **Syntax** <br>
         `ALTER TABLE table_name DROP COLUMN column_name;` <br>

   - **Show Columns:**
   - To view information about columns in a MySQL table, you can use the SHOW COLUMNS or DESCRIBE statement. These commands provide details about the 
      columns in the specified table, including their names, data types, default values, and more.
      - **Syntax** <br>
         `SHOW COLUMNS FROM table_name;` <br>

   - **VIEW**
   - A view is a database object that has no values. Its contents are based on the base table. It contains rows and columns similar to the real table. In 
     MySQL, the View is a virtual table created by a query by joining one or more tables. It is operated similarly to the base table but does not contain 
     any data of its own. The View and table have one main difference that the views are definitions built on top of other tables (or views). If any 
     changes occur in the underlying table, the same changes reflected in the View also.
      - **Syntax** <br>
         `CREATE VIEW view_name AS` <br>
          `SELECT column1, column2, ...` <br>
          `FROM table_name` <br>
          `WHERE condition;` <br>


5) MySQL Clauses (https://www.javatpoint.com/mysql-where)
  - **WHERE clause**
    - The WHERE clause allows you to filter rows from a table based on one or more conditions. It enables you to select, update, or delete only the rows 
      that meet the specified criteria, making your queries more precise and tailored to your needs.
       - **Syntax**
          - SELECT <br>
              `SELECT column1, column2, ...` <br>
              `FROM table_name` <br>
              `WHERE condition;` <br>
          - UPDATE <be>
              `UPDATE table_name` <br>
              `SET column1 = value1, column2 = value2, ...` <br>
              `WHERE condition;` <br>
          - DELETE <be>
              `DELETE FROM table_name` <br>
              `WHERE condition;` <br>

 - **MySQL Distinct Clause**
    - MySQL DISTINCT clause is used to remove duplicate records from the table and fetch only the unique records. The DISTINCT clause is only used with 
      the SELECT statement.
       - **Syntax**
           `SELECT DISTINCT expressions`<br>
           `FROM tables`<br>
           `[WHERE conditions];`<br>

 - **MySQL FROM Clause**
    - The MySQL FROM Clause is used to select some records from a table. It can also be used to retrieve records from multiple tables using JOIN 
      condition.
       - **Syntax**
           `FROM table1`<br>
           `[ { INNER JOIN | LEFT [OUTER] JOIN| RIGHT [OUTER] JOIN } table2`<br>
           `ON table1.column1 = table2.column1 ]`<br> 

 - **MySQL ORDER BY Clause**
    - The MYSQL ORDER BY Clause is used to sort the records in ascending or descending order.
       - **Syntax**
           `SELECT expressions`<br>
           `FROM tables`<br>
           `[WHERE conditions]`<br>
           `ORDER BY expression [ ASC | DESC ];`<br>

 - **MySQL GROUP BY Clause**
    - The MYSQL GROUP BY Clause is used to collect data from multiple records and group the result by one or more column. It is generally used in a 
      SELECT statement.
    - You can also use some aggregate functions like COUNT, SUM, MIN, MAX, AVG etc. on the grouped column.
       - **Syntax**
           `SELECT expression1, expression2, ... expression_n,`<br>
           `aggregate_function (expression)`<br>
           `FROM tables`<br>
           `[WHERE conditions]`<br>
           `GROUP BY expression1, expression2, ... expression_n;`<br>

- **MySQL HAVING Clause**
    - MySQL HAVING Clause is used with GROUP BY clause. It always returns the rows where condition is TRUE
       - **Syntax**<br>
           `SELECT expression1, expression2, ... expression_n,`<br>
           `aggregate_function (expression)`<br>
           `FROM tables  `<br>
           `[WHERE conditions]  `<br>
           `GROUP BY expression1, expression2, ... expression_n  `<br>
           `HAVING condition;`<br>

 

6) Control Flow Function (https://www.javatpoint.com/mysql-if) 
 - **1. Conditional Statements:**
    - if: The if statement allows you to execute a block of code if a specified condition evaluates to true.
       **Syntax**
        - `if (condition) {`
            `// Code to execute if condition is true`
          `}`

    - else: The else statement is used in conjunction with if to execute an alternative block of code if the if condition is false.
      **Syntax**
        - `if (condition) {` <br>
             `// Code to execute if condition is true` <br>
          `} else {` <br>
             `// Code to execute if condition is false` <br>
          `} ` <br>

     - elseif: The elseif statement can be used to add multiple conditions in a single control structure.
      **Syntax**
        - `if (condition1) {` <br>
              `// Code to execute if condition1 is true`<br>
          `} elseif (condition2) {`<br>
              `// Code to execute if condition2 is true`<br>
          `} else {`<br>
              `// Code to execute if none of the conditions are true`<br>
          `}`<br>

   - **2. Switch Statement:**
       - switch: The switch statement allows you to select one of many blocks of code to execute based on the value of an expression.
       **Syntax**<br>
        - `switch (expression) {`<br>
            `case value1:`<br>
               `// Code to execute if expression equals value1`<br>
               `break;`<br>
            `case value2:`<br>
               `// Code to execute if expression equals value2`<br>
               `break;`<br>
            `default:`<br>
               `// Code to execute if none of the cases match`<br>
             `break;`<br>
          `}`<br>
   - **3. Looping Statements:**
      - for: The for loop executes a block of code a specified number of times.
        **Syntax**<br>
          - `for ($i = 0; $i < 10; $i++) {`<br>
               `// Code to execute in each iteration`<br>
            `}`<br>

      - while: The while loop executes a block of code as long as a specified condition is true.
        **Syntax**<br>
          - `while (condition) {`<br>
               `// Code to execute while condition is true`<br>
            `}`<br>

      - do...while: The do...while loop is similar to while, but it always executes the code block at least once before checking the condition.
        **Syntax**<br>
          - `do {`<br>
                `// Code to execute at least once`<br>
            `} while (condition);`<br>

       - foreach: The foreach loop is used to iterate over the elements of an array or other iterable objects.
        **Syntax**<br>
          - `foreach ($array as $element) {`<br>
               `// Code to execute for each element in the array`<br>
            `}`<br>

   - ** 4. Function Control:**
      - return: The return statement is used to exit a function and return a value to the calling code.
      **Syntax**<br>
          - `function add($a, $b) {`<br>
               `return $a + $b;`<br>
            `}`<br>
      - exit: The exit function is used to terminate the script execution.
      **Syntax**<br>
          - `if ($condition) {`<br>
               `exit("Script terminated");`<br>
            `}`<br>
       

7) MySQL Conditions (https://www.javatpoint.com/mysql-and)
  - In MySQL, conditions are expressed as expressions that evaluate to either true or false. Common operators used in conditions include =, != (or <>), 
    <, >, <=, >=, AND, OR, NOT, and parentheses to group conditions.
    - **Syntax**<br>
       - `column_name operator value`<br>

  - **column_name:** The name of the column you want to compare.
  - **operator:** The comparison operator used to define the condition.
  - **value:** The value you want to compare against.
    - **Example**
  - 1 Retrieve all employees who are in the "Sales" department:
    -  `SELECT * FROM Employees WHERE Department = 'Sales';`

  - 2 Update the salary for employees with an age greater than 30:
    -  `UPDATE Employees SET Salary = Salary * 1.1 WHERE Age > 30;`

  - 3 Delete all orders placed before a certain date:
    -  `DELETE FROM Orders WHERE OrderDate < '2023-01-01';`

8) MySQL Join (https://www.javatpoint.com/mysql-join)
  - **1. INNER JOIN:**
    -  **Description:** Returns only the rows that have matching values in both tables being joined.
       **Syntax** <br>
       -  `SELECT column1, column2, ...`<br>
          `FROM table1`<br>
          `INNER JOIN table2 ON table1.column_name = table2.column_name;`<br>

  - **2. LEFT JOIN (or LEFT OUTER JOIN):**
    -  **Description:** Returns all rows from the left (first) table and the matched rows from the right (second) table. If there are no matches, it 
        returns NULL values for columns from the right table.
       **Syntax** <br>
       -  `SELECT column1, column2, ...`<br>
          `FROM table1`<br>
          `LEFT JOIN table2 ON table1.column_name = table2.column_name;`<br>

  - **3. RIGHT JOIN (or RIGHT OUTER JOIN):**
    -  **Description:** Similar to LEFT JOIN but returns all rows from the right (second) table and the matched rows from the left (first) table. If 
       there are no matches, it returns NULL values for columns from the left table.
       **Syntax** <br>
       - `SELECT column1, column2, ...`<br>
         `FROM table1`<br>
         `RIGHT JOIN table2 ON table1.column_name = table2.column_name;`<br>

  - **4. FULL JOIN (or FULL OUTER JOIN):**
    -  **Description:** Returns all rows when there is a match in either the left (first) table or the right (second) table. If there are no matches, it 
       returns NULL values for columns from the non-matching table.
       **Syntax** <br>
       - `SELECT column1, column2, ...`<br>
         `FROM table1`<br>
         `FULL JOIN table2 ON table1.column_name = table2.column_name;`<br>

  - **5. Self-Join:**
    -  **Description:** A self-join is a join where a table is joined with itself. It's useful when you have hierarchical data or need to compare rows 
       within the same table.
       **Syntax** <br>
       - `SELECT e1.EmployeeID, e1.FirstName, e1.LastName, e2.EmployeeID AS ManagerID, e2.FirstName AS ManagerFirstName, e2.LastName AS ManagerLastName`<br>
         `FROM Employees e1`<br>
         `LEFT JOIN Employees e2 ON e1.ManagerID = e2.EmployeeID;`<br>

9) Aggregate Functions (https://www.javatpoint.com/mysql-aggregate-functions)
  - **1. COUNT():**
   - **Description:** Counts the number of rows that match a specified condition or the total number of rows in a result set.
     **Example**
   - `SELECT COUNT(*) FROM Employees WHERE Department = 'Sales';`

 - **2. SUM():**
   - **Description:** Calculates the sum of values in a numeric column.
     **Example**
   - `SELECT SUM(Salary) FROM Employees;`

 - **3. AVG():**
   - **Description:** Computes the average (mean) of values in a numeric column.
   **Example**
   - `SELECT AVG(Age) FROM Employees;`

 - **4. MIN():**
   - **Description:** The column from which to find the minimum value.
   **Example**
   - `SELECT MIN(Salary) FROM Employees;`

 - **5. MAX():**
   - **Description:** Retrieves the maximum value in a column.
   **Example**
   - `SELECT MAX(Age) FROM Employees;`

 - **6. GROUP_CONCAT():**
   - **Description:** The GROUP_CONCAT() function concatenates values from multiple rows into a single string, separated by a specified delimiter. It's commonly used when you want to combine values from multiple rows within a group into a comma-separated list or another custom format.
   **Example**
   - `SELECT Department, GROUP_CONCAT(FirstName ORDER BY LastName ASC SEPARATOR ', ') AS EmployeeList`<br>
      `FROM Employees`<br>
      `WHERE Department = 'Sales'`<br>
      `GROUP BY Department;`<br>

 - **7. FIRST():**
   - **Description:** The FIRST() function returns the first value in a grouped set of values. It's typically used with the GROUP BY clause to retrieve the first value within each group.
   **Example**
   -  `SELECT Category, FIRST(ProductName) AS FirstProduct`<br>
      `FROM Products`<br>
      `GROUP BY Category;`<br>

 - **8. LAST():**
   - **Description:** The LAST() function returns the last value in a grouped set of values. However, MySQL does not have a built-in LAST() function like 
     it has FIRST(). You can achieve similar results using subqueries or ordering the data in descending order and then using LIMIT.
     **Example**
   -  `SELECT Category, ProductName AS LastProduct`<br>
      `FROM Products`<br>
      `WHERE (Category, DateAdded) IN (`<br>
      `SELECT Category, MAX(DateAdded)`<br>
      `FROM Products`<br>
      `GROUP BY Category`<br>
      `);`