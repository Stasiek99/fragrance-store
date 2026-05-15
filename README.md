# Aromaterie — Fragrance E-Commerce

**Full-stack Polish e-commerce platform for a fragrance store — product catalogue, cart, Stripe checkout, order management, and admin panel.**

![Angular](https://img.shields.io/badge/Angular-20-dd0031?logo=angular&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-11-e0234e?logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178c6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-4169e1?logo=postgresql&logoColor=white)
![Stripe](https://img.shields.io/badge/Payments-Stripe-635bff?logo=stripe&logoColor=white)
![Deployed on Vercel](https://img.shields.io/badge/Frontend-Vercel-000?logo=vercel&logoColor=white)
![Deployed on Railway](https://img.shields.io/badge/Backend-Railway-0b0d0e?logo=railway&logoColor=white)

**Live site:** [aromaterie.vercel.app](https://aromaterie.vercel.app)

🇬🇧 English | [🇵🇱 Polski](README.pl.md)

> Source code is private. This repository serves as project documentation.

---

## What it is

A production e-commerce platform built as a **pnpm monorepo** with an Angular 20 frontend (SSR on Vercel) and a NestJS 11 backend (Railway). Covers the full purchase funnel — browsing, cart, guest or authenticated checkout, Stripe payment, order tracking, and returns — with a full-featured back-office for managing products, orders, and customers.

---

## Screenshots

### Home

![Home](images/home.png)

### Product Catalogue

![Products](images/products.png)

### Product Detail

![Product](images/product.png)

### Cart & Checkout

![Checkout](images/checkout.png)

---

## Pages

| Route | Page |
|---|---|
| `/` | Home |
| `/products` | Product catalogue |
| `/products/:slug` | Product detail |
| `/category/:slug` | Category view |
| `/cart` | Shopping cart |
| `/checkout` | Checkout |
| `/auth/login` · `/register` | Authentication |
| `/account` | Customer dashboard |
| `/account/orders` | Order history |
| `/account/profile` · `/account/addresses` | Profile & address book |
| `/orders/track` | Guest order tracking |
| `/wishlist` | Wishlist |
| `/returns` | Return / withdrawal request |
| `/legal/terms` · `/legal/privacy` · `/legal/withdrawal` | Polish legal pages |

---

## Features

### Storefront
- **Product catalogue** — category filtering, slug-based URLs, variant selection (size, concentration)
- **Product detail** — image gallery, variant picker, reviews, add to wishlist, add to cart
- **Real-time stock** — SSE stream updates stock counts on the product page without a refresh
- **Cart** — persistent across sessions, quantity management, coupon code application
- **Wishlist** — saved products across sessions

### Checkout & Payments
- **Guest or authenticated checkout** — email-only or full account flow
- **Stripe** — hosted payment with webhook signature verification
- **Order lifecycle** — 8 statuses: `PENDING_PAYMENT → PAID → PROCESSING → SHIPPED → DELIVERED → CANCELLED → REFUNDED → PARTIALLY_REFUNDED`
- **PDF invoices** — generated and emailed automatically after payment
- **Shipping carriers** — InPost, DHL, GLS, DPD integrations

### Auth
- **JWT** — short-lived access tokens + rotating refresh tokens
- **Google OAuth** — one-click sign-in
- **Email verification** + forgot/reset password flows

### Customer Account
- Order history with per-item detail
- Address book
- Returns & 14-day EU withdrawal requests
- Product reviews with purchase verification (moderated)

### Back-Office
- **AdminJS panel** — CRUD for all models (users, products, orders, coupons, reviews…)
- **Coupon engine** — PERCENTAGE / FIXED_AMOUNT / FREE_SHIPPING discounts; 7 coupon types
- **Email queue** — BullMQ + Redis; transactional emails via Resend

### Infrastructure
- **SSR + PWA** — Angular Universal on Vercel with service worker
- **SEO** — dynamic meta tags, JSON-LD Product schema, sitemap.xml, canonical URLs, prerendering
- **Sentry** — error monitoring on both frontend and backend
- **Polish legal compliance** — Regulamin, Polityka prywatności (RODO), Prawo odstąpienia, cookie consent
- **E2E tests** — Playwright · **CI** — GitHub Actions

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Angular 20 (SSR, standalone, lazy routes) |
| UI | Taiga UI 4 |
| Backend | NestJS 11 |
| Database | PostgreSQL (Supabase) via Prisma 6 |
| Queue | BullMQ + Redis |
| Payments | Stripe |
| Email | Resend |
| Auth | JWT + Google OAuth 2.0 |
| Admin | AdminJS 7 |
| Storage | Supabase Storage |
| Monitoring | Sentry |
| Frontend hosting | Vercel |
| Backend hosting | Railway |
| E2E | Playwright |
| Monorepo | pnpm workspaces |
