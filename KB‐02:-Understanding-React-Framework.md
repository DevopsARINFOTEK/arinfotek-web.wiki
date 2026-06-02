# MODULE 1: INTRODUCTION TO REACT

# 1. What is React?

React is a JavaScript library used for building user interfaces.

It was created by:

- Facebook (Meta)

React is mainly used to build:

- Single Page Applications
- Dashboards
- Admin panels
- E-commerce websites
- Social media applications
- Real-time applications

---

# Understanding User Interface

User Interface means:

Everything users can see and interact with.

Examples:

- Buttons
- Menus
- Forms
- Cards
- Tables
- Navigation bars

---

# Why React Became Popular

Before React existed, developers mainly used:

- Vanilla JavaScript
- jQuery

As applications became larger:

- Code became difficult to maintain
- UI updates became slow
- Repeated code increased
- DOM manipulation became expensive

React solved these problems using:

- Components
- Virtual DOM
- Reusable architecture
- Efficient rendering

---

# Real Websites Using React

| Company | Usage |
|---|---|
| Facebook | Entire frontend |
| Instagram | Web application |
| Netflix | Streaming interface |
| Airbnb | Dashboard systems |
| WhatsApp Web | Messaging interface |

---

# 2. Understanding Single Page Applications (SPA)

Traditional websites reload entire webpages.

React applications usually work as:

```text
Single Page Applications
```

In SPA:

- Only required content updates
- Entire page does not reload

This creates:

- Faster user experience
- Smooth navigation
- Better performance

---

# Traditional Website Flow

```text
User Clicks Link
      ↓
Entire Page Reloads
      ↓
Server Sends New HTML
      ↓
Browser Renders Again
```

---

# React SPA Flow

```text
User Clicks Link
      ↓
React Updates Required Components
      ↓
Only Necessary UI Changes
      ↓
Fast User Experience
```

---

# MODULE 2: REACT ARCHITECTURE

# 3. Understanding React Architecture

React applications are built using reusable components.

Every UI section becomes a component.

Examples:

```text
Navbar
Sidebar
Footer
Login Form
Product Card
Dashboard Card
```

---

# Why Component-Based Architecture Matters

Suppose website has:

- 100 product cards

Without components:

Developer writes repeated code 100 times.

With React components:

Developer creates ONE reusable component.

React reuses it multiple times.

This improves:

- Code quality
- Maintainability
- Reusability
- Scalability

---

# React Application Architecture Flow

```text
User Action
      ↓
React Component
      ↓
State Changes
      ↓
Virtual DOM Updates
      ↓
Diffing Process
      ↓
Real DOM Updates
      ↓
Browser UI Updates
```

---

# React Internal Architecture Diagram

```text
+----------------------------------+
|            Browser UI            |
+----------------------------------+
                 ↑
                 |
+----------------------------------+
|             Real DOM             |
+----------------------------------+
                 ↑
                 |
+----------------------------------+
|           Virtual DOM            |
+----------------------------------+
                 ↑
                 |
+----------------------------------+
|         React Components         |
+----------------------------------+
                 ↑
                 |
+----------------------------------+
|         User Interaction         |
+----------------------------------+
```

---

# 4. Understanding DOM

DOM means:

```text
Document Object Model
```

Browser converts HTML into tree structure.

---

# Example HTML

```html
<body>

    <h1>Hello Students</h1>

    <p>Welcome to React</p>

</body>
```

---

# DOM Tree

```text
body
 ├── h1
 └── p
```

---

# Problem with Traditional DOM

Suppose webpage contains:

- 1000 elements

If one small element changes:

Traditional DOM manipulation may refresh large sections.

This becomes expensive.

---

# Example Problem

Suppose:

- User likes one product

Without optimized rendering:

Entire product list may refresh.

This reduces performance.

---

# 5. What is Virtual DOM?

Virtual DOM is lightweight JavaScript copy of Real DOM.

React updates Virtual DOM first.

Then React compares:

```text
Old Virtual DOM
vs
New Virtual DOM
```

This process is called:

```text
Diffing
```

React updates ONLY changed elements.

---

# Why Virtual DOM Improves Performance

Suppose webpage contains:

- 100 product cards

User clicks Like button on ONE product.

Without React:

Entire list may refresh.

With React:

Only selected product card updates.

This improves:

- Speed
- Performance
- User experience

---

# 6. React Rendering Lifecycle

React follows structured rendering process.

---

# React Rendering Flow

```text
Component Created
      ↓
JSX Converts to JavaScript
      ↓
Virtual DOM Generated
      ↓
Rendered to Real DOM
      ↓
User Interaction Happens
      ↓
State Updates
      ↓
Virtual DOM Re-generated
      ↓
Diffing Happens
      ↓
Only Changed Elements Update
```

---

# Understanding Rendering Internally

Suppose counter value changes:

React does NOT reload entire webpage.

Instead:

- React updates only changed text node

This makes React efficient.

---

# MODULE 3: REACT PROJECT STRUCTURE

# 7. Creating React Application

Modern React applications usually use:

```text
Vite
```

Vite provides:

- Faster development server
- Faster builds
- Better performance

---

# Create React Project

```bash
npm create vite@latest
```

---

# Install Dependencies

```bash
npm install
```

---

# Start Development Server

```bash
npm run dev
```

---

# 8. Professional React Folder Structure

```text
my-react-app/

├── public/
│
├── src/
│   ├── assets/
│   ├── components/
│   ├── pages/
│   ├── layouts/
│   ├── hooks/
│   ├── services/
│   ├── utils/
│   ├── context/
│   ├── App.jsx
│   └── main.jsx
│
├── package.json
├── vite.config.js
```

---

# 9. Understanding Every Folder Clearly

---

# `public/`

Contains static files.

Examples:

- favicon
- robots.txt
- images

Files here load directly.

---

# `src/`

Main application source code.

Most development happens here.

---

# `assets/`

Contains:

- Images
- Icons
- Fonts
- Videos

---

# `components/`

Contains reusable UI blocks.

Examples:

```text
Navbar.jsx
Footer.jsx
Sidebar.jsx
Button.jsx
ProductCard.jsx
```

---

# Why Components are Important

Without components:

Developers repeat same UI code many times.

With components:

UI becomes reusable.

---

# `pages/`

Contains complete webpages.

Examples:

```text
Home.jsx
About.jsx
Dashboard.jsx
Login.jsx
```

---

# `layouts/`

Defines reusable page layouts.

Example:

```text
AdminLayout.jsx
DashboardLayout.jsx
```

---

# `hooks/`

Contains reusable custom hooks.

Examples:

```text
useFetch.js
useAuth.js
```

---

# `services/`

Handles backend communication.

Examples:

- API requests
- Authentication requests
- Axios configuration

---

# `utils/`

Contains helper functions.

Examples:

- Date formatting
- Validation
- Calculations

---

# `context/`

Used for global state management.

Examples:

- Theme mode
- User authentication
- Cart management

---

# MODULE 4: JAVASCRIPT FOR REACT

# 10. Why JavaScript is Important in React

React is entirely built using JavaScript.

Students weak in JavaScript struggle in React.

Important JavaScript topics:

- Variables
- Functions
- Arrays
- Objects
- Arrow functions
- Destructuring
- Array methods
- Async programming

---

# 11. Variables in JavaScript

Variables store data.

---

# Runnable Example

```html
<!DOCTYPE html>

<html>

<body>

<script>

    // Changeable variable
    let studentName = "Rahul";

    // Constant variable
    const age = 22;

    console.log(studentName);

    console.log(age);

</script>

</body>

</html>
```

---

# Detailed Explanation

| Keyword | Meaning |
|---|---|
| let | Value can change |
| const | Value cannot change |

---

# Why React Uses const Frequently

React components usually remain constant references.

Therefore React commonly uses:

```javascript
const
```

---

# 12. Functions in JavaScript

Functions perform reusable tasks.

---

# Runnable Example

```html
<!DOCTYPE html>

<html>

<body>

<script>

    // Function definition
    function greetStudent() {

        console.log("Welcome Students");

    }

    // Function call
    greetStudent();

</script>

</body>

</html>
```

---

# Detailed Explanation

| Part | Meaning |
|---|---|
| function | Creates function |
| greetStudent | Function name |
| greetStudent() | Executes function |

---

# Why Functions Matter in React

React components themselves are functions.

Example:

```jsx
function App() {

    return <h1>Hello</h1>;

}
```

---

# 13. Arrow Functions

Arrow functions are heavily used in React.

---

# Runnable Example

```html
<!DOCTYPE html>

<html>

<body>

<script>

    const greetStudent = () => {

        console.log("Welcome Students");

    }

    greetStudent();

</script>

</body>

</html>
```

---

# Why React Uses Arrow Functions

Benefits:

- Cleaner syntax
- Shorter code
- Easier callbacks
- Common in hooks

---

# 14. Arrays in React

Arrays store multiple values.

---

# Runnable Example

```html
<!DOCTYPE html>

<html>

<body>

<script>

    const students = [

        "Rahul",

        "Priya",

        "Karan"

    ];

    console.log(students);

</script>

</body>

</html>
```

---

# Why Arrays Matter in React

React frequently renders UI from arrays.

Examples:

- Product lists
- Student lists
- Notifications
- Dashboard cards

---

# 15. map() Function

`map()` is one of the MOST IMPORTANT React concepts.

React uses `map()` to generate UI dynamically.

---

# Runnable Example

```html
<!DOCTYPE html>

<html>

<body>

<script>

    const students = [

        "Rahul",

        "Priya",

        "Karan"

    ];

    students.map(student => {

        console.log(student);

    });

</script>

</body>

</html>
```

---

# React Example Using map()

```jsx
function App() {

    const students = [

        "Rahul",

        "Priya",

        "Karan"

    ];

    return (

        <div>

            {

                students.map(student => (

                    <h1>{student}</h1>

                ))

            }

        </div>

    );

}

export default App;
```

---

# Internal Working

React loops through array and generates:

```html
<h1>Rahul</h1>
<h1>Priya</h1>
<h1>Karan</h1>
```

automatically.

---

# MODULE 5: JSX

# 16. What is JSX?

JSX means:

```text
JavaScript XML
```

JSX allows writing HTML inside JavaScript.

---

# JSX Example

```jsx
const element = <h1>Hello Students</h1>;
```

---

# Why JSX Exists

Without JSX:

React code becomes difficult to read.

JSX improves readability.

---

# JSX Internally Converts Into

```javascript
React.createElement("h1", null, "Hello Students");
```

---

# 17. Rules of JSX

JSX follows specific rules.

---

# Rule 1: Single Parent Element

Correct:

```jsx
return (

    <div>

        <h1>Hello</h1>

        <p>Welcome</p>

    </div>

);
```

---

# Wrong Example

```jsx
return (

    <h1>Hello</h1>

    <p>Welcome</p>

);
```

React throws error.

---

# Why Single Parent is Needed

React components must return ONE root element.

---

# MODULE 6: COMPONENTS

# 18. What are Components?

Components are reusable UI blocks.

Examples:

```text
Navbar
Footer
Sidebar
Product Card
Student Card
```

---

# Why Components Matter

Without components:

Large projects become messy.

With components:

UI becomes reusable and maintainable.

---

# 19. Basic Component Example

# File: Navbar.jsx

```jsx
function Navbar() {

    return (

        <nav>

            <h1>My Website</h1>

        </nav>

    );

}

export default Navbar;
```

---

# Explanation

| Part | Meaning |
|---|---|
| function Navbar | Component |
| return | UI returned |
| export default | Makes component usable elsewhere |

---

# Using the Component

# File: App.jsx

```jsx
import Navbar from "./Navbar";

function App() {

    return (

        <div>

            <Navbar />

        </div>

    );

}

export default App;
```

---

# Internal Working

React replaces:

```jsx
<Navbar />
```

with:

```html
<nav>
    <h1>My Website</h1>
</nav>
```

---

# MODULE 7: PROPS

# 20. What are Props?

Props pass data between components.

Props means:

```text
Properties
```

---

# Parent Component

```jsx
import StudentCard from "./StudentCard";

function App() {

    return (

        <div>

            <StudentCard
                name="Rahul"
                course="React Developer"
            />

        </div>

    );

}

export default App;
```

---

# Child Component

```jsx
function StudentCard(props) {

    return (

        <div>

            <h1>{props.name}</h1>

            <p>{props.course}</p>

        </div>

    );

}

export default StudentCard;
```

---

# Internal Flow

```text
Parent Component
      ↓
Passes Props
      ↓
Child Component Receives Data
      ↓
UI Displays Data
```

---

# MODULE 8: STATE MANAGEMENT

# 21. What is State?

State stores dynamic data.

Examples:

- Counter value
- Form input
- Notifications
- Theme mode

---

# useState Example

```jsx
import { useState } from "react";

function Counter() {

    const [count, setCount] = useState(0);

    return (

        <div>

            <h1>{count}</h1>

            <button
                onClick={() => setCount(count + 1)}
            >

                Increment

            </button>

        </div>

    );

}

export default Counter;
```

---

# Internal Flow

```text
Button Click
      ↓
setCount()
      ↓
State Updates
      ↓
Component Re-renders
      ↓
UI Updates
```

---

# Why React Re-renders

Whenever state changes:

React updates component UI automatically.

---

# MODULE 9: useEffect HOOK

# 22. What is useEffect?

`useEffect` handles side effects.

Examples:

- API calls
- Timers
- Local storage
- Event listeners

---

# Runnable Example

```jsx
import { useEffect } from "react";

function App() {

    useEffect(() => {

        console.log("Component Loaded");

    }, []);

    return <h1>React App</h1>;

}

export default App;
```

---

# Understanding Dependency Array

```jsx
[]
```

means:

Run effect only once after component loads.

---

# MODULE 10: API FETCHING

# 23. Fetching Data from API

Modern applications frequently fetch backend data.

---

# Runnable Example

```jsx
import { useEffect, useState } from "react";

function Users() {

    const [users, setUsers] = useState([]);

    useEffect(() => {

        fetch("https://jsonplaceholder.typicode.com/users")

        .then(response => response.json())

        .then(data => setUsers(data));

    }, []);

    return (

        <div>

            {

                users.map(user => (

                    <h2 key={user.id}>

                        {user.name}

                    </h2>

                ))

            }

        </div>

    );

}

export default Users;
```

---

# Internal API Flow

```text
Component Loads
      ↓
useEffect Executes
      ↓
API Request Sent
      ↓
Data Received
      ↓
State Updated
      ↓
Component Re-renders
      ↓
UI Displays Data
```

---

# MODULE 11: CONVERTING HTML INTO REACT

# 24. Traditional HTML Example

```html
<div class="card">

    <h1>Rahul</h1>

    <p>Frontend Developer</p>

    <button>Follow</button>

</div>
```

---

# Problem in React

React does NOT use:

```html
class=""
```

Instead React uses:

```jsx
className=""
```

---

# Converted React Version

```jsx
function StudentCard() {

    return (

        <div className="card">

            <h1>Rahul</h1>

            <p>Frontend Developer</p>

            <button>

                Follow

            </button>

        </div>

    );

}

export default StudentCard;
```

---

# HTML vs React JSX Differences

| HTML | React JSX |
|---|---|
| class | className |
| for | htmlFor |
| onclick | onClick |
| tabindex | tabIndex |

---

# MODULE 12: COMPLETE REACT APPLICATION FLOW

# 25. React Rendering Lifecycle

```text
main.jsx Loads
      ↓
App.jsx Renders
      ↓
Components Render
      ↓
JSX Converts to JavaScript
      ↓
Virtual DOM Generated
      ↓
Rendered to Real DOM
      ↓
User Interaction Happens
      ↓
State Updates
      ↓
Virtual DOM Updates
      ↓
Diffing Happens
      ↓
Changed Elements Update
```

---

# 26. Professional React Development Workflow

```text
Design UI
    ↓
Break UI into Components
    ↓
Create Routing
    ↓
Manage State
    ↓
Connect Backend APIs
    ↓
Handle Authentication
    ↓
Optimize Performance
    ↓
Deploy Application
```


