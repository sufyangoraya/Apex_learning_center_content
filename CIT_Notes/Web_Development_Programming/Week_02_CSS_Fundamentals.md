# Web Dev - Week 2: CSS Fundamentals

Welcome to Week 2. Last week, we created the structure of a web page with HTML. This week, we'll learn how to add style, design, and layout using **CSS (Cascading Style Sheets)**.

---

### **Part 1: What is CSS?**

If HTML is the **skeleton** of your web page, CSS is the **clothing, hair, and makeup**. It is a language used to describe the *presentation* of a document written in HTML. It controls the colors, fonts, layout, and overall visual appearance.

**How to Add CSS to Your HTML:**
There are three ways to add CSS, but we will focus on the best practice: an **External Stylesheet**.

1.  Create a new file in the same folder as your `index.html` file.
2.  Save this new file as `style.css`. All CSS files must end with the `.css` extension.
3.  Now, you need to *link* your HTML file to your CSS file. You do this by adding a special `<link>` tag inside the `<head>` section of your `index.html` file.

Your `index.html` head section should now look like this:
```html
<head>
  <title>My Awesome Web Page</title>
  <link rel="stylesheet" href="style.css">
</head>
```
*   The `rel="stylesheet"` attribute tells the browser that this is a stylesheet.
*   The `href="style.css"` attribute points to the CSS file you want to use.

Now, any styles you write in your `style.css` file will be applied to your `index.html` page.

---

### **Part 2: CSS Syntax - Writing the Rules**

CSS works by defining "rules". Each rule has three parts: a **selector**, a **property**, and a **value**.

```css
/* This is a CSS comment */

selector {
  property: value;
}
```

*   **Selector:** This specifies *which HTML element(s)* you want to style. You can select elements by their tag name (e.g., `h1`, `p`, `body`).
*   **Property:** The visual characteristic you want to change (e.g., `color`, `font-size`).
*   **Value:** The new setting for the property (e.g., `blue`, `16px`).

**Example:**
To make all `<h1>` headings blue and all `<p>` paragraphs have a font size of 16 pixels, you would write the following in your `style.css` file:

```css
h1 {
  color: blue;
}

p {
  font-size: 16px;
}
```

---

### **Part 3: Common CSS Properties**

Here are a few of the most common properties to get you started.

**For Text:**
*   `color`: Changes the text color. (e.g., `color: red;` or `color: #FF0000;`)
*   `font-size`: Changes the size of the text. (e.g., `font-size: 1.2em;` or `font-size: 18px;`)
*   `font-family`: Changes the typeface. It's best to provide a "font stack" in case the user doesn't have the first font installed. (e.g., `font-family: Arial, sans-serif;`)
*   `text-align`: Aligns the text within its element. (e.g., `text-align: center;`)

**For Backgrounds:**
*   `background-color`: Changes the background color of an element.

**Example `style.css` file:**
```css
body {
  background-color: #f0f0f0; /* A light grey background for the whole page */
  font-family: Helvetica, Arial, sans-serif;
}

h1 {
  color: #333333; /* A dark grey color for the main heading */
  text-align: center;
}

p {
  color: #555555; /* A medium grey for paragraph text */
  font-size: 16px;
}
```

---

### **Part 4: The Box Model - The Foundation of Layout**

This is the most important concept in CSS layout. Every single element on your page is a rectangular box. The **Box Model** describes the different layers of this box. From the inside out, they are:

1.  **Content:** The actual text, image, or other content.
2.  **Padding:** The transparent space *between* the content and the border. It's like the bubble wrap inside the box.
3.  **Border:** The line that goes *around* the padding and content. You can set its `border-width`, `border-style` (e.g., `solid`, `dotted`), and `border-color`.
4.  **Margin:** The transparent space *outside* the border. It's the space between this box and other boxes around it.

**Example:**
```css
p {
  padding: 20px; /* 20 pixels of space on all four sides inside the border */
  border: 1px solid black; /* A 1-pixel thick, solid black border */
  margin: 40px; /* 40 pixels of space on all four sides outside the border */
}
```
Understanding this model is the key to understanding how to space elements out and create layouts.

---

### **Week 2 Challenge**

1.  Open the `my_page.html` file you created in Week 1.
2.  Create a new file and save it as `style.css` in the same folder.
3.  **Link** the stylesheet to your HTML file by adding the `<link>` tag in the `<head>` section.
4.  In your `style.css` file, write rules to do the following:
    *   Change the `background-color` of the entire `body` to a light color.
    *   Center your `<h1>` heading and change its `font-family`.
    *   Change the `color` of your `<p>` tag.
    *   Give your `<ul>` (unordered list) element a `border` and some `padding`.
5.  Save both files and open `my_page.html` in your browser. It should now be styled!

Congratulations on completing Week 2! You now know how to control the look and feel of a website. Next week, we will learn **JavaScript**, the language that breathes life and interactivity into your web pages.
