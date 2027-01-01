# EPMCDMETST-85264: Implementation plan

## Overview

This plan delivers the Online Pet Store described in the approved stories (S01 to S41) as a single Node.js and Express application that serves both a REST API and static HTML/CSS/JS pages, with data held in local JSON files. Work follows the three milestones: pet management (MVP 1), authentication and products (MVP 2), and cart and orders (MVP 3). The application is new, so every path below is proposed: `src/` (server, with `routes/`, `services/`, `middleware/`, `storage/`, `validation/`), `public/` (pages), `data/` (JSON files), `tests/` and `postman/`. S40 is blocked until Q-40 is answered. All other open questions have a proposed default below, to be confirmed when this plan is reviewed.

## Planning assumptions

These are proposals, not ticket requirements. Changing one affects the tasks that use it.

| Questions | Proposed default |
|---|---|
| Q-01 | Node.js 24 LTS or later, Express 5 |
| Q-02 | Success: `{ "success": true, "data": ... }`. Error: `{ "success": false, "error": { "code", "message", "details" } }` |
| Q-03 | Commit seed pets and products; copy them into `data/` when a file is missing |
| Q-04 | "Available" means `availability: true` (boolean). Public list shows available pets only |
| Q-05, Q-07 | All pet fields except image URL and description are mandatory; age in whole years; category is free text |
| Q-06 | Server generates UUIDs |
| Q-08 | PUT requires the full object |
| Q-09 | Products and Login links open a "Coming soon" page in MVP 1 |
| Q-10 | Pets have a `featured` flag; show up to 4 available ones |
| Q-11 | List shows image, name, category, breed, age, price; detail shows all fields |
| Q-12, Q-13, Q-14 | Server-side `?search=` (partial, case-insensitive) and `?category=`, usable together |
| Q-15 | Automated tests in addition to Postman |
| Q-16 | Password 8 to 72 bytes; standard email format, compared case-insensitively; mobile 10 to 15 digits |
| Q-17 | Duplicate email returns 409 |
| Q-18 | Redirect to the login page after registering |
| Q-19, Q-20 | 1 hour token, stored in `localStorage` |
| Q-21 | No profile page |
| Q-22 | Admin seeded at startup from `ADMIN_EMAIL` and `ADMIN_PASSWORD` |
| Q-23, Q-41 | No admin UI for pets or products; the order management page (S41) is built |
| Q-24 | Product reads are public |
| Q-25 | The ticket's four categories are the only values (copy them from the ticket; `stories.md` does not list them). All fields except image URL and description are mandatory |
| Q-26 | Orders keep a snapshot of product details; carts drop deleted products and tell the user |
| Q-27 | Show "Out of stock" and disable add to cart |
| Q-28 | Products only |
| Q-29, Q-30 | Check stock both when adding and when ordering; adding an existing item increases its quantity |
| Q-31 | No tax or shipping; one currency; money calculated in integer minor units. Currency to be named by the product owner |
| Q-32 | `:id` is the product ID |
| Q-33, Q-34 | Initial status Pending; cash on delivery only; cart emptied after success |
| Q-35 | Required: name, street line, city, postal code, country, phone |
| Q-36 | 404 for another customer's order |
| Q-37 | No customer cancellation |
| Q-38 | Admins may use `GET /api/orders/:id` |
| Q-39 | Pending to Confirmed to Shipped to Delivered; Pending or Confirmed to Cancelled |
| Q-40 | **Not assumed. S40 stays blocked** |

The **[proposed]** acceptance criteria in `stories.md` are planned as written.

## Task list

Tasks are in dependency order. Estimates: S is up to half a day, M about one day, L more than one day.

### MVP 1: pet management

| ID | Description | Story | Depends on | Files likely affected | Est. |
|---|---|---|---|---|---|
| T01 | Scaffold project, Express server, static files, port-in-use handling, test runner | S01 | none | `package.json`, `src/app.js`, `src/server.js`, `src/config.js`, `.gitignore`, `README.md` | S |
| T02 | Response helpers, central error handler, request logging, API 404 | S02 | T01 | `src/middleware/errorHandler.js`, `src/middleware/logger.js`, `src/utils/response.js` | S |
| T03 | JSON store: per-file write queue, temp file and rename, corrupt-file protection, seeding | S03 | T01 | `src/storage/jsonStore.js`, `src/storage/seed/` | M |
| T04 | Get all pets and one pet | S04 | T02, T03 | `src/routes/pets.js`, `src/services/petService.js` | S |
| T05 | Add pet with validation | S05 | T04 | pet route and service, `src/validation/pet.js` | S |
| T06 | Update pet | S06 | T05 | pet route and service | S |
| T07 | Delete pet | S07 | T04 | pet route and service | S |
| T08 | Home page, shared navigation, base CSS, 404 page, "Coming soon" page | S08 | T01 | `public/index.html`, `public/404.html`, `public/coming-soon.html`, `public/css/`, `public/js/nav.js` | S |
| T09 | Pet listing page | S10 | T04, T08 | `public/pets.html`, `public/js/pets.js`, `public/js/api.js` | S |
| T10 | Featured pets on home page | S09 | T04, T08 | `public/js/home.js`, seed pets | S |
| T11 | Pet detail view and "not found" state | S11 | T09 | `public/pet.html`, `public/js/pet.js` | S |
| T12 | Search pets by name | S12 | T09 | pet service, `public/js/pets.js` | S |
| T13 | Filter pets by category, combined with search | S13 | T12 | pet service, `public/js/pets.js` | S |
| T14 | Postman collection for the five pet endpoints | S14 | T05, T06, T07 | `postman/petstore.postman_collection.json` | S |

### MVP 2: authentication and products

| ID | Description | Story | Depends on | Files likely affected | Est. |
|---|---|---|---|---|---|
| T15 | Registration API with bcrypt and unique email | S15 | T02, T03 | `src/routes/users.js`, `src/services/userService.js`, `src/validation/user.js` | M |
| T16 | Registration page | S16 | T08, T15 | `public/register.html`, `public/js/register.js` | S |
| T17 | Login API issuing JWT; secret from environment, fail at startup if missing | S17 | T15 | user route and service, `src/config.js`, `.env.example` | S |
| T18 | Login page and logout | S18 | T16, T17 | `public/login.html`, `public/js/auth.js`, `public/js/nav.js`, `public/js/api.js` | M |
| T19 | Authentication middleware and profile API | S19 | T17 | `src/middleware/auth.js`, user route | S |
| T20 | Admin role, admin seeding, protect pet writes, add admin login to Postman collection | S20 | T14, T19 | `src/middleware/requireAdmin.js`, pet route, user service, `postman/` | M |
| T21 | Get products, including seed data | S21 | T02, T03 | `src/routes/products.js`, `src/services/productService.js`, seed products | S |
| T22 | Add product | S22 | T20, T21 | product route and service, `src/validation/product.js` | S |
| T23 | Update product | S23 | T22 | product route and service | S |
| T24 | Delete product | S24 | T22 | product route and service | S |
| T25 | Product listing page | S25 | T08, T21 | `public/products.html`, `public/js/products.js` | S |
| T26 | Product detail view | S26 | T25 | `public/product.html`, `public/js/product.js` | S |
| T27 | Product search and category filter | S27 | T25 | product service, `public/js/products.js` | S |

### MVP 3: cart and orders

| ID | Description | Story | Depends on | Files likely affected | Est. |
|---|---|---|---|---|---|
| T28 | Add to cart API with stock check | S28 | T19, T21 | `src/routes/cart.js`, `src/services/cartService.js` | M |
| T29 | View cart with server-calculated total | S29 | T28 | cart route and service, `src/utils/money.js` | S |
| T30 | Update cart quantity | S30 | T29 | cart route and service | S |
| T31 | Remove cart item | S31 | T29 | cart route and service | S |
| T32 | Shopping cart page and add-to-cart buttons | S32 | T18, T26, T30, T31 | `public/cart.html`, `public/js/cart.js`, product pages | M |
| T33 | Multi-file commit for stock, order and cart: single lock, journal, startup recovery | S34 | T03, T29 | `src/storage/transaction.js`, `src/services/orderService.js`, `src/server.js`; product writes use the same lock | L |
| T34 | Place order API | S33 | T33 | `src/routes/orders.js`, order service, `src/validation/order.js` | M |
| T35 | Checkout page | S35 | T32, T34 | `public/checkout.html`, `public/js/checkout.js` | M |
| T36 | Order history API with ownership check | S36 | T34 | order route and service | S |
| T37 | Order history page | S37 | T18, T36 | `public/orders.html`, `public/js/orders.js` | S |
| T38 | Admin view all orders | S38 | T20, T34 | `src/routes/adminOrders.js`, order service | S |
| T39 | Admin update order status with allowed transitions | S39 | T38 | admin order route, order service | S |
| T40 | **Blocked (Q-40):** restore stock on cancellation | S40 | T39, Q-40 answer | order service, transaction module | M |
| T41 | Admin order management page | S41 | T18, T39 | `public/admin/orders.html`, `public/js/adminOrders.js` | M |

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Lost or partial writes, since JSON files have no transactions (S03, S34) | Serialized writes and atomic rename; journal with startup recovery (T33); tests for concurrency and injected write failure. Run one instance only |
| Product edits or deletes overwriting stock during an order | All product writes take the same lock as order placement |
| File rename can fail on Windows while another process holds the file | Short bounded retry in the store; test on Windows |
| Undefined order rules cause rework in MVP 3 (Q-28, Q-33, Q-39, Q-40) | Confirm the defaults before MVP 3 starts; keep status transitions in one table; S40 does not block other tasks |
| Pet management APIs are unauthenticated until T20 | Do not deploy publicly before T20; bind to `127.0.0.1` by default |
| Token in `localStorage` can be read by injected script | Render user data with `textContent`, set a Content Security Policy, short token lifetime |
| Secrets committed to the repository | `.env` and `data/` in `.gitignore`; commit only `.env.example` |
| Effort is underestimated across 41 stories | Deliver and review by milestone; estimates are unvalidated |

## Test approach

Proposed tools: `node:test` for unit tests, `supertest` for integration tests, Playwright for UI tests, plus the Postman collection. Each test run uses a temporary data directory. Numbers refer to the acceptance criteria (AC) in `stories.md`.

| Story | Unit | Integration | UI |
|---|---|---|---|
| S01 | | AC1 start and serve a static file; AC2 port in use | |
| S02 | AC1, AC2 response helpers and error handler | AC1, AC2 format, status, logging | |
| S03 | AC2 write queue; AC3 corrupt file | AC1 data survives restart | |
| S04 | | AC1, AC2 | |
| S05 | AC2 validation | AC1, AC2 nothing saved on 400 | |
| S06 | AC3 validation | AC1, AC2, AC3 | |
| S07 | | AC1, AC2 | |
| S08 | | AC2 unknown URL | AC1 |
| S09 | | | AC1, AC2 |
| S10 | | | AC1, AC2 |
| S11 | | | AC1, AC2 |
| S12 | AC1 matching | AC1 | AC1, AC2 |
| S13 | AC1 filtering | AC1 | AC1, AC2 |
| S14 | | AC1, AC2 run the Postman collection | |
| S15 | AC1 hashing and validation | AC1, AC2 | |
| S16 | | | AC1, AC2 |
| S17 | AC1 token signing | AC1, AC2 | |
| S18 | | | AC1, AC2, AC3 |
| S19 | AC2 middleware | AC1, AC2 | |
| S20 | AC1 to AC3 role check | AC1, AC2, AC3 on all pet writes | |
| S21 | | AC1, AC2 | |
| S22 | AC2 validation | AC1 including restart, AC2, AC3 | |
| S23 | AC2 validation | AC1, AC2, AC3 | |
| S24 | | AC1, AC2, AC3 | |
| S25 | | | AC1, AC2 |
| S26 | | | AC1, AC2 |
| S27 | AC1 matching | AC1 | AC1, AC2 |
| S28 | AC2 quantity rules | AC1, AC2 | |
| S29 | AC1 total calculation | AC1, AC2 | |
| S30 | AC2 quantity rules | AC1, AC2 | |
| S31 | | AC1, AC2 | |
| S32 | | | AC1, AC2 |
| S33 | AC1 total and snapshot | AC1, AC2 | |
| S34 | AC2 journal recovery | AC1, AC2 injected failure, AC3 concurrent orders | |
| S35 | | | AC1, AC2 |
| S36 | | AC1 including restart, AC2 | |
| S37 | | | AC1, AC2 |
| S38 | | AC1, AC2 | |
| S39 | AC1, AC2 transitions | AC1, AC2 | |
| S40 (blocked) | AC1, AC2 | AC1, AC2 | |
| S41 | | | AC1, AC2 |

## Deployment notes (local run)

These apply once the tasks above are built.

1. Install Node.js 24 LTS or later.
2. Run `npm install`.
3. Copy `.env.example` to `.env` and set `PORT` (default 3000). From T17 set `JWT_SECRET`; from T20 set `ADMIN_EMAIL` and `ADMIN_PASSWORD`.
4. Run `npm start` and open `http://localhost:3000`. Missing data files are seeded on first start.
5. Run `npm test` for unit and integration tests and `npm run test:ui` for UI tests (first run `npx playwright install`).
6. To reset data, stop the server and delete the files in `data/`.
7. Run a single instance only.
