# Readera – Week 2 Plan

> Online book-selling e-commerce website built following **Flow 1: E-commerce Website** (adapted for **Readera**).
> Stack: React + Vite + Tailwind + shadcn/ui (`client/`) · Express + Prisma + SQLite + Zod (`server/`).

---

## 1. Pages & UI Types

| Page | Route | UI Type | Purpose | Scope |
|---|---|---|---|---|
| **Home** | `/` | Landing | Hero banner, featured books, API/DB status badge in Navbar | MVP |
| **Book List** | `/products` | Listing | Search, genre/category filter, sort, pagination, quick view dialog | MVP |
| **Book Detail** | `/products/:id` | Detail | Book cover, title, author, genre, price, stock, description, Add to Cart | MVP |
| **Cart** | `/cart` | Listing / Summary | Quantity `+`/`-`, remove item, subtotal + 5% tax + total, empty state | MVP |
| **Checkout** | `/checkout` | Form (3-step) | Step 1: Address → Step 2: Mock Payment → Step 3: Review & Place Order | MVP |
| **Order History** | `/orders` | Listing / Dashboard | Past orders for the logged-in user with snapshot prices and totals | MVP |
| **Login / Register** | `/login` | Form | Auth forms with validation (real JWT `httpOnly` cookie login in Week 9) | MVP |
| **Not Found** | `*` | Status / Error | Friendly 404 page with link back to Home/Books | MVP |
| **Manage Books (Admin)** | `/admin/products` | Dashboard / Form | Add, edit, delete books with Zod validation (admin-only in Week 10) | MVP (Week 8+) |
| **Wishlist** | `/wishlist` | Listing | Save favorite books | Stretch |
| **Book Reviews** | On `/products/:id` | Form / List | Ratings and written reviews | Stretch |

> *Note:* Keeping `/products` and `/products/:id` matches the existing links in `client/src/App.jsx` and the Flow 1 API contract while representing Readera books.

---

## 2. Wireframes

### A. Book List (`/products`)
```text
+-------------------------------------------------------------------+
| Readera        Home | Books | Cart (2) | Orders     [API OK] Login|
+-------------------------------------------------------------------+
| [ Search books by title/author... ] [ Genre v ] [ Sort v ]        |
+-------------------------------------------------------------------+
| +---------------+ +---------------+ +---------------+ +---------+ |
| | [Book Cover]  | | [Book Cover]  | | [Book Cover]  | | [Cover] | |
| | Atomic Habits | | Deep Work     | | The Alchemist | | Dune    | |
| | [Self-Help]   | | [Productivity]| | [Fiction]     | | [Sci-Fi]| |
| | ₹399          | | ₹350          | | ₹299          | | ₹499    | |
| | [Quick View]  | | [Quick View]  | | [Quick View]  | | [View]  | |
| | [Add to Cart] | | [Add to Cart] | | [Add to Cart] | | [Add]   | |
| +---------------+ +---------------+ +---------------+ +---------+ |
|                     [ < Previous ]  Page 1 of 3  [ Next > ]       |
+-------------------------------------------------------------------+
```

### B. Book Detail (`/products/:id`)
```text
+-------------------------------------------------------------------+
| Readera        Home | Books | Cart (2) | Orders     [API OK] Login|
+-------------------------------------------------------------------+
| < Back to Books                                                   |
| +--------------------+   Book Title                               |
| |                    |   by Author Name          [Genre Badge]    |
| |   [ Book Cover ]   |   ₹399.00                 In Stock: 12     |
| |                    |                                            |
| |                    |   Description / Synopsis paragraph...      |
| +--------------------+                                            |
|                          Qty: [ - ] 1 [ + ]                       |
|                          [     Add to Cart     ]                  |
+-------------------------------------------------------------------+
```

### C. Checkout (`/checkout`)
```text
+-------------------------------------------------------------------+
| Checkout:  (1) Address  --->  (2) Payment  --->  (3) Review       |
+-------------------------------------------------------------------+
| Step Content Area                | Order Summary                  |
| -------------------------------- | ------------------------------ |
| Step 1: Full Name, Street,       | Atomic Habits x1        ₹399   |
|         City, Pincode, Phone     | Deep Work x2            ₹700   |
| Step 2: Mock Card Form           | ------------------------------ |
|         (Never real card data)   | Subtotal              ₹1,099   |
| Step 3: Review address & items   | Tax (5%)                 ₹55   |
|                                  | Total                 ₹1,154   |
| [ Back ]         [ Next / Place Order ]                           |
+-------------------------------------------------------------------+
```

---

## 3. Mermaid ERD (5 MVP Tables)

Follows Flow 1's 5-entity model (`User`, `Product`, `CartItem`, `Order`, `OrderItem`), where `Product` represents a Readera **Book**. `Wishlist` and `Review` are kept out as Stretch.

```mermaid
erDiagram
    User ||--o{ CartItem : "has"
    User ||--o{ Order : "places"
    Product ||--o{ CartItem : "added_to"
    Order ||--o{ OrderItem : "contains"
    Product ||--o{ OrderItem : "referenced_by"

    User {
        int id PK
        string name
        string email UK
        string passwordHash
        string role "USER or ADMIN"
        datetime createdAt
    }

    Product {
        int id PK
        string name "Book title"
        string slug UK
        string description
        float price
        int stock
        string category "Genre"
        string imageUrl "Cover URL"
        datetime createdAt
    }

    CartItem {
        int id PK
        int userId FK "Unique with productId"
        int productId FK
        int quantity
    }

    Order {
        int id PK
        int userId FK
        float total
        string status
        string address
        datetime createdAt
    }

    OrderItem {
        int id PK
        int orderId FK
        int productId FK
        int quantity
        float priceAtPurchase
    }
```

- **Unique constraint:** `@@unique([userId, productId])` on `CartItem` so each user has at most one cart row per book.
- **Price snapshot:** `OrderItem.priceAtPurchase` preserves historical pricing even if an admin edits `Product.price` later.

---

## 4. REST API Table

Existing Week 1 route: `GET /api/health` (upgraded in Week 6 to verify database connectivity and return `{ ok: true, db: 'connected' }`).

### Auth
| Method | Path | Login Needed | Body | Response |
|---|---|---|---|---|
| `POST` | `/api/auth/register` | No | `{ name, email, password }` | `201` User object (never includes `passwordHash`) / `400` Zod errors / `409` duplicate email |
| `POST` | `/api/auth/login` | No | `{ email, password }` | `200` User object + sets `httpOnly` JWT cookie / `400` / `401` |
| `POST` | `/api/auth/logout` | No | — | `200` Clears JWT cookie |
| `GET` | `/api/auth/me` | Yes | — | `200` Current user / `401` |

### Books / Products
| Method | Path | Login Needed | Body / Query | Response |
|---|---|---|---|---|
| `GET` | `/api/products` | No | `?q=&category=&sort=&page=&limit=` (`sort`: `price_asc`, `price_desc`, `newest`) | `200` `{ items, total, page, pages }` |
| `GET` | `/api/products/:id` | No | — | `200` Product / `404` |
| `POST` | `/api/products` | Yes (`ADMIN`) | `{ name, slug, description, price, stock, category, imageUrl }` | `201` Created product / `400` Zod errors / `401` / `403` |
| `PATCH` | `/api/products/:id` | Yes (`ADMIN`) | Partial product fields | `200` Updated product / `400` / `401` / `403` / `404` |
| `DELETE` | `/api/products/:id` | Yes (`ADMIN`) | — | `204` No Content / `401` / `403` / `404` |

### Cart
| Method | Path | Login Needed | Body | Response |
|---|---|---|---|---|
| `GET` | `/api/cart` | Yes | — | `200` Logged-in user's cart items with included `product` |
| `POST` | `/api/cart` | Yes | `{ productId, quantity }` | `201` / `200` Added or incremented item (capped at stock) / `400` / `401` / `404` / `409` |
| `PATCH` | `/api/cart/:productId` | Yes | `{ quantity }` (integer `>= 1`) | `200` Updated item / `400` / `401` / `404` / `409` |
| `DELETE` | `/api/cart/:productId` | Yes | — | `204` No Content / `401` / `404` |

### Orders
| Method | Path | Login Needed | Body | Response |
|---|---|---|---|---|
| `POST` | `/api/orders` | Yes | `{ address }` (mock payment validated on client, never stored) | `201` Created order (`prisma.$transaction`) / `400` / `401` / `409` (insufficient stock) |
| `GET` | `/api/orders` | Yes | — | `200` Logged-in user's orders with `items` and `product` |

---

## 5. MVP vs Stretch Scope

### MVP (Required)
- [ ] Book catalogue with server-side search, genre filter, sort (`price_asc`, `price_desc`, `newest`), and pagination
- [ ] Book detail page (`/products/:id`) with `404` handling
- [ ] Register, login, logout with `bcrypt` hashing + `httpOnly` JWT cookie + `AuthContext`
- [ ] Admin-only book CRUD (`POST`, `PATCH`, `DELETE /api/products`) protected by `requireAuth` + `requireAdmin` and Zod validation
- [ ] Database-backed shopping cart scoped strictly to the logged-in user
- [ ] 3-step checkout (Address, Mock Payment, Review) using `prisma.$transaction`
- [ ] Order history page showing `priceAtPurchase` and server-calculated totals
- [ ] Hardening: global error handler (no stack traces), `helmet()`, strict CORS from `.env`, rate limiting on `/api/auth/*`, dark/light toggle, ErrorBoundary, skeletons, toasts
- [ ] At least 8 Vitest + Supertest integration tests (separate `.env.test` DB) and complete `README.md`

### Stretch (Optional — only after Weeks 1–12 are done)
- [ ] Wishlist
- [ ] Book ratings & reviews
- [ ] Multer book-cover image upload
- [ ] 3D book viewer
- [ ] `/api/stats` admin summary route
- [ ] Free cloud deployment (Vercel + Render + Neon/Supabase Postgres)

---

## 6. Key Design Decisions & Guardrails

1. **Price changes after ordering:** Never recalculate old orders from `Product.price` or trust a `total` sent from React. `POST /api/orders` reads current `Product.price` on the server inside the transaction, stores it in `OrderItem.priceAtPurchase`, and computes `Order.total` server-side.
2. **Negative stock prevention:** Inside `prisma.$transaction`, verify stock and decrement atomically (e.g., conditional update where `stock >= quantity`). If stock is insufficient, roll back the entire transaction and return HTTP `409 Conflict`.
3. **Guest vs logged-in cart:** MVP requires login for cart and checkout (all `/api/cart` and `/api/orders` routes use `requireAuth`) so each user only ever sees their own database cart.
4. **Payment safety:** Checkout uses a mock payment form for learning only—never collect, transmit, or store real card numbers or CVVs.
5. **Authorization & secrets:** Reading books is public; writing books requires `ADMIN`. Never return `passwordHash` in any API response. Keep `.env` and `*.db` out of Git.

---

## 7. 15-Week Build Order

| Weeks | Focus | Gate |
|---|---|---|
| **1–2** | Monorepo setup, `GET /api/health`, `project-brief.md`, `plan.md` (wireframes, ERD, API table) | — |
| **3–5** | Tailwind, reusable `ProductCard`, shadcn/ui + MCP, API fetch, React Router, Login form validation | **Gate 1:** FE-Lite Freeze (`v1-frontend`) |
| **6–8** | Prisma SQLite schema + seed, server-side search/filter/sort/pagination, Zod CRUD & `/admin/products` | **Gate 2:** Mid-Term Review (`feedback.md`) |
| **9–10** | `bcrypt` + `httpOnly` JWT cookie auth, `AuthContext`, `requireAuth`/`requireAdmin`, `CartItem`/`Order`/`OrderItem` relations | — |
| **11–12** | Database-backed Cart & atomic 3-step Checkout (`prisma.$transaction`) + Order History | **Gate 3:** MVP Feature Freeze (`v2-mvp`) |
| **13** | Hardening (`helmet`, rate-limit, global error handler), UX polish, dark mode, Lighthouse check | — |
| **14** | Vitest + Supertest suite, code audit, `checklist.md`, `README.md`, optional deployment | **Gate 4:** Release Candidate |
| **15** | Fresh-clone test, 3-minute demo video, 5 slides, live demo & viva | Final Showcase |
