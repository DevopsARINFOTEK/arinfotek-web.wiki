# 1. Introduction to React

React is a JavaScript library used for building User Interfaces (UI).

It was created by Meta (formerly Facebook) and is widely used to build:

- Websites
- Dashboards
- Admin Panels
- Single Page Applications (SPA)
- Mobile Applications (React Native)

React allows developers to build applications using reusable components instead of writing large HTML pages.

---

## Traditional Website Development

A traditional website contains:

```html
HTML → Structure
CSS → Styling
JavaScript → Behavior
```

Example:

```html
<h1>Hello World</h1>

<button onclick="changeText()">
    Click Me
</button>
```

```javascript
function changeText() {
    document.querySelector("h1").innerText = "Welcome";
}
```

As websites become larger:

- HTML grows
- JavaScript grows
- Maintenance becomes difficult

React solves this problem using components.

---

# 2. Why React?

React helps developers:

- Reuse code
- Build applications faster
- Manage UI efficiently
- Improve performance
- Organize large projects

Instead of creating one huge HTML page:

```text
Website
```

React breaks it into:

```text
Website
│
├── Header
├── Navbar
├── Hero Section
├── Services
├── Testimonials
├── Contact
└── Footer
```

Each block becomes a React Component.

---

# 3. React Architecture

## High-Level Architecture

```text
Browser
   │
   ▼
React Application
   │
   ▼
Components
   │
   ▼
Virtual DOM
   │
Compare Changes
   │
   ▼
Real DOM
   │
   ▼
Browser Screen
```

---

## Component-Based Architecture

React applications are made of components.

Example:

```text
App
│
├── Header
├── Hero
├── Services
├── About
├── Contact
└── Footer
```

Every component is independent.

Example:

```jsx
function Header() {
    return <h1>My Website</h1>;
}
```

---

# 4. How React Works

When React starts:

### Step 1

Loads the application.

### Step 2

Creates components.

### Step 3

Generates Virtual DOM.

### Step 4

Displays content in browser.

### Step 5

When data changes:

```text
State Changes
      │
      ▼
Component Re-renders
      │
      ▼
Virtual DOM Updates
      │
      ▼
Browser Updates Only Changed Parts
```

---

# 5. Virtual DOM vs Real DOM

## Real DOM

The browser converts HTML into a tree.

HTML:

```html
<body>
    <h1>Hello</h1>
</body>
```

DOM Tree:

```text
body
 │
 └── h1
      │
      └── Hello
```

Updating the DOM frequently is expensive.

---

## Virtual DOM

React creates a lightweight copy.

```text
Real DOM
    ▲
    │
Virtual DOM
```

When something changes:

```text
Old Virtual DOM
      vs
New Virtual DOM
```

React finds differences and updates only affected elements.

This process is called:

### Reconciliation

---

# 6. React Rendering Process

```text
JSX Code
    │
    ▼
JavaScript Objects
    │
    ▼
Virtual DOM
    │
    ▼
Rendered UI
    │
    ▼
State Changes
    │
    ▼
Virtual DOM Comparison
    │
    ▼
Browser Update
```

---

# 7. Installing React with Vite

## Step 1: Install Node.js

Download:

https://nodejs.org

Verify installation:

```bash
node -v
npm -v
```

---

## Step 2: Create React Project

```bash
npm create vite@latest my-react-app
```

Select:

```text
React
JavaScript
```

---

## Step 3: Move into Project

```bash
cd my-react-app
```

---

## Step 4: Install Packages

```bash
npm install
```

---

## Step 5: Run Project

```bash
npm run dev
```

Output:

```text
http://localhost:5173
```

Open in browser.

---

# 8. React Project Structure

After installation:

```text
my-react-app
│
├── node_modules
├── public
├── src
│   ├── assets
│   ├── App.css
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
│
├── package.json
├── package-lock.json
├── vite.config.js
└── index.html
```

---

# 9. Purpose of Every File and Folder

## node_modules

Contains installed packages.

```text
react
react-dom
vite
other dependencies
```

Do not edit manually.

---

## public

Contains static files.

Examples:

```text
favicon.ico
logo.png
robots.txt
```

---

## src

Main development folder.

Most coding happens here.

---

## assets

Stores:

```text
Images
Fonts
Icons
Videos
```

---

## App.jsx

Main application component.

Example:

```jsx
function App() {
    return <h1>Hello React</h1>;
}

export default App;
```

---

## App.css

Styles for App component.

---

## index.css

Global styles.

Example:

```css
body {
    margin: 0;
}
```

---

## main.jsx

Application entry point.

```jsx
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";

ReactDOM.createRoot(
    document.getElementById("root")
).render(
    <App />
);
```

---

## package.json

Project configuration.

Contains:

```json
{
  "dependencies": {
    "react": "...",
    "react-dom": "..."
  }
}
```

---

## vite.config.js

Vite configuration file.

---

## index.html

Root HTML file.

```html
<div id="root"></div>
```

React renders inside this div.

---

# 10. Cleaning the Default Vite Project

## App.jsx

Delete everything and replace with:

```jsx
function App() {
    return <h1>Hello React</h1>;
}

export default App;
```

---

## App.css

Delete all content.

---

## index.css

Replace with:

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

---

# 11. Creating Your First React Application

## App.jsx

```jsx
function App() {
    return (
        <div>
            <h1>Welcome to React</h1>
            <p>This is my first React application.</p>
        </div>
    );
}

export default App;
```

---

# 12. Understanding Components

A component is a reusable piece of UI.

Example:

```jsx
function Header() {
    return <h1>AR Infotek</h1>;
}
```

Use:

```jsx
<Header />
```

---

# 13. Creating Multiple Components

## Folder Structure

```text
src
│
├── components
│   ├── Header.jsx
│   ├── Hero.jsx
│   ├── Services.jsx
│   └── Footer.jsx
```

---

## Header.jsx

```jsx
function Header() {
    return (
        <header>
            <h1>AR Infotek</h1>
        </header>
    );
}

export default Header;
```

---

## Hero.jsx

```jsx
function Hero() {
    return (
        <section>
            <h2>Welcome to AR Infotek</h2>
            <p>Software Development Company</p>
        </section>
    );
}

export default Hero;
```

---

## Services.jsx

```jsx
function Services() {
    return (
        <section>
            <h2>Services</h2>

            <ul>
                <li>Web Development</li>
                <li>Mobile Apps</li>
                <li>AI Solutions</li>
            </ul>
        </section>
    );
}

export default Services;
```

---

## Footer.jsx

```jsx
function Footer() {
    return (
        <footer>
            <p>Copyright 2026</p>
        </footer>
    );
}

export default Footer;
```

---

# 14. Assembling Components

## App.jsx

```jsx
import Header from "./components/Header";
import Hero from "./components/Hero";
import Services from "./components/Services";
import Footer from "./components/Footer";

function App() {
    return (
        <>
            <Header />
            <Hero />
            <Services />
            <Footer />
        </>
    );
}

export default App;
```

---

## Component Tree

```text
App
│
├── Header
├── Hero
├── Services
└── Footer
```

---

# 15. Passing Data Using Props

Props allow parent components to send data.

---

## App.jsx

```jsx
<Hero
    title="Welcome to AR Infotek"
    description="Technology Solutions"
/>
```

---

## Hero.jsx

```jsx
function Hero(props) {
    return (
        <>
            <h1>{props.title}</h1>
            <p>{props.description}</p>
        </>
    );
}

export default Hero;
```

---

# 16. Styling React Components

## Hero.css

```css
.hero {
    text-align: center;
    padding: 40px;
}
```

---

## Hero.jsx

```jsx
import "./Hero.css";

function Hero() {
    return (
        <section className="hero">
            <h1>Welcome</h1>
        </section>
    );
}
```

Notice:

```jsx
className
```

Instead of:

```html
class
```

---

# 17. Event Handling

```jsx
function App() {

    function showMessage() {
        alert("Button Clicked");
    }

    return (
        <button onClick={showMessage}>
            Click Me
        </button>
    );
}
```