# AG Pashmina Pvt. Ltd. — E-commerce Platform

A full-stack e-commerce site for **AG Pashmina Pvt. Ltd.**, a Nepali brand selling Himalayan pashmina, cashmere and yak wool. I built it as freelance work for the client, and it is live in production.

**Live site:** https://ag-pashmina-pvt-ltd.vercel.app

<!-- Add screenshots: save them in docs/ and uncomment these lines -->
<!-- ![Home page](docs/home.png) -->
<!-- ![Admin dashboard](docs/admin.png) -->

## Features

**For customers**
- Product catalogue with categories, sizes and colours, product detail pages and search-friendly SEO tags
- Cart, wishlist and checkout
- Sign up with email verification (one-time code) or **Google sign-in** (OAuth 2.0)
- Forgot / reset / change password flows
- Personal dashboard with order history
- Blog, education pages about pashmina, and a contact form

**For the business (admin dashboard)**
- Add, edit and delete products, with image uploads to **Cloudinary**
- Manage orders and order status
- Write and edit blog posts
- Read and manage contact messages
- Site settings
- **Live updates over WebSockets**, so the admin sees new orders and changes without refreshing

## Tech stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui (Radix), TanStack Query, React Router, Framer Motion |
| Backend | Node.js, Express 5, REST API, WebSockets (`ws`) |
| Database | PostgreSQL (`pg`) |
| Auth | JWT, bcrypt password hashing, Passport.js with Google OAuth 2.0, express-session |
| Media | Cloudinary, Multer, Sharp |
| Email | Resend (verification and password-reset codes) |
| Security | express-rate-limit, CORS, role-based admin routes |
| Testing | Vitest, Playwright |
| Hosting | Vercel (frontend) |

## Project structure

```
frontend/   React + TypeScript storefront and admin dashboard
  src/pages/        Shop, ProductDetail, Cart, Checkout, Wishlist, AdminDashboard, auth pages ...
  src/components/   Shared UI (shadcn/ui), product cards, admin forms
backend/    Express API
  src/routes/       REST endpoints (auth, products, orders, blog, contact, settings, uploads)
  src/controllers/  Business logic
  src/middleware/   JWT auth and admin checks
  src/config/       Database, Cloudinary, Passport, WebSocket setup
  src/services/     Transactional email
  migrations/       SQL schema changes
```

## Running locally

```bash
# Backend
cd backend
cp .env.example .env      # fill in database, Cloudinary, Google OAuth and Resend keys
npm install
npm run dev               # http://localhost:5000

# Frontend (new terminal)
cd frontend
npm install
npm run dev               # http://localhost:5173
```

## Author

**Salon Acharya**, full-stack developer
GitHub: [@SalonAcharya](https://github.com/SalonAcharya)
