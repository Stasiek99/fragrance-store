# Aromaterie — Sklep Internetowy z Perfumami

**Kompletna platforma e-commerce dla sklepu z perfumami — katalog produktów, koszyk, płatności Stripe, zarządzanie zamówieniami i panel administracyjny.**

![Angular](https://img.shields.io/badge/Angular-20-dd0031?logo=angular&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-11-e0234e?logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178c6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-4169e1?logo=postgresql&logoColor=white)
![Stripe](https://img.shields.io/badge/Płatności-Stripe-635bff?logo=stripe&logoColor=white)
![Deployed on Vercel](https://img.shields.io/badge/Frontend-Vercel-000?logo=vercel&logoColor=white)
![Deployed on Railway](https://img.shields.io/badge/Backend-Railway-0b0d0e?logo=railway&logoColor=white)

**Strona na żywo:** [aromaterie.vercel.app](https://aromaterie.vercel.app)

[🇬🇧 English](README.md) | 🇵🇱 Polski

> Kod źródłowy jest prywatny. To repozytorium służy jako dokumentacja projektu.

---

## Czym jest ten projekt

Produkcyjna platforma e-commerce zbudowana jako **monorepo pnpm** z frontendem Angular 20 (SSR na Vercel) i backendem NestJS 11 (Railway). Obsługuje pełny lejek zakupowy — przeglądanie, koszyk, zakup jako gość lub zalogowany użytkownik, płatność Stripe, śledzenie zamówień i zwroty — wraz z zapleczem administracyjnym do zarządzania produktami, zamówieniami i klientami.

---

## Zrzuty ekranu

### Strona główna

![Strona główna](images/home.png)

### Katalog produktów

![Produkty](images/products.png)

### Szczegóły produktu

![Produkt](images/product.png)

### Koszyk i zamówienie

![Zamówienie](images/checkout.png)

---

## Podstrony

| Ścieżka | Strona |
|---|---|
| `/` | Strona główna |
| `/products` | Katalog produktów |
| `/products/:slug` | Szczegóły produktu |
| `/category/:slug` | Widok kategorii |
| `/cart` | Koszyk |
| `/checkout` | Zamówienie |
| `/auth/login` · `/register` | Uwierzytelnianie |
| `/account` | Panel klienta |
| `/account/orders` | Historia zamówień |
| `/account/profile` · `/account/addresses` | Profil i adresy |
| `/orders/track` | Śledzenie zamówienia bez konta |
| `/wishlist` | Lista życzeń |
| `/returns` | Zwrot / odstąpienie od umowy |
| `/legal/terms` · `/legal/privacy` · `/legal/withdrawal` | Strony prawne |

---

## Funkcjonalności

### Sklep
- **Katalog produktów** — filtrowanie po kategorii, adresy URL oparte na slug, wybór wariantów
- **Szczegóły produktu** — galeria zdjęć, wybór wariantu, opinie, lista życzeń i koszyk
- **Stan magazynowy w czasie rzeczywistym** — strumień SSE bez przeładowania strony
- **Koszyk** — zapisywany między sesjami, zarządzanie ilością, kody rabatowe
- **Lista życzeń** — produkty zapisane między sesjami

### Zamówienia i płatności
- **Zakup jako gość lub zalogowany** — tylko e-mail lub pełne konto
- **Stripe** — płatność hostowana z weryfikacją podpisu webhooka
- **Cykl życia zamówienia** — 8 statusów: `PENDING_PAYMENT → PAID → PROCESSING → SHIPPED → DELIVERED → CANCELLED → REFUNDED → PARTIALLY_REFUNDED`
- **Faktury PDF** — generowane i wysyłane automatycznie po płatności
- **Przewoźnicy** — integracje z InPost, DHL, GLS, DPD

### Uwierzytelnianie
- **JWT** — krótkotrwałe access tokeny + rotujące refresh tokeny
- **Google OAuth** — logowanie jednym kliknięciem
- Weryfikacja e-mail, reset hasła

### Konto klienta
- Historia zamówień ze szczegółami
- Książka adresowa
- Zwroty i 14-dniowe prawo odstąpienia od umowy
- Opinie o produktach z weryfikacją zakupu (moderowane)

### Zaplecze administracyjne
- **Panel AdminJS** — CRUD dla wszystkich modeli
- **Silnik kuponów** — PERCENTAGE / FIXED_AMOUNT / FREE_SHIPPING; 7 typów kuponów
- **Kolejka e-maili** — BullMQ + Redis; e-maile transakcyjne przez Resend

### Infrastruktura
- **SSR + PWA** — Angular Universal na Vercel z service worker
- **SEO** — dynamiczne meta tagi, JSON-LD, sitemap.xml, kanoniczne URL, prerenderowanie
- **Sentry** — monitoring błędów na frontendzie i backendzie
- **Zgodność z prawem polskim** — Regulamin, Polityka prywatności (RODO), Prawo odstąpienia, baner cookie
- **Testy E2E** — Playwright · **CI** — GitHub Actions

---

## Stack technologiczny

| Warstwa | Technologia |
|---|---|
| Frontend | Angular 20 (SSR, standalone, lazy routes) |
| UI | Taiga UI 4 |
| Backend | NestJS 11 |
| Baza danych | PostgreSQL (Supabase) przez Prisma 6 |
| Kolejka | BullMQ + Redis |
| Płatności | Stripe |
| E-mail | Resend |
| Uwierzytelnianie | JWT + Google OAuth 2.0 |
| Panel admina | AdminJS 7 |
| Storage | Supabase Storage |
| Monitoring | Sentry |
| Hosting frontendowy | Vercel |
| Hosting backendowy | Railway |
| Testy E2E | Playwright |
| Monorepo | pnpm workspaces |
