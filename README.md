<div align="center">
  <img src="cover.png?v=3" alt="ItaFood Live Preview" width="100%" />


# 🍔 ItaFood — Architecture Case Study

**Multi-tenant Delivery SaaS Platform designed to free local restaurants from high marketplace commissions.**

![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-5-000000?style=for-the-badge&logo=fastify&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-7-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-BullMQ-DC382D?style=for-the-badge&logo=redis&logoColor=white)

[🌐 Live Platform](https://itafooddelivery.com.br) • [🇧🇷 Português](README.pt-BR.md)

</div>

> **Note:** The production source code is proprietary and lives in a private repository. This repository serves as a **public technical case study** showcasing the architecture, engineering trade-offs, and system design.

---

## 🎯 The Problem

Local restaurants often lose up to **27% of each order** to traditional delivery marketplaces while also losing direct ownership of their customers, pricing data, and brand experience.

**ItaFood** solves this with an end-to-end SaaS ecosystem combining a white-label storefront, real-time kitchen operations, zero-cost GPS tracking, and automated Pix payments.

---

## 🏗️ High-Level Architecture

```mermaid
flowchart LR
  C["Customer Web Storefront\n(Walled Garden /[slug])"] --> API["Fastify 5 API\n(JWT + Tenant Guard)"]
  H["Public Discovery Hub\n(/)"] --> API
  K["Merchant Admin & KDS\n(/admin)"] <-->|"WebSocket"| WS["Socket.io Server"]
  D["Courier PWA\n(GPS + QR Scanner)"] <-->|"Throttled Telemetry"| WS
  WS --> API
  API --> PG[("PostgreSQL 18\n(Neon sa-east-1 + Prisma 7)")]
  API --> RD[("Redis\n(Upstash sa-east-1)")]
  API --> BQ["BullMQ Workers\n(Pix Expiration Jobs)"]
  API <-->|"HMAC Webhook"| PIX["Pix Payment Gateway"]
  C -->|"Maps & Routing"| OSM["Leaflet + OpenStreetMap + OSRM"]
```

---

## 🧩 Core Modules

1. **White-Label Storefront (`/[slug]`):** Strictly isolated *Walled Garden* layout — no global header, no back-links to competitors, keeping 100% of a restaurant's traffic focused on its own brand.
2. **Public Discovery Hub (`/`):** City-level portal for customer acquisition that tags orders by origin (`DISCOVERY_HUB`).
3. **Merchant Panel & Real-Time KDS (`/admin`):** Live Kanban Kitchen Display System over WebSocket with audio alerts, automatic thermal printing (`58mm`/`80mm` ESC/POS + dispatch QR code), menu engineering (**BCG Matrix**), coupons, FIFO cashback, and simplified P&L.
4. **Courier PWA (`/admin/entregador`):** Mobile-first delivery app with QR code dispatch scanning, continuous Geolocation API telemetry, Waze/Google Maps shortcuts, and 4-digit delivery PIN verification.
5. **Live Order Tracking (`/pedidos/:id/rastreamento`):** Smooth interpolated courier tracking using **Leaflet + OpenStreetMap + OSRM** — **R$ 0.00** spent on Google Maps/Mapbox APIs.
6. **SuperAdmin Console (`/superadmin`):** Tenant lifecycle, subscription plans, restaurant approvals, and SaaS metrics (MRR, churn).

---

## 🔐 Key Engineering Decisions

| Decision | Why It Matters |
| :--- | :--- |
| **Zero IDOR Multi-Tenancy** | Every `/admin/*` route and Socket.io room (`store:${storeId}`) derives tenant scope strictly from the verified JWT (`request.tenant.storeId`), ignoring tenant IDs from request bodies or query strings. |
| **Kitchen Protection for Pix** | Online Pix orders start as `AWAITING_PAYMENT` and **never** enter the KDS until confirmed asynchronously by an HMAC-validated webhook. Unpaid orders expire automatically after 10 minutes via BullMQ. |
| **Zero-Cost GPS Tracking** | Courier coordinates are throttled (`>= 5m` or `6s`), cached in Redis (`TTL 900s`), broadcast via Socket.io, and rendered client-side with smooth LERP interpolation on OSM/OSRM. |
| **Immutable Order Snapshots** | Financial math uses `Decimal(10, 2)` and `order_items` persist immutable snapshots of product name, unit price, and cost at purchase time. |
| **FIFO Cashback per Store** | Scoped to `(customer_phone, store_id)`, credited only on `COMPLETED` orders, and debited by earliest expiration first. |

---

## 📦 Monorepo Structure

```text
itafood-platform/
├── apps/
│   ├── web/        # Next.js 15 (App Router, React 19, Tailwind CSS, shadcn/ui, Zustand)
│   └── api/        # Fastify 5, Prisma 7, Socket.io, BullMQ, Redis
├── packages/
│   └── shared/     # @itafood/shared — Zod schemas, enums, and pure calculators
└── docs/           # PRD, ERD, API contract, wireframes, and brandbooks
```

---

## 🛠️ Stack

- **Frontend:** Next.js 15, React 19, TypeScript, Tailwind CSS, shadcn/ui, Zustand, Leaflet + OSRM
- **Backend:** Fastify 5, Prisma 7, PostgreSQL 18 (Neon `sa-east-1`), Redis (Upstash `sa-east-1`), BullMQ, Socket.io, Zod
- **Cloud & Observability:** Vercel (`gru1`), Render, Cloudflare R2, Sentry
- **Architecture:** Turborepo monorepo (`@itafood/*`, `pnpm` workspaces), multi-tenant JWT isolation, HMAC webhooks, PWA
- **Companion Native Apps:** Android (Kotlin + Jetpack Compose) & iOS (Swift + SwiftUI) in private repos

---

<div align="center">
  <img src="cover.png?v=3" alt="ItaFood Live Preview" width="100%" />

  <sub>Built by <a href="https://github.com/Da6-Dev">Davi Passos</a> • <a href="https://davipsss.netlify.app">Portfolio</a> • <a href="https://www.linkedin.com/in/davipsss/">LinkedIn</a></sub>
</div>
