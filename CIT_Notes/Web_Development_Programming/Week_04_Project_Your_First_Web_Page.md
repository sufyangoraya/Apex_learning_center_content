# Web Dev - Week 4: Your First Web Page (Project)

Welcome to Week 4, our final week. It's time to combine everything you've learned: HTML for structure, CSS for style, and JavaScript for interactivity.

**Our Project:** We will build a simple but fun "Random Color Generator". The page will have a button, and every time you click it, the background color of the page will change to a random new color, and the name of that color will be displayed.

---

### **Step 1: Set Up Your Files**

In your `Web_Development_Programming` folder, create the three files we will need:
1.  `index.html`
2.  `style.css`
3.  `script.js`

---

### **Step 2: The HTML Structure (`index.html`)**

First, we'll build the skeleton of our page. The HTML is very simple. We need a main container, a heading to show the color's code, and a button to click.

Copy the following code into your `index.html` file:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Random Color Generator</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <main>
        <div class="container">
            <h1>Current Color: <span id="color-code">#FFFFFF</span></h1>
            <button id="change-color-btn">Change Color</button>
        </div>
    </main>

    <script src="script.js"></script>
</body>
</html>
```
*   We've linked our CSS and JS files.
*   We have a `<h1>` with a `<span>` inside it. A `<span>` is an inline element that's perfect for targeting a small piece of text with JavaScript. We've given it an `id` of `color-code`.
*   We have a `<button>` with an `id` of `change-color-btn`.

---

### **Step 3: The CSS Styling (`style.css`)**

Next, let's add some style to make our page look clean and centered. This CSS uses Flexbox (`display: flex;`) to easily center the container in the middle of the page.

Copy the following code into your `style.css` file:

```css
/* Basic reset */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: sans-serif;
    /* We'll add a transition to make the color change smooth */
    transition: background-color 0.5s;
}

main {
    min-height: 100vh; /* Make the main section at least the full height of the viewport */
    display: flex;
    justify-content: center;
    align-items: center;
}

.container {
    text-align: center;
}

h1 {
    font-size: 2rem;
    background-color: white;
    padding: 20px;
    border-radius: 10px;
}

button {
    margin-top: 20px;
    padding: 10px 20px;
    font-size: 1rem;
    border: 2px solid black;
    border-radius: 5px;
    cursor: pointer;
}
```

---

### **Step 4: The JavaScript Logic (`script.js`)**

This is where the magic happens. We need to write code that generates a random color, and then add an event listener to our button to trigger the change.

Copy the following code into your `script.js` file:

```javascript
// 1. Get references to our HTML elements
const changeColorBtn = document.getElementById('change-color-btn');
const colorCodeSpan = document.getElementById('color-code');
const body = document.body;

// 2. Create a function to generate a random hex color
function getRandomHexColor() {
    const letters = '0123456789ABCDEF';
    let color = '#';
    for (let i = 0; i < 6; i++) {
        color += letters[Math.floor(Math.random() * 16)];
    }
    return color;
}

// 3. Create the main function that will be called on click
function changeColor() {
    // Get a new random color
    const newColor = getRandomHexColor();

    // Update the background color of the page
    body.style.backgroundColor = newColor;

    // Update the text content of the span to show the new color code
    colorCodeSpan.textContent = newColor;
}

// 4. Add the 'click' event listener to our button
changeColorBtn.addEventListener('click', changeColor);

```
**How it works:**
1.  We grab the button, the `span` where we display the text, and the `body` element.
2.  The `getRandomHexColor` function builds a random color code (like `#3A86FF`) by picking 6 random characters from the `letters` string.
3.  The `changeColor` function is the main logic. It calls `getRandomHexColor` to get a new color, then it changes the `backgroundColor` style of the `body`, and finally, it updates the `textContent` of our `span` element.
4.  The `addEventListener` ties our `changeColor` function to the button's `click` event.

---

### **Run Your Project!**

Save all three files (`index.html`, `style.css`, and `script.js`) in the same folder. Find `index.html` on your computer and double-click it to open it in your browser. Click the button and watch your first interactive web application come to life!

---

### **Final Course Conclusion**

**An enormous and heartfelt congratulations on completing this entire course!**

Over the past several weeks, you have built an incredible foundation across the entire landscape of modern Information Technology.

*   In **IT Fundamentals**, you learned what a computer is, how networks function, and how to keep yourself secure in a digital world.
*   In **Microsoft Office**, you progressed from a beginner to a power user, capable of creating professional Word documents, analyzing data with Excel, and designing engaging PowerPoint presentations.
*   In **Web Development**, you learned the three core languages of the web—HTML, CSS, and JavaScript—and have now successfully built your first interactive web page.

This is a massive accomplishment. The skills you have learned are practical, valuable, and the bedrock of countless careers. You now have the knowledge to explore any of these fields in greater depth.

Thank you for your dedication. I wish you the very best in all your future projects and learning.
