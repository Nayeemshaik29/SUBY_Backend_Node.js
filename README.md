# SUBY Backend 🍽️

<p align="center"><img src="docs/banner.svg" width="100%" alt="SUBY Backend banner"/></p>

> A **Node.js + Express + MongoDB** REST backend for a vendor marketplace: vendors register, create firms (restaurants / shops) and manage their products.

![Node](https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens)

## 🏗️ Data model

```mermaid
erDiagram
    VENDOR ||--o{ FIRM : owns
    FIRM ||--o{ PRODUCT : sells
    VENDOR { string username string email string password }
    FIRM { string firmName string area string category string image }
    PRODUCT { string productName number price string category string image }
```

## 🔌 API

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| POST | `/vendor/register` | – | Register a vendor (bcrypt-hashed password) |
| POST | `/vendor/login` | – | Returns a JWT |
| GET | `/vendor/all-vendors`, `/vendor/single-vendor/:id` | – | Browse vendors |
| POST | `/firm/add-firm` | JWT | Create a firm with image upload |
| DELETE | `/firm/:firmId` | – | Remove a firm |
| POST | `/product/add-product/:firmId` | – | Add a product to a firm |
| GET | `/product/:firmId/products` | – | List a firm's products |
| DELETE | `/product/:productId` | – | Remove a product |
| GET | `/uploads/:imageName` | – | Serve uploaded images |

## 🚀 Run

```bash
cd backend
npm install
# create backend/.env with: MONGO_URI=<your-mongodb-uri> and WhatIsYourName=<jwt-secret>
npm run dev
```

## 📁 Structure

```
backend/
├── controllers/   vendor · firm · product
├── models/        Vendor · Firm · Product (Mongoose)
├── routes/        REST routes
├── middlewares/   verifyToken (JWT)
└── index.js       Express app
```

---

<p align="center">Built by <a href="https://github.com/Nayeemshaik29"><b>Shaik Nayeem Basha</b></a> · <a href="https://nayeem-shaik.vercel.app">Portfolio</a></p>
