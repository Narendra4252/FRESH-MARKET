# FreshMarket — Complete Hyperlocal Marketplace (v2.0 with Payment Gateway & Offline UPI Sync)

## Quick Start in VS Code
1. Start PostgreSQL:
   `docker compose up -d`
2. Start Backend (Java 21 + Spring Boot 3.4.5):
   `cd backend && mvn spring-boot:run`
3. Start Frontend (React + Vite):
   `cd frontend && npm install && npm run dev`
4. Optional AI Service:
   `cd ai-service && pip install -r requirements.txt && uvicorn app.main:app --reload --port 8000`

## Pre-Seeded Test Accounts (Password: `password123`)
- **Customer:** `9876543210` (Narendra Kumar)
- **Seller 1:** `9876543211` (Sharma Fresh Farms)
- **Seller 2:** `9876543212` (Green Basket Mart)
- **Seller 3:** `9876543213` (Kisan Mandi Traders)
- **Delivery Partner:** `9876543214` (Rahul Kumar)
