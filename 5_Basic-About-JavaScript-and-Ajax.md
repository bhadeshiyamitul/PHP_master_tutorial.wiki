## Basic About JavaScript and Ajax
   **Javascript**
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
  
    - Example 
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


