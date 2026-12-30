# Distribution & Sales System (B2B + B2C + Sales Reps) — Demo

نظام توزيع وبيع أولي (جملة + قطاعي + مناديب) لمنتجات التنظيف ومستحضرات التجميل. ملف HTML واحد، بدون سيرفر وبدون أي حزم خارجية.

A single-file, Arabic RTL prototype of a distribution and sales system for cleaning products and cosmetics. Open `index.html` in a browser and it runs. Data is saved in the browser's `localStorage`.

> **Demo only.** All data is fictional (generated demo shops, products and orders). There is no backend, no login, and no real payments.

## Screenshots

| Customer | Sales rep |
|---|---|
| ![](screenshots/01-customer-shop.png) | ![](screenshots/02-rep-orders.png) |

| Admin - products | Admin - analytics |
|---|---|
| ![](screenshots/03-admin-products.png) | ![](screenshots/04-admin-analytics.png) |

## Run

1. Download or clone the repo.
2. Open `index.html` in any modern browser (double-click).

No install, no build, no server. Fonts (Cairo / Tajawal) load from Google Fonts; offline it falls back to the system font.

## Features

**Top bar**
- Switch instantly between 3 roles: Customer / Rep / Admin (the role is remembered).
- Reset demo data, export JSON/CSV, import CSV, print/report.

**Customer**
- Account type preview: B2C (retail) or B2B (wholesale). Prices change automatically.
- Category filter (cleaning / cosmetics) and name search.
- Every product has 3 selling units (piece / dozen / carton) with its own B2C and B2B price.
- Cart and checkout with cash on delivery (COD). The order is saved immediately.

**Sales rep**
- KPIs: orders count, total sales, collected, remaining (all computed from the data).
- Tabs: "My orders" and "My customers' orders", with an alert for orders under review.
- Quick form to create an order on behalf of a customer, with an amount collected at order time.
- Partial or full payment collection, and status change (under review / confirmed / delivered / cancelled).

**Admin**
- Products & prices: add/edit product, edit piece/dozen/carton prices, update stock.
- Orders & collection: review all orders, change status, close a customer's account.
- Analytics & reactivation: sales / collected / remaining / stock value, charts, low-stock and slow-moving stock alerts.
- Call List: customers segmented as Active / At Risk / Critical / Lost, with priority score, most-bought product, copy-message and WhatsApp buttons.
- Settings: working date, segment thresholds, recovery weights, message templates.

## How the numbers work

- Order total = sum of its lines. Remaining = total − collected. Both are computed, never stored, so they cannot drift apart.
- No negative values. A payment cannot exceed the remaining amount. An order with collected money cannot be cancelled.
- Stock is kept in pieces. It is deducted when an order is created (with an availability check) and restored on cancel.
- Segments: overdue ratio = days since last order ÷ the customer's own average gap between orders (one-time buyers use an assumed 21-day cycle). At Risk ≥ 1.5, Critical ≥ 3, Lost ≥ 5.
- Priority score = historical revenue × recovery chance (At Risk 1, Critical 0.7, Lost 0.25).

## Demo data and assumptions

- 18 products, 72 wholesale shops + 5 retail customers, 951 orders (generated, fictional).
- The demo "today" is 2026-11-30 (the last order date). Change it in Admin → Settings.
- Dozen prices come from the demo list. Piece, carton and retail prices are derived with assumed margins and can be edited.

## Data (localStorage keys)

`dist_v1_db` (products, customers, reps, orders, settings), `dist_v1_ui` (role, selections), `dist_v1_cart`. Use "Reset demo data" to start over.

## Limits (by design, this is a prototype)

- Data lives only in one browser. No sync between devices or users.
- Roles are a view switch, not real permissions.
- A real version would need a database, an API and authentication.

## Built by

**Ahmed Elbitaar** — [LinkedIn](https://www.linkedin.com/in/YOUR-PROFILE)

## License

MIT — see [LICENSE](LICENSE).
