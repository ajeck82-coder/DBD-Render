# Dar Es Salaam On-Demand Delivery Platform (MVP)

A modern, high-performance, full-stack On-Demand Delivery Platform designed specifically for the city of **Dar Es Salaam, Tanzania**.

## Architecture Overview

The system consists of 5 tightly integrated components:

1. **Backend & Realtime Gateway (`/backend`)**:
   - Built with Node.js, Express, TypeScript, Socket.IO, and Prisma ORM.
   - Tanzanian phone authentication (`+255...`) with OTP verification.
   - Smart proximity dispatch algorithm for bodaboda (motorcycles) and bajaj (tuk-tuks).
   - Tanzanian Mobile Money Hub (Vodacom M-Pesa, Tigo Pesa, Airtel Money, AzamPay).
   - Automated commission split (15% platform default, customizable per store).

2. **Customer Mobile Application (`/apps/customer-app`)**:
   - Tailored mobile UX for Dar Es Salaam residents.
   - Ward selector (Masaki, Mikocheni, Kariakoo, Kinondoni, Oysterbay, Ilala, Sinza, etc.).
   - Live order tracking with simulated driver GPS progression.
   - Mobile Money STK Push payments in Tanzanian Shilling (TZS).

3. **Driver Mobile Application (`/apps/driver-app`)**:
   - Driver shift controls (Online / Offline).
   - 30-second radar broadcast alert with acoustic notifications.
   - Turn-by-turn order lifecycle steps (*Accept -> At Store -> Picked Up -> At Customer -> Delivered*).
   - Daily & weekly earnings wallet in TZS.

4. **Dark Store & Partner Portal (`/apps/partner-portal`)**:
   - Real-time kitchen order board with sound alerts.
   - Menu & inventory manager with instant *In Stock / Out of Stock* toggles.
   - Daily revenue, order analytics, and settlement requests.

5. **Web Admin Dashboard (`/apps/admin-dashboard`)**:
   - Executive metrics (Gross Merchandise Value in TZS, Platform Net Commission, Active Trips).
   - Store onboarding and custom commission settings.
   - Driver fleet verification & live map tracker across Dar Es Salaam.
   - Mobile money reconciliation audit logs.

---

## Quick Start (Local Development)

### 1. Prerequisites
- Node.js (v18+) & npm (v9+)

### 2. Setup & Database Seed
```bash
# In root directory
npm install
npm run db:generate
npm run db:migrate
npm run db:seed
```

### 3. Run All Services Concurrently
```bash
npm run dev
```

### Service URLs:
- **Backend API**: `http://localhost:5000/api/v1`
- **Customer Mobile App**: `http://localhost:3000`
- **Driver Mobile App**: `http://localhost:3001`
- **Partner / Store Portal**: `http://localhost:3002`
- **Admin Dashboard**: `http://localhost:3003`

---

## Demo Test Credentials (Pre-seeded)

- **Admin**: Phone `+255700000001` | OTP `123456`
- **Partner Store (Masaki Grill)**: Phone `+255700000002` | OTP `123456`
- **Dark Store (Kariakoo Express)**: Phone `+255700000003` | OTP `123456`
- **Bodaboda Driver (Juma Bakari)**: Phone `+255700000010` | OTP `123456`
- **Customer (Neema Mushi)**: Phone `+255700000020` | OTP `123456`
