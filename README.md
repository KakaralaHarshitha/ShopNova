# ShopNova — Online Shopping and E-Commerce Platform

A complete, functional, full-stack **Online Shopping and E-Commerce Platform** built with **7 independent Spring Boot microservices**, **MySQL 8.0**, and a modern **React.js + Vite** storefront.

---

## Project Structure

```text
online-shopping-ecommerce/
├── frontend/                         # React + Vite storefront (port 5173)
│   └── src/
│       ├── api.js                    # Unified REST client for all 7 microservices
│       ├── context/ShopContext.jsx   # Global Auth, Cart, Wishlist & Toast state
│       ├── components/               # Navbar, Footer, ProductCard
│       └── pages/                    # 15 complete pages (Customer + Admin)
├── backend/
│   ├── auth-service/                 # Port 8081 -> ecommerce_auth_db
│   ├── product-service/              # Port 8082 -> ecommerce_product_db
│   ├── cart-service/                 # Port 8083 -> ecommerce_cart_db
│   ├── order-service/                # Port 8084 -> ecommerce_order_db
│   ├── payment-service/              # Port 8085 -> ecommerce_payment_db
│   ├── inventory-service/            # Port 8086 -> ecommerce_inventory_db
│   ├── delivery-service/             # Port 8087 -> ecommerce_delivery_db
│   └── start-all-services.ps1        # One-click PowerShell launcher for Windows
├── database/
│   ├── 01_create_databases.sql       # Creates all 7 MySQL schemas
│   └── 02_full_schema_and_seed.sql   # Complete SQL reference DDL
├── documentation/
│   ├── PROJECT_DOCUMENTATION.md      # Abstract, Architecture, ER & Use Case Diagrams, APIs
│   └── ShopNova_Postman_Collection.json
└── README.md
```

---

## Running Ports

| Service | Port | Database Schema | Health Check |
|---|---|---|---|
| **AuthService** | `8081` | `ecommerce_auth_db` | `GET http://localhost:8081/api/auth/health` |
| **ProductService** | `8082` | `ecommerce_product_db` | `GET http://localhost:8082/api/products/health` |
| **CartService** | `8083` | `ecommerce_cart_db` | `GET http://localhost:8083/api/cart/health` |
| **OrderService** | `8084` | `ecommerce_order_db` | `GET http://localhost:8084/api/orders/health` |
| **PaymentService** | `8085` | `ecommerce_payment_db` | `GET http://localhost:8085/api/payments/health` |
| **InventoryService** | `8086` | `ecommerce_inventory_db` | `GET http://localhost:8086/api/inventory/health` |
| **DeliveryService** | `8087` | `ecommerce_delivery_db` | `GET http://localhost:8087/api/deliveries/health` |
| **React Frontend** | `5173` | — | `http://localhost:5173` |

---

## Account Setup

No default customer or administrator login is created. Customers can register through the storefront. An administrator can be provisioned by setting both `SHOPNOVA_ADMIN_EMAIL` and `SHOPNOVA_ADMIN_PASSWORD` before starting auth-service; the initializer does not overwrite an existing account.

> **Note:** Payments are strictly **simulated** (COD, UPI, CARD_MOCK). Never enter real card details.

---


## Quick Setup & Run Instructions

### Java Runtime
Install **JDK 25 (LTS)** and Maven 3.6.3 or later before running the backend services. Verify the selected runtime with `java -version`; all seven service builds target Java 25.

### 1. MySQL Database Setup
Ensure MySQL 8.0 is running on `localhost:3306`.
Run `database/01_create_databases.sql` in MySQL Workbench or CLI (services also auto-create their schemas via `createDatabaseIfNotExist=true`):
```bash
mysql -u root -p < database/01_create_databases.sql
```
If your MySQL password is not `root`, set environment variables before starting the services:
```powershell
$env:DB_USERNAME="root"
$env:DB_PASSWORD="your_mysql_password"
```

### 2. Configure JWT and optional administrator bootstrap (PowerShell)

Set these variables in the same PowerShell session that will launch the services. Every microservice must receive the **same** `JWT_SECRET` so tokens issued by auth-service can be validated consistently. The `.env.example` file contains placeholders only; Spring Boot does not load `.env` automatically.

```powershell
$bytes = New-Object byte[] 32
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
try { $rng.GetBytes($bytes) } finally { $rng.Dispose() }
$env:JWT_SECRET = [Convert]::ToBase64String($bytes)

# Optional: set both only if you want auth-service to create an initial admin.
$env:SHOPNOVA_ADMIN_EMAIL = Read-Host "Administrator email"
$secureAdminPassword = Read-Host "Administrator password" -AsSecureString
$env:SHOPNOVA_ADMIN_PASSWORD = (New-Object System.Net.NetworkCredential("", $secureAdminPassword)).Password
```

Keep the generated secret private and consistent across all seven service processes. Do not commit `.env` or paste secrets into source files.

### 3. Start All 7 Backend Microservices
**Option A (One-click on Windows):**
```powershell
cd backend
.\start-all-services.ps1
```
**Option B (Individual terminals):**
```bash
cd backend/auth-service && mvn spring-boot:run
cd backend/product-service && mvn spring-boot:run
cd backend/cart-service && mvn spring-boot:run
cd backend/order-service && mvn spring-boot:run
cd backend/payment-service && mvn spring-boot:run
cd backend/inventory-service && mvn spring-boot:run
cd backend/delivery-service && mvn spring-boot:run
```

### 4. Start the React Frontend
```bash
cd frontend
npm install
npm run dev
```
Open `http://localhost:5173` in your browser!

---

## Demonstrating the Three-Product Purchase Scenario
1. Open `http://localhost:5173` and **Register** a customer account.
2. Browse **Products** and use the **Search bar** & **Price Filter**.
3. Add **three different products** (e.g., *Sony WH-1000XM5*, *Nike Air Zoom Pegasus*, *Clean Code*).
4. Open **Cart**, update quantities, and observe automatic **Subtotal, 5% Discount (over ₹5,000), Free Delivery, GST (18%), and Total**.
5. Proceed to **Checkout**, enter delivery details, and click **Continue to Payment**.
6. *(Optional Failure Test)* Check **Simulate Payment Failure** → click Pay → verify error appears, stock is unchanged, and cart is preserved!
7. Uncheck failure mode → select **Mock UPI** or **Mock Card** → click **Pay Now**.
8. View the **Order Confirmation** page with unique `ORD-...`, `TXN-...`, and `TRK-...` IDs.
9. Click **Track Order** to view the 7-stage delivery progress bar.
10. If an administrator account was provisioned from environment variables, sign in with that account in a separate session, open **Admin Dashboard**, verify KPIs and inventory, and advance delivery status through **Processing → Packed → Shipped → Out for Delivery → Delivered**.
11. Return to the customer's **My Orders** page → click **Write Review** on a delivered product and submit a rating & review!
