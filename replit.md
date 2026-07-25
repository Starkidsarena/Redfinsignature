# Forma — Minimalist E-Commerce Store

A world-class ultra-minimalist e-commerce store. Warm stone palette, editorial typography (Playfair Display + Inter), and confident Framer Motion animations throughout.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm --filter @workspace/store run dev` — run the storefront (port 24964)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite, Tailwind CSS, Framer Motion, Lucide React, wouter (routing)
- API: Express 5
- DB: PostgreSQL + Drizzle ORM (`lib/db/src/schema/products.ts`)
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec at `lib/api-spec/openapi.yaml`)
- Build: esbuild (CJS bundle)

## Where things live

- `lib/api-spec/openapi.yaml` — API contract (source of truth)
- `lib/db/src/schema/products.ts` — Products table schema
- `artifacts/api-server/src/routes/products.ts` — Product API routes
- `artifacts/store/src/` — Storefront frontend
- `artifacts/store/public/products/` — Product images (product-1.jpg through product-6.jpg)

## Product Schema

```
Product {
  id: integer (serial PK)
  name: text
  price: numeric(10,2)
  description: text
  imageUrl: text
  featured: boolean (default false)
  createdAt: timestamp
  updatedAt: timestamp
}
```

## Routes

### Customer
- `/` — Homepage: hero + featured products grid
- `/products/:id` — Product detail page
- `/cart` — Shopping cart (localStorage-persisted)

### Admin (hidden from nav)
- `/admin` — Dashboard: product table + store stats
- `/admin/products/new` — Add product
- `/admin/products/:id/edit` — Edit product

## API Endpoints

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/api/products` | List all products |
| POST | `/api/products` | Create product |
| GET | `/api/products/featured` | Featured products (homepage) |
| GET | `/api/products/stats` | Store stats (admin) |
| GET | `/api/products/:id` | Get product by ID |
| PUT | `/api/products/:id` | Update product |
| DELETE | `/api/products/:id` | Delete product |

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- Numeric `price` comes back as a string from Postgres; always `parseFloat(String(product.price))` in routes
- `/api/products/featured` and `/api/products/stats` routes must be declared BEFORE `/:id` in Express
- Cart state is client-only (localStorage) — no cart API endpoints exist
- Product images served as static assets from `artifacts/store/public/products/`
