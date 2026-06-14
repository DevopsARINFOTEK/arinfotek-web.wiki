# Deploying React + Vite + TailwindCSS + Express.js + PostgreSQL to Vercel + Neon

This guide covers:

- React + Vite + TailwindCSS Frontend
- Node.js + Express Backend
- PostgreSQL Database
- Neon Serverless PostgreSQL
- Vercel Hosting
- GitHub Source Control using VS Code GUI
- Database Backup Synchronization

---

# Project Structure

Recommended structure:

```text
project-root/
│
├── backend/
│   ├── server.js
│   ├── package.json
│   └── ...
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── ...
│
├── database/
│   ├── arinfotekdb.sql
│   └── README.md
│
└── vercel.json
```

The database folder stores the latest PostgreSQL backup.

This allows:

- Database version tracking
- Easy migration
- Backup history
- Team collaboration

---

# Step 1: Verify Local Application

## Frontend

```bash
cd frontend
npm install
npm run dev
```

Verify:

```text
http://localhost:5173
```

opens correctly.

## Backend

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

Verify PostgreSQL is running.

Example:

```sql
SELECT * FROM login;

SELECT * FROM users;

SELECT * FROM courses;
```

---

# Step 2: Update Frontend API Calls

Search entire frontend source code.

Replace:

```javascript
http://localhost:5000/login
```

with

```javascript
/api/login
```

Replace:

```javascript
http://localhost:5000/register
```

with

```javascript
/api/register
```

Replace:

```javascript
http://localhost:5000/courses
```

with

```javascript
/api/courses
```

Example:

Before

```javascript
axios.post("http://localhost:5000/login", data);
```

After

```javascript
axios.post("/api/login", data);
```

---

# Step 3: Update Backend Routes

Remove `/api` from Express routes.

Before

```javascript
app.post("/api/login", loginHandler);

app.post("/api/register", registerHandler);

app.get("/api/courses", coursesHandler);
```

After

```javascript
app.post("/login", loginHandler);

app.post("/register", registerHandler);

app.get("/courses", coursesHandler);
```

Vercel automatically exposes:

```text
/api/login

/api/register

/api/courses
```

---

# Step 4: Update PostgreSQL Connection

Replace:

```javascript
const pool = new Pool({
    user: process.env.DB_USER,
    host: process.env.DB_HOST,
    database: process.env.DB_NAME,
    password: process.env.DB_PASSWORD,
    port: process.env.DB_PORT
});
```

with

```javascript
const { Pool } = require("pg");

const pool = new Pool({
    connectionString: process.env.DATABASE_URL,
    ssl: {
        rejectUnauthorized: false
    }
});
```

---

# Step 5: Update SQL Queries

Use schema-qualified tables.

Before

```sql
SELECT * FROM login;
```

After

```sql
SELECT * FROM public.login;
```

Examples

```sql
SELECT * FROM public.users;
```

```sql
SELECT * FROM public.courses;
```

---

# Step 6: Keep app.listen()

Keep existing code.

Example:

```javascript
const PORT = process.env.PORT || 5000;

app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});
```

---

# Step 7: Create vercel.json

Create:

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

# Step 8: Create Database Backup Folder

Create:

```text
project-root/database/
```

Example:

```text
database/
│
├── arinfotekdb.sql
└── README.md
```

Store the latest exported PostgreSQL backup here.

---

# Step 9: Export PostgreSQL Database

Open terminal.

```bash
pg_dump -U postgres -d arinfotekdb > database/arinfotekdb.sql
```

This creates:

```text
database/arinfotekdb.sql
```

The SQL file should be committed to GitHub.

Whenever schema changes:

1. Export database again.
2. Replace old SQL file.
3. Commit changes.
4. Push to GitHub.

This keeps database structure synchronized.

---

# Step 10: Create GitHub Repository Using VS Code

Open project in VS Code.

Open:

```text
Source Control
```

icon on left sidebar.

If repository is not initialized:

Click:

```text
Initialize Repository
```

---

# Step 11: Authenticate GitHub in VS Code

Open:

```text
Accounts
```

(bottom left corner)

Select:

```text
Sign in with GitHub
```

Authorize browser login.

Return to VS Code.

Verify GitHub account is connected.

---

# Step 12: Commit Project Using VS Code

Open:

```text
Source Control
```

Review changed files.

Click:

```text
+
```

to stage files.

Enter commit message:

```text
Initial Deployment Setup
```

Click:

```text
Commit
```

---

# Step 13: Publish Repository to GitHub

In Source Control panel:

Click:

```text
Publish Branch
```

Select:

```text
Public Repository
```

or

```text
Private Repository
```

VS Code automatically:

- Creates repository
- Connects GitHub
- Pushes source code

No terminal commands required.

---

# Step 14: Create Neon Project

Create account.

Create project.

Example:

```text
Project Name:
ARINFOTEK

Database Name:
arinfotekdb

Region:
Mumbai
```

---

# Step 15: Import Database into Neon

Open:

```text
Project
→ Import Data
```

Upload:

```text
database/arinfotekdb.sql
```

Neon imports:

- Tables
- Data
- Indexes
- Constraints

---

# Step 16: Verify Database

Run:

```sql
SELECT table_name
FROM information_schema.tables
WHERE table_schema='public';
```

Verify tables.

Check data:

```sql
SELECT * FROM public.login;

SELECT * FROM public.users;

SELECT * FROM public.courses;
```

---

# Step 17: Create Vercel Project

Login to Vercel.

Click:

```text
Add New Project
```

Import:

```text
arinfotek-vercel-deploy-dev-trail
```

repository.

Do not deploy yet.

---

# Step 18: Connect Neon to Vercel

In Neon:

```text
Project
→ Integrations
→ Vercel
```

Connect Vercel account.

Select project.

Example:

```text
arinfotek-vercel-deploy-dev-trail
```

Approve integration.

Neon automatically injects:

```text
DATABASE_URL
```

into Vercel.

---

# Step 19: Verify DATABASE_URL

Open:

```text
Vercel
→ Project
→ Settings
→ Environment Variables
```

Verify:

```text
DATABASE_URL
```

exists.

No manual entry required.

---

# Step 20: Deploy Application

Click:

```text
Deploy
```

Vercel:

1. Installs frontend packages
2. Installs backend packages
3. Builds React application
4. Creates frontend service
5. Creates backend service
6. Connects Neon database
7. Publishes application

---

# Step 21: Verify Deployment

Create test endpoint.

```javascript
app.get("/test", (req, res) => {
    res.json({
        status: "working"
    });
});
```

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

# Step 22: Verify Frontend

Open:

```text
https://your-app.vercel.app
```

Verify:

- Login
- Registration
- Course listing
- Database operations
- API calls

---

# Step 23: Monitor Logs

Open:

```text
Vercel Dashboard
→ Project
→ Functions
→ Logs
```

Check:

- API errors
- Database errors
- Console output

---

# Database Backup Synchronization Process

Whenever database schema changes:

1. Update local PostgreSQL database.
2. Export latest backup.

```bash
pg_dump -U postgres -d arinfotekdb > database/arinfotekdb.sql
```

3. Open VS Code Source Control.
4. Stage updated SQL file.
5. Commit changes.
6. Sync Changes.
7. Push to GitHub.

This ensures:

- Source code
- Database schema
- Sample data

remain synchronized.

---

# Final Checklist

## Frontend

- [ ] Localhost URLs removed
- [ ] Using /api routes

## Backend

- [ ] /api removed from Express routes
- [ ] Using DATABASE_URL
- [ ] Using public.table_name
- [ ] app.listen() retained

## Database

- [ ] Exported local database
- [ ] Backup stored in database folder
- [ ] Imported into Neon
- [ ] Tables verified
- [ ] Data verified

## GitHub

- [ ] VS Code authenticated with GitHub
- [ ] Repository published
- [ ] Database backup committed
- [ ] Source code pushed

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

https://your-app.vercel.app

Backend

https://your-app.vercel.app/api/login

https://your-app.vercel.app/api/register

https://your-app.vercel.app/api/courses

Database

Neon PostgreSQL