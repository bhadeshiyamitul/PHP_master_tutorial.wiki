## Working with PHP and MySQL

1) Basic of Database Connection 
   - **1 Choose a Database Server:**
       You need to decide which database server you want to connect to. Common choices include MySQL, PostgreSQL, SQLite, Microsoft SQL Server, and more. 
       Ensure that the chosen database server is installed and running.

   - **2 Install a Database Extension:**
       Depending on the database server you choose, you may need to install the corresponding PHP database extension. For example, for MySQL, you'll 
       typically use the mysqli or PDO extension, both of which need to be enabled in your PHP installation.

   - **3 Configure Connection Details:**
       You'll need to gather the necessary information to connect to the database, including:
       -  Database host (server) name or IP address.
       -  Database port (if not using the default port).
       -  Database name.
       -  Database username and password.

   - **4 Write PHP Code for Database Connection:**
       Use PHP code to establish a connection to the database. Depending on the database extension you choose, you'll use different functions and 
       methods.Here are examples for connecting using mysqli extensions:

          `<?PHP` <br>
          `$host = "localhost";`<br>
          `$username = "your_username";`<br>
          `$password = "your_password";`<br>
          `$database = "your_database";`<br>

          `// Create a connection`<br>
          `$conn = new mysqli($host, $username, $password, $database);`<br>

          `// Check connection`<br>
          `if ($conn->connect_error) {`<br>
              `die("Connection failed: " . $conn->connect_error);`<br>
          `} else {`<br>
              `echo "Connected successfully!";`<br>
          `}`<br>
          `?>`<br>

2) CRUD operation with single table 

3) Various practice examples  at least 5-6 
