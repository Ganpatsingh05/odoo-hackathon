# 📋 AssetFlow - Hackathon Task Board

> **Hackathon Duration:** 8 Hours
>
> **Team Size:** 4 Members
>
> **Tech Stack:** React + Spring Boot + PostgreSQL

---

# 🎯 Primary Goal

Build a working MVP demonstrating the complete lifecycle of an enterprise asset.

Flow:

Login
→ Organization Setup
→ Register Asset
→ Allocate Asset
→ Prevent Double Allocation
→ Book Shared Resource
→ Prevent Booking Conflict
→ Raise Maintenance Request
→ Dashboard Update

---

# 🚨 PRIORITY

## 🔴 MUST HAVE

- Authentication
- Organization Setup
- Asset Registration
- Asset Allocation
- Conflict Detection
- Resource Booking
- Booking Conflict Validation
- Maintenance Request
- Dashboard

---

## 🟡 GOOD TO HAVE

- Notifications
- Activity Logs
- Asset History
- Reports
- QR Code

---

# 👨‍💻 MEMBER 1
## Authentication + Organization Setup

### Authentication

- [ ] Login UI
- [ ] Signup UI
- [ ] Forgot Password
- [ ] JWT Authentication
- [ ] Role Based Authentication

---

### Organization

#### Department

- [ ] Create Department
- [ ] Update Department
- [ ] Delete Department
- [ ] List Departments

---

#### Categories

- [ ] Create Category
- [ ] Update Category
- [ ] Delete Category
- [ ] List Categories

---

#### Employees

- [ ] Add Employee
- [ ] Edit Employee
- [ ] Delete Employee
- [ ] Assign Role
- [ ] Department Mapping

---

### Backend APIs

- [ ] Login API
- [ ] Signup API
- [ ] Department CRUD
- [ ] Category CRUD
- [ ] Employee CRUD

---

### Database

- [ ] Users
- [ ] Roles
- [ ] Departments
- [ ] Categories

---

# 👨‍💻 MEMBER 2
## Asset Management

### Asset Registration

- [ ] Register Asset

Fields

- [ ] Asset Name
- [ ] Asset Tag
- [ ] Serial Number
- [ ] Category
- [ ] Condition
- [ ] Location
- [ ] Acquisition Date
- [ ] Cost

---

### Asset Directory

- [ ] Asset List
- [ ] Search
- [ ] Filters

---

### Asset Details

- [ ] View Details
- [ ] Update Asset
- [ ] Delete Asset
- [ ] Lifecycle Status

---

### Backend

- [ ] Asset CRUD
- [ ] Asset Search
- [ ] Asset Status Update

---

### Database

- [ ] Assets
- [ ] Asset History

---

# 👨‍💻 MEMBER 3
## Allocation + Booking + Maintenance

---

## Asset Allocation

- [ ] Allocate Asset

- [ ] Return Asset

- [ ] Transfer Asset

- [ ] Expected Return Date

---

### Conflict Validation

- [ ] Prevent Double Allocation

- [ ] Show Current Holder

---

## Booking

- [ ] Booking Page

- [ ] Booking Calendar

- [ ] Create Booking

- [ ] Cancel Booking

- [ ] Overlap Validation

---

## Maintenance

- [ ] Raise Request

- [ ] Approve Request

- [ ] Reject Request

- [ ] Resolve Request

---

### Backend

- [ ] Allocation APIs

- [ ] Booking APIs

- [ ] Maintenance APIs

---

### Database

- [ ] Allocation

- [ ] Booking

- [ ] Maintenance

---

# 👨‍💻 TEAM LEAD (YOU)

## Backend

- [ ] Spring Security

- [ ] JWT Filter

- [ ] Global Exception Handler

- [ ] CORS

- [ ] API Documentation

---

## Dashboard

### KPI Cards

- [ ] Assets Available

- [ ] Assets Allocated

- [ ] Active Bookings

- [ ] Pending Maintenance

- [ ] Upcoming Returns

---

### Dashboard UI

- [ ] Sidebar

- [ ] Navbar

- [ ] Dashboard Cards

- [ ] Charts (Optional)

---

### Integration

- [ ] Connect Authentication

- [ ] Connect Assets

- [ ] Connect Allocation

- [ ] Connect Booking

- [ ] Connect Maintenance

---

### Final Work

- [ ] Resolve Merge Conflicts

- [ ] Test APIs

- [ ] Bug Fixes

- [ ] Deployment

- [ ] Demo Data

- [ ] Presentation

---

# 🗄 DATABASE CHECKLIST

## Users

- [ ] User ID
- [ ] Name
- [ ] Email
- [ ] Password
- [ ] Role

---

## Department

- [ ] Department Name
- [ ] Status

---

## Category

- [ ] Category Name

---

## Asset

- [ ] Asset Tag
- [ ] Name
- [ ] Category
- [ ] Status
- [ ] Condition
- [ ] Location

---

## Allocation

- [ ] Employee
- [ ] Asset
- [ ] Return Date

---

## Booking

- [ ] Resource
- [ ] Start Time
- [ ] End Time

---

## Maintenance

- [ ] Asset
- [ ] Description
- [ ] Priority
- [ ] Status

---

# ⏳ HACKATHON PLAN

## Hour 0 → 1

Everyone

- [ ] Clone Repository

- [ ] Setup Project

- [ ] Create Database

- [ ] Create Branch

---

## Hour 1 → 5

Member 1

- [ ] Authentication
- [ ] Organization

---

Member 2

- [ ] Assets

---

Member 3

- [ ] Allocation
- [ ] Booking
- [ ] Maintenance

---

Team Lead

- [ ] Dashboard
- [ ] Backend Config
- [ ] Integration Support

---

## Hour 5 → 6

Everyone

- [ ] Merge Branches

- [ ] Connect APIs

- [ ] Resolve Errors

---

## Hour 6 → 7

Everyone

- [ ] Test Complete Flow

- [ ] Fix Bugs

- [ ] Improve UI

---

## Hour 7 → 8

Everyone

- [ ] Final Testing

- [ ] Deploy

- [ ] Demo Practice

---

# 🎬 DEMO CHECKLIST

- [ ] Login

- [ ] Create Department

- [ ] Create Category

- [ ] Add Employee

- [ ] Register Asset

- [ ] Allocate Asset

- [ ] Prevent Double Allocation

- [ ] Book Resource

- [ ] Prevent Booking Conflict

- [ ] Raise Maintenance

- [ ] Dashboard Updates

---

# 🚀 DEFINITION OF DONE

✅ Authentication Works

✅ CRUD Operations Work

✅ Database Connected

✅ APIs Working

✅ React Connected to Spring Boot

✅ PostgreSQL Integrated

✅ End-to-End Demo Successful

---

# 📞 Communication Rules

- Pull latest changes before starting new work.
- Push small, meaningful commits frequently.
- Inform the team before changing shared models or APIs.
- Resolve conflicts immediately—don't leave them until the end.
- Keep the `develop` branch stable throughout the hackathon.