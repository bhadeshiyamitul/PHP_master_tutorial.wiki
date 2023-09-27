## Getting Started with PHP Basics 

1) About PHP 
- The term PHP is an acronym for PHP: Hypertext Preprocessor. PHP is a server-side scripting language designed specifically for web development. It is open-source which means it is free to download and use. It is very simple to learn and use. The files have the extension “.php”. 
- Rasmus Lerdorf inspired the first version of PHP and participated in the later versions. It is an interpreted language and it does not require a compiler. 
   1. PHP code is executed in the server.
   2. It can be integrated with many databases such as Oracle, Microsoft SQL Server, MySQL, PostgreSQL, Sybase, and Informix.
   3. It is powerful to hold a content management system like WordPress and can be used to control user access.
   4. One of the main reasons behind this is that PHP can be easily embedded in HTML files and HTML codes can also be written in a PHP file.
   5. The thing that differentiates PHP from the client-side language like HTML is, that PHP codes are executed on the server whereas HTML codes are 
      directly rendered on the browser. PHP codes are first executed on the server and then the result is returned to the browser.
   6. The only information that the client or browser knows is the result returned after executing the PHP script on the server and not the actual PHP 
      codes present in the PHP file. Also, PHP files can support other client-side scripting languages like CSS and JavaScript.

2) Installation of PHP 
- XAMPP 
  - XAMPP is the most popular PHP development environment. XAMPP is a completely free, easy to install Apache distribution containing PHP, MySQL and 
    Perl. The XAMPP open source package has been set up to be incredibly easy to install and to use.
  - (download link)https://www.apachefriends.org/download.html

- LAMPP
  - LAMP is an open-source Web development platform that uses Linux as the operating system, Apache as the Web server, MySQL as the relational database 
    management system and PHP/Perl/Python as the object-oriented scripting language.
  - (command line) https://liangjima.com/docs/Linux/WSL/LAMP/

- WAMP
  - WampServer is a local server package for Windows, allowing you to install and host web applications that use Apache, PHP and MySQL.
  - (download link) https://www.wampserver.com/en/


3) Lets Start 
  - https://www.w3schools.com/php/default.asp

4) Basic PHP Syntax
- A PHP script or code starts with `<?php and ends with ?>`
- The default file extension for PHP files is “.php”. For example: file1.php
- A PHP file normally contains some PHP statements, variables, functions and some HTML tags as well.
- Let us start with a simple PHP script. We will create a program to print “Hello World!” using the PHP function echo.
  - `<?php`  <br>
      `echo "Hello World!";` <br>
   `?>`

5) PHP Comments
- Single Line Comment
  - `<?php`  <br>
       `echo "Hello World!"; // This is single line comment`  <br>
       `#This is also a single line comment`  <br>
    `?>`
- Multiple Line Comment
  -  `<?php`  <br>
       `/* This is a multiple line comment` <br>
       `here we print Hello World statement */` <br>
       `echo "Hello World!";` <br>
     `?>`

6) PHP Variables Rules
- A variable starts with the $ sign, followed by the name of the variable
- A variable name must start with a letter or the underscore character
- A variable name cannot start with a number
- A variable name can only contain alpha-numeric characters and underscores (A-z, 0-9, and _ )
- Variable names are case-sensitive ($age and $AGE are two different variables)
  - `<?php` <br>
      `$content = "Hello PHP!";` <br>
      `$a = 10;` <br>
      `$_msg = 'Hello again';` <br>

      `echo $content;` <br>
      `echo "<br>".$a;` <br>
      `echo "<br>".$_msg;` <br>
    `?>`

7) PHP Operators
- Arithmetic operators
- Assignment operators
- Comparison operators
- Increment/Decrement operators
- Logical operators
- String operators
- Array operators
  - For full details now open this link (https://tutorialsclass.com/php-operators/)

8) PHP Errors
 - There are four basic types of run-time errors in PHP:
   - **Notices:** These are small, non-critical errors that PHP encounters while executing a script. For example, if you are accessing a variable that 
     has not yet been defined. By default, such errors are not displayed to the user at all.
   - **Warnings:** These are some serious errors – for example, if you try to include a file using include() function and file does not exist at given 
     path. By default, these errors are displayed to the user, but they do not terminate PHP script and rest of the program executes.
   - **Fatal errors:** These are critical errors in php. For example, calling a function that does not exist. These errors immediately terminate the PHP 
     script’s execution. By default these are visible to the users in browser.
   - **Parse Error:** These errors also terminate the php script execution immediately. Beginners encounter these errors often, when there is mistake in 
     PHP code/syntax. For example, when we miss semicolon or does not close brackets properly.
   - For full details now open this link (https://tutorialsclass.com/php-errors/)

9) PHP Arrays 
 - PHP array is a linear data structure that can store more than one values under a single variable.

   **Types of Arrays**
   - **Numeric/Indexed Array −** An array with a numeric index. Values are stored and accessed in linear fashion.
   - **Associative array −** An array with strings as an index. This stores element values in association with key values rather than in a strict linear 
     index order.
   - **Multidimensional array −** An array containing one or more arrays and values are accessed using multiple indices.
   - For full details now open this link (https://tutorialsclass.com/php-array/)

