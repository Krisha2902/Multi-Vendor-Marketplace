# ShopNest — Multi-Vendor Marketplace Platform

**ShopNest** is a full-stack multi-vendor e-commerce web application built with **React 19 (Vite 8)**, **Node.js**, **Express 5**, and **MongoDB (Mongoose 9)**. Customers can browse category-curated catalogs and independent seller storefronts, manage wishlists and multi-vendor carts, and place orders with server-verified pricing and stock checks. Vendors manage their own product catalogs and item-level order fulfillment, while administrators govern vendor onboarding, categories, users, and platform-wide orders.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Architecture](#project-architecture)
- [Project Structure](#project-structure)
- [Installation Instructions](#installation-instructions)
- [How to Run Locally](#how-to-run-locally)
- [Demo Accounts](#demo-accounts)
- [Verification & Testing](#verification--testing)
- [Screenshots](#screenshots)
- [API Documentation & Postman](#api-documentation--postman)
- [Production Deployment](#production-deployment)

---

## Project Overview

ShopNest separates marketplace operations into three distinct role-based workflows backed by a layered Express + MongoDB REST API:

1. **Customers** discover products via search, category filters, sorting, and independent seller storefronts, save favorites in a persistent wishlist, build a multi-vendor cart, check out using simulated Card, UPI, or Cash on Delivery (COD), and track per-item fulfillment in **My Orders**.
2. **Vendors** apply through the storefront onboarding modal (`POST /api/vendors/apply`), receive admin approval, and gain access to the **Vendor Dashboard** to manage their product listings and update fulfillment statuses strictly for their own items inside customer orders.
3. **Administrators** use the **Admin Control Center** to monitor platform revenue and order KPIs, approve/reject/suspend/reactivate vendor stores, manage product categories, inspect all multi-vendor orders, and activate or block user accounts.

Related documentation in [`docs/`](./docs):
- [API Contracts](./docs/API_CONTRACTS.md)
- [Project Flow](./docs/PROJECT_FLOW.md)
- [Implementation Plan](./docs/IMPLEMENTATION_PLAN.md)
- [Postman Collection](./docs/ShopNest.postman_collection.json)

---

## Features

### Customer Storefront & Shopping Flow
- **Multi-view storefront**: Home showcase (`HeroSection`, `CategoriesBar`, `FeaturedProducts`, `FeaturedSellers`, `NewArrivals`, `JoinSellerBanner`, `TrustSection`) plus dedicated **Shop**, **Categories**, **Sellers**, and **About** pages.
- **Search, filtering & pagination**: Server-backed product search, category filtering, price range, minimum rating, stock availability, seller filter, sorting (`popular`, `price_asc`, `price_desc`, `rating_desc`, `newest`), and pagination in `ShopPage`.
- **Product Quick View & Seller Storefronts**: `QuickViewModal` with discounted price computation, live stock display, and quantity selector; `SellerDetailModal` showing verified seller profiles and active listings.
- **Persistent Cart & Wishlist**: `CartDrawer` and `WishlistDrawer` persisted in `localStorage`, with 1-click move-to-cart and quantity controls.
- **Checkout & Order Tracking**: `CheckoutModal` supporting **Card**, **UPI**, and **COD**; the backend recomputes discounted totals, verifies category/vendor/product availability, atomically decrements stock (with rollback if any item fails), and generates `SN-YYYY-XXXXXX` order numbers. Customers track item-level vendor status in `MyOrdersModal`.

### Vendor Portal
- **Seller Application Workflow**: Authenticated customers apply to open a store (`POST /api/vendors/apply`) and view live status (`pending`, `approved`, `rejected` with reason, or `suspended`) via `GET /api/vendors/me`.
- **Catalog Management**: Approved vendors create, edit, toggle active/inactive status, and delete products scoped strictly to their own store (`/api/vendor/products`).
- **Item-Level Order Fulfillment**: Vendors see only orders containing their products (`/api/vendor/orders`) and update item statuses (`pending` → `processing` → `shipped` → `delivered` / `cancelled`), automatically recomputing overall order status.
- **Seller Metrics**: Live KPIs for total products, total orders, vendor revenue, and pending fulfillment (`/api/vendor/stats`).

### Admin Control Center
- **Platform KPIs**: Gross revenue, paid vs. COD pending revenue, order status breakdown, active sellers, users, and catalog counts (`/api/admin/stats`).
- **Vendor Governance**: Filter stores by status and approve, reject (with optional reason), suspend, or reactivate vendors. Approving a vendor promotes the user's role to `vendor`.
- **Category Management**: Create, update, hide/show (`isActive`), and safely delete categories (blocked when products still reference the category).
- **Order Monitor**: Filter orders by order status or payment status, search by order number/customer/city, and inspect multi-vendor item splits.
- **User Directory**: Filter users by role or active state and enable/disable accounts (with safeguards preventing admins from disabling themselves or other admin accounts).

### Security & Validation
- Password hashing with `bcryptjs` and stateless JWT authentication (`protect` + `authorize(...roles)` middleware).
- Declarative request body and MongoDB `ObjectId` validation (`validateBody`, `validateObjectIdParam`, `src/validations/schemas.js`).
- Centralized error handler normalizing Mongoose validation, cast, and duplicate-key (`409`) errors into consistent JSON responses.
- In-memory IP rate limiting (`authLimiter`: 25 requests / 15 min on `/api/auth/login` and `/api/auth/register`; `apiLimiter`: 300 requests / 15 min on `/api/*`, skipping `/api/health`).
- Security headers via `helmet`, request logging via `morgan`, and `CLIENT_URL` CORS allowlist.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 19, Vite 8, Axios, Lucide React, Custom CSS (`Playfair Display` & `Plus Jakarta Sans`) |
| **Backend** | Node.js (`>= 18`), Express 5, Mongoose 9, `bcryptjs`, `jsonwebtoken`, `helmet`, `cors`, `morgan`, `dotenv` |
| **Database** | MongoDB / MongoDB Atlas |
| **Testing & Quality** | Node built-in test runner (`node:test` + `node:assert/strict`), ESLint 10, Vite production build |
| **Deployment** | Render (`render.yaml` for backend) & Vercel (`frontend/vercel.json` for frontend SPA) |

---

## Project Architecture

### System Overview

```mermaid
flowchart LR
    UI["React 19 SPA (Vite)"] -->|"Axios + Bearer JWT"| API["Express 5 REST API (/api/*)"]
    API --> MW["Helmet / CORS / Rate Limiter / Auth & Role / Validation"]
    MW --> CTRL["Controllers"]
    CTRL --> SVC["Services (Business Logic & Stock Atomicity)"]
    SVC --> REPO["Repositories (Mongoose Queries)"]
    REPO --> DB[("MongoDB")]
```

### Backend Layered Architecture

The backend follows a clean separation of concerns inside `backend/src/`:

1. **Routes (`routes/`)**: Map HTTP endpoints to middleware chains (`protect`, `authorize`, `validateObjectIdParam`, `validateBody`, `authLimiter`) and controllers. Note that vendor endpoints are mounted under both `/api/vendors` and `/api/vendor`, alongside `/api/vendor/products`.
2. **Middlewares (`middlewares/`)**: Handle JWT verification and role checks (`auth.js`), schema validation (`validate.js`), IP rate limiting (`rateLimiter.js`), and centralized JSON error formatting (`errorHandler.js`).
3. **Controllers (`controllers/`)**: Extract request parameters/body/user context, invoke service functions via `asyncHandler`, and send HTTP responses.
4. **Services (`services/`)**: Enforce domain rules—for example, `order.service.js` validates active products/categories/approved vendors, computes discounted prices server-side, performs conditional atomic stock decrements, and rolls back decremented stock if any subsequent item fails.
5. **Repositories (`repositories/`)**: Encapsulate Mongoose queries and population logic.
6. **Models (`models/`)**: Five core Mongoose schemas:
   - `User`: `name`, `email`, hashed `password`, `role` (`admin` | `vendor` | `customer`), `isActive`
   - `Vendor`: `user` (unique ref), `shopName`, `category`, `description`, `status` (`pending` | `approved` | `rejected` | `suspended`), `rejectionReason`
   - `Category`: `name`, `slug`, `icon`, `image`, `description`, `isActive`
   - `Product`: `title`, `description`, `price`, `discount`, `stock`, `images`, `category` (ref), `vendor` (ref), `isFeatured`, `isActive`, `rating`, `reviewsCount`, virtual `discountedPrice`
   - `Order`: `orderNumber`, `customer` (ref), `items` (subdocuments with `product`, `vendor`, `price`, `quantity`, `itemStatus`), `shippingAddress`, `paymentMethod` (`card` | `upi` | `cod`), `paymentStatus`, `subtotal`, `shippingFee`, `totalAmount`, `status`

### Frontend Architecture

- **State & Auth (`context/AuthContext.jsx`, `api/axios.js`)**: Stores the JWT in `localStorage` (`token`), attaches `Authorization: Bearer <token>` automatically via an Axios request interceptor, and clears stale sessions on `401` responses via a `shopnest:unauthorized` window event.
- **Marketplace State (`App.jsx`)**: Manages active tab navigation (`home`, `shop`, `categories`, `sellers`, `about`, `vendor-dashboard`, `admin`), cart/wishlist persistence (`shopnest_cart`, `shopnest_wishlist`, `shopnest_wishlist_map` in `localStorage`), and modal/drawer state.
- **Public API Layer (`api/publicMarketplace.js`)**: Consumes `/api/products`, `/api/products/featured`, `/api/products/new-arrivals`, `/api/categories`, and `/api/sellers`.

---

## Project Structure

```text
Multi-Vendor-Marketplace/
├── backend/
│   ├── src/
│   │   ├── config/          # MongoDB connection (db.js)
│   │   ├── controllers/     # auth, admin, vendor, product, publicProduct, publicSeller, category, order
│   │   ├── middlewares/     # auth.js, validate.js, rateLimiter.js, errorHandler.js
│   │   ├── models/          # User.js, Vendor.js, Category.js, Product.js, Order.js
│   │   ├── repositories/    # Mongoose data access layer
│   │   ├── routes/          # Express route definitions
│   │   ├── scripts/         # seedAdmin.js, seedCategories.js, seedDemo.js
│   │   ├── services/        # Business logic & atomic order/stock services
│   │   ├── utils/           # ApiError.js, asyncHandler.js
│   │   ├── validations/     # Request & ObjectId validation schemas
│   │   └── app.js           # Express app & middleware configuration
│   ├── tests/
│   │   └── api.test.js      # Auth, RBAC, order stock/rollback & rate-limiter integration tests
│   ├── .env.example
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── public/              # Static assets (hero-banner.jpg, seller-illustration.jpg, icons)
│   ├── src/
│   │   ├── api/             # axios.js, publicMarketplace.js
│   │   ├── assets/          # Bundled static assets
│   │   ├── components/      # Storefront pages, AdminVendors, VendorDashboard, drawers & modals
│   │   ├── context/         # AuthContext.jsx
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.jsx
│   ├── .env.example
│   ├── eslint.config.js
│   ├── index.html
│   ├── package.json
│   ├── vercel.json          # Vercel SPA rewrite rules
│   └── vite.config.js
├── docs/
│   ├── API_CONTRACTS.md
│   ├── IMPLEMENTATION_PLAN.md
│   ├── PROJECT_FLOW.md
│   └── ShopNest.postman_collection.json
├── render.yaml              # Render Blueprint for backend
└── README.md
```

---

## Installation Instructions

### Prerequisites
- **Node.js** `>= 18` (LTS `20+` recommended) and **npm**
- **MongoDB** (MongoDB Atlas cluster or local MongoDB instance)

### 1. Clone the Repository

```bash
git clone <your-repo-url>
cd Multi-Vendor-Marketplace
```

### 2. Install Dependencies

Install backend and frontend packages separately:

```bash
# Backend dependencies
cd backend
npm install

# Frontend dependencies
cd ../frontend
npm install
```

### 3. Configure Environment Variables

Create `.env` files from the provided examples.

**macOS / Linux:**
```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
```

**Windows (PowerShell):**
```powershell
Copy-Item backend\.env.example backend\.env
Copy-Item frontend\.env.example frontend\.env
```

#### `backend/.env`

| Variable | Description | Example |
|---|---|---|
| `PORT` | HTTP port for the Express server | `5000` |
| `MONGO_URI` | MongoDB connection string | `mongodb+srv://<user>:<pass>@<cluster>.mongodb.net/shopnest?retryWrites=true&w=majority` |
| `JWT_SECRET` | Long random secret used to sign JWTs | `replace_with_a_long_random_secret_string` |
| `JWT_EXPIRES_IN` | JWT expiration duration | `7d` |
| `CLIENT_URL` | Comma-separated allowed CORS origin(s) | `http://localhost:5173` |
| `ADMIN_EMAIL` | Email used by `npm run seedadmin` | `admin@shopnest.com` |
| `ADMIN_PASSWORD` | Password used by `npm run seedadmin` | `ChangeMeStrong123!` |

#### `frontend/.env`

| Variable | Description | Example |
|---|---|---|
| `VITE_API_URL` | Base URL of the backend REST API | `http://localhost:5000/api` |

---

## How to Run Locally

### 1. Seed the Database

From the `backend/` directory:

```bash
cd backend

# Create the Admin account defined in backend/.env
npm run seedadmin

# Seed full demo marketplace data (8 categories, 8 approved sellers, 22 products,
# 1 demo customer, 1 pending vendor application, and 2 sample multi-vendor orders)
npm run seed:demo
```

> If you only want the 8 base categories without demo sellers/products, run `npm run seed:categories` instead of `npm run seed:demo`.

### 2. Start the Backend Server

```bash
cd backend
npm run dev
```

The API server runs at `http://localhost:5000` (health check: `GET http://localhost:5000/api/health` → `{"ok":true}`).

### 3. Start the Frontend Development Server

In a second terminal:

```bash
cd frontend
npm run dev
```

Open `http://localhost:5173` in your browser.

---

## Demo Accounts

Available after running `npm run seedadmin` and `npm run seed:demo`:

| Role | Email | Password | Notes |
|---|---|---|---|
| **Admin** | *(from `ADMIN_EMAIL` in `backend/.env`)* | *(from `ADMIN_PASSWORD`)* | Full marketplace governance |
| **Customer** | `customer@shopnest.com` | `Customer@123` | Pre-seeded with 2 sample orders |
| **Approved Seller (Fashion)** | `fashion.seller@shopnest.com` | `Seller@123` | Store: `StyleHaven` |
| **Approved Seller (Handmade)** | `handmade.seller@shopnest.com` | `Seller@123` | Store: `The Clay Studio` |
| **Pending Seller** | `pending.seller@shopnest.com` | `Seller@123` | Store: `Amber Craft Collective` (ready for admin approval) |

Other category sellers created by `seed:demo` (all with password `Seller@123`): `home.seller@shopnest.com`, `beauty.seller@shopnest.com`, `electronics.seller@shopnest.com`, `sports.seller@shopnest.com`, `toys.seller@shopnest.com`, and `books.seller@shopnest.com`.

---

## Verification & Testing

```bash
# Backend API integration tests (uses mocked Mongoose models — no live DB required)
cd backend
npm test

# Frontend lint & production bundle check
cd frontend
npm run lint
npm run build
```

---

## Screenshots

> No screenshots are currently committed in the repository. Once you run the app locally, save captures into `docs/screenshots/` and link them below.

| View | Description | Screenshot |
|---|---|---|
| **Home Storefront** | Hero banner, category bar, featured products, and featured sellers | `docs/screenshots/home-storefront.png` *(add capture)* |
| **Shop & Filters** | Multi-criteria catalog filtering, sorting, and pagination | `docs/screenshots/shop-filters.png` *(add capture)* |
| **Quick View, Cart & Checkout** | Product modal, slide-over cart drawer, and Card/UPI/COD checkout | `docs/screenshots/cart-checkout.png` *(add capture)* |
| **Vendor Dashboard** | Seller product CRUD, KPI metrics, and item-level order fulfillment | `docs/screenshots/vendor-dashboard.png` *(add capture)* |
| **Admin Control Center** | Platform KPIs, vendor approval/suspension, categories, orders, and users | `docs/screenshots/admin-dashboard.png` *(add capture)* |

---

## API Documentation & Postman

- Full endpoint specification, auth headers, and error formats: [docs/API_CONTRACTS.md](./docs/API_CONTRACTS.md)
- Importable Postman collection: [docs/ShopNest.postman_collection.json](./docs/ShopNest.postman_collection.json)

---

## Production Deployment

### 1. Database (MongoDB Atlas)
1. Create a MongoDB Atlas cluster and database user.
2. Under **Network Access**, allow your backend host IPs (or `0.0.0.0/0` for dynamic cloud IPs).
3. Copy the connection URI including the database name (e.g., `.../shopnest?retryWrites=true&w=majority`).

### 2. Backend (Render / Railway)
Use the included [`render.yaml`](./render.yaml) Blueprint (configured with `rootDir: backend`) or deploy manually:
- **Root Directory:** `backend`
- **Build Command:** `npm install`
- **Start Command:** `npm start`
- **Health Check Path:** `/api/health`
- **Environment Variables:** `NODE_ENV=production`, `MONGO_URI`, `JWT_SECRET`, `JWT_EXPIRES_IN=7d`, `CLIENT_URL=https://<your-vercel-domain>.vercel.app`, plus `ADMIN_EMAIL` and `ADMIN_PASSWORD` if running `npm run seedadmin` / `npm run seed:demo` in the service shell.

### 3. Frontend (Vercel)
1. Import the repository in Vercel and set **Root Directory** to `frontend`.
2. Vercel uses [`frontend/vercel.json`](./frontend/vercel.json) (`vite` build with SPA fallback rewrite to `/index.html`).
3. Set `VITE_API_URL=https://<your-backend-domain>/api` in Vercel environment variables.
4. After deploying, set `CLIENT_URL` on your backend host to your final Vercel HTTPS origin so CORS allows live requests.
