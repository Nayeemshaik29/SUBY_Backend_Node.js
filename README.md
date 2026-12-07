<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/banner-light.svg">
    <img src=".github/assets/banner-dark.svg" width="100%" alt="SUBY Backend: a cart of products slides in.">
  </picture>
</p>

A REST API for a food vendor marketplace. Vendors register and log in, create a firm (a restaurant or shop) with an image, and add products to it. Customers can list vendors, a vendor's firms and a firm's products.

![Node](https://img.shields.io/badge/Node.js-Express_4-112B3C?logo=nodedotjs&logoColor=FF9F1C)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_8-112B3C?logo=mongodb&logoColor=FF9F1C)
![JWT](https://img.shields.io/badge/Auth-JWT_1h-112B3C?logo=jsonwebtokens&logoColor=2EC4B6)
![bcrypt](https://img.shields.io/badge/Passwords-bcrypt-112B3C?logoColor=2EC4B6)

## Data model

```mermaid
erDiagram
    VENDOR ||--o{ FIRM : owns
    FIRM ||--o{ PRODUCT : sells
    VENDOR {
        string username
        string email
        string password "bcrypt hash"
    }
    FIRM {
        string firmName
        string area
        string category "veg, non-veg"
        string region "south-indian, north-indian, chinese, bakery"
        string offer
        string image
    }
    PRODUCT {
        string productName
        string price
        string category "veg, non-veg"
        boolean bestSeller
        string description
        string image
    }
```

## API

| Method | Path | Auth | What it does |
|---|---|---|---|
| POST | `/vendor/register` | none | Create a vendor. The password is hashed with bcrypt, and a taken email returns 400. |
| POST | `/vendor/login` | none | Returns a JWT that expires in one hour. |
| GET | `/vendor/all-vendors` | none | List vendors. |
| GET | `/vendor/single-vendor/:id` | none | One vendor. |
| POST | `/firm/add-firm` | token | Create a firm for the signed-in vendor, with an image upload. |
| DELETE | `/firm/:firmId` | none | Delete a firm. |
| POST | `/product/add-product/:firmId` | none | Add a product to a firm, with an image upload. |
| GET | `/product/:firmId/products` | none | List a firm's products. |
| DELETE | `/product/:productId` | none | Delete a product. |
| GET | `/firm/uploads/:imageName`, `/product/uploads/:imageName` | none | Serve an uploaded image. |

Send the JWT in a `token` header, not in `Authorization`.

## Run it locally

You need Node.js and a MongoDB database.

```bash
cd backend
npm install
# create backend/.env with: MONGO_URI=<your connection string> and WhatIsYourName=<a long random string>
npm run dev        # nodemon, port 3000
```

`WhatIsYourName` is the variable the code reads for the JWT secret.

Try it:

```bash
curl -X POST localhost:3000/vendor/register -H 'Content-Type: application/json' \
  -d '{"username":"asha","email":"asha@example.com","password":"change-me-123"}'
```

## Things to know

- **`node_modules` is committed** (954 files at the repository root). Add a root `.gitignore` and remove the folder from the repository.
- Deleting a firm or a product does not need a token, so anyone can call those routes. Adding a product is also open.
- Uploaded images are stored in `uploads/` on the server's disk.

## Project structure

```
backend/
├── index.js         Express app, Mongo connection, route mounting, port 3000
├── routes/          vendor, firm, product
├── controllers/     vendor, firm, product
├── models/          Vendor, Firm, product
└── middlewares/     verifyToken (reads the token header)
```

## Author

**Shaik Nayeem Basha**, Associate Software Engineer.
[GitHub](https://github.com/Nayeemshaik29) · [LinkedIn](https://www.linkedin.com/in/nayeem-shaik29/)
