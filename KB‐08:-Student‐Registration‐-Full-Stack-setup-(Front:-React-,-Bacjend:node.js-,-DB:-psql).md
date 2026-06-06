# Student Registration System Documentation

This guide covers the complete setup for your full-stack student registration system. It includes the PostgreSQL database schema, the Node.js backend environment, and the React frontend interface.

## 1. Project Directory Structure

Create a main folder for your project. Divide it into two primary directories: one for the backend API and one for the frontend user interface.

```text
ar-infotek-project/
  ├── backend/
  │   ├── .env
  │   ├── server.js
  │   ├── db/
  │   │   └── config.js
  │   └── routes/
  │       └── registration.js
  └── frontend/
      ├── tailwind.config.js
      ├── src/
      │   ├── App.jsx
      │   ├── index.css
      │   └── components/
      │       └── StudentRegistration.jsx
```

## 2. Database Setup

Open your PostgreSQL command line tool or GUI client. Execute this SQL query to create the table.

```sql
CREATE TABLE student_registrations (
    id SERIAL PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    dob DATE NOT NULL,
    gender VARCHAR(20) NOT NULL,
    contact_number VARCHAR(15) NOT NULL,
    alternate_number VARCHAR(15) NOT NULL,
    home_address TEXT NOT NULL,
    college_name VARCHAR(255) NOT NULL,
    degree VARCHAR(100) NOT NULL,
    branch VARCHAR(100) NOT NULL,
    year_of_study VARCHAR(20) NOT NULL,
    semester VARCHAR(20) NOT NULL,
    student_reg_id VARCHAR(50) NOT NULL,
    email_address VARCHAR(255) UNIQUE NOT NULL,
    status VARCHAR(20) DEFAULT 'Pending',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

Explanation:

SERIAL PRIMARY KEY: Automatically generates a unique ID number for every new student.

VARCHAR(X): Stores text strings up to X characters long.

UNIQUE NOT NULL: Ensures no two students can register with the exact same email address, and prevents empty submissions.

DEFAULT CURRENT_TIMESTAMP: Automatically records the exact time the student submits the form.

### Table Properties
* **`SERIAL PRIMARY KEY`**: Generates a sequential, unique ID number for every new student record.
* **`VARCHAR(X)`**: Stores text strings up to the specified character limit.
* **`UNIQUE NOT NULL`**: Enforces that no two students can register with the exact same email address. It prevents the database from accepting empty submissions for that field.
* **`DEFAULT CURRENT_TIMESTAMP`**: Records the exact server time when the database receives the submission.

## 3. Backend Setup

Open your terminal and navigate inside the main `ar-infotek-project` folder. Run these initialization commands.

```bash
mkdir backend
cd backend
npm init -y
npm install express pg cors dotenv
npm install --save-dev nodemon
```
Command Explanation:

* mkdir backend: Creates a new directory named "backend".

* cd backend: Changes your current terminal directory to the new "backend" folder.

* npm init -y: Initializes a new Node.js project. The -y flag answers "yes" to all default setup questions, generating a package.json file.

* npm install express pg cors dotenv: Installs your core dependencies. express handles your web server and routing. pg connects your app to PostgreSQL. cors allows your frontend to securely request data from this backend. dotenv loads hidden environment variables.

* npm install --save-dev nodemon: Installs nodemon for your local development environment. It watches your code for changes and automatically restarts the server.

### Backend Files

Create the following four files inside your `backend` folder.

#### `backend/.env`
* Create the Environment File : Create a new file named .env in the backend folder.
* Replace the placeholder credentials with your actual PostgreSQL username, password, and database name.
```env
PORT=5000
DATABASE_URL=postgres://your_username:your_password@localhost:5432/your_database_name
```
Explanation: * PORT=5000: Sets the port number where your backend server will listen for requests.

DATABASE_URL: Defines the connection string. Replace the placeholder credentials with your actual PostgreSQL username, password, and database name.

* Update this .env file snippet with your actual database credentials before your backend can connect to PostgreSQL.

Here is exactly what you need to change:

1. Replace your_username with your PostgreSQL username. The default username is usually postgres.

2. Replace your_password with the password you set when you installed PostgreSQL.

3. Replace your_database_name with the name of the database you created for this project.

For example, if your username is postgres, your password is admin123, and your database is called arinfotek, your file must look like this:

```env
PORT=5000
DATABASE_URL=postgres://postgres:admin123@localhost:5432/arinfotek
```
Save the file after making these changes. You can then start your Node.js server.

#### `backend/db/config.js`
This file establishes the connection pool to your PostgreSQL database.
```javascript
const { Pool } = require('pg');
require('dotenv').config();

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});

module.exports = {
  query: (text, params) => pool.query(text, params),
};
```
Explanation

* This code snippet configures the connection between your Node.js backend and your PostgreSQL database. Here is the line-by-line explanation of what it does.

```env const { Pool } = require('pg'); ```
This imports the Pool class from the pg library. A connection pool manages multiple database connections efficiently. It reuses active connections instead of opening and closing a new one for every single user request.

```env require('dotenv').config(); ```
This loads the hidden environment variables you saved in your .env file into the application's memory.

```env const pool = new Pool({ connectionString: process.env.DATABASE_URL, }); ```
This creates a new pool instance. It uses the DATABASE_URL variable from your .env file to locate and authenticate with your specific PostgreSQL database.

```env module.exports = { query: (text, params) => pool.query(text, params), }; ```

This exports a function named query. By doing this, you can import this file into your other backend files and execute SQL commands directly without needing to write the connection setup code again.

#### `backend/routes/registration.js`
* This file defines the API route that receives the frontend form data, validates it, and inserts it into the database.
```javascript
const express = require('express');
const router = express.Router();
const db = require('../db/config');

router.post('/apply', async (req, res) => {
  const {
    fullName, dob, gender, contactNumber, alternateNumber,
    homeAddress, collegeName, degree, branch, year,
    semester, studentRegId, emailAddress
  } = req.body;

  if (!/^[a-zA-Z\s]+$/.test(fullName)) {
    return res.status(400).json({ error: 'Full name must contain only letters and spaces.' });
  }
  if (!/^\d{10}$/.test(contactNumber) || !/^\d{10}$/.test(alternateNumber)) {
    return res.status(400).json({ error: 'Phone numbers must be exactly 10 digits.' });
  }

  try {
    const queryText = `
      INSERT INTO student_registrations (
        full_name, dob, gender, contact_number, alternate_number, 
        home_address, college_name, degree, branch, year_of_study, 
        semester, student_reg_id, email_address
      ) VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13)
      RETURNING *;
    `;

    const values = [
      fullName, dob, gender, contactNumber, alternateNumber,
      homeAddress, collegeName, degree, branch, year,
      semester, studentRegId, emailAddress
    ];

    const result = await db.query(queryText, values);
    res.status(201).json({ message: 'Registration submitted successfully', data: result.rows[0] });

  } catch (error) {
    console.error("DATABASE ERROR:", error); // <-- Add this line
    if (error.code === '23505') {
      return res.status(400).json({ error: 'A student with this email address is already registered.' });
    }
    res.status(500).json({ error: 'Internal server error' });
  }
});

module.exports = router;
```

**Explanation:**

`const express = require('express');`: Imports the Express library to handle web routing.

`const router = express.Router();`: Creates a modular route handler. This keeps your main server file clean by letting you split your routes into separate files.

`const db = require('../db/config');`: Imports the database connection pool you created earlier so this file can talk to PostgreSQL.

`router.post('/apply', async (req, res) => {`: This defines a route that listens specifically for HTTP POST requests at the /apply URL path.

              It uses async because database operations take time to complete. The server must wait for the database to respond before moving on.

              req represents the incoming request (the data from your React form). res represents the outgoing response (what the server sends back).

`const { fullName... } = req.body;`: Destructures and extracts the specific data fields sent from the frontend React form.

`if (!/^[a-zA-Z\s]+$/.test(fullName))`: This performs server-side validation. Even if you validate data on the frontend, you must always validate it on the backend for security.

             The code uses Regular Expressions (Regex) to ensure the name only contains letters/spaces and the phone numbers are exactly 10 digits.

             If the data fails these checks, it immediately returns a 400 Bad Request status and an error message, stopping the database operation.

`try {` : Starts a try...catch block. If anything goes wrong inside the try block (like a database connection failure), the server skips to the catch block instead of crashing entirely.

`const queryText = ... VALUES (, ...)`: queryText holds the raw SQL command.

             The $1, $2, $3 syntax represents placeholders. You use placeholders instead of directly pasting the user's input into the SQL string to protect your database from SQL Injection attacks.

             RETURNING *; tells PostgreSQL to send the newly created row back to the Node.js server after saving it.

`const values = [...]`: Maps the extracted variables from req.body to the placeholders in the SQL query.

`const result = await db.query(queryText, values);`: Executes the query and pauses execution until the database responds.

`res.status(201).json(...)`: Sends a success HTTP status (201 Created) back to your React app, along with a success message and the saved student data.

`catch (error) {`: Catches any execution or database errors.

`if (error.code === '23505')`: Checks for PostgreSQL error code 23505, which triggers when a unique constraint (like the duplicate email address) is violated.

```env module.exports = router; ``` : This exports the fully configured router. It allows your main server.js file to import this block of code and attach it to the /api/registration URL path.

#### `backend/server.js`
This is the entry point for your backend application. It configures middleware and starts the server.
```javascript
const express = require('express');
const cors = require('cors');
require('dotenv').config();

const registrationRouter = require('./routes/registration');

const app = express();

app.use(cors());
app.use(express.json());

app.use('/api/registration', registrationRouter);

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```
**Explanation:**
* This code is the main entry point for your Node.js backend. It configures the Express server, applies necessary security rules, and connects your API routes.
`const express = require('express');`: Imports the Express framework to create and manage your web server.

`const cors = require('cors');`: Imports the Cross-Origin Resource Sharing (CORS) package. You need this because your React frontend and Node backend run on different local network ports.

`require('dotenv').config();` : Reads your .env file and loads your hidden variables (like the database password) into the application's memory.

`const registrationRouter = require('./routes/registration');` : Imports the specific routing file you built to handle student registration logic.

`const app = express();`: Initializes the main Express application object. You use this object to configure the entire server.

`app.use(cors());`: Activates Cross-Origin Resource Sharing. This permits your React application (running on port 5173) to communicate with this server (running on port 5000).

`app.use(express.json());`: Instructs the server to automatically parse incoming network requests carrying JSON payloads into JavaScript objects.When React sends the form data, this middleware translates it into a readable JavaScript object accessible via req.body.

`app.use('/api/registration', registrationRouter);`: Connects your URL path to your routing file. Any network request directed to http://localhost:5000/api/registration gets passed to registration.js for processing.

`const PORT = process.env.PORT || 5000;`: Defines the port number. It checks your .env file first. If it finds nothing there, it defaults to port 5000.

`app.listen(PORT, () => { ... });`: Starts the server and binds it to the specified port to listen for incoming network traffic. The console log prints a message to your terminal to confirm the server is active..

**Check of Backend Without Frontend**

* Install Thunder Client to send API request along with data
* Method 1: Using Thunder Client (VS Code Extension)
  - Open VS Code and go to the Extensions tab (or press Ctrl+Shift+X).
  - Search for and install Thunder Client.
  - Click the new Thunder Client lightning bolt icon on your left sidebar and click New Request.
  - Set the HTTP method dropdown to POST.
  - Set the URL to: http://localhost:5000/api/registration/apply
  - Click the Body tab, select JSON, and paste this exact test data:
  - JSON 
```
{
  "fullName": "Test Student",
  "dob": "2002-05-15",
  "gender": "Male",
  "contactNumber": "9876543210",
  "alternateNumber": "8765432109",
  "homeAddress": "123 Tech Park, Chennai",
  "collegeName": "Anna University",
  "degree": "BE/BTech",
  "branch": "Computer Science",
  "year": "3",
  "semester": "5",
  "studentRegId": "AU2026CS101",
  "emailAddress": "teststudent1@example.com"
}
```
   - Click Send.

**Method 2: Using cURL (Command Line)**
*If you prefer the terminal, you can send the request directly using cURL. Open a new terminal window (keep your server running in the first one) and paste this entire command:

For Windows (Command Prompt):

```
curl -X POST http://localhost:5000/api/registration/apply ^
-H "Content-Type: application/json" ^
-d "{\"fullName\":\"Test Student\",\"dob\":\"2002-05-15\",\"gender\":\"Male\",\"contactNumber\":\"9876543210\",\"alternateNumber\":\"8765432109\",\"homeAddress\":\"123 Tech Park, Chennai\",\"collegeName\":\"Anna University\",\"degree\":\"BE/BTech\",\"branch\":\"Computer Science\",\"year\":\"3\",\"semester\":\"5\",\"studentRegId\":\"AU2026CS101\",\"emailAddress\":\"teststudent1@example.com\"}"
```

**Verifying the Results**
* When you click send using any of these methods, check the response block.

* Success: If your database and server are configured correctly, you will receive a 201 Created status code. The response body will look like this:

* JSON response
```
{
  "message": "Registration submitted successfully",
  "data": {
    "id": 1,
    "full_name": "Test Student",
    "email_address": "teststudent1@example.com",
    "status": "Pending",
    "created_at": "2026-06-06T18:00:00.000Z"
  }
}
```
* Duplicate Error: Try sending the exact same request a second time. You should receive a 400 Bad Request with the message: "A student with this email address is already registered."

* Validation Error: Try changing the fullName to "Test123" and sending it. You should receive a 400 Bad Request with the message: "Full name must contain only letters and spaces."

## 4. Frontend Setup

Open a new terminal window. Navigate to the main `ar-infotek-project` folder. Run these commands to scaffold the React application and install Tailwind CSS.

```bash
npm create vite@latest frontend -- --template react
cd frontend
npm install
npm install -D tailwindcss@3 postcss autoprefixer
npx tailwindcss init -p
```
# React Project Setup Commands Explained

## 1. Create a New React Project

```bash
npm create vite@latest frontend -- --template react
```

### What this command does

Creates a new React project using the latest version of Vite.

### Breakdown

#### `npm`
Node Package Manager (NPM).

Used to install packages and run JavaScript tools.

#### `create`
Runs a project creation package.

#### `vite@latest`
Uses the latest available version of Vite.

**Vite** is a frontend build tool that:

- Creates project structures
- Starts development servers
- Processes React code
- Supports hot reloading during development
- Builds optimized production files

#### `frontend`
Specifies the name of the project directory to be created.

#### `--`
Separates npm arguments from Vite arguments.

#### `--template react`
Instructs Vite to generate a React project template.

---

## 2. Change to the Project Directory

```bash
cd frontend
```

### What this command does

Changes the current terminal location to the newly created project folder.

### Breakdown

#### `cd`
Stands for "Change Directory".

#### `frontend`
The directory to move into.

---

## 3. Install Project Dependencies

```bash
npm install
```

### What this command does

Reads the `package.json` file and installs all required project dependencies.

### Breakdown

#### `npm`
Node Package Manager.

#### `install`
Downloads and installs all packages defined in the project's dependency lists.

### Files Created

#### `node_modules`
Contains all installed packages.

#### `package-lock.json`
Records the exact versions of installed packages.

---

## 4. Install Tailwind CSS and Related Development Tools

```bash
npm install -D tailwindcss postcss autoprefixer
```

### What this command does

Installs Tailwind CSS and its supporting tools as development dependencies.

### Breakdown

#### `npm install`
Installs packages.

#### `-D`
Short form of `--save-dev`.

Adds packages to the `devDependencies` section of `package.json`.

#### `tailwindcss`
CSS utility framework used for styling user interfaces.

#### `postcss`
Tool that processes and transforms CSS during the build process.

#### `autoprefixer`
Automatically adds browser-specific CSS prefixes for compatibility.

---

## 5. Generate Tailwind Configuration Files

```bash
npx tailwindcss init -p
```

### What this command does

Creates the configuration files required by Tailwind CSS and PostCSS.

### Breakdown

#### `npx`
Runs a package executable without requiring a global installation.

#### `tailwindcss`
Executes the Tailwind CSS command-line interface.

#### `init`
Creates the Tailwind configuration file.

#### `-p`
Creates the PostCSS configuration file in addition to the Tailwind configuration file.

### Files Created

#### `tailwind.config.js`
Contains Tailwind CSS configuration settings.

#### `postcss.config.js`
Contains PostCSS configuration settings.

---

### Frontend Files

Create or update the following four files in your `frontend` folder.

#### `frontend/tailwind.config.js`
This file configures your utility classes and sets your brand colors.
```javascript
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        primary: '#1e5aa8',
        accent: '#ff891c',
        darkbg: '#0b1324',
      },
      fontFamily: {
        sans: ['Inter', 'sans-serif'],
      }
    },
  },
  plugins: [],
}
```
# tailwind.config.js

```javascript
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        primary: '#1e5aa8',
        accent: '#ff891c',
        darkbg: '#0b1324',
      },
      fontFamily: {
        sans: ['Inter', 'sans-serif'],
      }
    },
  },
  plugins: [],
}
```

## Explanation

### `/** @type {import('tailwindcss').Config} */`
Provides type support and auto-completion in editors like VS Code.

### `export default {}`
Exports the Tailwind configuration object.

### `content`
```javascript
content: [
  "./index.html",
  "./src/**/*.{js,ts,jsx,tsx}",
]
```

Specifies the files Tailwind should scan for CSS class names.

### `theme`
```javascript
theme: {}
```

Contains theme customization settings.

### `extend`
```javascript
extend: {}
```

Adds custom values while keeping Tailwind's default theme.

### `colors`
```javascript
colors: {
  primary: '#1e5aa8',
  accent: '#ff891c',
  darkbg: '#0b1324',
}
```

Defines custom color names that can be used throughout the project.

### `fontFamily`
```javascript
fontFamily: {
  sans: ['Inter', 'sans-serif'],
}
```

Sets **Inter** as the default sans-serif font.

### `plugins`
```javascript
plugins: []
```

Used to add Tailwind plugins. Currently, no plugins are configured.
#### `frontend/src/index.css`
Replace all existing code in this file with these directives.
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

#### `frontend/src/components/StudentRegistration.jsx`
This component handles the form state, user input, and the API request to your backend.
```jsx
import React, { useState } from 'react';

export default function StudentRegistration() {
  const [formData, setFormData] = useState({
    fullName: '', dob: '', gender: '', contactNumber: '', alternateNumber: '',
    homeAddress: '', collegeName: '', degree: '', branch: '', year: '',
    semester: '', studentRegId: '', emailAddress: ''
  });

  const [message, setMessage] = useState({ type: '', text: '' });

  const handleChange = (e) => {
    setFormData({ ...formData, [e.target.name]: e.target.value });
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    setMessage({ type: 'info', text: 'Submitting registration...' });

    try {
      const response = await fetch('http://localhost:5000/api/registration/apply', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(formData)
      });
      
      const data = await response.json();
      
      if (response.ok) {
        setMessage({ type: 'success', text: 'Registration completed successfully!' });
        setFormData({
          fullName: '', dob: '', gender: '', contactNumber: '', alternateNumber: '',
          homeAddress: '', collegeName: '', degree: '', branch: '', year: '',
          semester: '', studentRegId: '', emailAddress: ''
        });
      } else {
        setMessage({ type: 'error', text: data.error || 'Registration failed.' });
      }
    } catch (err) {
      setMessage({ type: 'error', text: 'Connection failed. Check your local server backend.' });
    }
  };

  return (
    <div className="min-h-screen bg-gradient-to-b from-[#1e5aa8] to-[#0f172a] font-sans text-slate-800 antialiased pb-16">
      <div className="bg-white py-4 px-6 md:px-12 shadow-sm flex flex-col sm:flex-row justify-between items-center max-w-7xl mx-auto rounded-b-xl mb-8">
        <div className="flex items-center mb-4 sm:mb-0">
          <img src="/arinfotek_logo.png" alt="AR INFOTEK" className="h-10 md:h-12 w-auto object-contain" />
        </div>
        <h1 className="text-2xl md:text-4xl font-black text-[#1e5aa8] tracking-tight">Student Registration</h1>
      </div>

      <div className="max-w-4xl mx-auto px-4">
        <div className="bg-white/95 backdrop-blur-md rounded-3xl p-6 md:p-12 shadow-2xl border border-white/20">
          {message.text && (
            <div className={`p-4 mb-6 rounded-xl text-sm font-bold text-center ${message.type === 'success' ? 'bg-green-100 text-green-800' : message.type === 'error' ? 'bg-red-100 text-red-800' : 'bg-blue-100 text-blue-800'}`}>
              {message.text}
            </div>
          )}

          <form onSubmit={handleSubmit} className="space-y-6">
            <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div>
                <label className="block text-sm font-bold text-slate-700 mb-1">Full Name <span className="text-red-500">*</span></label>
                <input type="text" name="fullName" value={formData.fullName} onChange={handleChange} pattern="[A-Za-z\s]+" title="Use only letters and spaces" placeholder="Use only letters and spaces" className="w-full px-4 py-3 rounded-xl border border-slate-200 bg-slate-50/50 focus:bg-white focus:border-primary focus:outline-none transition-all" required />
              </div>
              <div>
                <label className="block text-sm font-bold text-slate-700 mb-1">Date of Birth <span className="text-red-500">*</span></label>
                <input type="date" name="dob" value={formData.dob} onChange={handleChange} className="w-full px-4 py-3 rounded-xl border border-slate-200 bg-slate-50/50 focus:bg-white focus:border-primary focus:outline-none transition-all text-slate-500" required />
              </div>
            </div>

            <div>
              <label className="block text-sm font-bold text-slate-700 mb-1">Gender <span className="text-red-500">*</span></label>
              <select name="gender" value={formData.gender} onChange={handleChange} className="w-full px-4 py-3 rounded-xl border border-slate-200 bg-slate-50/50 focus:bg-white focus:border-primary focus:outline-none transition-all appearance-none" required>
                <option value="">Choose your gender</option>
                <option value="Male">Male</option>
                <option value="Female">Female</option>
                <option value="Other">Other</option>
              </select>
            </div>

            <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div>
                <label className="block text-sm font-bold text-slate-700 mb-1">Contact Number <span className="text-red-500">*</span></label>
                <input type="tel" name="contactNumber" value={formData.contactNumber} onChange={handleChange} pattern="\d{10}" placeholder="10 digit mobile number" className="w-full px-4 py-3 rounded-xl border border-slate-200 bg-slate-50/50 focus:bg-white focus:border-primary focus:outline-none transition-all" required />
              </div>
              <div>
                <label className="block text-sm font-bold text-slate-700 mb-1">Alternate Number <span className="text-red-500">*</span></label>
                <input type="tel" name="alternateNumber" value={formData.alternateNumber} onChange={handleChange} pattern="\d{10}" placeholder="10 digit mobile number" className="w-full px-4 py-3 rounded-xl border border-slate-200 bg-slate-50/50 focus:bg-white focus:border-primary focus:outline-none transition-all" required />
              </div>
            </div>

            <div>
              <label className="block text-sm font-bold text-slate-700 mb-1">Home Address <span className="text-red-500">*</span></label>
              <textarea name="homeAddress" rows="3" value={formData.homeAddress} onChange={handleChange} placeholder="Enter your full home address" className="w-full px-4 py-3 rounded-xl border border-slate-200 bg-slate-50/50 focus:bg-white focus:border-primary focus:outline-none transition-all resize-none" required />
            </div>

            <div>
              <label className="block text-sm font-bold text-slate-700 mb-1">College Name <span className="text-red-500">*</span></label>
              <input type="text" name="collegeName" value={formData.collegeName} onChange={handleChange} placeholder="Enter your college name" className="w-full px-4 py-3 rounded-xl border border-slate-200 bg-slate-50/50 focus:bg-white focus:border-primary focus:outline-none transition-all" required />
            </div>

            <div>
              <label className="block text-sm font-bold text-slate-700 mb-1">Degree <span className="text-red-500">*</span></label>
              <select name="degree" value={formData.degree} onChange={handleChange} className="w-full px-4 py-3 rounded-xl border border-slate-200 bg-slate-50/50 focus:bg-white focus:border-primary focus:outline-none transition-all appearance-none" required>
                <option value="">Select your degree</option>
                <option value="BE/BTech">B.E. / B.Tech</option>
                <option value="BCA">BCA</option>
                <option value="BSc">B.Sc</option>
                <option value="MCA">MCA</option>
                <option value="MSc">M.Sc</option>
                <option value="Diploma">Diploma</option>
              </select>
            </div>

            <div>
              <label className="block text-sm font-bold text-slate-700 mb-1">Branch <span className="text-red-500">*</span></label>
              <select name="branch" value={formData.branch} onChange={handleChange} className="w-full px-4 py-3 rounded-xl border border-slate-200 bg-slate-50/50 focus:bg-white focus:border-primary focus:outline-none transition-all appearance-none" required>
                <option value="">Select your branch</option>
                <option value="Computer Science">Computer Science & Engineering</option>
                <option value="Information Technology">Information Technology</option>
                <option value="Electronics and Communication">Electronics & Communication</option>
                <option value="Electrical and Electronics">Electrical & Electronics</option>
                <option value="Other">Other Branch</option>
              </select>
            </div>

            <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div>
                <label className="block text-sm font-bold text-slate-700 mb-1">Year <span className="text-red-500">*</span></label>
                <select name="year" value={formData.year} onChange={handleChange} className="w-full px-4 py-3 rounded-xl border border-slate-200 bg-slate-50/50 focus:bg-white focus:border-primary focus:outline-none transition-all appearance-none" required>
                  <option value="">Select</option>
                  <option value="1">1st Year</option>
                  <option value="2">2nd Year</option>
                  <option value="3">3rd Year</option>
                  <option value="4">4th Year</option>
                </select>
              </div>
              <div>
                <label className="block text-sm font-bold text-slate-700 mb-1">Semester <span className="text-red-500">*</span></label>
                <select name="semester" value={formData.semester} onChange={handleChange} className="w-full px-4 py-3 rounded-xl border border-slate-200 bg-slate-50/50 focus:bg-white focus:border-primary focus:outline-none transition-all appearance-none" required>
                  <option value="">Select</option>
                  <option value="1">Semester 1</option>
                  <option value="2">Semester 2</option>
                  <option value="3">Semester 3</option>
                  <option value="4">Semester 4</option>
                  <option value="5">Semester 5</option>
                  <option value="6">Semester 6</option>
                  <option value="7">Semester 7</option>
                  <option value="8">Semester 8</option>
                </select>
              </div>
            </div>

            <div>
              <label className="block text-sm font-bold text-slate-700 mb-1">Student Registration ID <span className="text-red-500">*</span></label>
              <input type="text" name="studentRegId" value={formData.studentRegId} onChange={handleChange} placeholder="As given in college ID card" className="w-full px-4 py-3 rounded-xl border border-slate-200 bg-slate-50/50 focus:bg-white focus:border-primary focus:outline-none transition-all" required />
            </div>

            <div>
              <label className="block text-sm font-bold text-slate-700 mb-1">Email Address <span className="text-red-500">*</span></label>
              <input type="email" name="emailAddress" value={formData.emailAddress} onChange={handleChange} className="w-full px-4 py-3 rounded-xl border border-slate-200 bg-slate-50/50 focus:bg-white focus:border-primary focus:outline-none transition-all" required />
            </div>

            <div className="pt-4">
              <button type="submit" className="w-full py-4 rounded-xl bg-gradient-to-r from-[#ff891c] to-orange-600 text-white font-extrabold shadow-lg hover:shadow-orange-300 hover:-translate-y-0.5 transition-all text-base tracking-wide">
                Submit Registration
              </button>
            </div>
          </form>
        </div>
      </div>
    </div>
  );
}
```

#### `frontend/src/App.jsx`
Update this file to import and display your new component on the screen.
```jsx
import StudentRegistration from './components/StudentRegistration';

function App() {
  return (
    <StudentRegistration />
  );
}

export default App;
```

## 5. Running the Application

You must run both the frontend and backend servers at the same time to process registrations.

1. Open your first terminal, navigate to the `backend` folder, and type:
```bash
npx nodemon server.js
```
2. Open your second terminal, navigate to the `frontend` folder, and type:
```bash
npm run dev
```

Place your `arinfotek_logo.png` image file inside the `frontend/public/` directory. This ensures the logo renders correctly on the registration page.