## Basics of Jquery
    **Jquery** (https://www.javatpoint.com/jquery-tutorial)
      - jQuery is a fast, small, and feature-rich JavaScript library that simplifies web development by providing an easy-to-use, cross-browser-compatible 
        way to interact with HTML documents, handle events, perform animations, and make AJAX requests. It abstracts many complex and repetitive tasks, 
        making it a powerful tool for web developers. Here's a basic description of jQuery along with an example:

      - Example: Using jQuery to Hide and Show Elements
          In this example, we'll use jQuery to hide and show a "Click me" button and a hidden message when the button is clicked.

            <!DOCTYPE html>
            <html>
            <head>
                <title>jQuery Example</title>
                <!-- Include jQuery library -->
                <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
            </head>
            <body>
            <button id="toggleButton">Click me</button>
            <p id="message" style="display: none;">Hello, jQuery!</p>
            <script>
            $(document).ready(function() {
                // Attach a click event handler to the button
                $("#toggleButton").click(function() {
                    // Toggle the visibility of the message
                    $("#message").toggle();
                });
            });
            </script>
            </body>
            </html>

     **In this example:**

        - We include the jQuery library by adding a <script> tag with the jQuery source URL. It's essential to include jQuery before your custom script.
        - We create an HTML button with the id "toggleButton" and a hidden <p> element with the id "message."
        - In the JavaScript code, we use $(document).ready() to ensure the DOM is fully loaded before executing jQuery code.
        - We attach a click event handler to the button with $("#toggleButton").click(function() { ... }). When the button is clicked, the code inside 
          the function is executed.
        - Inside the event handler, we use $("#message").toggle() to toggle the visibility of the "message" element between hidden and visible.

          <!DOCTYPE html>
          <html>
          <head>
              <title>jQuery and Ajax Example</title>
              <!-- Include jQuery library -->
              <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
          </head>
          <body>

          <h1>Random User Generator</h1>
          <button id="getUser">Get User</button>
          <div id="userInfo">
              <img id="userImage" src="" alt="User Image">
              <p><strong>Name:</strong> <span id="userName"></span></p>
              <p><strong>Email:</strong> <span id="userEmail"></span></p>
              <p><strong>Location:</strong> <span id="userLocation"></span></p>
          </div>
          <script>
          $(document).ready(function() {
              $("#getUser").click(function() {
                  $.ajax({
                      url: "YOUR FILE PATH",
                      dataType: "json",
                      success: function(data) {
                          var user = data.results[0];
                          $("#userName").text(user.name.first + " " + user.name.last);
                          $("#userEmail").text(user.email);
                          $("#userLocation").text(user.location.city + ", " + user.location.country);
                          $("#userImage").attr("src", user.picture.large);
                      },
                      error: function() {
                          alert("Error fetching user data.");
                      }
                  });
              });
          });
          </script>
          </body>
          </html>


