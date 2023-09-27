## MySQL And Database Management 

Get started with MySQL Queries from [https://www.javatpoint.com/mysql-queries](https://www.javatpoint.com/mysql-queries) 

Please cover below points and also do practice on the PHPMyAdmin

1) MySQL Data Types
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
   - (https://www.javatpoint.com/mysql-data-types)

2) MySQL Database
- MySQL is an open-source relational database management system (RDBMS) that efficiently stores, manages, and retrieves structured data. It uses SQL 
  (Structured Query Language) for data manipulation, provides robust data security, supports various storage engines, and is widely used for web 
  applications, business systems, and more due to its reliability and scalability.
  - (https://www.javatpoint.com/mysql-create-database) 

3) MySQL Connect
- First, we need to make connection between PHP & MySQL Server. Then, PHP will be able to interact with MySQL database and access data.
- **PHP-MySQL connection using MySQLi functions:**
   - MySQLi stands for MySQL improved. The MySQLi extension was introduced with PHP version 5.0.0. We will interact with MySQL using various PHP 
     functions starting with “mysqli_”.
   - **Syntax**
     - mysqli_connect('server','username','password','database');

4) Table & Views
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

   - (https://www.javatpoint.com/mysql-create-table)

5) MySQL Clauses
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

   - (https://www.javatpoint.com/mysql-where)

5) [Control Flow Function](https://www.javatpoint.com/mysql-if)

6) [MySQL Conditions](https://www.javatpoint.com/mysql-and)

7) [MySQL Join](https://www.javatpoint.com/mysql-join)

8) [Aggregate Functions](https://www.javatpoint.com/mysql-aggregate-functions)
