# Deploying React + Vite + TailwindCSS + Express.js + PostgreSQL to Vercel + Neon

This guide explains how to deploy an application with:

- Frontend: React + Vite + TailwindCSS
- Backend: Node.js + Express
- Database: PostgreSQL
- Hosting: Vercel
- Database Hosting: Neon PostgreSQL

---

# Current Project Structure

```text
project-root/
│
├── backend/
│   ├── server.js
│   ├── package.json
│   └── package-lock.json
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   ├── vite.config.js
│   └── ...
│
└── vercel.json
```

---

# Step 1: Review Current Application

Before starting deployment ensure:

## Frontend

The frontend is working locally.

Start frontend:

```bash
cd frontend
npm install
npm run dev
```

Verify:

```text
http://localhost:5173
```

opens successfully.

## Backend

Start backend:

```bash
cd backend
npm install
npm start
```

Verify:

```text
http://localhost:5000
```

works correctly.

## Database

Verify local PostgreSQL database is working.

Example:

```sql
SELECT * FROM login;
SELECT * FROM users;
SELECT * FROM courses;
```

---

# Step 2: Update Frontend API Calls

Search entire frontend source code.

Find:

```javascript
http://localhost:5000
```

Replace all API calls.

## Before

```javascript
axios.post("http://localhost:5000/login", data);

axios.post("http://localhost:5000/register", data);

axios.get("http://localhost:5000/courses");

fetch("http://localhost:5000/users");
```

## After

```javascript
axios.post("/api/login", data);

axios.post("/api/register", data);

axios.get("/api/courses");

fetch("/api/users");
```

## Why?

Vercel will expose backend APIs through:

```text
/api/*
```

Example:

```text
/api/login
/api/register
/api/courses
/api/users
```

No localhost URLs should remain.

---

# Step 3: Update Backend Routes

Vercel configuration will automatically add:

```json
"routePrefix": "/api"
```

Therefore Express routes should NOT contain `/api`.

## Before

```javascript
app.post("/api/login", loginHandler);

app.post("/api/register", registerHandler);

app.get("/api/courses", coursesHandler);

app.get("/api/users", usersHandler);
```

## After

```javascript
app.post("/login", loginHandler);

app.post("/register", registerHandler);

app.get("/courses", coursesHandler);

app.get("/users", usersHandler);
```

## Result

Vercel automatically maps:

```javascript
app.post("/login")
```

to:

```text
https://your-app.vercel.app/api/login
```

---

# Step 4: Update PostgreSQL Connection

Remove old connection settings.

## Before

```javascript
const pool = new Pool({
    user: process.env.DB_USER,
    host: process.env.DB_HOST,
    database: process.env.DB_NAME,
    password: process.env.DB_PASSWORD,
    port: process.env.DB_PORT
});
```

## After

```javascript
const { Pool } = require("pg");

const pool = new Pool({
    connectionString: process.env.DATABASE_URL,
    ssl: {
        rejectUnauthorized: false
    }
});
```

## Why?

Neon provides a single connection string called:

```text
DATABASE_URL
```

This contains:

- Host
- Username
- Password
- Database
- SSL configuration

---

# Step 5: Update SQL Queries

Use explicit schema names.

## Before

```sql
SELECT * FROM login;

SELECT * FROM users;

SELECT * FROM courses;
```

## After

```sql
SELECT * FROM public.login;

SELECT * FROM public.users;

SELECT * FROM public.courses;
```

## Example

```javascript
const result = await pool.query(
    "SELECT * FROM public.login WHERE email = $1",
    [email]
);
```

---

# Step 6: Keep app.listen()

Do not remove app.listen().

Example:

```javascript
const PORT = process.env.PORT || 5000;

app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});
```

No modifications required.

---

# Step 7: Create vercel.json

Create file:

```text
project-root/vercel.json
```

Content:

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "experimentalServices": {
    "frontend": {
      "root": "frontend",
      "routePrefix": "/",
      "framework": "vite"
    },
    "backend": {
      "root": "backend",
      "routePrefix": "/api",
      "framework": "node",
      "entrypoint": "server.js"
    }
  }
}
```

---

# Step 8: Verify package.json Files

## frontend/package.json

Verify build scripts exist.

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build"
  }
}
```

## backend/package.json

Verify:

```json
{
  "scripts": {
    "start": "node server.js"
  }
}
```

Required dependencies:

```json
{
  "dependencies": {
    "express": "^5.x",
    "cors": "^2.x",
    "dotenv": "^17.x",
    "pg": "^8.x"
  }
}
```

---

# Step 9: Export Local PostgreSQL Database

Open terminal.

Export entire database.

```bash
pg_dump -U postgres -d arinfotekdb > arinfotekdb.sql
```

Example:

```bash
pg_dump -U postgres -d arinfotekdb > arinfotekdb.sql
```

Generated file:

```text
arinfotekdb.sql
```

Contains:

- Tables
- Data
- Constraints
- Indexes
- Primary Keys
- Foreign Keys

---

# Step 10: Create Neon Project

Create Neon account.

Create new project.

Example:

```text
Project Name:
ARINFOTEK

Database Name:
arinfotekdb

Region:
Mumbai
```

Click:

```text
Create Project
```

---

# Step 11: Import Database into Neon

Open Neon dashboard.

Navigate:

```text
Project
→ Import Data
```

Upload:

```text
arinfotekdb.sql
```

Neon imports:

- Tables
- Data
- Constraints
- Indexes

---

# Step 12: Verify Imported Database

Open SQL Editor.

Run:

```sql
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'public';
```

Verify tables.

Example:

```text
login
users
courses
students
enquiries
```

Check data.

```sql
SELECT * FROM public.login;

SELECT * FROM public.users;

SELECT * FROM public.courses;
```

---

# Step 13: Push Changes to GitHub

Check status.

```bash
git status
```

Add files.

```bash
git add .
```

Commit.

```bash
git commit -m "Ready for Vercel deployment"
```

Push.

```bash
git push origin main
```

Verify latest code appears in GitHub.

---

# Step 14: Create Vercel Project

Login to Vercel.

Click:

```text
Add New Project
```

Select repository.

Example:

```text
arinfotek-vercel-deploy-dev-trail
```

Click:

```text
Import
```

Vercel detects:

```text
frontend
backend
vercel.json
```

Do not deploy yet.

---

# Step 15: Connect Neon to Vercel

Open Neon dashboard.

Navigate:

```text
Project
→ Integrations
→ Vercel
```

Connect your Vercel account.

Select project:

```text
arinfotek-vercel-deploy-dev-trail
```

Approve integration.

Neon automatically creates:

```text
DATABASE_URL
```

inside the connected Vercel project.

---

# Step 16: Verify DATABASE_URL

Open Vercel.

Navigate:

```text
Project
→ Settings
→ Environment Variables
```

Verify:

```text
DATABASE_URL
```

exists.

No manual creation required.

---

# Step 17: Deploy Application

Return to:

```text
Project
→ Deployments
```

Click:

```text
Deploy
```

Vercel performs:

1. Install frontend dependencies
2. Install backend dependencies
3. Build React application
4. Configure frontend service
5. Configure backend service
6. Connect Neon database
7. Create deployment

---

# Step 18: Test Backend

Add test route.

```javascript
app.get("/test", (req, res) => {
    res.json({
        status: "working"
    });
});
```

Deploy again.

Open:

```text
https://your-app.vercel.app/api/test
```

Expected:

```json
{
  "status": "working"
}
```

---

# Step 19: Test Frontend

Open:

```text
https://your-app.vercel.app
```

Verify:

- Pages load
- Login works
- Registration works
- Database operations work
- API calls succeed

Open browser developer tools.

Check:

```text
Network Tab
```

Verify requests are sent to:

```text
/api/login
/api/register
/api/courses
```

---

# Step 20: Monitor Logs

Open:

```text
Vercel Dashboard
→ Project
→ Functions
→ Logs
```

Check:

- console.log()
- console.error()
- Database errors
- API errors
- Runtime errors

---

# Final Verification Checklist

## Frontend

- [ ] Removed all localhost URLs
- [ ] Using /api routes
- [ ] Production build succeeds

## Backend

- [ ] Removed /api from Express routes
- [ ] Using DATABASE_URL
- [ ] SQL uses public.table_name
- [ ] app.listen() retained

## PostgreSQL

- [ ] Database exported
- [ ] Database imported into Neon
- [ ] Tables verified
- [ ] Data verified

## GitHub

- [ ] Latest code pushed
- [ ] Repository up to date

## Neon

- [ ] Project created
- [ ] Database imported
- [ ] Connected to Vercel

## Vercel

- [ ] Project imported
- [ ] DATABASE_URL present
- [ ] Deployment successful

---

# Final URLs

Frontend

```text
https://your-app.vercel.app
```

Backend Examples

```text
https://your-app.vercel.app/api/login

https://your-app.vercel.app/api/register

https://your-app.vercel.app/api/courses

https://your-app.vercel.app/api/users
```

Database

```text
Neon PostgreSQL
```