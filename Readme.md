# 🚀 AssetFlow
## Enterprise Asset & Resource Management System

> Odoo Hackathon 2026
>
> **Duration:** 8 Hours
>
> **Team Size:** 4 Members
>
> **Tech Stack:** React + Spring Boot + PostgreSQL

---

# 📖 About Project

AssetFlow is an Enterprise Asset & Resource Management System designed to simplify how organizations manage their physical assets and shared resources.

Instead of spreadsheets and paper logs, organizations can:

- Register Assets
- Allocate Assets
- Track Asset Lifecycle
- Book Shared Resources
- Raise Maintenance Requests
- Prevent Double Allocation
- Prevent Booking Conflicts
- Monitor Assets through Dashboards

---

# 👥 Team Members

| Member | Responsibility |
|---------|----------------|
| 👨‍💻 Member 1 | Authentication + Organization Setup |
| 👨‍💻 Member 2 | Asset Management |
| 👨‍💻 Member 3 | Allocation + Booking + Maintenance |
| 👨‍💻 Team Lead | Dashboard + Integration + Backend Architecture + Deployment |

---

# 🛠 Tech Stack

## Frontend

- React
- Vite
- Tailwind CSS
- React Router
- Axios

## Backend

- Spring Boot
- Spring Security
- Spring Data JPA
- Hibernate
- JWT Authentication

## Database

- PostgreSQL

## Version Control

- Git
- GitHub

---

# 📁 Project Structure

```
AssetFlow

│
├── frontend
│
├── backend
│
├── database
│
│    ├── schema.sql
│    └── seed.sql
│
├── docs
│
│    ├── API.md
│    ├── Database.md
│    ├── Wireframes
│    └── Problem Statement
│
└── README.md
```

---

# 🌳 Git Workflow

## Branches

```
main

develop

feature/auth

feature/assets

feature/workflow

feature/dashboard
```

---

## Rules

- Never push directly to **main**
- Work only on your feature branch
- Merge into develop
- Final merge into main

---

# 📝 Commit Convention

```
feat:

fix:

refactor:

style:

docs:

test:
```

Examples

```
feat: add asset registration

feat: implement booking validation

fix: allocation conflict

docs: update README
```

---

# 🗂 Database Design

## Tables

```
Users

Roles

Departments

Categories

Assets

AssetHistory

Allocation

TransferRequest

Bookings

Maintenance

Notifications
```

---

# 🎯 Core Modules

## Authentication

- Login
- Signup
- JWT Authentication
- Forgot Password
- Role Based Access

---

## Organization

- Departments
- Categories
- Employees
- Roles

---

## Assets

- Register Asset
- Asset Directory
- Search
- Filters
- Asset History
- Asset Lifecycle

---

## Allocation

- Allocate Asset
- Return Asset
- Transfer Asset
- Prevent Double Allocation

---

## Booking

- Book Resource
- Calendar
- Overlap Validation
- Cancel Booking

---

## Maintenance

- Raise Request
- Approve
- Reject
- Resolve
- History

---

## Dashboard

- KPI Cards
- Recent Activities
- Notifications

---

# 👨‍💻 Work Distribution

---

# 👨‍💻 MEMBER 1

## Authentication + Organization Setup

### Frontend

- Login Page
- Signup Page
- Forgot Password
- Organization Setup Page
- Employee Directory
- Department CRUD
- Category CRUD

### Backend

- JWT Authentication
- User APIs
- Department APIs
- Category APIs
- Employee APIs

### Database

```
Users

Roles

Departments

Categories
```

### APIs

```
POST /login

POST /signup

GET /departments

POST /departments

PUT /departments

DELETE /departments

GET /employees

POST /employees

GET /categories
```

---

# 👨‍💻 MEMBER 2

## Asset Management

### Frontend

- Asset Registration
- Asset Directory
- Asset Details
- Asset Search
- Filters

### Backend

- Asset CRUD
- Search APIs
- Asset Status
- Asset History

### Database

```
Assets

AssetHistory
```

### APIs

```
POST /assets

GET /assets

GET /assets/{id}

PUT /assets

DELETE /assets

GET /assets/search
```

---

# 👨‍💻 MEMBER 3

## Allocation + Booking + Maintenance

### Asset Allocation

- Allocate Asset
- Return Asset
- Transfer Asset

### Booking

- Book Resource
- Booking Calendar
- Cancel Booking
- Overlap Validation

### Maintenance

- Raise Request
- Approve
- Reject
- Resolve

### Backend

- Allocation APIs
- Booking APIs
- Maintenance APIs

### Database

```
Allocation

TransferRequest

Bookings

Maintenance
```

### APIs

```
POST /allocate

POST /transfer

POST /return

POST /booking

DELETE /booking

POST /maintenance

PUT /maintenance/status
```

---

# 👨‍💻 TEAM LEAD (YOU)

## Responsibilities

### Backend

- Project Architecture
- Common Configurations
- Spring Security
- Global Exception Handler
- CORS
- API Integration

### Frontend

- Dashboard
- Navbar
- Sidebar
- Routing
- Notifications

### Dashboard

Display

- Assets Available
- Assets Allocated
- Active Bookings
- Pending Transfers
- Maintenance Today
- Upcoming Returns

### Integration

- Connect frontend with backend
- Fix API issues
- Resolve merge conflicts
- Code review

### Final Work

- Testing
- Deployment
- Demo Data
- Presentation

---

# ⏰ Hackathon Timeline

---

## 🟢 Hour 0 - 1

Everyone

- Clone Repository
- Project Setup
- Database Design
- API Planning

---

## 🟢 Hour 1 - 5

Member 1

Authentication

Organization

---

Member 2

Asset Module

---

Member 3

Allocation

Booking

Maintenance

---

Team Lead

Dashboard

Backend Architecture

Common Components

---

## 🟢 Hour 5 - 6

Integration

- Connect APIs
- Merge Branches
- Fix Errors

---

## 🟢 Hour 6 - 7

Testing

Bug Fixes

UI Polish

Demo Data

---

## 🟢 Hour 7 - 8

Deployment

Presentation

Demo Practice

---

# 🚨 Priority Order

## Must Complete

- [ ] Login
- [ ] Signup
- [ ] Departments
- [ ] Categories
- [ ] Employee Directory
- [ ] Register Asset
- [ ] Allocate Asset
- [ ] Prevent Double Allocation
- [ ] Book Resource
- [ ] Prevent Overlapping Booking
- [ ] Maintenance Request
- [ ] Dashboard

---

## Nice To Have

- [ ] Notifications
- [ ] Asset History
- [ ] Reports
- [ ] QR Code
- [ ] Export PDF

---

# 🎬 Demo Flow

1. Login as Admin

2. Create Department

3. Create Category

4. Add Employee

5. Register Asset

6. Allocate Asset

7. Try allocating same asset again (Should Fail)

8. Book Meeting Room

9. Try overlapping booking (Should Fail)

10. Raise Maintenance Request

11. Approve Maintenance

12. Dashboard Updates

---

# 🏆 Goal

Build a working MVP that demonstrates the complete lifecycle of an enterprise asset, from registration to allocation, booking, maintenance, and monitoring within the 8-hour hackathon.

---

# 📌 Important Rules

- Keep commits small and meaningful.
- Sync with the team before merging.
- Finish the core workflow before adding extra features.
- Test every module independently before integration.
- Prioritize a stable demo over unfinished features.

---

## Good Luck Team! 
Let's build a clean, working ERP that showcases solid architecture and a complete end-to-end workflow.