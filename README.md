# TIMS Backend API

## 📌 Overview

TIMS (Task/Inventory Management System) Backend API is built to manage products, indents, and role-based operations using secure JWT authentication.

Base URL:

```
http://localhost:8080/api
```

---

## 🔐 Authentication

### 1. Login

**POST** `/auth/login`

**Request Body:**

```json
{
  "email": "user@example.com",
  "password": "123456"
}
```

**Response:**

```json
{
  "token": "JWT_TOKEN_HERE"
}
```

---

### 2. Register

**POST** `/auth/register`

**Request Body:**

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "123456",
  "role": "HEAD_OFFICE"
}
```

---

## 📦 Products API (🔒 Requires Authorization)

**Header Required:**

```
Authorization: Bearer <JWT_TOKEN>
```

### Endpoints:

* **GET** `/products` → Get all products
* **GET** `/products/{id}` → Get product by ID
* **POST** `/products` → Create product *(HEAD_OFFICE only)*
* **PUT** `/products/{id}` → Update product *(HEAD_OFFICE only)*
* **DELETE** `/products/{id}` → Delete product *(HEAD_OFFICE only)*

**Sample Request Body (Create Product):**

```json
{
  "name": "Laptop",
  "description": "Gaming Laptop",
  "price": 75000
}
```

---

## 📑 Indents API (🔒 Requires Authorization)

**Header Required:**

```
Authorization: Bearer <JWT_TOKEN>
```

### Endpoints:

* **POST** `/indents/create/{userId}` → Create indent *(PROJECT_HEAD)*
* **GET** `/indents` → Get all indents
* **GET** `/indents/{id}` → Get indent by ID
* **PUT** `/indents/approve/{id}` → Approve indent *(HEAD_OFFICE)*
* **PUT** `/indents/reject/{id}` → Reject indent *(HEAD_OFFICE)*

---

## 👥 Role-Based Access Test APIs

* **GET** `/test/head` → HEAD_OFFICE access
* **GET** `/test/project` → PROJECT_HEAD access
* **GET** `/test/store` → STORE_OFFICE access

---

## ⚠️ Important Notes

* Always include JWT token in the Authorization header for secured APIs.
* Format:

```
Authorization: Bearer <JWT_TOKEN>
```

---

## 🔄 Frontend Flow

1. User logs in → receives JWT token
2. Token is stored (localStorage/sessionStorage)
3. Token is sent in every API request

---

## 🚀 Tech Stack (Optional - You can edit)

* Java / Spring Boot
* Spring Security + JWT
* REST APIs

---

## 📌 Author

Jay Shende

---
