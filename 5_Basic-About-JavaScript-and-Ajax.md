## Basic About JavaScript and Ajax
   **Javascript** (https://www.tutorialspoint.com/javascript/index.htm)
   - Javascript is a MUST for students and working professionals to become a great Software Engineer specially when they are working in Web Development 
     Domain. I will list down some of the key advantages of learning Javascript:   

        - **Client-Side Language:** JavaScript is primarily a client-side scripting language, meaning it runs in the web browser on the user's 
           device. It can manipulate the Document Object Model (DOM) of a web page, allowing it to interact with HTML and CSS to create dynamic and 
           responsive web applications.

        - **High-Level Language:** JavaScript is a high-level language, which means it is relatively easy to read, write, and understand. It abstracts 
            many low-level details, making it accessible to developers of various skill levels.

        - **Interactivity:** JavaScript is commonly used to add interactivity to web pages. This includes actions like form validation, handling user 
           input, creating animations, and responding to user events such as clicks and keystrokes.

        - **Syntax:** JavaScript has a C-style syntax, similar to languages like C, C++, and Java. It uses semicolons to end statements and curly braces 
           to define blocks of code.

        - **Variables:** You can declare variables in JavaScript using var, let, or const. Variables can hold various types of data, including numbers, 
           strings, and objects.

        - **Data Types:** JavaScript has several data types, including:
             - **Primitive Types:** Numbers, strings, booleans, null, undefined, and symbols.
             - **Reference Types:** Objects, arrays, functions, and dates.
        - **Functions:** JavaScript supports both named and anonymous functions. Functions can be defined using the function keyword and can take 
           parameters and return values.

        - **Events:** JavaScript can respond to various events triggered by the user or the browser, such as clicks, mouse movements, key presses, and 
           form submissions. Event handlers can be used to execute code in response to these events.

        - **DOM Manipulation:** JavaScript can interact with the Document Object Model (DOM) to change the content and structure of a web page 
           dynamically. This allows for creating dynamic user interfaces and updating page content without requiring a full page reload.

        - **Libraries and Frameworks:** JavaScript has a rich ecosystem of libraries and frameworks like jQuery, React, Angular, and Vue.js that 
            simplify web development tasks and provide reusable code and components.

        - **Asynchronous Programming:** JavaScript supports asynchronous programming through features like callbacks, Promises, and async/await. This 
            allows developers to work with tasks that might take time to complete, such as fetching data from a server, without blocking the user 
            interface.

        - **Server-Side JavaScript:** While primarily used in the browser, JavaScript can also run on the server using technologies like Node.js. 
            Server-side JavaScript allows for building full-stack web applications.
  
- Example <br>
  **1. Displaying an Alert:** This example shows a simple alert message when a button is clicked.
        
        <!DOCTYPE html>
        <html>
        <body>
        <button onclick="showAlert()">Click Me</button>
        <script>
        function showAlert() {
            alert("Hello, World!");
        }
        </script>
        </body>
        </html>
   **2. Changing Text Content:** This example demonstrates how to change the text content of an HTML element when a button is clicked.
        
        <!DOCTYPE html>
        <html>
        <body>
        <p id="demo">This is a paragraph.</p>
        <button onclick="changeText()">Change Text</button>
        <script>
        function changeText() {
            document.getElementById("demo").innerHTML = "Text changed!";
        }
        </script>
        </body>
        </html>

   **3. Handling User Input:**  Capture user input from a text field and display it on the page.
        
        <!DOCTYPE html>
        <html>
        <body>
        <input type="text" id="userInput" placeholder="Type something">
        <button onclick="showInput()">Submit</button>
        <p id="output"></p>
        <script>
        function showInput() {
            var userInput = document.getElementById("userInput").value;
            document.getElementById("output").innerHTML = "You typed: " + userInput;
        }
        </script>
        </body>
        </html>

   **4. Conditional Statements:**  Use an if statement to check if a number is greater than or equal to 18.
        
        <!DOCTYPE html>
        <html>
        <body>
        <p id="output"></p>
        <script>
        var age = 20;
        if (age >= 18) {
            document.getElementById("output").innerHTML = "You are an adult.";
        } else {
            document.getElementById("output").innerHTML = "You are not an adult.";
        }
        </script>
        </body>
        </html>

   **5. Loops:** Use a for loop to display numbers from 1 to 5.
        
        <!DOCTYPE html>
        <html>
        <body>
        <p id="output"></p>
        <script>
        var result = "";
        for (var i = 1; i <= 5; i++) {
            result += i + " ";
        }
        document.getElementById("output").innerHTML = result;
        </script>
        </body>
        </html>

   **6. Arrays and Functions:** Create an array of colors and a function to display them in a list.
        
        <!DOCTYPE html>
        <html>
        <body>
        <ul id="colorList"></ul>
        <script>
        var colors = ["Red", "Green", "Blue", "Yellow", "Orange"];
        function displayColors() {
            var colorList = document.getElementById("colorList");
            for (var i = 0; i < colors.length; i++) {
                var listItem = document.createElement("li");
                listItem.textContent = colors[i];
                colorList.appendChild(listItem);
            }
        }
        displayColors();
        </script>
        </body>
        </html>

   **AJAX** (https://www.tutorialspoint.com/ajax/index.htm)
    - Ajax full form(Asynchronous JavaScript and XML) is a technology used in web development to send and receive data from a server without having to 
      reload the entire web page. It enables you to create dynamic and interactive web applications by making asynchronous requests to a server and 
      updating the content on the page dynamically. Here's a basic description of Ajax along with a few examples:
   
      **1. Fetching Data from a Server:**  In this example, we use Ajax to fetch data from a server (in this case, a JSON file) and display it on a web 
           page without refreshing the page.
       
        `<!DOCTYPE html>`<br>
        `<html>`<br>
        `<body>`<br>
        `<button onclick="loadData()">Load Data</button>`<br>
        `<p id="data"></p>`<br>
          `<script>`<br>
            `function loadData() {`<br>
            `var xhr = new XMLHttpRequest();`<br>
            `xhr.onreadystatechange = function() {`<br>
            `if (xhr.readyState == 4 && xhr.status == 200) {`<br>
            `var data = JSON.parse(xhr.responseText);`<br>
            `document.getElementById("data").innerHTML = data.message;`<br>
            `}`<br>
            `};`<br>
            `xhr.open("GET", "data.json", true);`<br>
            `xhr.send();`<br>
            `}`<br>
          `</script>`<br>
        `</body>`<br>
        `</html>`<br>

        **2. Submitting Form Data:** This example shows how to use Ajax to submit form data to a server without reloading the page.

        `<!DOCTYPE html>`<br>
        `<html>`<br>
        `<body>`<br>
        `<form id="myForm">`<br>
        `<input type="text" name="name" placeholder="Name">`<br>
        `<input type="email" name="email" placeholder="Email">`<br>
        `<button type="button" onclick="submitForm()">Submit</button>`<br>
        `</form>`<br>
        `<p id="response"></p>`<br>
          `<script>`<br>
            `function submitForm() {`<br>
            `var form = document.getElementById("myForm");`<br>
            `var formData = new FormData(form);`<br>
            `var xhr = new XMLHttpRequest();`<br>
            `xhr.onreadystatechange = function() {`<br>
            `if (xhr.readyState == 4 && xhr.status == 200) {`<br>
            `document.getElementById("response").innerHTML = xhr.responseText;`<br>
            `}`<br>
            `};`<br>
            `xhr.open("POST", "process.php", true);`<br>
            `xhr.send(formData);`<br>
            `}`<br>
          `</script>`<br>
        `</body>`<br>
        `</html>`<br>

        **3. Auto-Suggest Search:** In this example, Ajax is used to provide auto-suggestions as a user types in a search box.

        `<!DOCTYPE html>`<br>
        `<html>`<br>
        `<body>`<br>
        `<input type="text" id="search" onkeyup="getSuggestions()">`<br>
        `<ul id="suggestions"></ul>`<br>
          `<script>`<br>
            `function getSuggestions() {`<br>
            `var input = document.getElementById("search").value;`<br>
            `var xhr = new XMLHttpRequest();`<br>
            `xhr.onreadystatechange = function() {`<br>
            `if (xhr.readyState == 4 && xhr.status == 200) {`<br>
            `var suggestions = JSON.parse(xhr.responseText);`<br>
            `var list = document.getElementById("suggestions");`<br>
            `list.innerHTML = "";`<br>
            `suggestions.forEach(function(item) {`<br>
              `var listItem = document.createElement("li");`<br>
              `listItem.textContent = item;`<br>
              `list.appendChild(listItem);`<br>
            `});`<br>
            `}`<br>
            `};`<br>
            `xhr.open("GET", "suggest.php?q=" + input, true);`<br>
            `xhr.send();`<br>
            `}`<br>
          `</script>`<br>
        `</body>`<br>
        `</html>`<br>




