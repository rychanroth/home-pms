# Home PMS — Pharmacy Point of Sale & Inventory

A pharmacy management system built with **Laravel 13** and **Alpine.js**. It pairs an admin back office (products, stock, suppliers, users, reporting) with a fast, touch-friendly point-of-sale screen for cashiers.

## Features

### Admin
- **Dashboard** — date-range revenue, estimated profit (cost vs. selling price), today's sales, top products, low-stock and near-expiry counts, recent sales.
- **Products** — CRUD with image upload, optional expiration date, base units (tablet, bottle, mL, …), supplier assignment, active/inactive toggle, and filters for search, product type, category, stock status, and expiry status.
- **Catalogue** — product types, hierarchical categories (with circular-reference protection), and suppliers.
- **Stock ledger** — immutable record of every stock movement (purchase, customer return, adjustment in/out, sale, expiry, damage, supplier return). Movements can be added but never edited or deleted.
- **Sales history** — paginated list and per-sale detail with line items and cashier.
- **Users** — manage admins and cashiers, images, and password resets. Guards against deleting the primary admin or yourself.
- **Site settings** — site name, logo, and support email, cached for fast reads.

### Cashier (POS)
- Searchable product grid with category filtering.
- Session-backed cart updated over AJAX (add, increment, remove, clear).
- Checkout validates stock, active status, and expiry **inside a database transaction**, then writes the sale, line items, and stock movements atomically.
- Printable thermal receipt.
- Personal sales history for the signed-in cashier.

## Tech Stack

| Layer     | Technology                                              |
| --------- | ------------------------------------------------------- |
| Backend   | PHP 8.3+, Laravel 13                                    |
| Frontend  | Blade, Alpine.js, Tailwind CSS, Vite                    |
| Auth      | Laravel Breeze (session auth, verification, reset)      |
| Database  | SQLite by default (any Laravel-supported DB works)      |
| Tooling   | Composer, npm, PHPUnit, Laravel Pint, Laravel Pail      |

## Roles

| Role      | Access                                                        |
| --------- | ------------------------------------------------------------- |
| `admin`   | Everything under `/admin` plus the POS                     |
| `cashier` | POS, cart, checkout, and personal sales (`/pos`)            |

New users default to the **cashier** role. Admins are assigned from the Users screen (or via Tinker, below).

## Getting Started

### Requirements
- PHP 8.3+ with the usual Laravel extensions
- Composer
- Node.js 20+ and npm

### Installation

```bash
composer install
npm install

cp .env.example .env
php artisan key:generate

touch database/database.sqlite
php artisan migrate

npm run build
```

Create a signed-in user. Registration (`/register`) works out of the box, but the new account will be a cashier. Promote an admin with Tinker:

```bash
php artisan tinker
>>> $user = App\Models\User::first();
>>> $user->update(['role' => 'admin']);
```

The bundled seeder creates `test@example.com` (password: `password`), also as a cashier, so promote it as above if you want an admin immediately:

```bash
php artisan db:seed
```

### Storage

Product, user, category, and logo uploads are stored on the `public` disk. Link it once:

```bash
php artisan storage:link
```

### Running Locally

```bash
# App, queue worker, logs, and Vite together
composer dev
```

Or run the pieces separately:

```bash
php artisan serve
npm run dev
```

### Tests

```bash
composer test
# or
php artisan test
```

Tests run against an in-memory SQLite database (see `phpunit.xml`).

## Usage

1. Sign in and, if you are an admin, land on `/admin`; cashiers are redirected to `/pos`.
2. Set up product types, categories, suppliers, and products in the admin panel.
3. Record incoming stock from **Record Stock** (`/admin/stock-movements/create`).
4. At the POS, add products to the cart, pick a payment method (cash, card, insurance), and check out.
5. Review sales and stock history under **Sales History** and **Inventory Ledger**.

## Project Structure

```
app/
├── Enums/                 # BaseUnit, PaymentMethod, StockMovementReason, UserRole
├── Http/
│   ├── Controllers/
│   │   ├── Admin/         # Dashboard, products, catalogue, stock, sales, users, settings
│   │   ├── Auth/          # Breeze authentication controllers
│   │   └── Cashier/       # POS, session cart, transactional checkout
│   └── Middleware/        # EnsureIsAdmin (`admin` alias)
├── Models/                # Product, Category, Supplier, Sale, SaleItem, StockMovement, …
└── Scopes/                # ProductScope (search / stock / expiry filters)

database/
├── migrations/            # Schema for products, sales, ledger, settings, roles
└── seeders/               # Demo seeding

resources/
├── views/admin/           # Back-office screens
├── views/cashier/pos      # POS screen and receipt
└── layouts/               # Admin, POS, app, and guest layouts

routes/
├── web.php                # Admin + POS routes
└── auth.php               # Breeze auth routes
```

### Data Model (essentials)

- `Product` belongs to `ProductType` and `Category`, and has many `Supplier`s.
- `Sale` has many `SaleItem`s and belongs to a cashier (`User`).
- `StockMovement` is the append-only inventory ledger, optionally linked to a `Sale` or `Supplier`; each row records direction via `StockMovementReason`.
- `SiteSetting` is a cached key/value store used for the site name, logo, and support email.

## Roadmap / Possible Future Improvements

### Reliability & correctness
- **Checkout concurrency** — `StockInController` locks product rows with `lockForUpdate()`, but `CheckoutController` does not. Add row locking and re-check stock inside the transaction to prevent overselling during simultaneous checkouts.
- **Server-side cart validation** — `CartController@add` trusts `qty` and the stored session price. Validate positive quantities, active products, and available stock, and re-read the current price at checkout rather than using the price captured when the item was added.
- **Sale number collisions** — the `POS-YYYYMMDD-XXXX` suffix is random; handle unique-constraint failures with a retry or a per-day sequence.
- **Atomic error handling in stock entry** — returning a redirect from inside the `DB::transaction` closure works but bypasses validation exceptions; prefer throwing a validation exception so the transaction rolls back explicitly.
- **Snapshot sale data** — `sale_items.product_id` becomes `NULL` when a product is deleted, losing history. Store the product name/unit/price at sale time, or soft-delete products instead.
- **Automated tests** — only the default Breeze auth/profile tests exist. Add feature tests for checkout, stock in/out, role middleware, product filtering, and category circular-reference prevention.

### Security & access control
- **Form Requests and Policies** — move inline `$request->validate()` calls into Form Requests and add policies for products, sales, and users instead of relying only on the `admin` middleware.
- **Close public registration** — this is an internal business app; make accounts invite-only or admin-created, and enable `MustVerifyEmail` if self-registration stays.
- **Rate limiting** — throttle login, checkout, and cart endpoints; add activity/audit logging for admin actions.
- **Configurable currency** — the POS hardcodes `$`; move currency symbol/locale into `SiteSetting` or config.

### Inventory & catalogue
- **Batch/lot and FEFO tracking** — track expiry per batch rather than per product, and sell first-expiring stock first.
- **Low-stock and expiry alerts** — scheduled queue jobs that email or notify admins; configurable thresholds instead of the hardcoded `<= 5`.
- **Stocktake/adjustment workflow** — a dedicated physical-count flow instead of manual adjustment movements.
- **Multi-location support** — branches/warehouses, stock transfers, and per-location ledgers.
- **Database indexes** — add indexes on `stock_movements(product_id, created_at)`, `sales(created_at, cashier_id)`, and the product filter columns to keep dashboards and ledgers fast as data grows.

### POS & payments
- **Richer payments** — cash tendered/change calculation, split payments, discounts, tax, refunds/voids with reversing stock movements, and payment reference capture.
- **Barcode scanning** — USB/keyboard-wedge scanner support and a quick-add input.
- **Receipt options** — configurable receipt header/footer, logo, and direct thermal-printer/ESC-POS integration.
- **Offline-tolerant POS** — service worker/PWA or queued checkout retries for unreliable connections.
- **Keyboard shortcuts and accessibility** — faster cashier workflows and screen-reader/keyboard support.

### Reporting & operations
- **Exports and Z-reports** — CSV/PDF sales and stock exports, end-of-day cashier summaries, and tax reports.
- **Stored profit** — persist `unit_cost` on `sale_items` at checkout so profit reporting is a single `SUM()` instead of loading `chunk()`ed models.
- **Dashboard charts** — revenue and top-product trends over time.
- **Notification preferences** — let admins choose which alerts they receive and where.

### UX & housekeeping
- **Image lifecycle** — `ProductController@destroy` does not delete the product image, and uploads are not resized/thumbnailed; add cleanup, thumbnails, and image validation limits shared with categories/users.
- **Consistent flash/error UI** — unify success and validation feedback across admin screens.
- **Localization** — externalize strings and support multiple languages/date formats.
- **API layer** — a JSON API for a future mobile app or external integrations, reusing the same services/policies.

## Notes

- Stock is decremented on checkout and adjusted by the ledger; the POS blocks checkout for inactive, expired, or insufficiently stocked products.
- Stock movements are intentionally not editable or deletable to preserve an audit trail.
- Estimated profit looks up the matching stock movement's `unit_cost` for each sale item; it falls back to `0` when no cost is recorded.
- The app defaults to SQLite. To use MySQL/PostgreSQL, update `DB_*` values in `.env` and rerun migrations.

## License

This project is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
