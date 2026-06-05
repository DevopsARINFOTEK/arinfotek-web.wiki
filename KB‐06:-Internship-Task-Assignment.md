# ARINFOTEK Training & Internship Management Portal

## Project Overview

The ARINFOTEK Portal is a centralized web application for managing:

- User Authentication
- Student Management
- Course Management
- Internship Management
- Invoicing
- Payment Tracking
- Automated Certificate Generation
- Admin & Employee Operations

The application will be developed using React, Node.js, PostgreSQL, and Vercel.

---

# Technology Stack

## Frontend

- React.js
- Vite
- Tailwind CSS
- React Router DOM
- Axios

## Backend

- Node.js
- Vercel Functions (Serverless APIs)
- JWT Authentication
- bcryptjs

## Database

- Neon PostgreSQL
- Managed through Vercel Storage

## Hosting

- Vercel

## Source Control

- GitHub

## Project Management

- GitHub Projects
- GitHub Issues
- GitHub Milestones
- GitHub Pull Requests

## Future CI/CD

- GitHub Actions

---

# Solution Architecture

```text
┌────────────────────────────────┐
│          React Frontend        │
│      Vite + Tailwind CSS       │
│           (Vercel)             │
└───────────────┬────────────────┘
                │
                │ HTTPS
                ▼
┌────────────────────────────────┐
│      Vercel Functions API      │
│                                │
│ /api/auth                      │
│ /api/students                  │
│ /api/courses                   │
│ /api/internships               │
│ /api/invoices                  │
│ /api/payments                  │
│ /api/certificates              │
└───────────────┬────────────────┘
                │
                ▼
┌────────────────────────────────┐
│       Neon PostgreSQL DB       │
│      (Vercel Storage)          │
└────────────────────────────────┘
```

---

# User Roles

```text
ADMIN
EMPLOYEE
STUDENT
INTERN
```

---

# Development Groups

| Group | Module |
|---------|---------|
| Group 1 | Login & Profile Management |
| Group 2 | Student Registration & Student Dashboard |
| Group 3 | Admin & Employee Dashboard |
| Group 4 | Internship Registration & Internship Dashboard |
| Group 5 | Course Management & Invoicing |
| Group 6 | Payment Processing |
| Group 7 | Automated Certificate Generation |

---

# Database Schema

---

![AR INFOTEK DB ER Diagram](https://github.com/DevopsARINFOTEK/arinfotek-web/blob/main/ER-Diagram-ARINFOTEK.png)

## users

Stores authentication and profile information.

```sql
CREATE TABLE users (
    user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    username VARCHAR(50) UNIQUE NOT NULL,

    email VARCHAR(255) UNIQUE NOT NULL,

    password_hash TEXT NOT NULL,

    role VARCHAR(20) NOT NULL
    CHECK (
        role IN (
            'ADMIN',
            'EMPLOYEE',
            'STUDENT',
            'INTERN'
        )
    ),

    first_name VARCHAR(100),

    last_name VARCHAR(100),

    phone VARCHAR(20),

    profile_image TEXT,

    is_active BOOLEAN DEFAULT TRUE,

    last_login TIMESTAMP,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## user_sessions

Tracks user login sessions.

```sql
CREATE TABLE user_sessions (

    session_id UUID PRIMARY KEY
    DEFAULT gen_random_uuid(),

    user_id UUID
    REFERENCES users(user_id),

    login_time TIMESTAMP
    DEFAULT CURRENT_TIMESTAMP,

    logout_time TIMESTAMP,

    ip_address VARCHAR(100),

    user_agent TEXT,

    is_active BOOLEAN DEFAULT TRUE
);
```

---

## student_details

Stores additional student information.

```sql
CREATE TABLE student_details (

    student_id UUID PRIMARY KEY
    REFERENCES users(user_id),

    college_name VARCHAR(255),

    degree VARCHAR(100),

    department VARCHAR(100),

    graduation_year INTEGER,

    address TEXT
);
```

---

## courses

Master course catalog.

```sql
CREATE TABLE courses (

    course_id UUID PRIMARY KEY
    DEFAULT gen_random_uuid(),

    course_code VARCHAR(50) UNIQUE,

    course_name VARCHAR(255) NOT NULL,

    description TEXT,

    duration_weeks INTEGER,

    fee NUMERIC(10,2),

    status VARCHAR(20),

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## batches

Course batch information.

```sql
CREATE TABLE batches (

    batch_id UUID PRIMARY KEY
    DEFAULT gen_random_uuid(),

    course_id UUID
    REFERENCES courses(course_id),

    batch_name VARCHAR(100),

    trainer_name VARCHAR(100),

    start_date DATE,

    end_date DATE,

    status VARCHAR(20)
);
```

### Batch Status

```text
UPCOMING
ACTIVE
COMPLETED
```

---

## enrollments

Tracks student course subscriptions and progress.

```sql
CREATE TABLE enrollments (

    enrollment_id UUID PRIMARY KEY
    DEFAULT gen_random_uuid(),

    student_id UUID
    REFERENCES users(user_id),

    batch_id UUID
    REFERENCES batches(batch_id),

    enrollment_status VARCHAR(30),

    enrolled_date TIMESTAMP
    DEFAULT CURRENT_TIMESTAMP,

    remarks TEXT
);
```

### Enrollment Status

```text
ENQUIRY
REGISTERED
PAYMENT_PENDING
ENROLLED
IN_PROGRESS
COMPLETED
DROPPED
```

---

## internships

Internship registration and tracking.

```sql
CREATE TABLE internships (

    internship_id UUID PRIMARY KEY
    DEFAULT gen_random_uuid(),

    student_id UUID
    REFERENCES users(user_id),

    domain VARCHAR(100),

    mentor_name VARCHAR(100),

    start_date DATE,

    end_date DATE,

    status VARCHAR(30)
);
```

### Internship Status

```text
REGISTERED
ACTIVE
COMPLETED
CANCELLED
```

---

## invoices

Invoice management.

```sql
CREATE TABLE invoices (

    invoice_id UUID PRIMARY KEY
    DEFAULT gen_random_uuid(),

    student_id UUID
    REFERENCES users(user_id),

    amount NUMERIC(10,2),

    invoice_date DATE,

    due_date DATE,

    status VARCHAR(20)
);
```

### Invoice Status

```text
PENDING
PAID
CANCELLED
```

---

## payments

Payment transactions.

```sql
CREATE TABLE payments (

    payment_id UUID PRIMARY KEY
    DEFAULT gen_random_uuid(),

    invoice_id UUID
    REFERENCES invoices(invoice_id),

    amount NUMERIC(10,2),

    payment_mode VARCHAR(50),

    transaction_reference VARCHAR(255),

    payment_date TIMESTAMP,

    status VARCHAR(20)
);
```

### Payment Modes

```text
UPI
CARD
BANK_TRANSFER
CASH
```

---

## certificates

Automated certificate generation and verification.

```sql
CREATE TABLE certificates (

    certificate_id UUID PRIMARY KEY
    DEFAULT gen_random_uuid(),

    certificate_number VARCHAR(100)
    UNIQUE NOT NULL,

    student_id UUID
    REFERENCES users(user_id),

    course_id UUID
    REFERENCES courses(course_id),

    batch_id UUID
    REFERENCES batches(batch_id),

    issue_date DATE,

    certificate_url TEXT,

    verification_code VARCHAR(100),

    status VARCHAR(20)
);
```

### Certificate Status

```text
GENERATED
ISSUED
REVOKED
```

---

# Group Responsibilities

---

# Group 1
## Login & Profile Management

### Features

- Login
- Logout
- Profile View
- Profile Update
- Change Password
- Session Tracking

### Database Tables

```text
users
user_sessions
```

### APIs

```http
POST /api/auth/login

POST /api/auth/logout

GET /api/auth/profile

PUT /api/auth/profile

PUT /api/auth/change-password
```

---

# Group 2
## Student Registration & Student Dashboard

### Features

- Student Registration
- Student Search
- Student Profile
- Student Dashboard

### Tables

```text
users
student_details
enrollments
```

### Dashboard Widgets

```text
My Courses
Enrollment Status
Payment Status
Certificates
Internship Status
```

### APIs

```http
POST /api/students

GET /api/students

GET /api/students/{id}

PUT /api/students/{id}
```

---

# Group 3
## Admin & Employee Dashboard

### Features

- Dashboard
- Reports
- Charts
- Analytics
- Statistics

### Dashboard Widgets

```text
Total Students
Total Courses
Total Enrollments
Active Batches
Active Internships
Pending Payments
Certificates Issued
```

### Database

```text
Read-only access through APIs
```

---

# Group 4
## Internship Registration & Dashboard

### Features

- Internship Registration
- Internship Allocation
- Mentor Assignment
- Internship Tracking
- Internship Dashboard

### Tables

```text
internships
```

### APIs

```http
POST /api/internships

GET /api/internships

GET /api/internships/{id}

PUT /api/internships/{id}
```

---

# Group 5
## Course Management & Invoicing

### Features

- Course Creation
- Course Update
- Batch Creation
- Batch Management
- Invoice Generation
- Invoice Tracking

### Tables

```text
courses
batches
invoices
```

### APIs

```http
POST /api/courses

GET /api/courses

PUT /api/courses/{id}

DELETE /api/courses/{id}

POST /api/invoices

GET /api/invoices
```

---

# Group 6
## Payment Processing

### Features

- Payment Entry
- Payment Tracking
- Receipt Generation
- Payment History

### Tables

```text
payments
```

### APIs

```http
POST /api/payments

GET /api/payments

GET /api/payments/{id}
```

---

# Group 7
## Automated Certificate Generation

### Features

- Certificate Template Management
- Auto Certificate Generation
- PDF Generation
- QR Code Generation
- Verification Portal
- Certificate Download
- Email Distribution

### Tables

```text
certificates
```

### Certificate Generation Rule

```text
Enrollment Status = COMPLETED

AND

Invoice Status = PAID

THEN

Generate Certificate
```

### APIs

```http
POST /api/certificates/generate

GET /api/certificates

GET /api/certificates/{id}

GET /api/certificates/verify/{verificationCode}
```

---

# Git Branch Strategy

```text
main

develop

feature/group1-login-profile

feature/group2-student

feature/group3-admin-dashboard

feature/group4-internship

feature/group5-course-invoice

feature/group6-payment

feature/group7-certificate
```
---

# MVP Deliverables

The Minimum Viable Product must support:

- User Authentication
- Profile Management
- Student Registration
- Course Management
- Batch Management
- Student Enrollment
- Internship Registration
- Invoice Generation
- Payment Tracking
- Automated Certificate Generation
- Admin Dashboard
- Employee Dashboard
