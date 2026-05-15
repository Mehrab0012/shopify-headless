# Architecture — Headless Shopify × Next.js Storefront
**Project type:** Clothing brand e-commerce  
**Stack:** Shopify (backend) + Next.js 16 App Router (frontend)  
**Goal:** Lightweight, sub-second performance under high traffic, with a decoupled UI layer so the same commerce backend can power multiple branded storefronts.

---

## 1. Core Principles

**1. Headless by default.**  
Shopify owns inventory, products, orders, checkout, and payments. Next.js owns every pixel the customer sees. They talk exclusively through Shopify's Storefront API (GraphQL). Neither layer knows the internals of the other.

**2. Zero unnecessary dependencies.**  
If a browser API or 10 lines of vanilla JS can do the job, no library is added. No Axios (use `fetch`), no Lodash (use native array/object methods), no Redux (use React Server Components + URL state + Zustand only where truly needed), no heavy UI kits (write the components you actually need). Every dependency is a maintenance burden and a bundle cost.

**3. Server-first rendering.**  
React Server Components (RSC) do the heavy lifting. Pages that don't need interactivity ship zero client JS for those sections. The client bundle stays small regardless of how large the product catalog grows.

**4. Edge-cached data.**  
Product listings, collections, and static pages are cached at the CDN edge (Vercel Edge Network). Only cart and account calls are dynamic. High traffic hits the edge, not the origin.

**5. Swappable UI, shared commerce core.**  
The data/commerce layer lives in a shared package. Each brand gets its own Next.js app with its own design system. Swapping a storefront's look never touches the commerce logic, and the commerce logic never leaks into the UI.

---

## 2. Stack Decisions

| Concern | Choice | Why |
|---|---|---|
| Commerce backend | **Shopify** (Storefront API) | Handles products, inventory, checkout, payments, discounts — battle-tested at scale |
| Frontend framework | **Next.js 16** (App Router) | RSC, edge rendering, built-in image optimization, ISR — no extra libraries needed for routing or data fetching |
| Styling | **Tailwind CSS** (utility classes only) | Zero-runtime, purged in production, no JS cost, fast to build with |
| State management | **React context + Zustand** (cart only) | Zustand is 1 KB; used only for cart state that must persist across navigations |
| Data fetching | **Native `fetch`** with Next.js cache tags | No Axios, no SWR needed — Next.js extends `fetch` with caching/revalidation built in |
| Image handling | **Next.js `<Image>`** | Lazy loading, WebP/AVIF conversion, responsive sizes — no extra library |
| Fonts | **`next/font`** | Self-hosted, zero layout shift, zero external requests |
| Animation | **CSS transitions / `@keyframes`** | Covers 90% of needs; no Framer Motion unless a specific interaction truly requires it |
| Deployment | **Vercel** | Native Next.js support, edge network, ISR, zero config |
| Environment secrets | `.env.local` + Vercel env vars | Never committed; Shopify tokens stay server-side only |

---

## 3. High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                        BRAND STOREFRONTS                    │
│                                                             │
│   apps/brand-clothing/          apps/brand-xyz/            │
│   (Next.js 15 App Router)       (Next.js 15 App Router)    │
│   Own design system             Own design system           │
│         │                              │                    │
│         └──────────────┬───────────────┘                    │
│                        │                                    │
│              packages/commerce                              │
│         (shared Storefront API client,                      │
│          GraphQL queries, TypeScript types,                  │
│          cart helpers, formatter utils)                     │
│                        │                                    │
└────────────────────────┼────────────────────────────────────┘
                         │  Shopify Storefront API (GraphQL)
                         ▼
              ┌────────────────────┐
              │     SHOPIFY        │
              │  Products          │
              │  Collections       │
              │  Inventory         │
              │  Checkout          │
              │  Payments          │
              │  Discounts         │
              │  Customer accounts │
              └────────────────────┘
```

---

## 4. Monorepo Folder Structure

```
/
├── apps/
│   └── brand-clothing/               ← First storefront (this project)
│       ├── app/
│       │   ├── layout.tsx            ← Root layout, fonts, global CSS
│       │   ├── page.tsx              ← Homepage (RSC)
│       │   ├── products/
│       │   │   ├── page.tsx          ← Collection / all products (RSC)
│       │   │   └── [handle]/
│       │   │       └── page.tsx      ← Product detail page (RSC)
│       │   ├── collections/
│       │   │   └── [handle]/
│       │   │       └── page.tsx      ← Collection page (RSC)
│       │   ├── cart/
│       │   │   └── page.tsx          ← Cart page
│       │   ├── search/
│       │   │   └── page.tsx          ← Search results
│       │   └── api/
│       │       └── revalidate/
│       │           └── route.ts      ← Shopify webhook → on-demand ISR
│       ├── components/
│       │   ├── layout/
│       │   │   ├── Header.tsx
│       │   │   ├── Footer.tsx
│       │   │   └── MobileMenu.tsx
│       │   ├── product/
│       │   │   ├── ProductCard.tsx
│       │   │   ├── ProductGallery.tsx
│       │   │   ├── ProductInfo.tsx
│       │   │   └── VariantSelector.tsx
│       │   ├── cart/
│       │   │   ├── CartDrawer.tsx
│       │   │   ├── CartItem.tsx
│       │   │   └── CartSummary.tsx
│       │   └── ui/
│       │       ├── Button.tsx        ← Hand-written, no UI library
│       │       ├── Badge.tsx
│       │       └── Skeleton.tsx
│       ├── styles/
│       │   └── globals.css           ← Tailwind base + CSS custom properties
│       ├── public/                   ← Static assets (SVGs, favicon)
│       ├── next.config.ts
│       ├── tailwind.config.ts
│       └── .env.local
│
├── packages/
│   └── commerce/                     ← Shared, brand-agnostic commerce layer
│       ├── client.ts                 ← Shopify Storefront API fetch wrapper
│       ├── queries/
│       │   ├── product.ts            ← getProduct, getProducts, searchProducts
│       │   ├── collection.ts         ← getCollection, getCollections
│       │   ├── cart.ts               ← createCart, addToCart, updateCart, removeFromCart
│       │   └── shop.ts               ← getShopInfo, getNavigation
│       ├── types/
│       │   ├── product.ts
│       │   ├── collection.ts
│       │   ├── cart.ts
│       │   └── shopify.ts            ← Raw Storefront API response types
│       ├── utils/
│       │   ├── format.ts             ← formatPrice, formatDate (native Intl, no library)
│       │   └── normalize.ts          ← Map raw Shopify types to clean app types
│       └── index.ts                  ← Public exports
│
├── package.json                      ← Workspace root (npm workspaces or pnpm)
└── turbo.json                        ← Turborepo build pipeline (optional but recommended)
```

**Adding a second brand later:**  
Duplicate `apps/brand-clothing/` → `apps/brand-xyz/`. Point it at a different Shopify store (different `.env.local`). It imports the same `packages/commerce` layer. Zero duplication of business logic.

---

## 5. Commerce Layer (packages/commerce)

### 5.1 Storefront API Client

```typescript
// packages/commerce/client.ts

const SHOPIFY_DOMAIN = process.env.SHOPIFY_STORE_DOMAIN!;
const SHOPIFY_TOKEN  = process.env.SHOPIFY_STOREFRONT_ACCESS_TOKEN!;
const API_URL        = `https://${SHOPIFY_DOMAIN}/api/2025-01/graphql.json`;

export async function shopifyFetch<T>({
  query,
  variables,
  cache = 'force-cache',
  tags,
}: {
  query: string;
  variables?: Record<string, unknown>;
  cache?: RequestCache;
  tags?: string[];
}): Promise<T> {
  const res = await fetch(API_URL, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'X-Shopify-Storefront-Access-Token': SHOPIFY_TOKEN,
    },
    body: JSON.stringify({ query, variables }),
    cache,
    next: tags ? { tags } : undefined,
  });

  if (!res.ok) throw new Error(`Shopify API error: ${res.status}`);

  const { data, errors } = await res.json();
  if (errors) throw new Error(errors[0].message);

  return data as T;
}
```

- All calls are server-side. The Storefront token never touches the browser.
- `cache: 'force-cache'` + `tags` = ISR with on-demand revalidation via Shopify webhooks.
- `cache: 'no-store'` for cart mutations.

### 5.2 Cache Tag Strategy

| Data | Cache | Tag | Invalidated by |
|---|---|---|---|
| Product detail | ISR | `product-{handle}` | Shopify `products/update` webhook |
| Collection | ISR | `collection-{handle}` | Shopify `collections/update` webhook |
| All products list | ISR | `products` | Shopify `products/update` webhook |
| Cart | `no-store` | — | Always fresh |
| Shop metadata | ISR, long TTL | `shop` | Manual revalidate |

### 5.3 On-demand Revalidation (Webhook Route)

```typescript
// apps/brand-clothing/app/api/revalidate/route.ts
import { revalidateTag } from 'next/cache';
import { NextRequest, NextResponse } from 'next/server';

export async function POST(req: NextRequest) {
  const secret = req.headers.get('x-revalidate-secret');
  if (secret !== process.env.REVALIDATE_SECRET) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
  }
  // Shopify sends the topic in a header
  const topic = req.headers.get('x-shopify-topic') ?? '';
  if (topic.startsWith('products')) revalidateTag('products');
  if (topic.startsWith('collections')) revalidateTag('collections');
  return NextResponse.json({ revalidated: true });
}
```

When a product is updated in Shopify admin, this fires instantly — no need to redeploy.

---

## 6. UI Layer (apps/brand-clothing)

### 6.1 Rendering Strategy per Page

| Route | Strategy | Reason |
|---|---|---|
| `/` (homepage) | RSC + ISR | Static hero, featured collections — edge cached |
| `/products` | RSC + ISR | Product grid — edge cached, revalidated on product change |
| `/products/[handle]` | RSC + ISR | Product detail — edge cached, revalidated on product change |
| `/collections/[handle]` | RSC + ISR | Collection grid — edge cached |
| `/search` | RSC + dynamic | Query param driven, can't be fully cached |
| `/cart` | Client component | Zustand cart state, real-time |
| Cart drawer | Client component | Interactive, always fresh |

### 6.2 Client Components — Keep Them Small

Only these sections are client components:

- `CartDrawer` — needs open/close toggle and cart state
- `VariantSelector` — updates selected variant on user interaction
- `MobileMenu` — toggle open/close
- `ProductGallery` — thumbnail click changes main image

Everything else — headers, footers, product cards, collection grids — is RSC. They ship as HTML. No hydration, no JS cost.

### 6.3 Cart State

Zustand is used only for the cart. Cart data lives in a Shopify Cart (server-side cart ID stored in a cookie). Zustand holds the optimistic UI state between navigations.

```typescript
// No heavy state library. Zustand is ~1KB.
import { create } from 'zustand';

interface CartStore {
  isOpen: boolean;
  open: () => void;
  close: () => void;
}

export const useCartStore = create<CartStore>((set) => ({
  isOpen: false,
  open:  () => set({ isOpen: true }),
  close: () => set({ isOpen: false }),
}));
```

Cart mutations (add, update, remove) use Next.js Server Actions — no API route needed, no client-side fetch boilerplate.

### 6.4 What Is Not Used and Why

| Library | Alternative used | Reason skipped |
|---|---|---|
| Axios | Native `fetch` | `fetch` is built-in and Next.js extends it with caching |
| Lodash | Native JS (`.map`, `.filter`, `.reduce`) | No utility library for things the language already does |
| React Query / SWR | Next.js `fetch` + cache tags | RSC + ISR eliminates the need for client-side data fetching on most pages |
| Redux / Zustand everywhere | Zustand for cart only | Most state is URL state or server state — no global store needed |
| MUI / Chakra / Radix UI full | Hand-written components | Shipping a full component library for 8 components is wasteful; write only what's needed |
| Framer Motion | CSS transitions | Product pages need subtle transitions, not a 140 KB animation runtime |
| date-fns / moment | Native `Intl.DateTimeFormat` | Formatting one or two dates never justifies a library |
| styled-components / Emotion | Tailwind CSS | Zero runtime, zero JS cost |

---

## 7. Performance Architecture

### 7.1 Core Web Vitals Targets

| Metric | Target |
|---|---|
| LCP (Largest Contentful Paint) | < 1.5 s |
| INP (Interaction to Next Paint) | < 100 ms |
| CLS (Cumulative Layout Shift) | < 0.05 |
| Total JS bundle (client) | < 80 KB gzipped |
| Lighthouse performance score | 95+ |

### 7.2 Image Optimization

- All product images use Next.js `<Image>` with explicit `width`, `height`, and `sizes`.
- Shopify CDN serves images; Next.js re-optimizes them to WebP/AVIF.
- Hero images use `priority` prop (no lazy load for LCP element).
- Product card thumbnails are lazy-loaded and sized correctly to avoid layout shift.

```typescript
<Image
  src={product.featuredImage.url}
  alt={product.featuredImage.altText}
  width={800}
  height={1000}
  sizes="(max-width: 768px) 50vw, 25vw"
  className="object-cover"
/>
```

### 7.3 Font Loading

```typescript
// app/layout.tsx
import { Inter } from 'next/font/google';

const inter = Inter({
  subsets: ['latin'],
  display: 'swap',
  variable: '--font-sans',
});
```

Self-hosted, preloaded, zero layout shift, zero external DNS lookup.

### 7.4 High Traffic Handling

- **Edge caching:** Product and collection pages are served from Vercel's edge (200+ locations). Origin is hit only on cache miss or revalidation.
- **ISR:** Pages are rebuilt in the background on demand (webhook trigger), not per-request. The server never renders the same page twice under normal traffic.
- **No database calls from the frontend:** All data comes from Shopify's globally distributed CDN via GraphQL. No database bottleneck.
- **Cart via Shopify:** Cart operations go to Shopify's infrastructure, not your server.
- **Vercel Serverless Functions** handle only cart mutations and the revalidate webhook — these are stateless, auto-scaling.

---

## 8. Multi-Brand / Multi-Site Strategy

This is the key architectural decision. The rule is:

> **Commerce logic is shared. Design is brand-specific.**

### What lives in `packages/commerce` (shared, never changes per brand):
- Shopify API client and fetch wrapper
- All GraphQL queries (products, collections, cart, search)
- TypeScript types for all Shopify entities
- Normalizer functions (raw Shopify → clean app types)
- Price/date formatters

### What lives in `apps/[brand]/` (unique per brand):
- All visual components (colors, typography, layout, spacing)
- Tailwind config (brand tokens, custom colors)
- Page structure and layout choices
- Custom sections (lookbook, size guide, brand story)
- `.env.local` (points to that brand's Shopify store)

### To launch a second brand:

1. Copy `apps/brand-clothing/` → `apps/brand-xyz/`
2. Replace all design tokens in `tailwind.config.ts`
3. Rewrite `components/` with the new brand's visual language
4. Set new `.env.local` with the second Shopify store credentials
5. Deploy as a separate Vercel project

The data layer (`packages/commerce`) is imported unchanged. No Shopify query is rewritten. No cart logic is duplicated.

---

## 9. Environment Variables

```bash
# apps/brand-clothing/.env.local

# Shopify — server-side only (never prefixed with NEXT_PUBLIC_)
SHOPIFY_STORE_DOMAIN=your-store.myshopify.com
SHOPIFY_STOREFRONT_ACCESS_TOKEN=xxxxxxxxxxxxxxxxxxxx

# Webhook revalidation secret
REVALIDATE_SECRET=a-long-random-string
```

**Rule:** Nothing Shopify-related is exposed to the browser. No `NEXT_PUBLIC_SHOPIFY_*` variables. All API calls are server-side (RSC or Server Actions).

---

## 10. Deployment Architecture

```
Developer pushes to main
        │
        ▼
  Vercel CI builds
  (turbo build --filter=brand-clothing)
        │
        ▼
  Static pages pre-rendered (ISR)
  Serverless functions deployed (cart, revalidate)
        │
        ▼
  Vercel Edge Network (global CDN)
        │
    ┌───┴───────────────────┐
    │                       │
  User request         Shopify webhook
  (product page)       (product updated)
    │                       │
    ▼                       ▼
  Edge cache hit      /api/revalidate
  < 50ms TTFB         revalidateTag('products')
                      Next request gets fresh page
```

---

## 11. Dependency List (Intentionally Short)

### Runtime requirement
```
Node.js: 24.x LTS  (current LTS as of May 2026; v26 becomes LTS in October 2026)
```

### Production dependencies
```json
{
  "next": "16.2.6",
  "react": "19.2.6",
  "react-dom": "19.2.6",
  "zustand": "5.0.13"
}
```

### Dev dependencies
```json
{
  "typescript": "6.0.3",
  "tailwindcss": "4.3.0",
  "@types/react": "19.2.6",
  "@types/node": "24.x"
}
```

That's it. No Axios. No date library. No UI framework. No animation library. No state management framework. No query client.

---

## 12. Decision Log

| Decision | Chosen | Rejected | Reason |
|---|---|---|---|
| Shopify integration method | Storefront API (GraphQL) | Shopify Hydrogen | Hydrogen forces React Router — App Router RSC is faster and more flexible |
| Frontend framework | Next.js 16 App Router | Remix, Astro | Best ISR + RSC + edge support; Vercel native; v16 drops auto-lint on build for cleaner CI |
| Styling | Tailwind CSS | CSS Modules, styled-components | Zero runtime, utility-first, fast to iterate |
| State | Zustand (cart only) | Redux, Jotai, full Zustand | Cart is the only truly global client state |
| TypeScript | 6.0.3 | 5.x | TS 6 ships Temporal types, improved inference, #/ subpath imports — clean break from 5.x |
| Monorepo tool | pnpm workspaces + Turborepo | Nx, Lerna | Lightweight, fast caching, industry standard in 2026 |
| Deployment | Vercel | Netlify, Railway | Native Next.js support, best edge ISR |
| Image CDN | Shopify CDN + Next.js Image | Cloudinary | Two CDNs for images is redundant; Next.js Image + Shopify CDN is sufficient |
