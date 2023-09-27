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

          <?PHP
          $host = "localhost";
          $username = "your_username";
          $password = "your_password";
          $database = "your_database";

          // Create a connection
          $conn = new mysqli($host, $username, $password, $database);

          // Check connection
          if ($conn->connect_error) {
              die("Connection failed: " . $conn->connect_error);
          } else {
              echo "Connected successfully!";
          }
          ?>

2) CRUD operation with single table 
    - employee table 
    - column name       
        - 'id'
        - 'name',
        - 'address',
        - 'mobile',
        - 'gender(radio button)',
        - 'hobbies(checkbox multi check)'
        - 'country (dropdown)'
        - 'status (dropdown)'
        - 'city (dropdown)'

3) Various practice examples  at least 5-6 
     - employee table column name above (one column as userid)
     - employee login column name     
         - 'id'
         - 'email'
         - 'password'
         - 'usertype' enum datatype set ('normal','client')

     - blog table column name
         - 'id'
         - 'userid'
         - 'title'
         - 'description'
         - 'image'

     
     - examples
         - register
         - login
         - display login user using session
              - (column display ('email', 'name',' address'))
         - add blog menu
              - CRUD operation blog (blog display user-wise)
              - blog data insert & update using jQuery Ajax
              - validation required (client & serve side)
         - normal user login (CRUD operation blog)
         - client user login (display only blog record not insert , update & delete)
 



