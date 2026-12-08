# Sach Opticals — Next.js E-commerce

Next.js App Router + TypeScript + MongoDB/Mongoose starter.

## Features
- Responsive product storefront, search and category filters
- Cart and Cash on Delivery checkout
- Customer registration and sign in
- Admin sign in, product creation, order dashboard and status updates
- MongoDB persistence and stock decrement during checkout

## Local setup
1. Run npm install.
2. Copy .env.example to .env.local and fill all four variables.
3. Run npm run dev and open localhost:3000.

## Vercel setup
Add MONGODB_URI, JWT_SECRET, ADMIN_EMAIL and ADMIN_PASSWORD in Project Settings → Environment Variables for Production and Preview. Then redeploy. The first successful admin sign-in provisions the admin account.

## Important
Checkout currently uses Cash on Delivery; no payment gateway is connected. Before production sales, add rate limiting, database transactions for stock/order consistency, email notifications, order ownership checks, and a security review. Do not commit real credentials.
