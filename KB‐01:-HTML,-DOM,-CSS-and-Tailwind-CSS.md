# HTML, DOM, CSS and Tailwind CSS  
## Beginner to Advanced Practical Learning Guide

This documentation is designed for:

- Students
- Beginners
- Interns
- Junior frontend developers

This guide explains frontend development from basics with practical examples that can be directly executed in a browser.

---

# MODULE 1: INTRODUCTION TO WEB DEVELOPMENT

# 1. What is a Website?

A website is a collection of webpages connected together using links.

Examples:

- Google
- YouTube
- Amazon
- Netflix

A website can contain:

- Text
- Images
- Videos
- Forms
- Buttons
- Navigation menus

---

# 2. Frontend Technologies

Frontend development mainly uses three technologies.

| Technology | Purpose |
|---|---|
| HTML | Structure |
| CSS | Styling |
| JavaScript | Interactivity |

---

# Example

When you open YouTube:

| Technology | Usage |
|---|---|
| HTML | Creates video layout |
| CSS | Adds colors and design |
| JavaScript | Handles likes and comments |

---

# MODULE 2: HTML

# 3. Introduction to HTML

HTML stands for:

```text
HyperText Markup Language
```

HTML creates the structure of webpages.

HTML defines:

- Headings
- Paragraphs
- Images
- Tables
- Forms
- Buttons

HTML does NOT handle design.

---

# 4. Creating Your First HTML Page

The following example creates a simple webpage.

---

# Code Example

```html
<!DOCTYPE html>

<html>

<head>

    <title>My First Website</title>

</head>

<body>

    <h1>Hello Students</h1>

    <p>Welcome to frontend development.</p>

</body>

</html>
```

---

# Explanation

| Code | Meaning |
|---|---|
| `<!DOCTYPE html>` | Declares HTML5 |
| `<html>` | Root element |
| `<head>` | Invisible webpage information |
| `<title>` | Browser tab title |
| `<body>` | Visible webpage content |
| `<h1>` | Main heading |
| `<p>` | Paragraph |

---

# 5. HTML Headings

HTML provides six heading levels.

Headings help organize webpage content properly.

Search engines also use headings to understand webpage structure.

---

# Code Example

```html
<!DOCTYPE html>

<html>

<head>

    <title>HTML Headings</title>

</head>

<body>

    <h1>Main Heading</h1>

    <h2>Sub Heading</h2>

    <h3>Section Heading</h3>

    <h4>Smaller Heading</h4>

    <h5>Very Small Heading</h5>

    <h6>Smallest Heading</h6>

</body>

</html>
```

---

# Explanation

| Tag | Purpose |
|---|---|
| h1 | Largest heading |
| h2 | Second largest heading |
| h3 | Section heading |
| h6 | Smallest heading |

---

# 6. HTML Paragraphs

Paragraph tags are used to display blocks of text.

Paragraphs automatically create spacing between content.

---

# Code Example

```html
<!DOCTYPE html>

<html>

<head>

    <title>Paragraph Example</title>

</head>

<body>

    <p>
        HTML creates webpage structure.
    </p>

    <p>
        CSS creates webpage design.
    </p>

    <p>
        JavaScript creates webpage interactivity.
    </p>

</body>

</html>
```

---

# Explanation

| Tag | Purpose |
|---|---|
| p | Creates paragraph |
| body | Contains visible content |

---

# 7. HTML Text Formatting

HTML provides tags for formatting text.

Formatting improves readability and highlights important information.

---

# Code Example

```html
<!DOCTYPE html>

<html>

<head>

    <title>Text Formatting</title>

</head>

<body>

    <b>Bold Text</b>

    <br><br>

    <strong>Important Text</strong>

    <br><br>

    <i>Italic Text</i>

    <br><br>

    <u>Underlined Text</u>

</body>

</html>
```

---

# Explanation

| Tag | Purpose |
|---|---|
| b | Bold text |
| strong | Important text |
| i | Italic text |
| u | Underlined text |
| br | Line break |

---

# 8. HTML Links

Links connect webpages together.

Without links, internet navigation would not exist.

---

# Code Example

```html
<!DOCTYPE html>

<html>

<head>

    <title>Links Example</title>

</head>

<body>

    <a 

        href="https://google.com"

        target="_blank"

    >

        Open Google

    </a>

    <br><br>

    <a 

        href="https://github.com"

        target="_blank"

    >

        Open GitHub

    </a>

</body>

</html>
```

---

# Explanation

| Attribute | Meaning |
|---|---|
| href | Destination URL |
| target="_blank" | Opens new browser tab |

---

# 9. HTML Images

Images are added using the `<img>` tag.

Images improve webpage appearance and user engagement.

---

# Code Example

```html
<!DOCTYPE html>

<html>

<head>

    <title>Image Example</title>

</head>

<body>

    <img 

        src="https://via.placeholder.com/300"

        alt="Student Image"

        width="300"

        height="200"

    >

</body>

</html>
```

---

# Explanation

| Attribute | Meaning |
|---|---|
| src | Image URL |
| alt | Accessibility text |
| width | Image width |
| height | Image height |

---

# 10. HTML Lists

Lists organize content clearly.

HTML supports two major list types.

- Ordered List
- Unordered List

---

# Code Example

```html
<!DOCTYPE html>

<html>

<head>

    <title>Lists Example</title>

</head>

<body>

    <h2>Ordered List</h2>

    <ol>

        <li>Wake Up</li>

        <li>Study HTML</li>

        <li>Practice Coding</li>

    </ol>

    <h2>Unordered List</h2>

    <ul>

        <li>HTML</li>

        <li>CSS</li>

        <li>JavaScript</li>

    </ul>

</body>

</html>
```

---

# Explanation

| Tag | Meaning |
|---|---|
| ol | Ordered list |
| ul | Unordered list |
| li | List item |

---

# 11. HTML Tables

Tables display structured information.

Tables are commonly used in dashboards and admin panels.

---

# Code Example

```html
<!DOCTYPE html>

<html>

<head>

    <title>Table Example</title>

</head>

<body>

    <table border="1">

        <tr>

            <th>Name</th>

            <th>Department</th>

            <th>Salary</th>

        </tr>

        <tr>

            <td>Rahul</td>

            <td>Developer</td>

            <td>50000</td>

        </tr>

        <tr>

            <td>Priya</td>

            <td>Designer</td>

            <td>45000</td>

        </tr>

    </table>

</body>

</html>
```

---

# Explanation

| Tag | Meaning |
|---|---|
| table | Creates table |
| tr | Table row |
| th | Table heading |
| td | Table data |

---

# 12. HTML Forms

Forms collect user information.

Examples:

- Login forms
- Registration forms
- Contact forms

---

# Code Example

```html
<!DOCTYPE html>

<html>

<head>

    <title>Form Example</title>

</head>

<body>

<form>

    <label>Full Name</label>

    <input type="text">

    <br><br>

    <label>Email</label>

    <input type="email">

    <br><br>

    <label>Password</label>

    <input type="password">

    <br><br>

    <label>Gender</label>

    <input type="radio" name="gender">
    Male

    <input type="radio" name="gender">
    Female

    <br><br>

    <button>

        Register

    </button>

</form>

</body>

</html>
```

---

# Explanation

| Input Type | Purpose |
|---|---|
| text | Text input |
| email | Email validation |
| password | Hidden input |
| radio | Single selection |

---

# MODULE 3: CSS

# 13. Introduction to CSS

CSS stands for:

```text
Cascading Style Sheets
```

CSS controls webpage appearance.

CSS handles:

- Colors
- Fonts
- Layout
- Spacing
- Animations

Without CSS, websites look plain.

---

# 14. Inline CSS

Inline CSS is written directly inside HTML tags.

This approach is mainly used for quick testing.

---

# Code Example

```html
<!DOCTYPE html>

<html>

<head>

    <title>Inline CSS</title>

</head>

<body>

    <h1 style="color:red; font-size:50px;">

        Welcome Students

    </h1>

    <p style="color:blue; font-size:20px;">

        This paragraph uses inline CSS.

    </p>

</body>

</html>
```

---

# Explanation

| Property | Meaning |
|---|---|
| color:red | Red text |
| font-size:50px | Text size |
| style | Inline CSS attribute |

---

# 15. Internal CSS

Internal CSS is written inside the `<style>` tag.

This approach is useful for styling a single webpage.

---

# Code Example

```html
<!DOCTYPE html>

<html>

<head>

    <title>Internal CSS</title>

    <style>

        body {

            background-color: lightgray;

        }

        h1 {

            color: blue;

            font-size: 50px;

        }

        p {

            color: darkgreen;

            font-size: 20px;

        }

    </style>

</head>

<body>

    <h1>Frontend Development</h1>

    <p>This webpage uses internal CSS.</p>

</body>

</html>
```

---

# Explanation

| Selector | Purpose |
|---|---|
| body | Styles entire page |
| h1 | Styles headings |
| p | Styles paragraphs |

---

# 16. External CSS

External CSS stores styles inside a separate `.css` file.

This is the industry standard approach.

---

# HTML File

Save this file as:

```text
index.html
```

---

# Code Example

```html
<!DOCTYPE html>

<html>

<head>

    <title>External CSS</title>

    <link rel="stylesheet" href="style.css">

</head>

<body>

    <h1>Frontend Development</h1>

    <p>This webpage uses external CSS.</p>

</body>

</html>
```

---

# CSS File

Save this file as:

```text
style.css
```

---

# Code Example

```css
body {

    background-color: #f2f2f2;

}

h1 {

    color: purple;

    font-size: 50px;

}

p {

    color: gray;

    font-size: 20px;

}
```

---

# Explanation

| Part | Meaning |
|---|---|
| link | Connects CSS file |
| rel="stylesheet" | CSS relationship |
| href | CSS file path |

---

# 17. CSS Selectors

Selectors target HTML elements.

---

# Code Example

```html
<!DOCTYPE html>

<html>

<head>

<style>

    /* Element selector */
    p {

        color: red;

    }

    /* Class selector */
    .card {

        background-color: lightblue;

        padding: 20px;

    }

    /* ID selector */
    #header {

        color: green;

    }

</style>

</head>

<body>

    <h1 id="header">

        Website Header

    </h1>

    <div class="card">

        Student Card

    </div>

    <p>

        Paragraph Example

    </p>

</body>

</html>
```

---

# Explanation

| Selector | Symbol | Purpose |
|---|---|---|
| Element | none | Targets tags |
| Class | . | Reusable styling |
| ID | # | Unique styling |

---

# 18. CSS Box Model

Every HTML element behaves like a box.

The box model contains:

- Content
- Padding
- Border
- Margin

---

# Code Example

```html
<!DOCTYPE html>

<html>

<head>

<style>

.card {

    width: 300px;

    padding: 20px;

    border: 5px solid black;

    margin: 50px;

    background-color: lightblue;

}

</style>

</head>

<body>

<div class="card">

    Student Card

</div>

</body>

</html>
```

---

# Explanation

| Property | Purpose |
|---|---|
| width | Element width |
| padding | Inner spacing |
| border | Outline |
| margin | Outer spacing |

---

# 19. Flexbox

Flexbox simplifies layout alignment.

Flexbox is widely used in modern websites.

---

# Code Example

```html
<!DOCTYPE html>

<html>

<head>

<style>

.container {

    display: flex;

    justify-content: space-around;

    align-items: center;

    height: 300px;

    background-color: lightgray;

}

.box {

    width: 100px;

    height: 100px;

    background-color: blue;

    color: white;

    display: flex;

    justify-content: center;

    align-items: center;

}

</style>

</head>

<body>

<div class="container">

    <div class="box">1</div>

    <div class="box">2</div>

    <div class="box">3</div>

</div>

</body>

</html>
```

---

# Explanation

| Property | Purpose |
|---|---|
| display:flex | Enables flexbox |
| justify-content | Horizontal alignment |
| align-items | Vertical alignment |

---

# 20. CSS Grid

Grid creates two-dimensional layouts.

Grid is commonly used for dashboards and galleries.

---

# Code Example

```html
<!DOCTYPE html>

<html>

<head>

<style>

.grid-container {

    display: grid;

    grid-template-columns: repeat(2,1fr);

    gap: 20px;

}

.box {

    background-color: orange;

    padding: 50px;

}

</style>

</head>

<body>

<div class="grid-container">

    <div class="box">1</div>

    <div class="box">2</div>

    <div class="box">3</div>

    <div class="box">4</div>

</div>

</body>

</html>
```

---

# Explanation

| Property | Meaning |
|---|---|
| display:grid | Enables grid |
| repeat(2,1fr) | Two equal columns |
| gap | Space between boxes |

---

# 21. Responsive Design

Responsive websites adapt to mobile screens.

Modern websites must work properly on:

- Mobile
- Tablet
- Desktop

---

# Code Example

```html
<!DOCTYPE html>

<html>

<head>

<style>

.container {

    display: flex;

    gap: 20px;

}

.box {

    width: 200px;

    height: 200px;

    background-color: blue;

}

@media (max-width: 768px) {

    .container {

        flex-direction: column;

    }

}

</style>

</head>

<body>

<div class="container">

    <div class="box"></div>

    <div class="box"></div>

</div>

</body>

</html>
```

---

# Explanation

| Code | Meaning |
|---|---|
| @media | Responsive rule |
| max-width:768px | Mobile screens |
| flex-direction:column | Vertical layout |

---

# MODULE 4: TAILWIND CSS

# 22. Introduction to Tailwind CSS

Tailwind is a utility-first CSS framework.

Instead of writing separate CSS files, you directly use utility classes.

---

# Traditional CSS

```css
.card {

    background-color: blue;

    padding: 20px;

}
```

---

# Tailwind Equivalent

```html
<div class="bg-blue-500 p-5">
```

---

# 23. Tailwind Card Example

```html
<!DOCTYPE html>

<html>

<head>

    <title>Tailwind Example</title>

    <script src="https://cdn.tailwindcss.com"></script>

</head>

<body class="bg-gray-100 flex justify-center items-center h-screen">

    <div class="bg-white p-6 rounded-lg shadow-lg w-80">

        <h1 class="text-3xl font-bold text-blue-600">

            Frontend Development

        </h1>

        <p class="text-gray-600 mt-4">

            Tailwind CSS Example

        </p>

        <button class="bg-blue-500 text-white px-4 py-2 rounded mt-4">

            Register

        </button>

    </div>

</body>

</html>
```

---

# Explanation

| Class | Meaning |
|---|---|
| bg-white | White background |
| p-6 | Padding |
| rounded-lg | Rounded corners |
| shadow-lg | Shadow |
| text-3xl | Large text |
| mt-4 | Margin top |

Here is a line-by-line breakdown of your HTML code, including an explanation of the HTML tags, attributes, and specific Tailwind CSS classes used to style the page.

### **Document Setup and Head**

* `<!DOCTYPE html>`: This declaration tells the web browser that the document is written in HTML5. It ensures the browser renders the page correctly.
* `<html>`: This is the root element that wraps all the content on the entire web page.
* `<head>`: This container holds meta-information about the page. The content inside the head does not display directly on the screen.
* `<title>Tailwind Example</title>`: This defines the title of the document. You will see "Tailwind Example" in your browser's top tab.
* `<script src="https://cdn.tailwindcss.com"></script>`: This line embeds an external JavaScript file. 
    * **Attribute `src`:** Stands for "source." It tells the browser where to find the script. In this case, it fetches the Tailwind CSS framework via a Content Delivery Network (CDN), allowing you to use Tailwind's classes immediately without installing files locally.
* `</head>`: Closes the head section.

### **Body and Layout**

* `<body class="bg-gray-100 flex justify-center items-center h-screen">`: The body tag contains all the visible content of your web page.
    * **Attribute `class`:** Used to assign CSS styles to an HTML element.
    * `bg-gray-100`: Applies a very light gray background color to the entire page.
    * `flex`: Turns the body into a flexbox container, which is a CSS method for aligning and distributing space among items.
    * `justify-center`: Horizontally centers the content inside the body.
    * `items-center`: Vertically centers the content inside the body.
    * `h-screen`: Sets the height of the body to 100% of the viewport (your full screen height).

### **Content Container (The Card)**

* `<div class="bg-white p-6 rounded-lg shadow-lg w-80">`: A `div` is a generic container used to group elements together. Here, it acts as a central "card" holding your text and button.
    * `bg-white`: Gives this specific container a solid white background.
    * `p-6`: Adds padding inside the container. It adds 24 pixels of space between the edges of the white box and the text inside it.
    * `rounded-lg`: Rounds the corners of the white box.
    * `shadow-lg`: Adds a large, soft drop shadow behind the white box to make it look like it sits above the gray background.
    * `w-80`: Sets a fixed width for the container of 320 pixels.

### **Text and Typography**

* `<h1 class="text-3xl font-bold text-blue-600">`: The `h1` tag represents the most important main heading on the page.
    * `text-3xl`: Increases the text size to 30 pixels.
    * `font-bold`: Increases the font weight to make the text thick and bold.
    * `text-blue-600`: Colors the text a medium-dark shade of blue.
* `Frontend Development`: The actual text displayed on the screen for the heading.
* `</h1>`: Closes the heading element.
* `<p class="text-gray-600 mt-4">`: The `p` tag stands for paragraph and holds standard text.
    * `text-gray-600`: Colors the text a medium gray.
    * `mt-4`: Adds a top margin. It pushes the paragraph 16 pixels down, creating space between it and the heading above.
* `Tailwind CSS Example`: The actual text displayed in the paragraph.
* `</p>`: Closes the paragraph element.

### **Interactive Elements**

* `<button class="bg-blue-500 text-white px-4 py-2 rounded mt-4">`: Creates a clickable button.
    * `bg-blue-500`: Sets the button's background color to a standard blue.
    * `text-white`: Makes the text inside the button white.
    * `px-4`: Adds horizontal padding (left and right), giving the text 16 pixels of breathing room on the sides.
    * `py-2`: Adds vertical padding (top and bottom), giving the text 8 pixels of breathing room above and below.
    * `rounded`: Slightly rounds the corners of the button.
    * `mt-4`: Adds 16 pixels of margin to the top, separating the button from the paragraph above it.
* `Register`: The text displayed inside the button.
* `</button>`: Closes the button element.
* `</div>`: Closes the white container card.
* `</body>`: Closes the visible content section of the webpage.
* `</html>`: Closes the entire HTML document.
---

# MODULE 5: EXPLANATION OF YOUR `index.html`

# Complete Line-by-Line Documentation of `index.html`
# Detailed Explanation of Every Tag, Attribute, Class and Section

---

# 1. HTML Document Declaration

```html
<!DOCTYPE html>
```

---

# Explanation

This line declares the document type.

Purpose:

- Tells browser that webpage uses HTML5
- Prevents compatibility issues
- Ensures modern browser rendering

Without this line:

- Browser may enter quirks mode
- Layouts can behave incorrectly

---

# 2. Opening HTML Tag

```html
<html lang="en" class="scroll-smooth scroll-pt-2">
```

---

# Explanation of `<html>`

The `<html>` tag is the root element of the webpage.

Everything inside webpage exists within this tag.

---

# Explanation of Attributes

| Attribute | Meaning |
|---|---|
| lang="en" | Declares English language |
| class | Applies Tailwind utility classes |

---

# Explanation of Tailwind Classes

| Class | Meaning |
|---|---|
| scroll-smooth | Smooth scrolling animation |
| scroll-pt-2 | Adds top padding during scrolling |

---

# Why `scroll-smooth` is Used

Without smooth scrolling:

- Navigation jumps abruptly

With smooth scrolling:

- Navigation becomes smooth and professional

---

# 3. Opening Head Tag

```html
<head>
```

---

# Explanation

The `<head>` section contains invisible webpage information.

Users normally do not see content inside `<head>`.

The head section contains:

- Title
- Meta tags
- CSS imports
- Font imports
- JavaScript imports

---

# 4. Character Encoding Meta Tag

```html
<meta charset="UTF-8">
```

---

# Explanation

Defines character encoding.

`UTF-8` supports:

- English
- Tamil
- Hindi
- Emoji
- Special symbols

Without UTF-8:

- Characters may display incorrectly

---

# 5. Viewport Meta Tag

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

---

# Explanation

Makes webpage responsive on mobile devices.

---

# Understanding Every Attribute

| Part | Meaning |
|---|---|
| name="viewport" | Controls mobile viewport |
| width=device-width | Matches screen width |
| initial-scale=1.0 | Default zoom level |

---

# Why This is Important

Without this tag:

- Mobile layout becomes broken
- Website appears zoomed out

---

# 6. Browser Title

```html
<title>AR INFOTEK</title>
```

---

# Explanation

Defines browser tab title.

Appears in:

- Browser tabs
- Search engine results
- Bookmarks

---

# 7. Tailwind CSS CDN

```html
<script src="https://cdn.tailwindcss.com"></script>
```

---

# Explanation

Loads Tailwind CSS framework from CDN.

---

# Understanding Every Part

| Part | Meaning |
|---|---|
| script | Loads JavaScript |
| src | External file URL |
| cdn.tailwindcss.com | Tailwind CDN server |

---

# Why Tailwind CDN is Needed

Without this line:

Tailwind classes will not work.

Examples:

```html
bg-blue-500
text-white
flex
grid
```

would not apply styling.

---

# 8. Google Fonts Import

```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;800;900&display=swap" rel="stylesheet">
```

---

# Explanation

Imports Google Font called `Inter`.

---

# Understanding Every Part

| Part | Meaning |
|---|---|
| link | External resource |
| href | Font URL |
| family=Inter | Font family |
| wght | Font weights |
| rel="stylesheet" | CSS relationship |

---

# Font Weights Explained

| Weight | Meaning |
|---|---|
| 300 | Light |
| 400 | Normal |
| 600 | Semi-bold |
| 800 | Extra bold |
| 900 | Heavy bold |

---

# 9. AOS Animation Library CSS

```html
<link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet">
```

---

# Explanation

Imports AOS animation library.

AOS means:

```text
Animate On Scroll
```

This library adds:

- Fade animations
- Slide animations
- Scroll effects

---

# 10. Tailwind Configuration Script

```html
<script>
tailwind.config = {
    theme: {
        extend: {
            colors: {
                primary: '#1e5aa8',
                accent: '#ff891c',
            }
        }
    }
}
</script>
```

---

# Explanation

This creates custom Tailwind colors.

---

# Understanding Structure

| Part | Meaning |
|---|---|
| theme | Tailwind theme |
| extend | Extends default settings |
| colors | Custom colors |

---

# Custom Colors Added

| Name | HEX Value |
|---|---|
| primary | #1e5aa8 |
| accent | #ff891c |

---

# Why This is Useful

Now HTML can use:

```html
bg-primary
text-accent
```

instead of repeating HEX colors everywhere.

---

# 11. Opening Style Tag

```html
<style>
```

---

# Explanation

Contains internal CSS styles.

Used for:

- Custom styling
- Scrollbar styling
- Glassmorphism effects

---

# 12. Scrollbar Styling

```css
::-webkit-scrollbar {
    width: 8px;
}
```

---

# Explanation

Customizes browser scrollbar width.

---

# Understanding Every Part

| Part | Meaning |
|---|---|
| ::-webkit-scrollbar | Scrollbar pseudo-element |
| width:8px | Scrollbar width |

---

# 13. Scrollbar Thumb Styling

```css
::-webkit-scrollbar-thumb {
    background: linear-gradient(#1e5aa8, #ff891c);
    border-radius: 999px;
}
```

---

# Explanation

Styles draggable scrollbar thumb.

---

# Understanding Properties

| Property | Meaning |
|---|---|
| background | Gradient color |
| linear-gradient | Smooth color transition |
| border-radius | Rounded corners |

---

# 14. Body Tag

```html
<body class="bg-white text-slate-800 antialiased font-sans">
```

---

# Explanation

The `<body>` contains all visible webpage content.

---

# Tailwind Class Breakdown

| Class | Meaning |
|---|---|
| bg-white | White background |
| text-slate-800 | Dark gray text |
| antialiased | Smooth text rendering |
| font-sans | Sans-serif font |

---

# 15. Header Section

```html
<header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md">
```

---

# Explanation

Creates sticky navigation bar.

---

# Understanding Classes

| Class | Meaning |
|---|---|
| sticky | Navbar sticks during scrolling |
| top-0 | Positioned at top |
| z-50 | High layer priority |
| bg-white/95 | Semi-transparent white |
| backdrop-blur-md | Background blur effect |

---

# Why Sticky Navbar is Useful

Navigation always remains visible while scrolling.

---

# 16. Navigation Container

```html
<div class="max-w-7xl mx-auto px-6 py-2 flex items-center justify-between">
```

---

# Explanation

Creates centered flexbox container.

---

# Understanding Classes

| Class | Meaning |
|---|---|
| max-w-7xl | Maximum width |
| mx-auto | Horizontally center |
| px-6 | Horizontal padding |
| py-2 | Vertical padding |
| flex | Enables flexbox |
| items-center | Vertical alignment |
| justify-between | Space between items |

---

# 17. Logo Section

```html
<a href="#home" class="flex items-center gap-3">
```

---

# Explanation

Creates clickable logo section.

---

# Understanding Attributes

| Attribute | Meaning |
|---|---|
| href="#home" | Scrolls to home section |

---

# Tailwind Classes

| Class | Meaning |
|---|---|
| flex | Flexbox layout |
| items-center | Vertical alignment |
| gap-3 | Space between elements |

---

# 18. Navigation Menu

```html
<nav class="hidden md:flex items-center gap-1">
```

---

# Explanation

Creates responsive navigation menu.

---

# Understanding Classes

| Class | Meaning |
|---|---|
| hidden | Hidden by default |
| md:flex | Visible on medium screens |
| items-center | Vertical alignment |
| gap-1 | Small spacing |

---

# Responsive Behavior

| Screen Size | Behavior |
|---|---|
| Mobile | Hidden |
| Tablet/Desktop | Visible |

---

# 19. Navigation Links

```html
<a href="#about" class="px-4 py-2 rounded-xl hover:bg-slate-100">
```

---

# Explanation

Creates navigation button.

---

# Understanding Classes

| Class | Meaning |
|---|---|
| px-4 | Horizontal padding |
| py-2 | Vertical padding |
| rounded-xl | Rounded corners |
| hover:bg-slate-100 | Hover background color |

---

# What `hover:` Means

Applies style when mouse hovers over element.

---

# 20. Hero Section

```html
<section id="home" class="relative overflow-hidden min-h-[90vh] flex items-center bg-[#0f172a]">
```

---

# Explanation

Creates landing page hero section.

---

# Understanding Every Class

| Class | Meaning |
|---|---|
| relative | Relative positioning |
| overflow-hidden | Hides overflow |
| min-h-[90vh] | 90% viewport height |
| flex | Enables flexbox |
| items-center | Vertical alignment |
| bg-[#0f172a] | Dark background |

---

# Why `90vh` is Used

`vh` means viewport height.

`90vh` means:

90% of screen height.

---

# 21. Grid Layout

```html
<div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
```

---

# Explanation

Creates responsive grid layout.

---

# Understanding Classes

| Class | Meaning |
|---|---|
| grid | Enables CSS Grid |
| md:grid-cols-2 | 2 columns on tablets |
| lg:grid-cols-4 | 4 columns on desktop |
| gap-6 | Space between cards |

---

# Responsive Layout Behavior

| Screen | Columns |
|---|---|
| Mobile | 1 |
| Tablet | 2 |
| Desktop | 4 |

---

# 22. Buttons

```html
<button class="bg-primary text-white px-6 py-3 rounded-2xl">
```

---

# Explanation

Creates styled button.

---

# Understanding Classes

| Class | Meaning |
|---|---|
| bg-primary | Custom primary color |
| text-white | White text |
| px-6 | Horizontal padding |
| py-3 | Vertical padding |
| rounded-2xl | Rounded corners |

---

# 23. Card Layouts

```html
<div class="bg-white rounded-3xl shadow-xl p-6">
```

---

# Explanation

Creates modern card component.

---

# Understanding Classes

| Class | Meaning |
|---|---|
| bg-white | White background |
| rounded-3xl | Large rounded corners |
| shadow-xl | Large shadow |
| p-6 | Padding |

---

# 24. Mobile Menu Button

```html
<button id="menuBtn" class="md:hidden">
```

---

# Explanation

Creates hamburger menu button.

---

# Understanding Classes

| Class | Meaning |
|---|---|
| md:hidden | Hidden on desktop |

---

# Responsive Behavior

| Screen | Visibility |
|---|---|
| Mobile | Visible |
| Desktop | Hidden |

---

# 25. JavaScript Mobile Menu

```javascript
function toggleMenu() {

    menu.classList.toggle('hidden');

}
```

---

# Explanation

Shows or hides mobile navigation.

---

# Understanding Every Part

| Code | Meaning |
|---|---|
| function | Creates function |
| toggleMenu | Function name |
| classList | Access element classes |
| toggle | Add/remove class |
| hidden | Hides element |

---

# How Toggle Works

If class exists:

- Removes it

If class does not exist:

- Adds it

---

# 26. AOS Initialization

```javascript
AOS.init({ duration: 800, once: true });
```

---

# Explanation

Initializes animation library.

---

# Understanding Properties

| Property | Meaning |
|---|---|
| duration:800 | Animation duration |
| once:true | Animate once only |
