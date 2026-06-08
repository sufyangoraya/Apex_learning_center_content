# Web Dev - Week 1: HTML Fundamentals

Welcome to Week 1 of your Web Development course! This week, we start with the absolute foundation of every single website: **HTML**.

---

### **Part 1: What is HTML?**

**HTML** stands for **H**yper**T**ext **M**arkup **L**anguage. It is **not** a programming language. Instead, it is a **markup language** used to define the **structure and content** of a web page.

*   Think of it like the **skeleton** of a human body. It provides the structure and holds everything in its proper place.
*   It uses a system of **tags** to tell the web browser (like Chrome or Firefox) what each piece of content is. For example, `<h1>` tells the browser, "This is a main heading."

---

### **Part 2: The Basic Structure of an HTML Document**

Every HTML document has the same fundamental structure. Create a new file in a text editor (like Notepad or Visual Studio Code) and save it as `index.html`. All HTML files must end with the `.html` extension.

Here is the boilerplate code for any web page:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>My First Web Page</title>
  </head>
  <body>
    <!-- Your content will go here! -->
  </body>
</html>
```

Let's break this down:
*   **`<!DOCTYPE html>`:** The very first line. It declares that this is an HTML5 document.
*   **`<html>`:** The root element. All other elements go inside this tag.
*   **`<head>`:** This section contains meta-information about the page that is **not** displayed to the user. This includes things like the page title, links to stylesheets (which we'll learn about next week), and other metadata.
*   **`<title>`:** The text you put here will appear in the browser's tab.
*   **`<body>`:** This is the most important section. **All visible content** of your web page—headings, paragraphs, images, links—goes inside the `<body>` tag.

**Anatomy of a Tag:**
*   Most tags have an opening tag (e.g., `<h1>`) and a closing tag (e.g., `</h1>`).
*   The closing tag is identical to the opening tag but with a forward slash (`/`) before the tag name.

---

### **Part 3: Common HTML Tags for Content**

Here are the most essential tags you will use to build your content. All of these go inside the `<body>` of your document.

**Headings:**
Used for titles and subtitles. There are six levels, from most important (`<h1>`) to least important (`<h6>`).
```html
<h1>This is a Main Heading</h1>
<h2>This is a Sub-heading</h2>
<h3>This is a smaller sub-heading</h3>
```

**Paragraphs:**
Used for blocks of regular text.
```html
<p>This is a paragraph of text. It can contain many sentences.</p>
```

**Links (Anchor Tags):**
Used to create hyperlinks to other pages.
```html
<a href="https://www.google.com">Click here to go to Google</a>
```
*   The `<a>` tag is the anchor tag.
*   The `href` is an **attribute**. It specifies the destination URL (the **h**ypertext **ref**erence).
*   The text between the opening `<a>` and closing `</a>` tags is the clickable part of the link.

**Images:**
Used to display an image. This is a self-closing tag, meaning it does not have a closing tag.
```html
<img src="https://www.w3schools.com/html/pic_trulli.jpg" alt="Italian Trulli houses">
```
*   The `<img>` tag is the image tag.
*   The `src` attribute is the **source** of the image. This can be a URL or a local file path.
*   The `alt` attribute is the **alternative text**. This text is displayed if the image cannot load, and it is crucial for accessibility as screen readers will read it aloud to visually impaired users. **Always include an `alt` attribute.**

---

### **Part 4: Putting It All Together**

Here is what a complete, simple HTML file looks like.

```html
<!DOCTYPE html>
<html>
  <head>
    <title>My Awesome Web Page</title>
  </head>
  <body>
    <h1>Welcome to My Page!</h1>
    <p>This is my very first website. It's simple, but it's a great start.</p>
    <h2>Here are some useful resources:</h2>
    <a href="https://www.w3schools.com/html/">Learn more HTML</a>
    <h2>Here is a picture:</h2>
    <img src="https://www.w3schools.com/html/pic_trulli.jpg" alt="Italian Trulli houses" width="500">
  </body>
</html>
```
*(Note: I added a `width` attribute to the image tag to control its size).*

---

### **Week 1 Challenge**

1.  Open a plain text editor (like Notepad, or preferably a code editor like VS Code).
2.  Create a new file.
3.  Write the full HTML boilerplate structure (`<!DOCTYPE html>`, `<html>`, etc.).
4.  Give your page a **title** of your own choosing.
5.  In the `<body>`, add the following:
    *   A main heading (`<h1>`) with your name.
    *   A paragraph (`<p>`) with a short sentence about yourself.
    *   A sub-heading (`<h2>`) that says "My Favorite Websites".
    *   An **unordered list** (`<ul>`) with a few list items (`<li>`), where each list item is a **link** (`<a>`) to one of your favorite websites.
6.  Save the file as `my_page.html`.
7.  Find the file on your computer and **double-click it**. It should open in your default web browser for you to see!

Congratulations on completing Week 1! You have built your first web page. Next week, we will learn **CSS**, the language used to style our HTML and make it look good.
