# ÉLAN — Clothing E-commerce Prototype

A static, clickable **prototype** of a fully-custom clothing e-commerce & product-management system, built to walk a client through the whole flow (A→Z) for approval before development.

> Visual mockup only — no backend. Dummy data + free stock photography (Unsplash).

## Pages (10)

**Storefront (customer-facing)**
- `index.html` — Home / landing
- `shop.html` — Catalog with filters (size, colour, price)
- `product.html` — Product detail (variants, add to bag)
- `checkout.html` — Cart + checkout + payment
- `account.html` — Customer dashboard (orders, live tracking, returns, wishlist)

**Admin (back-office)**
- `admin-dashboard.html` — Overview (KPIs, sales, low-stock)
- `admin-products.html` — Products & inventory (variant stock)
- `admin-orders.html` — Orders & fulfilment pipeline
- `admin-customers.html` — CRM, leads, marketing & social publishing

**System**
- `workflow.html` — The complete A→Z workflow, modules & phased roadmap *(walk the client through this)*

Use the dark **demo bar** at the top of every page to jump between sections.

## Deploy (to show the client a live link)

**GitHub Pages:** repo **Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)` → Save.**
Live at `https://alloymobile.github.io/prototype/` in ~1 min. (`.nojekyll` is included so files serve as-is.)

**Cloudflare Pages:** connect the repo, framework = None, build command = *(none)*, output dir = `/`.

## Roadmap
- **Phase 1 (this):** full e-commerce + operations — sell, manage, fulfil, promote.
- **Phase 2:** procurement / sourcing (supplier management, purchase orders).
- **Future:** marketplaces, POS, mobile app, AI size/fit, loyalty, international.
