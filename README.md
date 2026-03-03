# 🏭 Yarn Mill ERP - GST Invoicing System 2026

## Production-Ready GST Invoicing ERP for Yarn Mill

**Tech Stack:** Java 21 (Spring Boot 3.2) | Angular 18 | MySQL 8 | Docker

---

## 📋 Features

| Feature | Details |
|---------|---------|
| **GSTIN Validation** | 15-digit regex validation, state code extraction |
| **GST Calculation** | Intra-state: CGST+SGST split, Inter-state: IGST |
| **Tamil Nadu Default** | State Code 33, configurable |
| **HSN Codes** | Pre-loaded: 5205 (Cotton), 5402 (Synthetic), etc. |
| **E-Invoice / QR Code** | 2026 compliant QR data generation |
| **RCM Support** | Reverse Charge Mechanism flag |
| **Invoice FormArray** | Multiple yarn types in single bill |
| **Daily Reports** | Sales, GST, Expenses summary |
| **Monthly Reports** | GSTR-1 style, HSN-wise summary |
| **P&L Report** | Gross profit, net profit, margins |
| **Balance Sheet** | Assets, liabilities, equity |
| **Journal Entries** | Auto-generated from invoices & expenses |
| **JWT Auth** | Access + Refresh tokens |
| **Role-Based Access** | ADMIN, ACCOUNTANT, MANAGER, VIEWER |
| **Docker** | API + UI + MySQL + Nginx containers |
| **Unit Tests** | GST calculation test suite |

---

## 🚀 Quick Start

### Option 1: Docker (Recommended)

```bash
# Clone and navigate
cd yarn-mill-erp

# Copy env file
cp .env.example .env

# Start all services
docker compose up -d

# Access UI: http://localhost
# API Swagger: http://localhost:8080/api/v1/swagger-ui.html
# Adminer DB: http://localhost:8081
```

### Option 2: Local Development

**Prerequisites:** Java 21, Maven, Node.js 20, MySQL 8

```bash
# Start MySQL (or use Docker)
docker run -d --name mysql -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=yarnmill_db -p 3306:3306 mysql:8.0

# Start API
cd api
mvn spring-boot:run

# Start UI (new terminal)
cd ui
npm install
npm start
```

---

## 🔐 Default Credentials

| Username | Password | Role |
|----------|----------|------|
| `admin` | `Admin@123` | ADMIN |

---

## 📐 GST Logic

### Intra-State (Tamil Nadu to Tamil Nadu)
```
GST Rate 5% → CGST 2.5% + SGST 2.5%
₹10,000 × 2.5% = ₹250 CGST
₹10,000 × 2.5% = ₹250 SGST
Total GST = ₹500
```

### Inter-State (Tamil Nadu to Karnataka)
```
GST Rate 5% → IGST 5%
₹10,000 × 5% = ₹500 IGST
```

---

## 🧪 Unit Tests

```bash
cd api
mvn test
```

Tests cover:
- GSTIN 15-digit validation
- Intra/Inter state detection
- CGST+SGST split calculation
- IGST calculation
- Taxable value with discounts
- Round off calculation
- Cotton yarn specific scenarios (HSN 5205)

---

## 📡 API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/auth/login` | JWT login |
| POST | `/invoices` | Create GST invoice |
| GET | `/invoices` | List with filters |
| GET | `/invoices/{id}` | Invoice details |
| PATCH | `/invoices/{id}/confirm` | Confirm invoice |
| POST | `/expenses` | Record expense |
| GET | `/reports/daily` | Daily report |
| GET | `/reports/monthly` | Monthly GST report |
| GET | `/reports/profit-loss` | P&L statement |
| GET | `/reports/balance-sheet` | Balance sheet |
| GET | `/parties` | List parties |
| GET | `/parties/validate-gstin/{gstin}` | GSTIN validation |
| GET | `/hsn-codes` | HSN code lookup |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────┐
│              Docker Compose                  │
│  ┌─────────┐  ┌──────────┐  ┌───────────┐  │
│  │  Nginx  │  │  Spring  │  │  MySQL 8  │  │
│  │  +      │  │  Boot 21 │  │  Flyway   │  │
│  │ Angular │  │  API     │  │ Migrations│  │
│  │   18    │  │          │  │           │  │
│  └────┬────┘  └────┬─────┘  └─────┬─────┘  │
│       │             │              │         │
│       └────── proxy ─┴── JPA ──────┘         │
└─────────────────────────────────────────────┘
```

---

## 📊 Database Schema

- `users` + `roles` + `user_roles` — Auth
- `parties` — Customers/Suppliers (with GSTIN)
- `hsn_codes` — Pre-loaded yarn HSN codes
- `invoices` + `invoice_items` — GST Invoices (FormArray)
- `expenses` — Expense tracking with ITC
- `journal_entries` + `journal_entry_lines` — Auto-ledger
- `payments` — Payment tracking

---

## 📋 GST Report Fields (2026 Compliant)

- Seller GSTIN, Buyer GSTIN
- Place of Supply (state-wise)
- HSN Code (4/6/8 digit)
- CGST / SGST / IGST / Cess amounts
- IRN (Invoice Reference Number)
- Acknowledgement Number & Date
- QR Code data (e-invoice)
- E-Way Bill Number
- Reverse Charge flag
- Financial Year

---

## 🔧 Configuration

Edit `api/src/main/resources/application.yml`:

```yaml
app:
  gst:
    default-state-code: "33"  # Tamil Nadu
  company:
    gstin: 33AABCY1234D1Z5
  einvoice:
    enabled: true
```

---

## 📁 Project Structure

```
yarn-mill-erp/
├── api/                          # Spring Boot Java 21
│   ├── src/main/java/com/yarnmill/
│   │   ├── config/               # Security, JPA, OpenAPI
│   │   ├── controller/           # REST Controllers
│   │   ├── dto/                  # Request/Response DTOs
│   │   ├── entity/               # JPA Entities
│   │   ├── enums/                # Type enums
│   │   ├── exception/            # Global error handling
│   │   ├── repository/           # Spring Data JPA
│   │   ├── security/             # JWT Filter & Service
│   │   └── service/              # Business Logic
│   └── src/test/                 # Unit Tests
├── ui/                           # Angular 18
│   └── src/app/
│       ├── core/                 # Auth, Guards, Interceptors
│       ├── features/             # Invoices, Expenses, Reports
│       └── shared/               # Layout, Models
├── docker-compose.yml
└── .env.example
```
