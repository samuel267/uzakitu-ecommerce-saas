# Uzakitu — Multi-Tenant E-Commerce SaaS Platform
> **Role:** Mid-Level Full-Stack Engineer · Jan 2023 – Sep 2024  
> **Stack:** Node.js · MongoDB · Next.js · Tailwind CSS · Zustand · JWT · Docker · GitHub Actions  
> 🔗 **Live Platform:** [uzakitu.com](https://uzakitu.com)

---

## Overview

Uzakitu is a Kenyan e-commerce SaaS platform that enables businesses to create and manage their own online stores without building from scratch. Each business gets its own branded storefront, product catalogue, order management system, and admin dashboard — all running on shared infrastructure with strict data isolation.

I was the lead engineer responsible for the backend architecture, API design, frontend implementation, and mentoring of junior developers.

---

## The Problems I Solved

### 1. Multi-Tenant Architecture — 50+ Businesses, One Platform
The core engineering challenge: how do you run 50+ independent businesses on the same database and codebase, with each business completely isolated from the others?

**The approach I chose — shared DB, shared schema with tenant scoping:**

Three approaches exist for multi-tenancy:
- Separate database per tenant — strongest isolation, most expensive to operate
- Shared database, separate schemas — good isolation, complex migrations
- Shared database, shared schema with `tenant_id` — simplest operationally, requires disciplined enforcement

I chose the third approach for Uzakitu because it allowed us to onboard new merchants as a configuration change rather than a new deployment — critical for a fast-growing SaaS.

**What I built:**
- Every table carries a `tenant_id` foreign key linking records to their merchant
- All queries are scoped at the **service layer** — not just the controller — so tenant isolation is enforced even for internal service-to-service calls
- Middleware validates the authenticated merchant's tenant context on every request
- Merchant onboarding creates the tenant record, default store configuration, and admin user in a single atomic transaction

**Outcome:** 50+ businesses onboarded with zero cross-tenant data leaks. New merchant onboarding time reduced to a configuration step.

---

### 2. Scalable Backend APIs — Product, Order, Inventory, Auth
Each merchant needed a complete set of APIs for their store operations — product management, order processing, inventory tracking, and user authentication.

**What I built:**
- **Node.js backend APIs with MongoDB** for product catalogue, order processing, JWT-based authentication, and inventory management
- Product APIs supported variable schemas per merchant — a clothing store has sizes and colours, an electronics store has specs and warranties
- Inventory management with stock level tracking and low-stock alerts
- **JWT authentication** with separate token scopes for merchant admins, staff, and customers

---

### 3. Order Management & Payment Gateway Integration
Merchants needed a complete purchase-to-delivery workflow — from cart to payment confirmation to fulfilment.

**What I built:**
- Engineered a **secure order management system** with automated fulfilment workflows
- Integrated **multiple payment gateways** with PCI-compliant transaction handling
- Order state machine: `pending → paid → processing → shipped → delivered → completed`
- Each state transition triggered relevant notifications and fulfilment actions
- Built webhook handlers for payment confirmation callbacks

**Outcome:** Reduced manual fulfilment effort by ~35% through automated workflow triggers.

---

### 4. Admin Dashboard — Real-Time Analytics
Business owners needed visibility into their store performance — sales, inventory, customer orders — in one place.

**What I built:**
- Built a comprehensive **admin dashboard** using Next.js, Tailwind CSS, and Zustand
- Real-time sales analytics with daily, weekly, and monthly breakdowns
- Inventory management interface with bulk update capabilities
- Customer order tracking with status management
- **Next.js SSR and SSG** for optimal performance — improving average page load speeds by 45%

---

### 5. Mentoring Junior Developers
As the most senior engineer on the team, I took responsibility for raising the quality and consistency of the codebase.

**What I did:**
- Introduced structured **code review process** — every PR required review with written feedback explaining the reasoning behind requested changes
- Ran **pair programming sessions** for complex architectural decisions like the multi-tenant data model
- Established coding standards and patterns — service layer separation, error handling conventions, naming standards
- Mentored 3 junior developers through their growth from task execution to independent feature ownership

**Outcome:** PR rework rate dropped significantly. Juniors moved from needing daily guidance to independent feature delivery within 3 months.

---

## Architecture Overview

```
┌────────────────────────────────────────────────────────────┐
│                    Storefront Layer                         │
│  Merchant A Store  │  Merchant B Store  │  Merchant C...   │
│         (Next.js SSR/SSG — per-tenant routing)             │
└──────────┬─────────────────────────────────────────────────┘
           │
┌──────────▼─────────────────────────────────────────────────┐
│              Admin Dashboard (Next.js + Zustand)           │
│         Sales Analytics │ Inventory │ Order Management     │
└──────────┬─────────────────────────────────────────────────┘
           │ REST API (JWT + tenant context middleware)
┌──────────▼─────────────────────────────────────────────────┐
│              Node.js Backend APIs                          │
│  Product Service │ Order Service │ Inventory │ Auth        │
│              [tenant_id scoped at service layer]           │
└──────────┬─────────────────────────────────────────────────┘
           │
┌──────────▼──────────────────┐  ┌────────────────────────┐
│   MongoDB                   │  │  Payment Gateways      │
│   Products │ Orders │ Users  │  │  Mpesa │ Cards         │
│   [tenant_id on all records]│  │  PCI-DSS compliant     │
└─────────────────────────────┘  └────────────────────────┘
```

---

## Key Technical Decisions

| Decision | Rationale |
|---|---|
| Shared schema multi-tenancy | Operational simplicity — 50 tenants don't need 50 databases. Enforced isolation at service layer, not just query layer |
| MongoDB for product catalogue | Product schemas vary significantly across merchants — document model handles this flexibility better than rigid relational tables |
| Zustand over Redux | Lighter state management for the admin dashboard — Redux overhead wasn't justified for this use case |
| Next.js SSR for storefronts | SEO is critical for e-commerce — server-rendered product pages index better than client-rendered ones |
| Atomic tenant onboarding | Creating a merchant in multiple steps risks partial records — wrapping in a transaction ensures clean onboarding or clean rollback |

---

## Metrics

| Metric | Value |
|---|---|
| Businesses served | 50+ |
| Page load improvement | 45% faster via SSR/SSG |
| Manual fulfilment reduction | ~35% |
| Junior developers mentored | 3 |
| Cross-tenant data incidents | 0 |

---

## What I Learned

Multi-tenancy looks simple until you're debugging a query that accidentally returned another merchant's orders. **The most important lesson was: enforce tenant scoping at the service layer, not just the API layer.** Controllers get bypassed. Services don't. Building that discipline into the architecture from day one — rather than relying on developers remembering to add `WHERE tenant_id = ?` — is what kept 50+ businesses' data safe on shared infrastructure.

---

*This is a case study of professional work. The codebase is proprietary and lives in a private repository.*
