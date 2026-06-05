# ARINFOTEK Web Development

# Complete Local Development Environment Setup Guide

## React Frontend + Node.js Backend + PostgreSQL Database

Version: 1.0

---

# 1. Purpose

This document explains how to configure a Windows laptop for local development of the ARINFOTEK Training & Internship Management Portal.

All development must be completed and tested locally before code is committed to GitHub and later deployed to Vercel.

---

# 2. Solution Architecture

```text
┌─────────────────────┐
│ React Frontend      │
│ localhost:5173      │
└──────────┬──────────┘
           │
           │ HTTP/HTTPS + JSON
           ▼
┌─────────────────────┐
│ Node.js Backend     │
│ localhost:3000      │
└──────────┬──────────┘
           │
           │ PostgreSQL Protocol
           ▼
┌─────────────────────┐
│ PostgreSQL          │
│ localhost:5432      │
└─────────────────────┘
```

---

# 3. Technology Stack

## Frontend

```text
React.js
Vite
Tailwind CSS
Axios
React Router DOM
```

## Backend

```text
Node.js
Express.js
JWT
bcryptjs
```

## Database

```text
PostgreSQL
```

## Production

```text
Frontend  → Vercel

Backend   → Vercel

Database  → Neon PostgreSQL
```

## Source Control

```text
GitHub
```

---

# 4. Hardware Requirements

## Minimum

```text
CPU     : Intel i3 / Ryzen 3
RAM     : 8 GB
Storage : 20 GB Free
```

## Recommended

```text
CPU     : Intel i5 / Ryzen 5
RAM     : 16 GB
Storage : 50 GB SSD Free
```

---

# 5. Software Installation

Install in the following order.

## Step 1: Install Google Chrome

Download:

```text
https://www.google.com/chrome/
```

Verify Chrome launches.

---

## Step 2: Install Git

Download:

```text
https://git-scm.com/download/win
```

Verify:

```bash
git --version
```

Expected:

```text
git version 2.x.x
```

---

## Step 3: Install Node.js

Download:

```text
https://nodejs.org
```

Install:

```text
Node.js LTS Version
```

Verify:

```bash
node -v

npm -v
```

Expected:

```text
v22.x.x

10.x.x
```

---

## Step 4: Install Visual Studio Code

Download:

```text
https://code.visualstudio.com/
```

Verify VS Code opens successfully.

---

## Step 5: Install PostgreSQL

Download:

```text
https://www.postgresql.org/download/windows/
```

Recommended:

```text
PostgreSQL 17
```

Configuration:

```text
Port       : 5432

Username   : postgres

Password   : Your Password
```

Verify:

```bash
psql --version
```

Expected:

```text
psql (PostgreSQL) 17.x
```

---

## Step 6: Install pgAdmin

Download:

```text
https://www.pgadmin.org/download/
```

Verify pgAdmin opens.

---

## Step 7: Install Vercel CLI

```bash
npm install -g vercel
```

Verify:

```bash
vercel --version
```

---

# 6. Install VS Code Extensions

Install:

```text
ESLint

Prettier

Tailwind CSS IntelliSense

GitHub Pull Requests and Issues

PostgreSQL

Thunder Client

REST Client
```

---

# 7. Configure Git

```bash
git config --global user.name "Your Name"

git config --global user.email "your@email.com"
```

Verify:

```bash
git config --list
```

---

# 8. Create Project Folder

```bash
mkdir arinfotek-web

cd arinfotek-web
```

---

# 9. Initialize Git Repository

```bash
git init
```

---

# 10. Create Frontend Application

```bash
npx create-vite@latest frontend --template react
```

Move to frontend:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

---

# 11. Install Frontend Packages

```bash
npm install axios

npm install react-router-dom

npm install jwt-decode
```

Install Tailwind:

```bash
npm install tailwindcss @tailwindcss/vite
```

---

# 12. Configure Tailwind

Update:

```text
frontend/vite.config.js
```

```javascript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [
    react(),
    tailwindcss()
  ]
});
```

Update:

```text
frontend/src/index.css
```

```css
@import "tailwindcss";
```

---

# 13. Create Frontend Folder Structure

```text
frontend/src/

├── assets/

├── components/

├── pages/

├── layouts/

├── services/

├── hooks/

├── context/

├── router/

├── App.jsx

├── main.jsx

└── index.css
```

Create folders:

```bash
mkdir src\components

mkdir src\pages

mkdir src\layouts

mkdir src\services

mkdir src\hooks

mkdir src\context

mkdir src\router
```

---

# 14. Start Frontend

```bash
npm run dev
```

Frontend URL:

```text
http://localhost:5173
```

---

# 15. Create Backend Folder

Open new terminal.

Move to project root:

```bash
cd arinfotek-web
```

Create backend:

```bash
mkdir backend

cd backend
```

---

# 16. Initialize Backend Project

```bash
npm init -y
```

Creates:

```text
backend/package.json
```

---

# 17. Install Backend Packages

```bash
npm install express

npm install pg

npm install bcryptjs

npm install jsonwebtoken

npm install dotenv

npm install cors

npm install zod

npm install multer

npm install qrcode

npm install pdfkit
```

Development package:

```bash
npm install nodemon --save-dev
```

---

# 18. Create Backend Folder Structure

```text
backend/

├── src/

│   ├── routes/

│   ├── controllers/

│   ├── middleware/

│   ├── services/

│   ├── config/

│   ├── utils/

│   └── app.js

├── server.js

├── .env

└── package.json
```

Create folders:

```bash
mkdir src

mkdir src\routes

mkdir src\controllers

mkdir src\middleware

mkdir src\services

mkdir src\config

mkdir src\utils
```

---

# 19. Create Environment File

Create:

```text
backend/.env
```

Example:

```env
PORT=3000

DATABASE_URL=postgresql://postgres:password@localhost:5432/arinfotek

JWT_SECRET=arinfotek-secret-key

NODE_ENV=development
```

---

# 20. Create Express App

Create:

```text
backend/src/app.js
```

```javascript
const express = require("express");
const cors = require("cors");

const app = express();

app.use(
  cors({
    origin: "http://localhost:5173"
  })
);

app.use(express.json());

module.exports = app;
```

---

# 21. Create Server

Create:

```text
backend/server.js
```

```javascript
require("dotenv").config();

const app = require("./src/app");

const PORT =
process.env.PORT || 3000;

app.listen(PORT, () => {

  console.log(
    `Server running on ${PORT}`
  );

});
```

---

# 22. Create Health API

Create:

```text
backend/src/routes/health.routes.js
```

```javascript
const express = require("express");

const router =
express.Router();

router.get("/", (req, res) => {

  res.json({
    status: "OK"
  });

});

module.exports = router;
```

Update:

```text
backend/src/app.js
```

```javascript
const express = require("express");
const cors = require("cors");

const healthRoutes =
require("./routes/health.routes");

const app = express();

app.use(cors());

app.use(express.json());

app.use(
  "/api/health",
  healthRoutes
);

module.exports = app;
```

---

# 23. Start Backend

```bash
cd backend

npx nodemon server.js
```

Backend URL:

```text
http://localhost:3000
```

Health Check:

```text
http://localhost:3000/api/health
```

Expected:

```json
{
  "status":"OK"
}
```


---

# Appendix A
# Automated Project Setup Script

This PowerShell script automatically creates the complete ARINFOTEK Web development environment.

The script performs the following:

```text
Creates project folder

Initializes Git repository

Creates React Frontend

Installs Frontend Dependencies

Creates Frontend Folder Structure

Creates Backend Project

Installs Backend Dependencies

Creates Backend Folder Structure

Creates Environment Files

Creates Express Server

Creates Health API

Creates PostgreSQL Configuration

Creates Documentation Folders

Creates README.md

Creates .gitignore
```

---

# Save Script As

```text
setup-arinfotek.ps1
```

---

# Run Script

Open PowerShell:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

.\setup-arinfotek.ps1
```

---

# PowerShell Script

```powershell
# ==========================================
# ARINFOTEK WEB SETUP SCRIPT
# React + Node.js + PostgreSQL
# ==========================================

$ProjectName = "arinfotek-web"

Write-Host ""
Write-Host "Creating project structure..."
Write-Host ""

# ==========================================
# Create Project Folder
# ==========================================

mkdir $ProjectName -Force

Set-Location $ProjectName

# ==========================================
# Initialize Git
# ==========================================

git init

# ==========================================
# Frontend Setup
# ==========================================

Write-Host ""
Write-Host "Creating React Frontend..."
Write-Host ""

npx create-vite@latest frontend --template react

Set-Location frontend

npm install

npm install axios

npm install react-router-dom

npm install jwt-decode

npm install tailwindcss @tailwindcss/vite

mkdir src\assets -Force
mkdir src\components -Force
mkdir src\pages -Force
mkdir src\layouts -Force
mkdir src\services -Force
mkdir src\hooks -Force
mkdir src\context -Force
mkdir src\router -Force

@"
VITE_API_URL=http://localhost:3000/api
"@ | Out-File ".env"

Set-Location ..

# ==========================================
# Backend Setup
# ==========================================

Write-Host ""
Write-Host "Creating Backend..."
Write-Host ""

mkdir backend

Set-Location backend

npm init -y

npm install express

npm install pg

npm install bcryptjs

npm install jsonwebtoken

npm install dotenv

npm install cors

npm install zod

npm install multer

npm install qrcode

npm install pdfkit

npm install nodemon --save-dev

mkdir src -Force

mkdir src\routes -Force
mkdir src\controllers -Force
mkdir src\middleware -Force
mkdir src\services -Force
mkdir src\config -Force
mkdir src\utils -Force

@"
PORT=3000

DATABASE_URL=postgresql://postgres:password@localhost:5432/arinfotek

JWT_SECRET=arinfotek-secret-key

NODE_ENV=development
"@ | Out-File ".env"

# ==========================================
# server.js
# ==========================================

@'
require("dotenv").config();

const app = require("./src/app");

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {

    console.log(
        `Server running on port ${PORT}`
    );

});
'@ | Out-File "server.js"

# ==========================================
# app.js
# ==========================================

@'
const express = require("express");
const cors = require("cors");

const healthRoutes =
require("./routes/health.routes");

const app = express();

app.use(
    cors({
        origin: "http://localhost:5173"
    })
);

app.use(express.json());

app.use(
    "/api/health",
    healthRoutes
);

module.exports = app;
'@ | Out-File "src\app.js"

# ==========================================
# Health Route
# ==========================================

@'
const express = require("express");

const router = express.Router();

router.get("/", (req, res) => {

    res.status(200).json({
        status: "OK",
        application: "ARINFOTEK Web"
    });

});

module.exports = router;
'@ | Out-File "src\routes\health.routes.js"

# ==========================================
# PostgreSQL Config
# ==========================================

@'
const { Pool } = require("pg");

const pool = new Pool({

    connectionString:
    process.env.DATABASE_URL

});

module.exports = pool;
'@ | Out-File "src\config\db.js"

Set-Location ..

# ==========================================
# Root Folders
# ==========================================

mkdir database -Force
mkdir docs -Force
mkdir images -Force

# ==========================================
# .gitignore
# ==========================================

@"
node_modules/
.env
dist/
.vscode/
"@ | Out-File ".gitignore"

# ==========================================
# README
# ==========================================

@"
# ARINFOTEK Web

Frontend:
http://localhost:5173

Backend:
http://localhost:3000

Health:
http://localhost:3000/api/health
"@ | Out-File "README.md"

Write-Host ""
Write-Host "======================================="
Write-Host "ARINFOTEK WEB SETUP COMPLETED"
Write-Host "======================================="
Write-Host ""
```

---

# After Script Completion

## Start Frontend

Terminal 1:

```bash
cd arinfotek-web/frontend

npm run dev
```

---

## Start Backend

Terminal 2:

```bash
cd arinfotek-web/backend

npx nodemon server.js
```

---

# Create PostgreSQL Database

Open PostgreSQL Command Prompt:

```bash
psql -U postgres
```

Create database:

```sql
CREATE DATABASE arinfotek;
```

Verify:

```sql
\l
```

Connect:

```sql
\c arinfotek
```

Verify:

```sql
SELECT current_database();
```

Expected:

```text
arinfotek
```

---

# Final Verification

Frontend:

```text
http://localhost:5173
```

Backend:

```text
http://localhost:3000
```

Health API:

```text
http://localhost:3000/api/health
```

Expected Response:

```json
{
  "status": "OK",
  "application": "ARINFOTEK Web"
}
```

At this stage the local development environment is fully configured and ready for Login & Profile Management development.



---

# 24. Setup PostgreSQL

Open:

```bash
psql -U postgres
```

Create database:

```sql
CREATE DATABASE arinfotek;
```

Verify:

```sql
\l
```

Connect:

```sql
\c arinfotek
```

Verify:

```sql
SELECT current_database();
```

Expected:

```text
arinfotek
```

---

# 25. Create Database Configuration

Create:

```text
backend/src/config/db.js
```

```javascript
const { Pool } = require("pg");

const pool = new Pool({
  connectionString:
  process.env.DATABASE_URL
});

module.exports = pool;
```

---

# 26. Configure Frontend API URL

Create:

```text
frontend/.env
```

```env
VITE_API_URL=http://localhost:3000/api
```

---

# 27. Create Axios Service

Create:

```text
frontend/src/services/api.js
```

```javascript
import axios from "axios";

const api = axios.create({

  baseURL:
  import.meta.env.VITE_API_URL

});

export default api;
```

---

# 28. Test Frontend to Backend Communication

Example:

```javascript
import api from "../services/api";

const response =
await api.get("/health");

console.log(response.data);
```

Actual URL:

```text
http://localhost:3000/api/health
```

---

# 29. Create Root Folder Structure

```text
arinfotek-portal/

├── frontend/

├── backend/

├── database/

├── docs/

├── images/

├── README.md

└── .gitignore
```

---

# 30. Local Development URLs

Frontend:

```text
http://localhost:5173
```

Backend:

```text
http://localhost:3000
```

API Health:

```text
http://localhost:3000/api/health
```

PostgreSQL:

```text
localhost:5432
```

---

# 31. Verification Checklist

## Frontend

```text
React Starts Successfully

No Console Errors

Tailwind Working

Axios Installed
```

## Backend

```text
Express Starts Successfully

Health API Working

Environment Variables Loaded

Database Configuration Created
```

## Database

```text
PostgreSQL Running

Database Created

Connection Successful
```

---

# 32. Sprint 1 Ready

At this point every developer should have:

```text
React Frontend Running

Node.js Backend Running

PostgreSQL Running

GitHub Configured

VS Code Configured

Frontend Connected to Backend

Backend Ready to Connect to Database
```

The environment is now ready for Development.