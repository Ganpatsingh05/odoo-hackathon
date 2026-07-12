# API Contract

## Base URL

```
http://localhost:8080/api
```

---

# Authentication

## Login

POST /auth/login

Request

```json
{
  "email":"admin@gmail.com",
  "password":"123456"
}
```

Response

```json
{
  "token":"jwt-token",
  "role":"ADMIN"
}
```

---

## Signup

POST /auth/register

```json
{
  "name":"John",
  "email":"john@gmail.com",
  "password":"123456"
}
```

---

# Departments

GET /departments

POST /departments

PUT /departments/{id}

DELETE /departments/{id}

---

# Categories

GET /categories

POST /categories

PUT /categories/{id}

DELETE /categories/{id}

---

# Employees

GET /employees

POST /employees

PUT /employees/{id}

DELETE /employees/{id}

---

# Assets

GET /assets

POST /assets

GET /assets/{id}

PUT /assets/{id}

DELETE /assets/{id}

GET /assets/search

---

# Allocation

POST /allocation

POST /allocation/transfer

POST /allocation/return

---

# Booking

GET /booking

POST /booking

PUT /booking/{id}

DELETE /booking/{id}

---

# Maintenance

POST /maintenance

PUT /maintenance/{id}

GET /maintenance

---

# Dashboard

GET /dashboard