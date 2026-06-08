# Web Dev - Week 3: JavaScript Fundamentals

Welcome to Week 3. We've built the skeleton (HTML) and added the clothing (CSS). Now, we add the **brain and muscles** with **JavaScript (JS)**. JavaScript is a true programming language that runs in the web browser and allows you to create interactive, dynamic experiences for your users.

---

### **Part 1: What is JavaScript and How to Add It?**

JavaScript lets you change HTML and CSS on the fly in response to user actions, like clicks and scrolls. It's what makes modern web applications possible.

Like CSS, the best practice is to use an **External Script**.

1.  Create a new file in the same folder as your `index.html` and `style.css`.
2.  Save this new file as `script.js`. All JavaScript files must end with the `.js` extension.
3.  Now, you need to link your HTML file to your JS file. You do this by adding a `<script>` tag. **Crucially, this tag should be placed at the very end of your `<body>` section in your `index.html` file.** This ensures all your HTML content has loaded before the script tries to run.

Your `index.html` body might now look like this:
```html
<body>
  <h1>Welcome to My Page!</h1>
  <p>Some interesting text.</p>
  
  <!-- All your other content goes above this line -->
  <script src="script.js"></script>
</body>
```

---

### **Part 2: Core Programming Concepts**

Let's look at the absolute basics of the JavaScript language.

**Variables:**
A variable is a container for storing a value. In modern JavaScript, we declare variables with `let` (for values that can change) and `const` (for constant values that won't change).

```javascript
// This is a JavaScript comment
let score = 10; // score can be changed later
score = 15;

const name = "Alice"; // name cannot be changed
```

**Functions:**
A function is a reusable block of code that performs a specific task. You define a function once, and then you can "call" it many times.

```javascript
function greet() {
  // Code inside the function
  console.log("Hello, world!"); 
}

// Call the function to make it run
greet(); 
```
*The `console.log()` command is a useful debugging tool that prints messages to the browser's developer console (usually opened with the F12 key).*

---

### **Part 3: The Document Object Model (DOM)**

When your HTML file is loaded by the browser, it creates a live model of your page called the **Document Object Model (DOM)**. JavaScript can interact with this DOM to find, change, add, or delete HTML elements.

The first step is to get a reference to an HTML element. The easiest way to do this is by giving an element an `id` attribute in your HTML.

**HTML (`index.html`):**
```html
<p id="myParagraph">This is the original text.</p>
```

Now, in your JavaScript (`script.js`), you can grab this element:
```javascript
const paragraph = document.getElementById("myParagraph");
```

Once you have the element stored in a variable, you can manipulate it. For example, you can change its content:
```javascript
paragraph.textContent = "This text was changed by JavaScript!";
```

---

### **Part 4: Handling Events**

An **event** is an action that happens in the browser, like a user clicking a button, hovering over an element, or pressing a key. You can use JavaScript to "listen" for these events and run a function when they occur.

This is the key to interactivity.

**Example: A "Click" Event**

**HTML (`index.html`):**
Let's add a button and a paragraph with `id`s.
```html
<p id="message">Click the button!</p>
<button id="changeTextBtn">Change Text</button>
```

**JavaScript (`script.js`):**
1.  First, get references to both the button and the paragraph elements.
2.  Then, add an "event listener" to the button that listens for a 'click'.
3.  Tell the event listener to run a function when the click happens.

```javascript
// 1. Get references to the elements
const messageParagraph = document.getElementById("message");
const changeButton = document.getElementById("changeTextBtn");

// 2. Define the function that will run on click
function updateMessage() {
  messageParagraph.textContent = "The button was clicked!";
}

// 3. Add the event listener to the button
changeButton.addEventListener('click', updateMessage);
```
Now, when you open your `index.html` file in a browser and click the button, the `updateMessage` function will run, and the text of the paragraph will change.

---

### **Week 3 Challenge**

1.  Open the `my_page.html` and `style.css` files from last week.
2.  Create a new file and save it as `script.js` in the same folder.
3.  **Link** the script to your HTML file by adding the `<script>` tag at the bottom of the `<body>`.
4.  In your HTML file, add a new `<h2>` with an `id` of "main-heading". Also, add a `<button>` with an `id` of "my-button" below it. Give the button some text like "Click Me".
5.  In your `script.js` file, write the JavaScript code to do the following:
    *   Get a reference to the heading (`#main-heading`) and the button (`#my-button`).
    *   Create a function that changes the `textContent` of the heading to "This was changed by JavaScript!".
    *   Add a `'click'` event listener to the button that calls your new function.
6.  Save all files and open `my_page.html` in your browser. When you click the button, the heading text should change.

Congratulations on completing Week 3! You've taken your first steps into programming and can now make your web pages interactive. Next week is our final week, where we'll have a **capstone project** to combine HTML, CSS, and JavaScript.
