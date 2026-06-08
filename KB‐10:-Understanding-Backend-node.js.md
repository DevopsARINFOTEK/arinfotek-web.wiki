# Node.js using Express to connect to PostgreSQL

## Install Packages

```bash
npm init -y

npm install express pg dotenv
```

---

## Create `.env`

```env
DB_USER=postgres
DB_HOST=localhost
DB_NAME=testdb
DB_PASSWORD=postgres
DB_PORT=5432

PORT=5000
```

---

## Create `server.js`

```javascript
const express = require("express");
const { Pool } = require("pg");
require("dotenv").config();

const app = express();

app.use(express.json());

const pool = new Pool({
    user: process.env.DB_USER,
    host: process.env.DB_HOST,
    database: process.env.DB_NAME,
    password: process.env.DB_PASSWORD,
    port: process.env.DB_PORT
});


// Get all students with login username
app.get("/students", async (req, res) => {

    try {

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

    } catch (error) {

        res.status(500).json({
            error: error.message
        });

    }

});


// Login Check
app.post("/login", async (req, res) => {

    try {

        const { username, password } = req.body;

        const result = await pool.query(
            "SELECT * FROM login WHERE username = $1 AND password = $2",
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

    } catch (error) {

        res.status(500).json({
            error: error.message
        });

    }

});

app.listen(process.env.PORT, () => {
    console.log(`Server Running on Port ${process.env.PORT}`);
});
```

---

## Run the Application

```bash
node server.js
```

Expected Output:

```text
Server Running on Port 5000
```

---

# API Testing with Thunder Client

## Get All Students

### Request

```http
GET http://localhost:5000/students
```

### Example Response

```json
[
  {
    "student_id": 1,
    "student_name": "Anand Raj",
    "course": "BCA",
    "username": "anand"
  }
]
```

---

## Login Verification

### Request

```http
POST http://localhost:5000/login
```

### Body (JSON)

```json
{
  "username": "anand",
  "password": "pass123"
}
```

### Success Response

```json
{
  "message": "Login Success"
}
```

### Failure Response

```json
{
  "message": "Invalid Login"
}
```

---

# SQL Queries Used

## Student and Login Join

```sql
SELECT
    s.student_id,
    s.student_name,
    s.course,
    l.username
FROM student s
JOIN login l
ON s.login_id = l.login_id;
```

## Login Verification

```sql
SELECT *
FROM login
WHERE username = $1
AND password = $2;
```

---

# Project Structure

```text
project/
│
├── .env
├── server.js
├── package.json
└── node_modules/
```