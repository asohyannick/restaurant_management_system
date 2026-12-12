# 🍽️ Restaurant Management System (RMS-POS)

> A modern, secure and real-time **Restaurant Management & Point-of-Sale Platform** built with **Java 25**, **Spring Boot 4.2.x** and **Angular 22**.
> Seat, order, cook, serve, bill and analyse: tables, kitchen, stock and staff, all in one place. 👨‍🍳

👨‍💻 **Created and authored by [Asoh Yannick](#-author)**, Full Stack Java Developer (Spring Boot, Angular & Flutter).

![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.x-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16+-336791?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?logo=redis&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket-STOMP-010101?logo=socketdotio&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-22-DD0031?logo=angular&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## 📑 Table of Contents

1. [📖 Overview](#-overview)
2. [🎯 Business Requirements](#-business-requirements)
3. [🧰 Tech Stack](#-tech-stack)
4. [🏗️ Architecture](#️-architecture)
5. [📂 Project Structure](#-project-structure)
6. [⚙️ Getting Started](#️-getting-started)
7. [🔧 Configuration](#-configuration)
8. [🗄️ Database Migrations (Flyway)](#️-database-migrations-flyway)
9. [⚡ Order, Kitchen & Billing Design](#-order-kitchen--billing-design)
10. [🔐 Security & Data Privacy](#-security--data-privacy)
11. [🤖 AI Features (Spring AI)](#-ai-features-spring-ai)
12. [📚 API Documentation](#-api-documentation)
13. [🧪 Testing](#-testing)
14. [🐳 Docker](#-docker)
15. [🤝 Developer Onboarding & Contribution Guide](#-developer-onboarding--contribution-guide)
16. [🩹 Troubleshooting](#-troubleshooting)
17. [🗺️ Roadmap](#️-roadmap)
18. [👨‍💻 Author](#-author)
19. [📄 License](#-license)

---

## 📖 Overview

RMS-POS runs the whole restaurant floor and back office. Hosts manage **reservations and the waitlist**, waiters take **orders on tablets**, the **kitchen display** shows tickets by station in real time, cashiers **split bills and take payments**, and managers see **sales, food cost and labour** at a glance. Stock is deducted from recipes, suppliers and purchase orders are tracked, and staff shifts are managed. It works for a single restaurant or a group of branches.

| Actor | 🎭 What they do |
|---|---|
| 🛡️ **Super Admin** | Configures the whole system, branches, taxes, integrations and roles |
| 🏢 **Restaurant Manager** | Manages menu, prices, staff, shifts, approvals (voids, discounts), reports and stock |
| 🛎️ **Host / Receptionist** | Manages reservations, the waitlist and seating |
| 🧑‍🍽️ **Waiter / Server** | Opens tables, takes orders, sends them to the kitchen, serves, requests the bill |
| 🍸 **Bartender** | Handles drink orders at the bar station |
| 👨‍🍳 **Kitchen Staff / Chef** | Sees tickets on the kitchen display, marks items in preparation and ready |
| 💵 **Cashier** | Splits bills, takes payments, issues receipts, closes the cash drawer |
| 📦 **Inventory / Purchasing Officer** | Manages stock, suppliers, purchase orders and wastage |
| 💰 **Accountant** | Reviews sales, taxes, tips, cash reconciliation and exports |
| 🧑‍🤝‍🧑 **Customer** | Books a table online, orders online or by QR *(optional)*, pays and leaves feedback |

---

## 🎯 Business Requirements

> 📝 This section is the **source of truth** for the product scope. Each module maps to a package/feature in the backend and a feature area in the Angular app. Mark items with ✅ when done. More modules will be added later.

### 🔐 1. Authentication & Authorization
- [ ] Email/password login with **JWT** access + refresh tokens 🔑
- [ ] **Quick staff PIN login** on shared POS terminals, with automatic lock after inactivity 🔢
- [ ] Optional **Google sign-in** through Firebase Authentication 🔵 (customers)
- [ ] Forgot / reset password flow (email via Resend) 📧
- [ ] First-login password change for staff accounts
- [ ] **Role-based access control (RBAC)**: `SUPER_ADMIN`, `MANAGER`, `HOST`, `WAITER`, `BARTENDER`, `KITCHEN`, `CASHIER`, `INVENTORY_OFFICER`, `ACCOUNTANT`, `CUSTOMER`
- [ ] Method-level security (`@PreAuthorize`) and **branch scoping** (staff see **only their own branch's** data)
- [ ] **Manager approval** (PIN or login) for voids, refunds, large discounts and price overrides
- [ ] Account lock after repeated failed logins, logout and token revocation
- [ ] Optional 2FA for manager and accountant accounts

### 🏢 2. Restaurant, Branches & Settings
- [ ] Restaurant profile with one or **multiple branches** 🏬
- [ ] Opening hours, holidays and service periods (breakfast, lunch, dinner)
- [ ] Taxes (VAT / sales tax), **service charge**, currencies and rounding rules
- [ ] Receipt header/footer, logo and legal information
- [ ] Printers and stations configuration (kitchen, bar, receipt) 🖨️
- [ ] Payment methods enabled per branch
- [ ] Branch-level overrides of prices and menu availability

### 🪑 3. Floor Plan & Tables
- [ ] Sections / areas (indoor, terrace, bar, private room) and a visual **floor plan editor** 🗺️
- [ ] Tables with capacity, shape and position
- [ ] **Real-time table status**: `AVAILABLE`, `RESERVED`, `OCCUPIED`, `BILL_REQUESTED`, `NEEDS_CLEANING`, `OUT_OF_SERVICE`
- [ ] **Merge and split tables** for larger parties
- [ ] Transfer an order to another table or another waiter
- [ ] Waiter-to-table assignments per shift
- [ ] Table turn time and occupancy tracking

### 📅 4. Reservations & Waitlist
- [ ] Book, change and cancel reservations (staff, phone, or online)
- [ ] **Double-booking prevention** for tables
- [ ] Party size, date/time, duration, special requests (occasion, allergies, seating) 🎂
- [ ] Automatic table suggestion based on capacity and availability
- [ ] **Walk-in waitlist** with estimated wait time and notification when a table is ready 🔔
- [ ] Reminders by email (SMS future) and no-show tracking
- [ ] Deposits or card guarantee for large parties *(optional)*
- [ ] Guest notes and preferences linked to the customer profile

### 📋 5. Menu Management
- [ ] Categories, items, descriptions, photos and prices (MinIO) 🍕
- [ ] **Modifiers and options**: size, cooking level, extras, sides, with required and optional groups
- [ ] **Combos / set menus** and happy-hour pricing
- [ ] **Allergen and dietary tags** (vegan, halal, gluten-free, contains nuts…)
- [ ] Item routing to **stations** (kitchen, grill, bar, dessert)
- [ ] Availability toggle ("86'd" / sold out) in real time, plus scheduled menus
- [ ] Preparation time per item and course type (starter, main, dessert)
- [ ] Menu import/export (CSV)
- [ ] Printable and digital (QR) menus

### 🧾 6. Orders (Dine-in, Takeaway, Online)
- [ ] **Dine-in** orders linked to a table and number of guests
- [ ] **Takeaway / pickup** and **delivery** orders with customer details
- [ ] Online / QR table ordering by customers *(optional)*
- [ ] Add items with modifiers, notes ("no onions") and quantities
- [ ] **Seat numbers** and **courses**; hold and **fire** courses on demand 🔥
- [ ] **Send to kitchen** with automatic routing to the right stations
- [ ] Edit before sending; **void after sending** only with manager approval and a reason
- [ ] Merge, split and move orders or items between tables
- [ ] **Idempotent sending**: a double tap never creates duplicate kitchen tickets
- [ ] Order status: `OPEN → SENT → SERVED → BILL_REQUESTED → PAID → CLOSED` (plus `VOIDED`)
- [ ] **Only one open order per table** at a time

### 👨‍🍳 7. Kitchen Display System (KDS)
- [ ] Live tickets per station on kitchen screens, ordered by time and priority ⚡
- [ ] Item status: `NEW → IN_PREPARATION → READY → SERVED`
- [ ] Course and hold handling (only fired courses appear)
- [ ] Timers and colour warnings for late tickets ⏱️
- [ ] Bump (complete) tickets; recall a bumped ticket
- [ ] Alerts for allergies, rush orders and modified or cancelled items
- [ ] Waiter notification when food is ready 🔔
- [ ] Printed kitchen tickets as a fallback
- [ ] Kitchen performance metrics (average preparation time per station)

### 💳 8. Billing & Payments
- [ ] Bill with items, modifiers, taxes, service charge, discounts and tips 🧾
- [ ] **Split the bill**: by item, by seat, equally, or by custom amount
- [ ] **Multiple payments** per bill (multi-tender): cash, card, mobile money, vouchers, house account
- [ ] Card payments through a gateway (e.g. **Stripe**) or an integrated terminal *(future)* 💳
- [ ] **Tips**: add before or after payment; distribute to staff (individual or pooled) 💵
- [ ] **Discounts and promotions**: percentage, fixed, comps, staff meals, happy hour, voucher codes (with manager approval over limits)
- [ ] Partial payments, change due and rounding
- [ ] **Refunds and voids** with reason and manager approval ↩️
- [ ] Receipts: print, email or QR, with tax details (PDF stored in MinIO)
- [ ] Order is closed only when payments cover the total
- [ ] Idempotent payment handling and verified webhooks

### 💰 9. Shifts, Cash Drawer & End of Day
- [ ] Open and close **cashier shifts** with opening float 🏧
- [ ] Cash in/out (paid-outs, drops) with reasons
- [ ] **Cash reconciliation**: expected vs counted, variance recorded
- [ ] **X report** (mid-shift) and **Z report** (end of day) with totals by payment method, tax and category
- [ ] Day-end lock: closed business days cannot be edited
- [ ] Daily takings export for accounting

### 📦 10. Inventory & Recipes
- [ ] Ingredients and stock items with units (kg, litre, piece), conversions and storage locations
- [ ] **Recipes**: link menu items to ingredient quantities (with yield and waste %) 🥕
- [ ] **Automatic stock deduction** when items are sold (or sent to the kitchen)
- [ ] Stock in/out movements with batches and **expiry tracking** ⏰
- [ ] **Low-stock and expiry alerts**
- [ ] Stock counts (cycle counts and full counts) with variance reports
- [ ] **Wastage and spoilage** records with reasons
- [ ] Stock transfers between branches
- [ ] Food-cost per dish and per period

### 🚚 11. Suppliers & Purchasing
- [ ] Supplier directory with contacts, terms and price lists
- [ ] Purchase requests and **purchase orders** with approval workflow
- [ ] Goods receipt against purchase orders (partial deliveries supported)
- [ ] Supplier invoices matching and payment status
- [ ] Suggested orders from low stock and sales forecasts
- [ ] Supplier performance (delivery times, price changes)

### 👥 12. Staff, Shifts & Payroll Data
- [ ] Staff profiles, roles and certifications (e.g. food handling)
- [ ] **Shift rosters** with availability, time-off and swap requests 🗓️
- [ ] **Clock-in / clock-out** with break tracking
- [ ] Labour hours and cost per shift
- [ ] Tip allocation and service-charge distribution
- [ ] Timesheet export for payroll
- [ ] Performance: sales per waiter, average check, table turn time

### 🧑‍🤝‍🧑 13. Customers, Loyalty & Feedback
- [ ] Customer profiles with visit history, favourite dishes, allergies and notes 📇
- [ ] **Loyalty points**, tiers and rewards ⭐
- [ ] Vouchers and gift cards 🎁
- [ ] Birthday and win-back offers by email
- [ ] **Feedback and ratings** after a visit; alerts for low ratings
- [ ] Marketing consent and unsubscribe handling

### 🔔 14. Notifications & Communication
- [ ] **Real-time notifications** for staff (food ready, bill requested, low stock, new online order, reservation arriving) ⚡
- [ ] Transactional emails via **Resend** (reservation confirmation and reminder, receipt, voucher)
- [ ] Push notifications through Firebase Cloud Messaging 📱
- [ ] Waitlist "your table is ready" message
- [ ] SMS / WhatsApp notifications *(future)*

### 📊 15. Reporting & Analytics
- [ ] **Sales** by day, hour, category, item, branch, payment method and staff 📈
- [ ] **Menu engineering**: best sellers, low performers, margin per dish
- [ ] **Food cost %**, theoretical vs actual usage, and wastage reports
- [ ] **Labour cost %** and sales per labour hour
- [ ] Table turn time, covers, average spend per guest and peak times
- [ ] Voids, discounts, comps and refund reports (by staff, for audit)
- [ ] Reservation and no-show statistics
- [ ] Tax reports and daily/monthly financial summaries
- [ ] Export to CSV / Excel / PDF; scheduled email reports

### 🛠️ 16. System Administration
- [ ] Manage roles, permissions, branches and system settings
- [ ] **Audit logs** of every sensitive action (voids, discounts, price changes, refunds, cash adjustments): who, what, when and why 📜
- [ ] Maker–checker (four-eyes) approval for price changes, large refunds and stock adjustments
- [ ] Data backup, disaster recovery and retention policies
- [ ] Feature flags and maintenance mode
- [ ] Hardware setup guides (printers, cash drawers, tablets, kitchen screens)

### 🧱 17. Non-Functional Requirements
- [ ] **Security**: OWASP Top 10, input validation, rate limiting, CORS, secrets from environment
- [ ] **Correctness**: no duplicate kitchen tickets, no double payments, totals that always add up to the cent
- [ ] **Real-time**: orders reach the kitchen and table status updates reach every device within about a second
- [ ] **Reliability**: transactional order and payment flows, idempotent operations, safe retries
- [ ] **Resilience**: documented behaviour when the internet drops (local network mode or offline queue *(future)*) and a downtime procedure (paper tickets, manual billing)
- [ ] **Performance**: instant menu and table screens, Redis caching, pagination, indexed queries
- [ ] **Compliance**: tax and fiscal-receipt requirements of your country, data-protection law (e.g. GDPR), PCI-DSS scope reduction, food-safety record keeping
- [ ] **Scalability**: stateless API, horizontally scalable via Docker, multi-branch support
- [ ] **Observability**: structured logging, Actuator health and metrics (tickets per minute, kitchen time, failed payments)
- [ ] **Quality**: ≥ 80 % unit-test coverage on services

### ➕ 18. Future Modules *(to be added)*
- [ ] _Reserved for upcoming business requirements (self-order kiosks, offline mode, delivery-platform integrations, central kitchen, catering and events…)_

---

## 🧰 Tech Stack

| Layer | 🔧 Technology | 🎯 Purpose |
|---|---|---|
| ☕ Language | **Java 25** | Core language |
| 🌱 Framework | **Spring Boot 4.2.x** | Application framework |
| 🛡️ Security | **Spring Security + JWT** | AuthN / AuthZ |
| 🔌 Real-time | **Spring WebSocket (STOMP)** | Kitchen display, table status, staff alerts |
| 🔵 Social login & push | **Firebase** | Google sign-in (optional) and push notifications (FCM) |
| 🐘 Database | **PostgreSQL** | Primary datastore |
| 🛫 Migrations | **Flyway** | Versioned schema changes |
| ⚡ Cache | **Redis** | Caching menus and settings, rate limits, pub/sub for multi-node broadcast |
| 🗂️ Storage | **MinIO** (S3-compatible) | Menu photos, receipts, invoices, supplier documents |
| 💳 Payments | **Stripe** (optional) | Online and card payments, refunds, webhooks |
| 📧 Email | **Resend API** | Transactional email |
| 🤖 AI | **Spring AI** | Menu writing, demand and prep insights, report summaries |
| 📘 API docs | **OpenAPI / Swagger UI** (springdoc) | Interactive documentation |
| ✂️ Boilerplate | **Lombok** | Reduce getters/setters/builders |
| 🧪 Testing | **JUnit 6 + Mockito** | Unit & slice tests |
| 🐳 DevOps | **Docker / Docker Compose** | Local & deployment environments |
| 🅰️ Frontend | **Angular 22** | POS terminal, kitchen display, manager dashboard and customer pages |
| 🔨 Build | **Maven** (wrapper included) | Build & dependencies |

---

## 🏗️ Architecture

```
   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌──────────────┐
   │ Waiter POS  │  │ Kitchen     │  │ Cashier /   │  │ Manager /    │
   │ (tablet)    │  │ Display     │  │ Host        │  │ Customer web │
   └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └──────┬───────┘
          └─────────── Angular 22 SPA(s) ───┴────────────────┘
          HTTPS + JWT │              │ WebSocket (STOMP) + JWT
                    ┌─▼──────────────▼───────────┐
                    │     Spring Boot 4.2 API     │
                    │ Controller → Service →      │
                    │ Repository  (+ DTO/Mapper)  │
                    │ Orders · Kitchen · Billing  │
                    └───┬─────┬─────┬─────┬───────┘
        ┌───────────────┘     │     │     └───────────────┐
 ┌──────▼─────┐  ┌────────────▼┐ ┌──▼─────────┐   ┌───────▼────────┐
 │ PostgreSQL │  │    Redis    │ │   MinIO    │   │ External APIs  │
 │  + Flyway  │  │ cache/pubsub│ │  (files)   │   │ Stripe·Resend  │
 └────────────┘  └─────────────┘ └────────────┘   │ Firebase·AI LLM│
                                                  └────────────────┘
```

**Layered design:** `controller` (HTTP / WebSocket) → `service` (business rules, transactions) → `repository` (Spring Data JPA) → `entity` (database). Data crosses the API boundary only as `dto` objects, converted by `mapper` classes.

**Scheduled jobs** release reservations after no-show grace periods, send reminders, flag expiring stock, create daily snapshots, build end-of-day reports and clean up abandoned open orders.

---

## 📂 Project Structure

```
restaurantPos/
├── 📁 .mvn/                          # Maven wrapper config
├── 📁 src/
│   ├── 📁 main/
│   │   ├── 📁 java/com/asohFoods/restaurantPos/
│   │   │   ├── 📁 config/            # Security, CORS, WebSocket, Redis, MinIO, OpenAPI, Stripe, Firebase, AI beans
│   │   │   ├── 📁 constant/          # Enums & constants (roles, order/ticket/table status, payment methods)
│   │   │   ├── 📁 controller/        # REST + WebSocket controllers (thin, no business logic)
│   │   │   ├── 📁 dto/               # Request / response objects
│   │   │   ├── 📁 entity/            # JPA entities
│   │   │   ├── 📁 exception/         # Custom exceptions + global exception handler
│   │   │   ├── 📁 mapper/            # Entity ⇄ DTO mappers
│   │   │   ├── 📁 repository/        # Spring Data JPA repositories
│   │   │   ├── 📁 service/           # Business logic (interfaces + implementations)
│   │   │   ├── 📁 utils/             # Helpers (JWT, money, tax & split calculators, receipt builder…)
│   │   │   └── 📄 RestaurantPosApplication.java
│   │   └── 📁 resources/
│   │       ├── 📁 db/migration/      # Flyway SQL scripts (V1__init.sql, ...)
│   │       ├── 📁 static/
│   │       ├── 📁 templates/         # Email, receipt and report templates
│   │       ├── 📄 application.yaml           # Shared config
│   │       ├── 📄 application-dev.yaml       # Developer machine / shared dev
│   │       ├── 📄 application-test.yaml      # Automated tests
│   │       └── 📄 application-prod.yaml      # Production
│   └── 📁 test/                      # JUnit 6 + Mockito tests (mirrors main packages)
├── 📄 .gitattributes
├── 📄 .gitignore
├── 📄 HELP.md
├── 📄 pom.xml
├── 📄 mvnw / mvnw.cmd
└── 📄 README.md
```

> 🅰️ The Angular apps live in their **own folder/repository** (for example `restaurant-pos-ui/`) and talk to this API over REST and WebSocket.
> 📌 As the project grows, consider adding `scheduler/` and `kitchen/` packages. Adjust names to match your project.

---

## ⚙️ Getting Started

### ✅ Prerequisites

| Tool | Version | Check |
|---|---|---|
| ☕ JDK | **25** | `java -version` |
| 🔨 Maven | 3.9+ (or use `./mvnw`) | `mvn -v` |
| 🐳 Docker & Compose | latest | `docker -v` |
| 🌿 Node.js (frontend) | version required by Angular 22 | `node -v` |
| 🔧 Git | latest | `git --version` |
| 💡 IDE | IntelliJ IDEA (Lombok plugin + annotation processing **enabled**) | |

### 🚀 Quick Start

```bash
# 1️⃣ Clone
git clone <your-repository-url>
cd restaurantPos

# 2️⃣ Start infrastructure (PostgreSQL, Redis, MinIO)
docker compose up -d postgres redis minio

# 3️⃣ Create your local env file
cp .env.example .env        # then fill in the values (see Configuration)

# 4️⃣ Run the API with the "dev" profile
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=dev"
```

The API starts on **http://localhost:8080** 🎉

| 🔗 Service | URL |
|---|---|
| API | http://localhost:8080 |
| WebSocket endpoint | ws://localhost:8080/ws |
| Swagger UI | http://localhost:8080/swagger-ui.html |
| OpenAPI JSON | http://localhost:8080/v3/api-docs |
| MinIO Console | http://localhost:9001 |

### 🅰️ Run the Frontend

```bash
cd restaurant-pos-ui
npm install
ng serve          # http://localhost:4200
```

### ▶️ Running from IntelliJ
1. Open **Run → Edit Configurations → RestaurantPosApplication**
2. Set **Active profiles** to `dev`
3. Load environment variables from your `.env` (EnvFile plugin) or paste them into **Environment variables**

> 💡 To try the full flow locally, open the **waiter POS** and the **kitchen display** in two browser windows and watch a ticket appear when you send an order.
> ⚠️ Use **Stripe test keys and test card numbers only** in dev, and **synthetic customers**. Never use live keys or real customer data on a developer machine.

---

## 🔧 Configuration

Configuration is driven by **Spring profiles** and **environment variables**. 🔒 **Never commit secrets.**

### 🌍 Profiles

| Profile | Use |
|---|---|
| `dev` | Your laptop or the shared development server |
| `test` | Automated tests |
| `prod` | Production |

> ⚠️ If the app stops with *"Failed to determine a suitable driver class"*, no datasource was configured. Activate a profile (for example `dev`) or set the `DB_*` variables below.

### 🔑 Environment Variables

```dotenv
# 🐘 Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=restaurant_pos
DB_USER=postgres
DB_PASSWORD=change_me

# ⚡ Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# 🗂️ MinIO
MINIO_ENDPOINT=http://localhost:9000
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=change_me
MINIO_BUCKET=restaurant-files

# 🔐 JWT
JWT_SECRET=use_a_long_random_base64_secret
JWT_ACCESS_EXPIRATION_MS=900000
JWT_REFRESH_EXPIRATION_MS=604800000

# 🔢 POS terminal rules
POS_PIN_MAX_ATTEMPTS=5
POS_IDLE_LOCK_SECONDS=120
POS_MANAGER_APPROVAL_DISCOUNT_PERCENT=20

# 🍽️ Restaurant defaults (overridable per branch in system settings)
RPOS_DEFAULT_CURRENCY=USD
RPOS_DEFAULT_TAX_PERCENT=10
RPOS_DEFAULT_SERVICE_CHARGE_PERCENT=0
RPOS_RESERVATION_GRACE_MINUTES=15
RPOS_DEFAULT_RESERVATION_MINUTES=90

# 💳 Stripe (optional)
STRIPE_SECRET_KEY=sk_test_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx

# 📧 Resend
RESEND_API_KEY=re_xxx
MAIL_FROM=no-reply@yourdomain.com

# 🔵 Firebase (optional, Google sign-in + push, service account JSON path)
FIREBASE_CREDENTIALS_PATH=./secrets/firebase-service-account.json

# 🤖 Spring AI (example: OpenAI-compatible provider)
SPRING_AI_API_KEY=xxx

# 🌐 CORS / WebSocket origins
ALLOWED_ORIGINS=http://localhost:4200
```

> 💡 Add `.env` and `secrets/` to `.gitignore`. Commit only `.env.example` with fake values.

---

## 🗄️ Database Migrations (Flyway)

- Scripts live in `src/main/resources/db/migration`
- Naming: `V<version>__<description>.sql` → e.g. `V1__create_tables_reservations_and_orders.sql`
- ✅ **Never edit** a migration that has been merged; create a new version instead
- ✅ Hibernate DDL should be `validate` (or `none`), never `update`
- ✅ One logical change per migration; include indexes and constraints

The example below shows how the database itself protects the floor: **a table can have only one open order**, **overlapping reservations for the same table are impossible**, prices are **snapshotted** into order lines, and kitchen tickets are **idempotent**.

```sql
-- V1__create_tables_reservations_and_orders.sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE branches (
    id        BIGSERIAL PRIMARY KEY,
    name      VARCHAR(150) NOT NULL,
    currency  CHAR(3)      NOT NULL DEFAULT 'USD',
    timezone  VARCHAR(50)  NOT NULL DEFAULT 'UTC',
    status    VARCHAR(20)  NOT NULL DEFAULT 'ACTIVE'
);

CREATE TABLE users (
    id            BIGSERIAL PRIMARY KEY,
    branch_id     BIGINT       REFERENCES branches(id),
    email         VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    pin_hash      VARCHAR(255),                                -- quick POS login
    display_name  VARCHAR(100) NOT NULL,
    role          VARCHAR(30)  NOT NULL,
    status        VARCHAR(20)  NOT NULL DEFAULT 'ACTIVE',
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE TABLE dining_tables (
    id          BIGSERIAL PRIMARY KEY,
    branch_id   BIGINT      NOT NULL REFERENCES branches(id),
    label       VARCHAR(20) NOT NULL,
    section     VARCHAR(50),
    capacity    INTEGER     NOT NULL CHECK (capacity > 0),
    status      VARCHAR(30) NOT NULL DEFAULT 'AVAILABLE',
    UNIQUE (branch_id, label)
);

CREATE TABLE reservations (
    id            BIGSERIAL PRIMARY KEY,
    branch_id     BIGINT       NOT NULL REFERENCES branches(id),
    table_id      BIGINT       NOT NULL REFERENCES dining_tables(id),
    guest_name    VARCHAR(100) NOT NULL,
    guest_phone   VARCHAR(30),
    party_size    INTEGER      NOT NULL CHECK (party_size > 0),
    starts_at     TIMESTAMPTZ  NOT NULL,
    ends_at       TIMESTAMPTZ  NOT NULL,
    status        VARCHAR(20)  NOT NULL DEFAULT 'CONFIRMED',   -- CONFIRMED, SEATED, COMPLETED, CANCELLED, NO_SHOW
    notes         VARCHAR(500),
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    CHECK (ends_at > starts_at),
    -- a table cannot have two active reservations at overlapping times
    EXCLUDE USING gist (
        table_id WITH =,
        tstzrange(starts_at, ends_at, '[)') WITH &&
    ) WHERE (status NOT IN ('CANCELLED', 'NO_SHOW'))
);

CREATE TABLE menu_items (
    id          BIGSERIAL PRIMARY KEY,
    branch_id   BIGINT        NOT NULL REFERENCES branches(id),
    name        VARCHAR(150)  NOT NULL,
    price       NUMERIC(10,2) NOT NULL CHECK (price >= 0),
    station     VARCHAR(20)   NOT NULL DEFAULT 'KITCHEN',      -- KITCHEN, BAR, GRILL, DESSERT
    available   BOOLEAN       NOT NULL DEFAULT TRUE
);

CREATE TABLE orders (
    id             BIGSERIAL PRIMARY KEY,
    reference      UUID          NOT NULL UNIQUE,
    branch_id      BIGINT        NOT NULL REFERENCES branches(id),
    table_id       BIGINT        REFERENCES dining_tables(id),  -- NULL for takeaway / delivery
    waiter_id      BIGINT        NOT NULL REFERENCES users(id),
    type           VARCHAR(20)   NOT NULL DEFAULT 'DINE_IN',    -- DINE_IN, TAKEAWAY, DELIVERY, ONLINE
    status         VARCHAR(20)   NOT NULL DEFAULT 'OPEN',       -- OPEN, SENT, SERVED, BILL_REQUESTED, PAID, CLOSED, VOIDED
    guests         INTEGER       NOT NULL DEFAULT 1 CHECK (guests > 0),
    currency       CHAR(3)       NOT NULL,
    subtotal       NUMERIC(12,2) NOT NULL DEFAULT 0 CHECK (subtotal >= 0),
    discount_total NUMERIC(12,2) NOT NULL DEFAULT 0 CHECK (discount_total >= 0),
    tax_total      NUMERIC(12,2) NOT NULL DEFAULT 0 CHECK (tax_total >= 0),
    service_charge NUMERIC(12,2) NOT NULL DEFAULT 0 CHECK (service_charge >= 0),
    tip_total      NUMERIC(12,2) NOT NULL DEFAULT 0 CHECK (tip_total >= 0),
    total          NUMERIC(12,2) NOT NULL DEFAULT 0 CHECK (total >= 0),
    version        BIGINT        NOT NULL DEFAULT 0,            -- optimistic locking for concurrent waiters
    opened_at      TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    closed_at      TIMESTAMPTZ
);

-- only one open order per table, enforced by the database
CREATE UNIQUE INDEX uq_one_open_order_per_table
    ON orders (table_id)
    WHERE table_id IS NOT NULL AND status IN ('OPEN', 'SENT', 'SERVED', 'BILL_REQUESTED');

CREATE TABLE order_items (
    id            BIGSERIAL PRIMARY KEY,
    order_id      BIGINT        NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    menu_item_id  BIGINT        NOT NULL REFERENCES menu_items(id),
    item_name     VARCHAR(150)  NOT NULL,                       -- snapshot: later menu edits never change past orders
    unit_price    NUMERIC(10,2) NOT NULL CHECK (unit_price >= 0),  -- snapshot
    quantity      INTEGER       NOT NULL CHECK (quantity > 0),
    seat_no       INTEGER,
    course        INTEGER       NOT NULL DEFAULT 1,
    station       VARCHAR(20)   NOT NULL,
    status        VARCHAR(20)   NOT NULL DEFAULT 'NEW',         -- NEW, SENT, IN_PREPARATION, READY, SERVED, VOIDED
    notes         VARCHAR(255),
    void_reason   VARCHAR(255),
    voided_by     BIGINT        REFERENCES users(id)
);

CREATE TABLE kitchen_tickets (
    id            BIGSERIAL PRIMARY KEY,
    order_id      BIGINT       NOT NULL REFERENCES orders(id),
    station       VARCHAR(20)  NOT NULL,
    send_batch    INTEGER      NOT NULL,                        -- n-th time this order was sent to the kitchen
    status        VARCHAR(20)  NOT NULL DEFAULT 'NEW',          -- NEW, IN_PREPARATION, READY, BUMPED
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    ready_at      TIMESTAMPTZ,
    -- sending the same batch twice never creates a duplicate ticket for a station
    UNIQUE (order_id, station, send_batch)
);

CREATE TABLE payments (
    id               BIGSERIAL PRIMARY KEY,
    order_id         BIGINT        NOT NULL REFERENCES orders(id),
    method           VARCHAR(20)   NOT NULL,                    -- CASH, CARD, MOBILE_MONEY, VOUCHER, HOUSE_ACCOUNT
    amount           NUMERIC(12,2) NOT NULL CHECK (amount > 0),
    tip              NUMERIC(12,2) NOT NULL DEFAULT 0 CHECK (tip >= 0),
    status           VARCHAR(20)   NOT NULL DEFAULT 'COMPLETED',
    cashier_id       BIGINT        NOT NULL REFERENCES users(id),
    gateway_reference VARCHAR(100),                             -- gateway id, never card data
    idempotency_key  VARCHAR(100)  NOT NULL,
    created_at       TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    UNIQUE (order_id, idempotency_key)
);

CREATE INDEX idx_orders_branch_status ON orders (branch_id, status, opened_at DESC);
CREATE INDEX idx_items_order          ON order_items (order_id);
CREATE INDEX idx_tickets_station      ON kitchen_tickets (station, status, created_at);
CREATE INDEX idx_reservations_branch  ON reservations (branch_id, starts_at);
```

---

## ⚡ Order, Kitchen & Billing Design

A busy service has many hands on the same tables, tickets and bills. These rules keep it correct:

- 🪑 **One open order per table.** The partial unique index above makes it impossible for two waiters to open two orders on the same table, even if both tap at the same instant. The second gets a clear "table already has an open order" message with a link to it.
- ✏️ **Concurrent edits.** Orders carry a `version`. Two waiters adding items to the same order are handled with optimistic locking and a short retry; neither change is lost.
- 🧾 **Server decides the price.** Items, modifiers, taxes, service charge and discounts are calculated on the server from the database. Prices and names are **copied into order lines**, so later menu edits never change past orders.
- 🔁 **Idempotent "send to kitchen".** Each send gets a `send_batch` number, and `(order_id, station, send_batch)` is unique, so a double tap or a retry after a bad connection never prints two tickets.
- 👨‍🍳 **Routing to stations.** On send, items are grouped by station (kitchen, bar, grill, dessert), one ticket per station per batch. Courses that are on hold are created only when **fired**.
- ⚡ **Live kitchen display.** Ticket and item changes are broadcast over WebSocket to the right station only, **after the transaction commits**. When an item is marked ready, the waiter is notified.
- 🚫 **Voids after sending need approval.** Once an item has been sent, removing it requires a manager approval, a reason and an audit entry, and the kitchen ticket shows the cancellation.
- ➗ **Bill splitting that always adds up.** Splits by item, by seat or equally are allocated in **cents**; any leftover cent from division is assigned deterministically (for example to the first payer), so the parts always sum **exactly** to the total.
- 💳 **Multi-tender payments.** A bill can be paid with several payments. Each payment has an idempotency key, and the order moves to `PAID` only when payments cover the total (after tips are handled separately). Card results come from **verified, idempotently-processed webhooks**.
- 🔒 **Closed means closed.** Paid orders and closed business days are immutable. Corrections are refunds or reversal entries linked to the original, never edits.
- 🧮 **Exact money.** Use `BigDecimal` with an explicit scale and rounding mode (decide whether tax is rounded per line or per bill, and apply it consistently). Never `double` or `float`.
- 📦 **Stock deduction.** When items are sent (or paid, per configuration), ingredient quantities are deducted from the recipe in the same transaction or through an idempotent event, so a retry never deducts twice. Voids reverse the deduction.
- 📅 **Reservations.** The `EXCLUDE` constraint prevents overlapping bookings for a table. A scheduler releases reservations after the no-show grace period, and walk-ins can use tables that are free until the next booking.
- 🏧 **Cash drawer.** Cash payments and paid-outs belong to a cashier **shift**; closing the shift compares expected and counted cash and records the variance.
- 🔔 **Notify after commit.** WebSocket events, pushes and emails are sent only **after** the transaction commits.

Order lifecycle:

```
 OPEN ──(send to kitchen)──► SENT ──► SERVED ──(request bill)──► BILL_REQUESTED ──(payments cover total)──► PAID ──► CLOSED
   │                           │
   └──► VOIDED (before sending)└──► item voids after sending need manager approval
```

WebSocket conventions:

| Direction | Destination | Purpose |
|---|---|---|
| Server → kitchen station | `/topic/branches/{id}/stations/{station}/tickets` | New, changed and cancelled tickets |
| Server → waiter | `/user/queue/orders` | Food ready, bill requested, table events |
| Server → branch staff | `/topic/branches/{id}/tables` | Live table status changes |
| Server → manager | `/topic/branches/{id}/alerts` | Approvals needed, low stock, late tickets |
| Client (kitchen) → server | `/app/tickets/{id}/status` | Mark in preparation / ready / bumped |

---

## 🔐 Security & Data Privacy

A restaurant system handles money, staff actions and customer details. 🛡️ Treat them carefully, and follow the tax, fiscal and data-protection rules of your country.

- 🔑 **JWT**: short-lived access token + refresh token; the WebSocket handshake is authenticated with the same token
- 🔢 **POS PINs**: stored only as strong hashes, limited attempts, lock-out, auto-lock after idle time, and never logged
- 🛡️ **RBAC + branch scoping**: roles enforced with `@PreAuthorize`, plus "is this your branch?" checks in every service method **and on every WebSocket subscription**
- 👔 **Manager approval** for voids after sending, refunds, large discounts, price overrides and cash adjustments, each with reason and audit
- 🕵️ **Fraud and abuse monitoring**: unusual voids, discounts and refunds by staff, "no-sale" drawer opens, and repeated cash variances
- 💳 **Card data**: never store raw card numbers or CVV; use gateway tokens and hosted fields to keep PCI-DSS scope small
- 🔒 **Encryption**: sensitive customer fields encrypted at rest where practical; TLS (and `wss://`) everywhere in transit
- 🧂 Passwords hashed with **BCrypt**
- 🌐 CORS and WebSocket origins restricted to known frontend origins
- ✅ Bean Validation on every request DTO; amounts must be positive, quantities bounded
- 🧯 Rate limiting on login, PIN, public reservation, online ordering and promo-code endpoints (Redis counters)
- 🪝 Verify payment webhook signatures and process them idempotently
- 📜 **Audit trail** for order edits after sending, voids, discounts, refunds, price changes, stock adjustments, shift closes and role changes (who, what, when, why)
- 🚫 Never log tokens, passwords, PINs, card details or customers' personal data
- 🥜 **Allergen safety**: show allergen information clearly on the POS and kitchen tickets, flag allergy notes prominently, and never label a dish allergen-free unless the restaurant has declared it
- 🔗 Private files (supplier invoices, receipts) are served via **short-lived pre-signed URLs** after an access check
- 🧾 Keep tax and fiscal records for the legally required period; allow customer data export and deletion where the law permits
- 🧪 Use synthetic data outside production

---

## 🤖 AI Features (Spring AI)

- Provider and model are configured through `spring.ai.*` properties and environment variables
- Keep prompts in dedicated classes/resources, not scattered in services
- ✍️ **Menu writing assistant**: draft appetising descriptions and category suggestions from the chef's notes; the manager reviews and edits
- 📈 **Demand and prep insights**: summarise sales patterns by day and hour to help plan staffing and ingredient prep *(forecasting in the future)*
- 🧾 **Report summaries**: explain the day's or week's numbers in plain language for managers
- 🍽️ **Upsell suggestions** for waiters based on what sells well together
- 📦 **Purchase suggestions** from stock levels, usage and upcoming reservations *(a manager approves every order)*
- ⚠️ **AI never changes prices, approves voids or refunds, edits orders, or adjusts stock on its own**
- ⚠️ **Allergen and dietary information comes only from restaurant-declared data**, never from AI guesses
- ⚠️ **Do not send identifiable customer or staff data to an external model.** Send aggregated or de-identified facts, only to a provider your organisation has approved with a data-processing agreement
- Label AI-generated content clearly in the UI
- Wrap AI calls with timeouts and graceful fallbacks, since AI must never block taking orders or payments

---

## 📚 API Documentation

Interactive docs are generated automatically by **springdoc OpenAPI**:

- 🌐 Swagger UI → `http://localhost:8080/swagger-ui.html`
- 📄 OpenAPI spec → `http://localhost:8080/v3/api-docs`

Annotate controllers with `@Tag`, `@Operation` and `@ApiResponse` so every endpoint is documented. Click **Authorize** in Swagger UI and paste your JWT to test protected endpoints. 🔓

> 📡 WebSocket destinations are not part of OpenAPI. Keep the table in [Order, Kitchen & Billing Design](#-order-kitchen--billing-design) up to date instead.

Example: add items and send an order to the kitchen:

```http
POST /api/v1/orders/5c2e9b1a-7d34-4e8f-a0b6-1f3d8c7e2a90/items
Authorization: Bearer <jwt>
```

```json
{
  "items": [
    { "menuItemId": 301, "quantity": 2, "seatNo": 1, "course": 1, "notes": "No onions" },
    { "menuItemId": 415, "quantity": 1, "seatNo": 2, "course": 2 }
  ]
}
```

```http
POST /api/v1/orders/5c2e9b1a-7d34-4e8f-a0b6-1f3d8c7e2a90/send
Authorization: Bearer <jwt>
Idempotency-Key: 8a1d4f63-2b70-4c9e-9d15-7e3a6b0c2f48
```

```json
{
  "orderId": "5c2e9b1a-7d34-4e8f-a0b6-1f3d8c7e2a90",
  "status": "SENT",
  "sendBatch": 1,
  "tickets": [
    { "station": "KITCHEN", "items": 2 },
    { "station": "BAR", "items": 0 }
  ]
}
```

---

## 🧪 Testing

```bash
./mvnw test                 # run all unit tests
./mvnw verify               # tests + packaging checks
./mvnw test -Dtest=OrderServiceTest   # a single class
```

**Guidelines**
- 🧱 Unit-test the **service layer** with **JUnit 6 + Mockito** (`@ExtendWith(MockitoExtension.class)`, `@Mock`, `@InjectMocks`)
- 🧾 Name tests clearly: `shouldRejectOpenOrder_whenTableAlreadyHasAnOpenOrder()`
- 📐 Follow **Arrange → Act → Assert**
- 🧮 Test pricing and tax thoroughly: modifiers, combos, discounts, service charge, tax rounding (per line vs per bill), tips and refunds
- ➗ **Test bill splitting**: equal splits that do not divide evenly (e.g. 100.00 ÷ 3), split by item and seat, and check that the parts always sum exactly to the total
- 🪑 **Test table concurrency**: two waiters opening an order on the same table at once must produce exactly one open order
- 🔁 **Test idempotency**: sending the same batch twice (even concurrently) creates one set of kitchen tickets; the same payment key twice creates one payment
- 📅 **Test reservations**: overlapping bookings are rejected, back-to-back bookings are allowed, no-show release and walk-in use of free windows
- 👔 Test approvals: voids after sending, refunds and large discounts are rejected without manager approval
- 📦 Test recipes: stock deduction on send/sale, reversal on void, no double deduction on retry, low-stock alerts
- 🏧 Test shifts: expected vs counted cash, variance, closed days cannot be edited
- 🔐 Test access rules: staff cannot see other branches' data, only the right station receives its tickets, waiters cannot approve their own voids
- 🪝 Test webhooks: valid and invalid signatures, duplicates and out-of-order events
- 🚫 No real network calls (Stripe, Resend, Firebase and AI must be mocked)
- 🎯 Target **≥ 80 %** coverage on services, and full coverage of pricing, splitting and payment code
- 🌐 Use `application-test.yaml` for test configuration

---

## 🐳 Docker

Example `docker-compose.yml` for the local infrastructure:

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: restaurant_pos
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: change_me
    ports: ["5432:5432"]
    volumes: [pgdata:/var/lib/postgresql/data]

  redis:
    image: redis:7
    ports: ["6379:6379"]

  minio:
    image: minio/minio
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: change_me
    ports: ["9000:9000", "9001:9001"]
    volumes: [miniodata:/data]

volumes:
  pgdata:
  miniodata:
```

Build the API image:

```bash
./mvnw clean package -DskipTests
docker build -t restaurant-pos-api .
```

> 🔌 Running several API instances behind a load balancer? Rely on Redis pub/sub for WebSocket fan-out, and make sure the proxy allows WebSocket upgrades with a long idle timeout.
> 🖨️ Receipt and kitchen printers usually sit on the restaurant's local network. Plan how the API (or a small local print agent) reaches them.

---

## 🤝 Developer Onboarding & Contribution Guide

Welcome to the team! 🎉 Follow this guide to get productive quickly.

### 🗓️ Your First Day Checklist

- [ ] ☕ Install JDK 25, Docker, Git, IntelliJ IDEA
- [ ] 🔌 Install IntelliJ plugins: **Lombok**, **EnvFile**, **Docker**
- [ ] 🔓 Enable **Annotation Processing** (*Settings → Build → Compiler → Annotation Processors*)
- [ ] 📥 Clone the repository and start Docker services
- [ ] 🔑 Ask a teammate for your `.env` values (Resend key, Stripe **test** key, Firebase service account, AI key…)
- [ ] 🔏 Read the data-privacy rules and sign the team's confidentiality agreement
- [ ] ▶️ Run the app with the `dev` profile and open Swagger UI
- [ ] 🧪 Run `./mvnw test` and make sure everything is green
- [ ] 🍽️ Create a branch, tables and a menu, open an order, send it to the kitchen, bump the ticket and take a split payment
- [ ] 📖 Read the [Business Requirements](#-business-requirements) and [Order, Kitchen & Billing Design](#-order-kitchen--billing-design)
- [ ] 🐞 Pick a ticket labelled `good first issue`

### 🌿 Branching Strategy

| Branch | Purpose |
|---|---|
| `main` | Production-ready code 🚦 |
| `develop` | Integration branch |
| `feature/<ticket>-short-name` | New features, e.g. `feature/RPOS-21-bill-splitting` |
| `bugfix/<ticket>-short-name` | Bug fixes |
| `hotfix/<ticket>-short-name` | Urgent production fixes |

### 💬 Commit Convention ([Conventional Commits](https://www.conventionalcommits.org))

```
feat(order): send items to kitchen stations by batch
fix(auth): refresh token not rotated on login
docs(readme): update setup guide
test(billing): cover splitting 100.00 between three guests
refactor(menu): extract modifier price calculator
chore(deps): bump springdoc version
```

### 🔄 Contribution Workflow

1. 🍴 Create a branch from `develop`
2. 💻 Implement the change, following the standards below
3. 🧪 Add or update **unit tests**
4. 🗄️ Add a **new Flyway migration** if the schema changes
5. 📚 Update Swagger annotations and this README if behaviour changes
6. ✅ Run `./mvnw clean verify` locally
7. 📤 Push and open a **Pull Request** into `develop`
8. 👀 Get at least **1–2 approvals**, resolve comments
9. 🔀 Squash-merge once CI is green

### 🧑‍💻 Coding Standards

- 🧱 **Layering**: controllers stay thin; business logic belongs in `service`; no repositories in controllers
- 📦 **Never expose entities** in API responses or WebSocket events; always use DTOs
- ✂️ Use Lombok (`@Getter`, `@Builder`, `@RequiredArgsConstructor`); avoid `@Data` on JPA entities
- 💉 Prefer **constructor injection**, never field `@Autowired`
- 🚨 Throw **custom exceptions** handled by the global `@RestControllerAdvice`
- ✅ Validate input with `@Valid` and Bean Validation annotations
- 🔄 Use `@Transactional` on service methods that modify data
- 🧮 Use `BigDecimal` for money, **never** `double` or `float`; keep the **currency** with the amount and use explicit rounding; split bills in cents so parts sum exactly
- 🧾 **Snapshot** prices and names into order lines; never join back to live menu prices for past orders
- 🔁 Make every send, payment and scheduled job **idempotent**
- 👔 Route sensitive actions (void, refund, discount, price change) through the **approval service** so reason, approver and audit are never skipped
- 🏬 Scope **every query by `branch_id`**
- 📡 Publish WebSocket events, pushes and emails only **after** the transaction commits
- 🌍 Store timestamps in UTC and convert to the branch time zone for display and for "business day" boundaries
- 🏷️ Naming: classes `PascalCase`, methods/variables `camelCase`, constants `UPPER_SNAKE_CASE`, tables `snake_case`
- 📝 Keep methods small; comment the *why*, not the *what*
- 🔒 Never hard-code secrets or commit credentials

### 🌐 API Conventions

- Base path: `/api/v1/...`
- Nouns, plural resources: `/api/v1/orders`, `/api/v1/tables/{id}`, `/api/v1/reservations`
- Sending, paying and other retry-prone requests require an `Idempotency-Key` header
- Correct HTTP verbs and status codes (`201` on create, `204` on delete, `403` when approval is required, `404`, `409` for conflicts such as a table that already has an open order or a reservation overlap, `422`, `429`)
- Paginate lists: `?page=0&size=20&sort=openedAt,desc`
- Consistent error body:

```json
{
  "timestamp": "2026-12-12T17:00:00Z",
  "status": 409,
  "error": "Conflict",
  "message": "Table 12 already has an open order",
  "path": "/api/v1/orders"
}
```

### ⚡ Caching Rules (Redis)

- Cache **read-heavy, rarely changing** data (menus, categories, tax settings, floor plans, branch settings)
- Always set a **TTL**; keep item availability ("86'd") and table status very short, or evict on every change
- **Evict** the cache when the underlying data changes (`@CacheEvict` / `@CachePut`)
- **PostgreSQL is the source of truth** for orders, payments, stock and reservations
- **Never cache open orders or payment state** as a source of truth
- **Never cache customer personal data** without a scoped key and a short TTL

### 🗂️ File Upload Rules (MinIO)

- Validate content type and size before upload (images and PDF only)
- Store files under structured keys: `branches/{branchId}/menu/{uuid}.jpg`, `branches/{branchId}/receipts/{yyyy-MM}/{uuid}.pdf`, `branches/{branchId}/suppliers/{uuid}.pdf`
- Use opaque keys: no customer names in file paths
- Save only the object key in the database
- Serve private documents through **pre-signed URLs** with short expiry, after an access check

### ✅ Pull Request Checklist

- [ ] The code compiles and `./mvnw clean verify` passes
- [ ] Unit tests added or updated (pricing, tax, splitting and payment changes need edge-case tests)
- [ ] No secrets, debug prints or commented-out code
- [ ] No customer data, PINs or payment data in logs, test fixtures or screenshots
- [ ] Flyway migration added (if the schema changed)
- [ ] Swagger documentation and the WebSocket table updated
- [ ] Access rules (roles, branch scope) and approvals reviewed for new endpoints **and new WebSocket destinations**
- [ ] Order, kitchen and payment flows checked for **concurrency and idempotency**
- [ ] Voids, discounts and refunds go through the approval and audit path
- [ ] README or docs updated (if needed)
- [ ] PR description explains **what** and **why**, with linked ticket

### 🏁 Definition of Done

A task is done when it is **implemented**, **tested**, **documented**, **reviewed**, **merged**, and the acceptance criteria in its ticket are met. ✅

### 🆘 Getting Help

- 💬 Ask in the team chat channel before being blocked for more than 30 minutes
- 🐞 Report bugs with: steps to reproduce, expected vs actual result, logs (with no personal data)
- 🔐 Report security issues and suspected data exposure **privately** to the maintainers, not in public issues

---

## 🩹 Troubleshooting

| ❗ Problem | 💡 Fix |
|---|---|
| `Failed to configure a DataSource` / app exits with code 1 | No active profile or missing DB variables. Run with `-Dspring-boot.run.profiles=dev` and check `DB_*` values |
| Maven cannot resolve dependencies / HTTP 500 from a corporate Nexus | Build with a Central-only settings file: `mvn -s %USERPROFILE%\.m2\settings-central.xml clean install -U` |
| `[WARNING] ... failed to transfer ... HTTP Status: 401` for Flyway/GitHub/Red Gate feeds | Harmless; Maven falls back to Maven Central |
| Lombok getters/builders not found | Install the Lombok plugin and enable annotation processing |
| Flyway checksum mismatch | A merged migration was edited. Restore it and add a new migration instead |
| `gist operator class` / `tstzrange` error in migration | Enable the extension first: `CREATE EXTENSION IF NOT EXISTS btree_gist;` |
| `409 Conflict` when opening an order | That table already has an open order; open it, move it or close it first |
| `409 Conflict` when booking a table | The table has an overlapping reservation; choose another table or time |
| `ObjectOptimisticLockingFailureException` on orders | Two staff edited the same order at once. This is expected; retry and merge, and show the user the latest order |
| Kitchen display shows nothing | The screen is not subscribed to its station topic, the JWT expired on the WebSocket, or the item has no station configured |
| Duplicate kitchen tickets | The send request had no `Idempotency-Key` or no `send_batch`; check the unique constraint on `kitchen_tickets` |
| `403 Forbidden` when voiding an item | The item was already sent; a manager approval with a reason is required |
| Bill split is off by one cent | The split used floating-point or rounded each share separately; allocate in cents and give the remainder to a defined payer |
| Order will not close | Payments do not cover the total yet, or a payment is still `PENDING` |
| Stock goes negative or deducts twice | The recipe link is missing, or the deduction is not idempotent; check recipes and the deduction event key |
| Cash drawer variance every shift | Paid-outs or drops are not recorded, or tips are mixed into cash totals; review the shift report |
| Payment stays `PENDING` | The Stripe webhook did not arrive or failed signature verification; check `STRIPE_WEBHOOK_SECRET` and use the raw request body |
| WebSocket connects then disconnects immediately | Missing or expired JWT on the handshake, or the origin is not in `ALLOWED_ORIGINS` |
| Receipts do not print | The printer is not reachable from the server; use a local print agent or check network and printer configuration |
| Port 5432/6379/9000 already in use | Stop the conflicting service or change the mapped port in `docker-compose.yml` |
| 403 when pushing to GitHub | Git is using another cached account. Clear the credential in Windows Credential Manager and sign in with the right one |
| 401 on Swagger requests | Click **Authorize** and paste a valid JWT |

---

## 🗺️ Roadmap

- [ ] 🧱 Foundation: security, users, roles, branches, global error handling, audit logs
- [ ] 🪑 Floor plan, tables and real-time table status
- [ ] 📋 Menu, modifiers, allergens and station routing
- [ ] 🧾 Orders, courses and sending to the kitchen
- [ ] 👨‍🍳 Kitchen display system with live tickets
- [ ] 💳 Billing, split payments, tips and receipts
- [ ] 💰 Shifts, cash drawer and Z reports
- [ ] 📅 Reservations and waitlist
- [ ] 📦 Inventory, recipes and automatic stock deduction
- [ ] 🚚 Suppliers and purchase orders
- [ ] 👥 Staff rosters, clock-in and tip allocation
- [ ] 🧑‍🤝‍🧑 Customers, loyalty and feedback
- [ ] 📊 Reports: sales, food cost and labour cost
- [ ] 🤖 AI menu assistant and report summaries
- [ ] 🛵 Online ordering and delivery-platform integrations
- [ ] 📴 Offline mode for network outages
- [ ] 📱 Mobile apps (Flutter)
- [ ] 🚢 CI/CD pipeline & production deployment
- [ ] ➕ _More business requirements to be added_

---

## 👨‍💻 Author

**Asoh Yannick**: Full Stack Java Developer (Spring Boot, Angular and Flutter), creator and author of this project. 🌟

| 🔗 | Details |
|---|---|
| 🧑‍💻 Role | Creator, author & lead developer |
| 🛠️ Expertise | Spring Boot · Angular · Flutter |
| 🐙 GitHub | `https://github.com/asohyannick/` |
| 💼 LinkedIn | `https://linkedin.com/in/asohyannickk/` |
| 📧 Contact | `<your-email>` |

> 🙌 Contributions are welcome. Follow the [contribution guide](#-developer-onboarding--contribution-guide) to join the project.

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for details.

---

<p align="center">Built with ❤️ by <strong>Asoh Yannick</strong> using Spring Boot & Angular · Bon appétit! 🍽️</p>