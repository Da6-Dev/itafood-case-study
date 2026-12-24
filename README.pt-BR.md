<div align="center">
  <img src="cover.png?v=3" alt="ItaFood Live Preview" width="100%" />


# 🍔 ItaFood — Estudo de Caso de Arquitetura

**Plataforma SaaS Multi-Tenant de Delivery projetada para libertar restaurantes locais das altas comissões de marketplaces.**

![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-5-000000?style=for-the-badge&logo=fastify&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-7-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-BullMQ-DC382D?style=for-the-badge&logo=redis&logoColor=white)

[🌐 Plataforma em Produção](https://itafooddelivery.com.br) • [🇺🇸 English](README.md)

</div>

> **Nota:** O código-fonte de produção é proprietário e está em repositório privado. Este repositório funciona como um **estudo de caso técnico público**, apresentando arquitetura, decisões de engenharia e design de sistema.

---

## 🎯 O Problema

Restaurantes locais chegam a perder até **27% de cada pedido** em marketplaces tradicionais, além de abrir mão do relacionamento direto com o cliente, dos dados de venda e da identidade da própria marca.

O **ItaFood** resolve isso com um ecossistema SaaS completo: storefront white-label, operação de cozinha em tempo real, rastreamento GPS sem custo de APIs e pagamento Pix online automático.

---

## 🏗️ Arquitetura em Alto Nível

```mermaid
flowchart LR
  C["Storefront do Cliente\n(Walled Garden /[slug])"] --> API["Fastify 5 API\n(JWT + Tenant Guard)"]
  H["Hub Público de Descoberta\n(/)"] --> API
  K["Painel Lojista & KDS\n(/admin)"] <-->|"WebSocket"| WS["Socket.io Server"]
  D["PWA do Entregador\n(GPS + Scanner QR)"] <-->|"Telemetria Throttled"| WS
  WS --> API
  API --> PG[("PostgreSQL 18\n(Neon sa-east-1 + Prisma 7)")]
  API --> RD[("Redis\n(Upstash sa-east-1)")]
  API --> BQ["BullMQ Workers\n(Expiração Pix)"]
  API <-->|"Webhook HMAC"| PIX["Gateway Pix"]
  C -->|"Mapas e Rotas"| OSM["Leaflet + OpenStreetMap + OSRM"]
```

---

## 🧩 Principais Módulos

1. **Storefront White-Label (`/[slug]`):** Layout *Walled Garden* isolado — sem barra global ou links para concorrentes, retendo 100% do tráfego do restaurante.
2. **Hub Público de Descoberta (`/`):** Portal municipal para aquisição de novos clientes, registrando o canal de entrada (`DISCOVERY_HUB`).
3. **Painel do Lojista & KDS em Tempo Real (`/admin`):** Kanban de cozinha via WebSocket com alerta sonoro, impressão térmica automática (`58mm`/`80mm` ESC/POS + QR Code de despacho), engenharia de cardápio (**Matriz BCG**), cupons, cashback FIFO e DRE simplificada.
4. **PWA do Entregador (`/admin/entregador`):** Interface mobile-first com leitura de QR Code da comanda, telemetria contínua via Geolocation API, atalhos Waze/Google Maps e validação anti-fraude por PIN de 4 dígitos.
5. **Rastreamento ao Vivo (`/pedidos/:id/rastreamento`):** Mapa interativo com **Leaflet + OpenStreetMap + OSRM** e interpolação suave (LERP) — **custo R$ 0,00** em APIs de mapas.
6. **SuperAdmin (`/superadmin`):** Gestão de tenants, planos SaaS, aprovação de restaurantes e métricas (MRR, churn).

---

## 🔐 Decisões-Chave de Engenharia

| Decisão | Impacto |
| :--- | :--- |
| **Multi-Tenancy Zero IDOR** | 100% das rotas `/admin/*` e salas WebSocket (`store:${storeId}`) usam estritamente o `storeId` do JWT verificado (`request.tenant.storeId`), ignorando IDs enviados no corpo ou query. |
| **Proteção da Cozinha (Pix)** | Pedidos Pix nascem como `AWAITING_PAYMENT` e **jamais** entram no KDS antes da confirmação assíncrona via Webhook com HMAC. Pedidos não pagos expiram em 10 minutos via BullMQ. |
| **Rastreamento GPS Gratuito** | Coordenadas com throttling (`>= 5m` ou `6s`), cache no Redis (`TTL 900s`), broadcast via Socket.io e renderização suave em OSM/OSRM. |
| **Snapshots Imutáveis** | Cálculos financeiros em `Decimal(10, 2)` e `order_items` gravam snapshot imutável de nome, preço e custo unitário no instante da compra. |
| **Cashback FIFO por Loja** | Vinculado a `(customer_phone, store_id)`, creditado apenas em `COMPLETED` e debitado pelo vencimento mais próximo primeiro. |

---

## 🛠️ Stack

- **Frontend:** Next.js 15, React 19, TypeScript, Tailwind CSS, shadcn/ui, Zustand, Leaflet + OSRM
- **Backend:** Fastify 5, Prisma 7, PostgreSQL 18 (Neon `sa-east-1`), Redis (Upstash `sa-east-1`), BullMQ, Socket.io, Zod
- **Cloud & Observabilidade:** Vercel (`gru1`), Render, Cloudflare R2, Sentry
- **Arquitetura:** Monorepo Turborepo (`@itafood/*`, `pnpm` workspaces), isolamento multi-tenant via JWT, webhooks HMAC, PWA
- **Apps Nativos (privados):** Android (Kotlin + Jetpack Compose) & iOS (Swift + SwiftUI)

---

<div align="center">
  <img src="cover.png?v=3" alt="ItaFood Live Preview" width="100%" />

  <sub>Desenvolvido por <a href="https://github.com/Da6-Dev">Davi Passos</a> • <a href="https://davipsss.netlify.app">Portfólio</a> • <a href="https://www.linkedin.com/in/davipsss/">LinkedIn</a></sub>
</div>
