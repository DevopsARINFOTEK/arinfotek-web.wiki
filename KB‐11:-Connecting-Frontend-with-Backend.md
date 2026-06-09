# React Frontend with Tailwind CSS for Express + PostgreSQL Backend

## Objective

Build a React frontend using Tailwind CSS that:

1. Shows a Login page when the application starts.
2. Sends login credentials to the Express backend.
3. Displays the Student Details page only after successful login.
4. Retrieves student data from PostgreSQL through the backend.
5. Displays the student data in a table.

---

# Project Structure

```text
frontend/
│
├── src/
│   │
│   ├── components/
│   │   ├── Login.jsx
│   │   └── StudentList.jsx
│   │
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
│
├── package.json
└── vite.config.js
```

---

# Create React Project

```bash
npm create vite@latest frontend -- --template react

cd frontend

npm install
```

---

# Install Tailwind CSS

```bash
npm install -D tailwindcss @tailwindcss/vite
```

---

# Configure Tailwind

## src/index.css

```css
@import "tailwindcss";
```

---

# App Component

The App component controls which page is displayed.

- Login page is displayed initially.
- Student page is displayed after successful login.

## src/App.jsx

```jsx
import { useState } from "react";
import Login from "./components/Login";
import StudentList from "./components/StudentList";

function App() {

    const [isLoggedIn, setIsLoggedIn] = useState(false);

    return (

        <div className="max-w-5xl mx-auto p-6">

            {!isLoggedIn ? (
                <Login setIsLoggedIn={setIsLoggedIn} />
            ) : (
                <StudentList />
            )}

        </div>

    );

}

export default App;
```

---

# Login Component

This component:

- Accepts username and password.
- Sends login request to backend.
- Changes application state after successful login.

## src/components/Login.jsx

```jsx
import { useState } from "react";

function Login({ setIsLoggedIn }) {

    const [username, setUsername] = useState("");
    const [password, setPassword] = useState("");
    const [message, setMessage] = useState("");

    const handleLogin = async () => {

        try {

            const response = await fetch(
                "http://localhost:5000/login",
                {
                    method: "POST",
                    headers: {
                        "Content-Type": "application/json"
                    },
                    body: JSON.stringify({
                        username,
                        password
                    })
                }
            );

            const data = await response.json();

            if (data.message === "Login Success") {

                setIsLoggedIn(true);

            } else {

                setMessage(
                    "Invalid Username or Password"
                );

            }

        } catch (error) {

            setMessage("Server Error");

        }

    };

    return (

        <div className="max-w-md mx-auto mt-20 shadow-lg p-6 rounded">

            <h1 className="text-2xl font-bold mb-5 text-center">
                Login
            </h1>

            <input
                type="text"
                placeholder="Username"
                className="w-full border p-2 mb-3 rounded"
                value={username}
                onChange={(e) =>
                    setUsername(e.target.value)
                }
            />

            <input
                type="password"
                placeholder="Password"
                className="w-full border p-2 mb-3 rounded"
                value={password}
                onChange={(e) =>
                    setPassword(e.target.value)
                }
            />

            <button
                onClick={handleLogin}
                className="w-full bg-blue-600 text-white p-2 rounded"
            >
                Login
            </button>

            <p className="text-red-500 mt-3">
                {message}
            </p>

        </div>

    );

}

export default Login;
```

---

# Student List Component

This component:

- Displays a button.
- Retrieves student records from backend.
- Displays records in a table.

## src/components/StudentList.jsx

```jsx
import { useState } from "react";

function StudentList() {

    const [students, setStudents] = useState([]);

    const getStudents = async () => {

        try {

            const response = await fetch(
                "http://localhost:5000/students"
            );

            const data = await response.json();

            setStudents(data);

        } catch (error) {

            console.log(error);

        }
    };

    return (

        <div>

            <h1 className="text-3xl font-bold mb-5">
                Student Details
            </h1>

            <button
                onClick={getStudents}
                className="bg-green-600 text-white px-4 py-2 rounded mb-5"
            >
                Load Students
            </button>

            <table className="w-full border">

                <thead>

                    <tr className="bg-gray-200">

                        <th className="border p-2">
                            ID
                        </th>

                        <th className="border p-2">
                            Name
                        </th>

                        <th className="border p-2">
                            Course
                        </th>

                        <th className="border p-2">
                            Username
                        </th>

                    </tr>

                </thead>

                <tbody>

                    {students.map((student) => (

                        <tr key={student.student_id}>

                            <td className="border p-2">
                                {student.student_id}
                            </td>

                            <td className="border p-2">
                                {student.student_name}
                            </td>

                            <td className="border p-2">
                                {student.course}
                            </td>

                            <td className="border p-2">
                                {student.username}
                            </td>

                        </tr>

                    ))}

                </tbody>

            </table>

        </div>
    );
}

export default StudentList;
```

# Update vite.config.js

```
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [
    react(),
    tailwindcss(),
  ],
})

```

---

# Backend Requirements

## Install Required Packages

```bash
npm install express pg dotenv cors
```

---

# Enable CORS

## server.js

```javascript
const cors = require("cors");

app.use(cors());
app.use(express.json());
```

---

# Login API

```javascript
app.post("/login", async (req, res) => {

    const { username, password } = req.body;

    const result = await pool.query(
        "SELECT * FROM login WHERE username=$1 AND password=$2",
        [username, password]
    );

    if (result.rows.length > 0) {

        res.json({
            message: "Login Success"
        });

    } else {

        res.json({
            message: "Invalid Login"
        });

    }

});
```

---

# Student API

```javascript
app.get("/students", async (req, res) => {

    const result = await pool.query(`
        SELECT
            s.student_id,
            s.student_name,
            s.course,
            l.username
        FROM student s
        JOIN login l
        ON s.login_id = l.login_id
    `);

    res.json(result.rows);

});
```

---

# Start Backend

```bash
node server.js
```

Expected Output:

```text
Server Running on Port 5000
```

---

# Start React Frontend

```bash
npm run dev
```

Expected Output:

```text
Local: http://localhost:5173
```

---

# Testing

## Step 1

Open:

```text
http://localhost:5173
```

Login page appears.

---

## Step 2

Enter credentials:

```text
Username: anand
Password: pass123
```

Click Login.

---

## Step 3

Student Details page appears.

---

## Step 4

Click:

```text
Load Students
```

---

## Step 5

React sends request:

```http
GET http://localhost:5000/students
```

---

## Step 6

Data is displayed in table format.

---

# Application Flow

```text
React Login Page
        │
        ▼
POST /login
        │
        ▼
Express Server
        │
        ▼
PostgreSQL Login Table
        │
        ▼
Login Success
        │
        ▼
Student Details Page
        │
        ▼
Load Students Button
        │
        ▼
GET /students
        │
        ▼
Express Server
        │
        ▼
PostgreSQL Student Table
        │
        ▼
JSON Response
        │
        ▼
React Table Display
```