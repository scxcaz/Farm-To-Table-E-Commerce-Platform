# Farm-to-Table E-Commerce Platform

[![React](https://img.shields.io/badge/Frontend-React%20%7C%20TS%20%7C%20Vite-61dafb?style=for-the-badge\&logo=react)](https://react.dev/)
[![Node](https://img.shields.io/badge/Backend-Node.js%20%7C%20Express%20%7C%20TS-339933?style=for-the-badge\&logo=nodedotjs)](https://nodejs.org/)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB%20%28Mongoose%29-47a248?style=for-the-badge\&logo=mongodb)](https://www.mongodb.com/)
[![Docker](https://img.shields.io/badge/Infrastructure-Docker%20Compose-2496ed?style=for-the-badge\&logo=docker)](https://www.docker.com/)

A premium digital marketplace developed as a **CMSC 100 Web Development group project** inspired by the Department of Agriculture's goal of strengthening direct access between Filipino agricultural producers and consumers. The platform provides a transparent and direct system for farm-fresh commerce through product listings, ordering, admin management, and sales reporting.

---

## System Architecture

The application is structured as a decoupled client-server architecture with secure authentication, API-driven business logic, and persistent data and asset storage.

```mermaid
graph TD
    subgraph Client [Frontend React SPA]
        A[User Interface / React] --> B[Cart Context / React State]
        A --> C[Auth Context / Session State]
    end

    subgraph Server [Backend Node.js & Express API]
        D[Router Layer] --> E[VerifyToken / Auth Middleware]
        E --> F[Controller Layer]
        F --> G[Service Layer]
    end

    subgraph Persistence [Data & Asset Storage]
        G --> H[(MongoDB Atlas)]
        G --> I[Cloudinary API]
    end

    Client -- HTTPS Requests + JWT Bearer --> D
    E -- 1. JWT Decode & Validation <br/> 2. DB User Presence Check --> H
```

---

## Key Features

### Customer Experience

* **Animated Marketplace Landing:** A modern, animated landing page that introduces the platform and its initiative.
* **Secure Authentication:** JWT-based authentication with protected client-side routes.
* **Smart Product Catalog:** Search, category filtering, and multi-criteria sorting for agricultural products.
* **Database-Backed Shopping Cart:** Cart contents are synced dynamically to the database to preserve user selections across sessions.
* **Stock Protection:** Checkout inventory checks help prevent stock over-purchasing.
* **Order Tracking:** Customers can view past orders and cancel pending ones.

### Admin & Department of Agriculture Operations

* **Analytics Dashboard:** Summary statistics, recent transactions, and revenue trend visualization.
* **User Management:** Admin tools for viewing and managing registered customer accounts.
* **Inventory & Catalog Control:** CRUD actions for agricultural product listings, including remote image uploads through Cloudinary.
* **Order Fulfillment:** Admins can confirm pending orders, update order status, and deduct inventory stock.
* **Sales Performance Reporting:** Weekly, monthly, and annual sales breakdowns with aggregate indicators and CSV export tools.

---

## Project Structure

```text
├── backend/
│   ├── src/
│   │   ├── config/          # Database & Cloudinary configurations
│   │   ├── controllers/     # API route handlers & request parsing
│   │   ├── middlewares/     # Auth, error handling, & session filters
│   │   ├── models/          # Mongoose schemas & Mongo structures
│   │   ├── routes/          # Express route mappings
│   │   ├── services/        # Core business & database logic
│   │   └── utils/           # Helper functions & CLI tools
│   ├── package.json
│   └── tsconfig.json
├── frontend/
│   ├── src/
│   │   ├── components/      # Reusable UI modules
│   │   ├── context/         # Auth and Cart states (React Context)
│   │   ├── hooks/           # State management hooks
│   │   ├── pages/           # Landing, Consumer Shop, & Admin views
│   │   └── services/        # HTTP API communications
│   ├── package.json
│   └── vite.config.ts
├── docs/
│   └── images/             # README screenshots and interface previews
└── docker-compose.yml
```

---

## Getting Started

### Prerequisites

Ensure you have the following installed on your machine:

* [Node.js](https://nodejs.org/) (v18 or higher)
* [Docker Desktop](https://www.docker.com/products/docker-desktop/) (for containerized setup)
* A [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) connection string
* A [Cloudinary](https://cloudinary.com/) account for image uploads

---

### Configuration

Set up environment variables in both layers before launching the platform:

#### 1. Backend Configuration (`backend/.env`)

Copy the template and fill in your secure credentials:

```bash
cp backend/.env.example backend/.env
```

Ensure the following variables are configured:

* `MONGODB_URI`
* `JWT_SECRET`
* `CLOUDINARY_CLOUD_NAME`
* `CLOUDINARY_API_KEY`
* `CLOUDINARY_API_SECRET`

#### 2. Frontend Configuration (`frontend/.env`)

Copy the template:

```bash
cp frontend/.env.example frontend/.env
```

---

### Run Instructions

#### Option A: Running with Docker (Recommended)

Docker automatically coordinates services, volumes, and ports. From the root directory:

```bash
docker compose up --build
```

* **Frontend Access:** http://localhost:5173
* **Backend Server:** http://localhost:5000

#### Option B: Running Natively

Open two separate terminal windows:

##### Terminal 1: Backend Service

```bash
cd backend
npm install
npm run dev
```

##### Terminal 2: Frontend Client

```bash
cd frontend
npm install
npm run dev
```

---

## Interface Preview

### Landing Page

Introduces the Department of Agriculture marketplace initiative with animated interface components.

<img alt="Landing Page" src="./docs/images/landing-page.png" />

---

### Authentication (Sign Up & Log In)

Dual-role routing and state protection ensure seamless sessions.

|                        Sign Up                       |                                    Log In                                   |
| :--------------------------------------------------: | :-------------------------------------------------------------------------: |
| <img alt="Sign Up" src="./docs/images/signup.png" /> | <img width="498" height="750" alt="Log In" src="./docs/images/login.png" /> |

---

### Consumer Marketplace

Interactive product catalog with search, filtering, and a state-persistent shopping cart drawer.

|                            Shop & Products                            |                        Shopping Cart Drawer                       |
| :-------------------------------------------------------------------: | :---------------------------------------------------------------: |
| <img alt="Shop and Products" src="./docs/images/shop-products.png" /> | <img alt="Shopping Cart" src="./docs/images/shopping-cart.png" /> |

---

### Customer Profile & Orders

User dashboard for managing account details and monitoring order statuses.

|                             Profile Settings                            |                           Order History                           |
| :---------------------------------------------------------------------: | :---------------------------------------------------------------: |
| <img alt="Account Settings" src="./docs/images/account-settings.png" /> | <img alt="Order History" src="./docs/images/order-history.png" /> |

---

### Admin Operations Center

Admin-facing controls for managing users, inventory, orders, and sales reports.

* **Overview Dashboard:**

  <img alt="Dashboard" src="./docs/images/dashboard.png" />

* **User Management:**

  <img alt="Users Management" src="./docs/images/users-management.png" />

* **Inventory Panel:**

  <img alt="Inventory" src="./docs/images/inventory.png" />

* **Order Fulfillment:**

  <img alt="Order Fulfillment" src="./docs/images/order-fulfillment.png" />

* **Sales Reports:**

  <img alt="Sales Reports" src="./docs/images/sales-reports.png" />

---

## Project Context

This repository is a portfolio copy of a CMSC 100 Web Development group project. It preserves the original project history for transparency while presenting the project in a public-facing format.

## My Contributions

My main contributions included implementing and integrating full-stack features across backend services, frontend pages, admin dashboards, profile management, order workflows, sales reporting, and CSV export functionality. I also helped test workflows using Docker, Postman, and browser-based manual QA.
