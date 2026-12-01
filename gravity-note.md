# Gravity Note — ITEC 85 Inventory System Codebase Guide

> **System:** Cavite State University (CvSU) Inventory Management System  
> **Stack:** HTML5 / PHP 8+ (vanilla) · Vanilla ES6+ JavaScript · Custom CSS · SQLite via PHP PDO

---

## 1. High-Level Overview & Architecture

The **ITEC 85 Inventory System** is a browser-based campus equipment and supply management application built without external frontend frameworks, build pipelines, or Composer/npm dependencies. It consists of three core code layers backed by an embedded SQLite database:

| Layer | File | Responsibility |
| --- | --- | --- |
| **Document Shell & Security Headers** | [`index.php`](index.php) | Emits HTTP security headers and renders the two top-level views (`#login-view` and `#app-view`), plus `#modal-root` and `#toast-stack`. Contains no database or business logic. |
| **Client Application (SPA)** | [`assets/js/app.js`](assets/js/app.js) | Manages in-memory state (`appState`), client-side routing, DOM rendering for 10 views, inline SVG icon hydration (`ICONS`), modals, CSV export, and `fetch()` calls to `api.php`. |
| **Styling & Responsive Layout** | [`assets/css/styles.css`](assets/css/styles.css) | Defines CSS custom properties (`:root`), layout grids, cards, tables, modals, toasts, and responsive breakpoints (`1180px`, `900px`, `640px`). |
| **REST-like JSON API & DB Layer** | [`api.php`](api.php) | Manages PHP sessions, CSRF validation, role-based authorization, input/image validation, SQLite schema/migrations/seeding, and all read/write endpoints (`api.php?route=...`). |
| **Database** | [`database/inventory.sqlite`](database/inventory.sqlite) | Persistent SQLite database (overridable via `INVENTORY_DB_PATH`). |

---

## 2. How the Application Works (End-to-End Flow)

### Startup & Authentication Flow
1. The browser loads [`index.php`](index.php), which sets HTTP security headers, renders both `#login-view` (visible) and `#app-view` (`.hidden`), and loads [`assets/css/styles.css`](assets/css/styles.css) and [`assets/js/app.js`](assets/js/app.js).
2. On `DOMContentLoaded`, `app.js`:
   - Calls `hydrateIcons(document)` to inject inline SVG strings from `ICONS` into every `[data-icon]` element.
   - Requests `GET api.php?route=session` to receive the session's `csrfToken` and check whether `$_SESSION["authenticated"]` is active.
   - **If authenticated:** Stores `userId`, `role`, and `userName` in `appState`, calls `hydrateFromApi()` (`GET api.php?route=bootstrap`) to replace initial fallback arrays with live database rows, and invokes `enterApp()` to reveal `#app-view` and render the sidebar, topbar, and dashboard.
   - **If unauthenticated:** Requests `GET api.php?route=setup-status`. If `setupRequired` is `true` (no active administrator with a password exists), reveals the **"Set up the first administrator"** button (`#show-setup-btn`) on the login card.

### Request & Mutation Lifecycle
Every write action follows a strict server-authoritative loop:
1. User submits a form or triggers an action (e.g., save product, adjust stock, approve transaction, delete user).
2. `apiFetch(url, options)` attaches `credentials: 'same-origin'` and, for `POST` requests, the `X-CSRF-Token` header from `appState.csrfToken`.
3. `api.php` validates session state, active user status, CSRF token, role permissions, JSON structure, and field constraints, then executes the SQLite transaction.
4. On HTTP 200, `app.js` calls `hydrateFromApi()` to synchronize `appState` with the database, re-renders the sidebar, topbar, and current page, and displays a toast notification via `showToast()`.

---

## 3. Core Features & What the System Does

### 3.1 First-Time Administrator Setup
- Controlled by `GET api.php?route=setup-status` and `POST api.php?route=setup-admin`.
- Requires the server environment variable `INVENTORY_SETUP_KEY` to be set (otherwise `setup-admin` returns HTTP `503`).
- Validates the setup key in constant time (`hash_equals`), requires a valid email and a password of **12–200 characters**, and runs inside a `BEGIN IMMEDIATE` transaction.
- Either promotes/activates an existing migrated user row matching the email or inserts a new `Administrator` row, rotates the session ID and CSRF token, and signs the administrator in immediately.
- Once at least one active `Administrator` has a non-empty `password_hash`, `setup-status` returns `setupRequired: false` and `setup-admin` rejects further calls with HTTP `409`.

### 3.2 Role-Based Access Control (5 Roles)
Permissions are enforced server-side in `api.php` (`$permissions`) and mirrored in the UI (`getVisibleNavItems()`, `hasRole()`):

| Capability | Administrator | Inventory Staff | Custodian / Lab Technician | Viewer |
| --- | :---: | :---: | :---: | :---: |
| View Dashboard, Inventory, Transactions, Categories, Reports | Yes | Yes | Yes | Yes |
| Export Inventory CSV | Yes | Yes | Yes | Yes |
| Record Stock In / Stock Out & Quick Adjust | Yes | Yes | Yes | No |
| Create / Edit / Delete / Bulk Delete Products | Yes | Yes | No | No |
| Create Categories | Yes | Yes | No | No |
| Approve `Pending` Transactions | Yes | No | No | No |
| View & Manage Users (`User Management`) | Yes | No | No | No |
| Edit System Settings (`Settings`) | Yes | No | No | No |

### 3.3 Dashboard (`renderDashboard`)
- **KPI Summary Cards:** Displays `Total Products`, `Available Stocks` (sum of all product `quantity` values), `Low Stock Items` (`quantity < minLevel`), and `Total Transactions`.
  - *Note:* Footer trend indicators (e.g., `12 + productCountDelta`, `8.2%`, `18 + transactionCountDelta`) and the date-range cycler (`Nov 1 – Nov 17, 2026`, `Oct 1 – Oct 31, 2026`, `Q4 2026`) are UI display placeholders rather than date-filtered database queries.
- **Recent Inventory Activities:** Paginated table (6 rows/page) with a filter toggle cycling `All` -> `Stock In` -> `Stock Out`.
- **Low Stock Items Panel:** Respects `settings.autoLowStockAlert`, displays up to 4 items below `minLevel` with proportional progress bars (`quantity / minLevel`), provides one-click restock triggers (`openQuickAdjustModal`) for authorized roles, and links directly to the filtered Inventory view.

### 3.4 Inventory Management & Product CRUD (`renderInventory`, `renderAddProduct`)
- **Filtering & Pagination:** Live search across product `name`, `sku`, and `location`; dropdown filters for category, stock status (`In Stock`, `Low Stock`, `Out of Stock`), and location (using the 11 campus rooms in `LOCATIONS`); configurable page size (`7`, `10`, or `15` rows).
- **Bulk & Row Actions:** Multi-row selection with a bulk-delete bar (iterates `product-delete` per selected ID) and a per-row dropdown (`Quick Stock In`, `Quick Stock Out`, `Edit product`, `Delete`).
- **Add / Edit Product:**
  - Enforces required fields (`name`, `sku`, `category`, `quantity`, `minLevel`, `unit`, `location`) and case-insensitive unique SKUs (`409` on conflict).
  - Supports PNG/JPEG image upload (click or drag-and-drop, max 5 MB) stored as a base64 data URL.
  - **Quantity Integrity:** When creating a product with `quantity > 0`, `api.php` automatically creates a `"Completed"` `"Stock In"` audit record (`reference: "INITIAL-STOCK"`). When editing an existing product, the quantity input is `readonly` in the UI and `api.php` rejects quantity modifications (`400`), forcing all ongoing stock changes through auditable stock transactions.
- **CSV Export (`exportInventoryCSV`):** Generates and downloads `cvsu-inventory-export.csv` from the filtered dataset (or all products from Reports).

### 3.5 Stock Movements, Quick Adjustments & Approval Workflow
- **Stock In / Stock Out Pages (`renderStockMovement` -> `transaction-save`):** Allows selecting any product, entering quantity, reference/PO/requisition number, notes, and transaction status (`Completed` or `Pending`), alongside a panel of the 6 most recent logs of that type.
- **Quick Stock Adjust Modal (`openQuickAdjustModal` -> `adjust-stock`):** Triggered from Inventory rows, Dashboard low-stock cards, or the Topbar notification popover; immediately executes a `"Completed"` Stock In/Out adjustment.
- **Approval Policy Enforcement:** When `settings.requireApprovalStockOut` is `true`, the UI defaults Stock Out status to `Pending` and `api.php` forces every `Stock Out` submitted via `transaction-save` to `"Pending"`, regardless of the client payload.
- **Transactions Audit Page (`renderTransactionsPage` -> `transaction-approve`):** Full searchable/filterable ledger of all movements. `Administrator` users can click **Approve** on `Pending` entries to atomically apply the stock delta and transition the record to `"Completed"`.

### 3.6 Categories, User Management, Reports & Settings
- **Categories (`renderCategoriesPage`):** Card grid displaying category prefix code, description, product count, and total stock units, with a **"View items"** shortcut to filtered Inventory and a creation modal (`category-save`).
- **User Management (`renderUsersPage`):** Admin-only table listing staff name, email, department, role, status, and `lastActive`. Admins can create new active accounts (`user-save`, minimum 12-character password) and remove other accounts (`user-delete` with confirmation). Self-deletion and deletion of the last active administrator are blocked (`409`).
- **Reports (`renderReportsPage`):** Horizontal bar chart of stock units across the first 6 categories, an Audit Snapshot card (Active SKUs, Total Stock Units, Items Below Minimum, Pending Approvals), and CSV export.
- **Settings (`renderSettingsPage`):** Admin-only form persisting `campusName`, `defaultMinStock`, `autoLowStockAlert`, and `requireApprovalStockOut` via `settings-save`.

### 3.7 Global Search & Notification Bell
- **Command Palette (`openCommandPalette`):** Opened via the topbar search button or `Cmd+K` / `Ctrl+K`. Searches visible navigation pages and matching products (up to 6 results by name, SKU, or location).
- **Low-Stock Notification Popover (`renderNotificationsPopover`):** Shows an amber indicator dot (`#notif-dot`) when `autoLowStockAlert` is enabled and low-stock items exist; clicking opens up to 5 low-stock alerts with quick-restock actions.

---

## 4. Database Integration (`api.php` & SQLite)

### Connection & Configuration
- **Path Resolution:** Uses `getenv("INVENTORY_DB_PATH")` if set; otherwise defaults to `database/inventory.sqlite`. Automatically creates the parent directory with mode `0700` if needed.
- **PDO Settings:**
  - `PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION`
  - `PRAGMA foreign_keys = ON`
- **Startup Guardrails:** Verifies both `PDO` class existence and the `sqlite` PDO driver, returning HTTP `500` JSON errors if missing.

### Schema (7 Tables)

| Table | Columns & Constraints | Purpose |
| --- | --- | --- |
| `categories` | `id TEXT PRIMARY KEY`, `name TEXT NOT NULL UNIQUE`, `code TEXT NOT NULL`, `description TEXT` | Standardized equipment/supply groups. |
| `products` | `id TEXT PRIMARY KEY`, `name TEXT NOT NULL`, `sku TEXT NOT NULL UNIQUE`, `category TEXT NOT NULL`, `description TEXT`, `quantity INTEGER NOT NULL DEFAULT 0`, `min_level INTEGER NOT NULL DEFAULT 0`, `unit TEXT NOT NULL`, `location TEXT NOT NULL`, `image TEXT`, `icon TEXT`, `updated TEXT` | Inventory items, thresholds, locations, and optional base64 PNG/JPEG image. |
| `transactions` | `id TEXT PRIMARY KEY`, `product_id TEXT`, `item_name TEXT`, `sku TEXT`, `icon TEXT`, `type TEXT`, `qty INTEGER`, `date TEXT`, `status TEXT`, `reference TEXT`, `note TEXT` | Immutable-style audit trail storing denormalized item snapshots (`item_name`, `sku`, `icon`) so history remains readable if a product changes or is deleted. |
| `users` | `id TEXT PRIMARY KEY`, `name TEXT`, `email TEXT UNIQUE`, `role TEXT`, `department TEXT`, `status TEXT`, `last_active TEXT`, `password_hash TEXT` | Staff accounts, roles, account status, and password hashes. |
| `settings` | `key TEXT PRIMARY KEY`, `value TEXT` | Key-value store for campus preferences (`true`/`false` booleans serialized as text). |
| `app_meta` | `key TEXT PRIMARY KEY`, `value TEXT` | Migration markers (currently tracks `default_password_removed`). |
| `login_attempts` | `ip_hash TEXT NOT NULL`, `email TEXT NOT NULL`, `attempts INTEGER NOT NULL DEFAULT 0`, `first_attempt INTEGER NOT NULL`, `locked_until INTEGER NOT NULL DEFAULT 0`, `PRIMARY KEY (ip_hash, email)` | Per-IP-hash and email brute-force rate-limiting state. |

### Migrations, Seeding & Atomicity
- **Column Migration:** Inspects `PRAGMA table_info(users)` and executes `ALTER TABLE users ADD COLUMN password_hash TEXT` if missing.
- **Legacy Security Migration:** Runs once (guarded by `app_meta.key = 'default_password_removed'`). Clears `password_hash = NULL` and sets `status = 'Inactive'` on legacy demo accounts `u1`–`u5` so no default credentials remain usable.
- **Initial Seeding:** When `SELECT COUNT(*) FROM categories` is `0`, inserts 7 categories, 17 products, 5 inactive demo user rows (`password_hash = NULL`), and 3 sample transactions. (Note: `app.js` also defines `INITIAL_*` fallback arrays that are overwritten on `bootstrap`.)
- **Transactional Integrity:**
  - `setup-admin` and `user-delete` use `BEGIN IMMEDIATE` to prevent race conditions during initial admin creation or final-admin deletion.
  - `product-save`, `adjust-stock`, `transaction-save`, and `transaction-approve` wrap balance updates and audit inserts in `PDO::beginTransaction()` / `commit()`.
  - Stock deductions execute conditional atomic updates (`UPDATE products SET quantity=quantity+?, updated=? WHERE id=? AND quantity+? >= 0`) and require `rowCount() === 1`, preventing negative stock under concurrent requests.
  - `transaction-approve` returns idempotent success if already `"Completed"` and uses `UPDATE transactions SET status='Completed' WHERE id=? AND status='Pending'` (`rowCount() === 1`) so duplicate approval requests cannot double-apply stock changes.
  - Any unhandled `Throwable` inside the API handler rolls back an active PDO transaction, logs via `error_log()`, and returns a generic HTTP `500` error (`"The request could not be completed"`).

---

## 5. Security Architecture

### 5.1 Authentication, Passwords & Rate Limiting
- **No Hardcoded Credentials:** Passwords are never prefilled or embedded in source. First-admin creation is gated by the server-side `INVENTORY_SETUP_KEY`.
- **Password Hashing & Policy:** Passwords must be 12–200 characters and are hashed with `password_hash($password, PASSWORD_DEFAULT)` and verified with `password_verify()`.
- **Active Account Enforcement:** `login` rejects rows where `status === 'Inactive'` or `password_hash` is empty. On every subsequent authenticated request, `api.php` re-queries `users` by `$_SESSION["user_id"]` to verify the account still exists and remains `"Active"`, immediately invalidating sessions of removed or deactivated users.
- **Sign-In Throttling:** Failed logins increment `login_attempts` keyed by `(sha256(REMOTE_ADDR), lower(email))`. Five failures within 15 minutes (`900` seconds) lock that pair for 15 minutes (`429 Too Many Requests`). Successful login clears the row.

### 5.2 Session Hardening & CSRF Protection
- **PHP Session Flags:**
  - `session.use_strict_mode = 1` (prevents session fixation)
  - `session.use_only_cookies = 1`, `session.use_trans_sid = 0` (no URL session IDs)
  - `session.cookie_httponly = 1`, `session.cookie_samesite = Strict`
  - `secure => $isHttps` (when `$_SERVER["HTTPS"]` is non-empty and not `"off"`)
  - `session.gc_maxlifetime = 1800` + explicit 30-minute idle check against `$_SESSION["last_activity"]`
- **Session ID & Token Rotation:** `session_regenerate_id(true)` and `createCsrfToken()` (32 random bytes via `random_bytes(32)`) execute on login, first-admin setup, and idle/invalid session resets.
- **CSRF Gate:** Every `POST` request (including `login`, `setup-admin`, and `logout`) must provide a matching `X-CSRF-Token` header verified via `hash_equals()`.

### 5.3 Input, Upload & Output Protections
- **SQL Injection:** All user-supplied values use parameterized PDO prepared statements (`?` placeholders).
- **Strict Payload Validation:** `requestBody()` enforces `Content-Type: application/json` (`415`) and `JSON_THROW_ON_ERROR` (`400`). Helper functions (`requiredText`, `optionalText`, `positiveInt`) enforce types, trimmed non-empty strings, max lengths, valid emails (`FILTER_VALIDATE_EMAIL`), allowed enums (roles, transaction types/statuses, icon names), and integer bounds.
- **Image Upload Verification (`validImage`):** Rejects payloads over 7 MB text / 5 MB decoded bytes, enforces `data:image/(png|jpeg);base64,...`, decodes strictly, and confirms actual binary image headers via `getimagesizefromstring()` matching the declared MIME type.
- **XSS & Spreadsheet Formula Protection:**
  - `app.js` sanitizes dynamic strings with `escapeHtml()` before template interpolation.
  - `exportInventoryCSV()` prefixes cell values beginning with `=`, `+`, `-`, `@`, `\t`, or `\r` with `'` before quoting to prevent CSV formula injection in Excel/Sheets.
- **HTTP Security Headers:** Both `index.php` and `api.php` send `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`, and a strict `Content-Security-Policy` (`default-src 'self'`, `script-src 'self'`, `img-src 'self' data:`, `base-uri 'none'`, `frame-ancestors 'none'`, `form-action 'self'`). `index.php` also sets `Permissions-Policy: camera=(), microphone=(), geolocation=()` and `Strict-Transport-Security` over HTTPS; `api.php` sets `Cache-Control: no-store`.
- **Least-Privilege Data Exposure:** `bootstrap` returns `users` only when `$_SESSION["role"] === "Administrator"` (empty array otherwise).

### 5.4 Known Boundaries & Prototype Limitations
- **Account Recovery & Management Gaps:** Password reset, self-service password changes, and account editing/reactivation are not implemented (the Forgot Password link shows a toast directing users to an administrator).
- **No Actor Audit Trail:** `transactions` does not record which user ID created or approved each transaction.
- **No Category Deletion / Product FK Cascade:** There is no route to delete categories or edit/delete transactions, and `products.category` stores the category name string rather than a foreign key ID. Deleting a product leaves historical `transactions` rows intact by design.
- **Image Storage Growth:** Base64 data URLs are stored directly in `products.image` inside SQLite rather than on object/file storage.
- **Deployment Assumptions:** PHP's built-in server is for local development only. Production requires HTTPS termination, reverse-proxy forwarding configured so PHP detects HTTPS accurately (currently `$isHttps` checks only `$_SERVER["HTTPS"]`, not `X-Forwarded-Proto`), database backup/retention procedures, and removing `INVENTORY_SETUP_KEY` after initial setup.
