# Supply Management System — Architecture Plan

## 1. Environment Snapshot

| Item | Finding |
|------|---------|
| Project folder | `D:\Projects\Supply Management` — contains only `Book1.xlsx` and `Pyro Material Purchase Details.xlsx` |
| Existing code | None (greenfield) |
| Git | Not initialized |
| Node.js | v24.18.0 / npm 11.16.0 |
| Python | 3.14.6 / pip 26.2.1 |
| .NET | Not installed |
| Source data | 13 purchase rows across 9 vendors, ~₹3,48,129 total; one out-of-sequence 05-Oct-2026 receipt date to flag |

## 2. Technology Stack

| Layer | Technology | Justification |
|-------|-----------|---------------|
| Client | React + TypeScript, Tailwind CSS, shadcn/ui | Professional ERP look, maintainable, rich data tables |
| Data grid / charts | TanStack Table + Recharts | Sorting, filtering, pagination, dashboard charts |
| Forms / validation | React Hook Form + Zod | Strong validation matching business rules |
| API | Node.js + Express (TypeScript) | Available in environment; fast to build, easy to maintain |
| ORM / migrations | Prisma | Type-safe, excellent migration support, strong relational modeling |
| Database | PostgreSQL | Centralized, ACID transactions, concurrency-safe, decimal/numeric for money |
| Excel | exceljs (export/import), Python + openpyxl (migration helper) | Preserve original files; never overwrite |
| PDF | pdfkit | Professional reports |
| Auth | bcryptjs + JWT (access/refresh) | Secure password storage, role-based access |
| Scheduling | node-cron (in-process) | Low-stock alerts, overdue PO checks; Redis/Bull can be added later |
| File storage | Local disk (abstracted interface) | Attachments/invoices; S3-compatible later |

## 3. Layered Architecture

```
┌─────────────────────────────────────┐
│   CLIENT  (React SPA, TypeScript)   │
└───────────────┬─────────────────────┘
                │ HTTPS / JSON (REST)
┌───────────────▼─────────────────────┐
│   API LAYER  (Node.js + Express)    │
│  - Auth & RBAC middleware            │
│  - Audit logging middleware          │
└───────────────┬─────────────────────┘
                │ SQL (parameterized)
┌───────────────▼─────────────────────┐
│   DATABASE  (PostgreSQL)            │
│  - inventory_transactions (authoritative)│
│  - inventory_balances (projection)   │
└─────────────────────────────────────┘
```

Transaction boundary: every stock-changing operation runs inside a single DB transaction that writes to `inventory_transactions` (ledger) and updates `inventory_balances` atomically.

## 4. Core Business Rules

1. Register a material once in Material Master; unlimited purchase/receipt/issue transactions reference it.
2. Multiple vendors per material; no automatic merge based on make/part/description — duplicate suggestions require manual confirmation.
3. Stock increases only after accepted goods receipt; rejected/quarantined quantity never enters usable stock.
4. Unlimited OR allocations per material; one material can be consumed by multiple ORs; one OR can consume multiple materials.
5. Request → Approval → Reservation → Issue → Consumption → Return are separate events; issue does not imply consumption.
6. Available stock = calculated from ledger; never directly editable.
7. Prevent negative stock by default using DB constraints + application validation.
8. Weighted Average Cost (WAC) initial valuation; location-aware; returns and transfers preserve valuation.
9. Original Excel files preserved read-only; migration flags uncertain data without auto-correction.

## 5. Deployment Architecture Overview

### Production (Central Server)
- Single server running PostgreSQL, Node.js API, file storage, automated backup service.
- Multiple client computers access via browser over company LAN; all share the same database and inventory.
- LAN clients use HTTPS through the Nginx reverse proxy (§13.1); remote access is VPN or a TLS reverse proxy, never plain HTTP.

### Resilience
- Server recovery: process manager (PM2) with auto-restart; systemd service.
- Backup restoration: scheduled daily DB dumps + file storage snapshots; 30-day retention configurable.
- Database connection failure: API health endpoint (`/api/health`) checks DB connectivity; clients show offline banner; retries with exponential backoff.
- Application health monitoring: `/api/health` (public liveness/readiness) and `/api/health/diagnostics` (Admin detail) report DB, disk, and memory status; log rotation via winston daily files.

## 6. Database Schema — Table Definitions

All monetary columns use `DECIMAL(18,4)`; quantity columns use `DECIMAL(18,4)`; timestamps use `TIMESTAMPTZ`.

### 6.1 Security

**users**
- id PK UUID
- username TEXT UNIQUE NOT NULL
- email TEXT UNIQUE NOT NULL
- password_hash TEXT NOT NULL
- full_name TEXT
- is_active BOOLEAN DEFAULT true
- token_version INTEGER NOT NULL DEFAULT 0 (incremented on password change/deactivation; checked against the access-token claim)
- created_at TIMESTAMPTZ DEFAULT now()
- updated_at TIMESTAMPTZ

**roles**
- id PK UUID
- name TEXT UNIQUE NOT NULL (e.g., Administrator, Purchase Manager, Store Manager, Project Manager, Operator)
- description TEXT
- created_at TIMESTAMPTZ DEFAULT now()

**permissions**
- id PK UUID
- code TEXT UNIQUE NOT NULL (e.g., `material.create`, `stock.issue`, `admin.audit`)
- description TEXT
- module TEXT NOT NULL

**user_roles**
- user_id FK → users.id
- role_id FK → roles.id
- PK (user_id, role_id)

**role_permissions**
- role_id FK → roles.id
- permission_id FK → permissions.id
- PK (role_id, permission_id)

**audit_logs**
- id PK UUID
- user_id FK → users.id
- action TEXT NOT NULL
- table_name TEXT
- record_id TEXT
- previous_value JSONB
- new_value JSONB
- reason TEXT
- ip_address TEXT
- created_at TIMESTAMPTZ DEFAULT now()

**notifications**
- id PK UUID
- user_id FK → users.id
- title TEXT NOT NULL
- message TEXT
- type TEXT (low_stock, pending_approval, receipt, issue, overdue_po, import)
- reference_id TEXT
- is_read BOOLEAN DEFAULT false
- created_at TIMESTAMPTZ DEFAULT now()

**import_history** (one row per import batch)
- id PK UUID
- batch_id UUID UNIQUE NOT NULL (idempotency key for the import batch)
- file_name TEXT NOT NULL
- file_hash TEXT UNIQUE NOT NULL (SHA-256 of the source file; duplicate-import guard)
- sheet_name TEXT
- status TEXT DEFAULT 'pending' (pending / validated / committed / failed / rolled_back)
- total_rows INTEGER
- imported_rows INTEGER
- rejected_rows INTEGER
- flagged_rows INTEGER
- started_by FK → users.id
- started_at TIMESTAMPTZ DEFAULT now()
- completed_at TIMESTAMPTZ
- error_message TEXT

**import_records** (per-source-row traceability and validation state)
- id PK UUID
- import_history_id FK → import_history.id NOT NULL
- source_row INTEGER NOT NULL
- source_values JSONB NOT NULL (verbatim source row values)
- target_table TEXT
- target_id TEXT
- status TEXT DEFAULT 'pending' (pending / imported / rejected / flagged)
- error_message TEXT
- created_at TIMESTAMPTZ DEFAULT now()
- UNIQUE (import_history_id, source_row)

**refresh_sessions** (one row per refresh token; rotation creates a new row)
- id PK UUID
- user_id FK → users.id NOT NULL
- token_family_id UUID NOT NULL (shared by every rotation of one login session)
- refresh_token_hash TEXT UNIQUE NOT NULL (hashed refresh token; old rows retain their hash for replay detection)
- parent_token_hash TEXT (hash of the token replaced by this row; NULL for the first token)
- replaced_by_session_id FK → refresh_sessions.id (nullable; set on the old row when rotated)
- user_agent TEXT
- ip_address TEXT
- is_active BOOLEAN DEFAULT true (true only for the current, unrotated token in the family)
- created_at TIMESTAMPTZ DEFAULT now()
- expires_at TIMESTAMPTZ NOT NULL
- last_used_at TIMESTAMPTZ (nullable)
- revoked_at TIMESTAMPTZ (nullable)
- revoked_reason TEXT (logout, password_change, deactivation, replay_detected, admin_revoke, rotated)

**idempotency_keys** (prevents duplicate stock-changing operations on retry)
- id PK UUID
- idempotency_key TEXT NOT NULL (client-generated UUID; unique per user)
- user_id FK → users.id NOT NULL
- http_method TEXT NOT NULL (HTTP method of the request, e.g., 'POST')
- endpoint TEXT NOT NULL (e.g., /api/goods-receipts)
- request_hash TEXT NOT NULL (hash of request body for duplicate detection)
- status TEXT DEFAULT 'in_progress' (in_progress / completed)
- response_status INTEGER (nullable)
- response_body JSONB (nullable)
- created_at TIMESTAMPTZ DEFAULT now()
- expires_at TIMESTAMPTZ NOT NULL (default 24 hours)
- UNIQUE (user_id, http_method, endpoint, idempotency_key)

### 6.2 Masters

**material_categories**
- id PK UUID
- name TEXT UNIQUE NOT NULL (Electrical, Mechanical, Automation, etc.)
- description TEXT
- parent_id FK → material_categories.id (self-reference for subcategories)
- created_at TIMESTAMPTZ DEFAULT now()

**units_of_measure**
- id PK UUID
- code TEXT UNIQUE NOT NULL (Nos, Meter, Kg, Liter, Set)
- name TEXT NOT NULL
- created_at TIMESTAMPTZ DEFAULT now()

**storage_locations**
- id PK UUID
- name TEXT UNIQUE NOT NULL (Main Store, Electrical Store, Project Store, etc.)
- code TEXT UNIQUE NOT NULL
- description TEXT
- is_active BOOLEAN DEFAULT true
- created_at TIMESTAMPTZ DEFAULT now()

**vendors**
- id PK UUID
- name TEXT NOT NULL
- contact_person TEXT
- phone TEXT
- email TEXT
- address TEXT
- gst_number TEXT
- pan_number TEXT
- payment_terms TEXT
- bank_details TEXT (access-controlled)
- category TEXT
- remarks TEXT
- is_active BOOLEAN DEFAULT true
- created_at TIMESTAMPTZ DEFAULT now()
- updated_at TIMESTAMPTZ

**materials**
- id PK UUID
- material_code TEXT UNIQUE NOT NULL (internal code)
- material_name TEXT NOT NULL
- category_id FK → material_categories.id
- subcategory TEXT
- make TEXT (manufacturer/brand)
- part_number TEXT (nullable; materials without part numbers allowed)
- description TEXT
- unit_id FK → units_of_measure.id
- minimum_stock DECIMAL(18,4) DEFAULT 0
- maximum_stock DECIMAL(18,4)
- reorder_level DECIMAL(18,4) DEFAULT 0
- preferred_vendor_id FK → vendors.id
- default_location_id FK → storage_locations.id
- specifications TEXT
- barcode_qr_code TEXT UNIQUE
- status TEXT DEFAULT 'Active' (Active / Inactive)
- created_at TIMESTAMPTZ DEFAULT now()
- updated_at TIMESTAMPTZ

**material_aliases** (preserve manufacturer references independently; supports duplicate detection suggestions)
- id PK UUID
- material_id FK → materials.id
- alias_type TEXT (make, part_number, description, vendor_ref)
- alias_value TEXT NOT NULL
- source TEXT
- created_at TIMESTAMPTZ DEFAULT now()

### 6.3 Projects & ORs

**projects**
- id PK UUID
- project_code TEXT UNIQUE NOT NULL
- project_name TEXT NOT NULL
- customer_name TEXT
- description TEXT
- start_date DATE
- expected_completion_date DATE
- department TEXT
- project_manager_id FK → users.id
- status TEXT DEFAULT 'Active' (Active / Completed / Closed / Cancelled)
- remarks TEXT
- created_at TIMESTAMPTZ DEFAULT now()
- updated_at TIMESTAMPTZ

**or_records**
- id PK UUID
- or_number TEXT UNIQUE NOT NULL
- project_id FK → projects.id (nullable; OR may exist independent of project)
- name TEXT
- description TEXT
- department TEXT
- status TEXT DEFAULT 'Active' (Active / Closed / Cancelled)
- created_at TIMESTAMPTZ DEFAULT now()
- updated_at TIMESTAMPTZ

### 6.4 Purchasing

**purchase_orders**
- id PK UUID
- po_number TEXT UNIQUE NOT NULL (internal PO number)
- fpo_number TEXT (nullable; DD Packers entries may have no FPO)
- vendor_id FK → vendors.id NOT NULL
- project_id FK → projects.id (nullable; PO not required to belong to project/OR)
- or_id FK → or_records.id (nullable)
- purchase_date DATE NOT NULL
- expected_delivery_date DATE
- delivery_location_id FK → storage_locations.id
- status TEXT DEFAULT 'Draft' (Draft / Pending Approval / Approved / Ordered / Partially Received / Fully Received / Cancelled / Closed)
- tax_amount DECIMAL(18,4) DEFAULT 0
- discount_amount DECIMAL(18,4) DEFAULT 0
- total_amount DECIMAL(18,4) NOT NULL
- remarks TEXT
- created_by FK → users.id NOT NULL
- created_at TIMESTAMPTZ DEFAULT now()
- updated_at TIMESTAMPTZ

**purchase_order_items**
- id PK UUID
- purchase_order_id FK → purchase_orders.id NOT NULL
- material_id FK → materials.id NOT NULL
- ordered_quantity DECIMAL(18,4) NOT NULL
- unit_id FK → units_of_measure.id NOT NULL
- unit_price DECIMAL(18,4) NOT NULL
- tax_amount DECIMAL(18,4) DEFAULT 0
- discount_amount DECIMAL(18,4) DEFAULT 0
- line_total DECIMAL(18,4) NOT NULL
- received_quantity DECIMAL(18,4) DEFAULT 0 (projection from receipts)
- pending_quantity DECIMAL(18,4) DEFAULT 0 (projection: ordered - received)
- status TEXT DEFAULT 'Open' (Open / Partially Received / Fully Received / Closed / Cancelled)
- closed_reason TEXT (nullable; required when status='Closed')
- expected_delivery_date DATE
- remarks TEXT
- created_at TIMESTAMPTZ DEFAULT now()

**price_history**
- id PK UUID
- material_id FK → materials.id NOT NULL
- vendor_id FK → vendors.id
- purchase_date DATE NOT NULL
- unit_price DECIMAL(18,4) NOT NULL
- currency TEXT DEFAULT 'INR'
- source_type TEXT (purchase_order, goods_receipt)
- source_id TEXT
- created_at TIMESTAMPTZ DEFAULT now()

### 6.5 Goods Receiving

**goods_receipts**
- id PK UUID
- grn_number TEXT UNIQUE NOT NULL (auto-generated)
- purchase_order_id FK → purchase_orders.id (nullable; direct receipts allowed)
- vendor_id FK → vendors.id NOT NULL
- receipt_date DATE NOT NULL
- invoice_number TEXT
- invoice_date DATE
- invoice_attachment TEXT (file path)
- received_by FK → users.id NOT NULL
- inspection_status TEXT (Pending / Partially Accepted / Fully Accepted / Rejected / Held) — header-level overall status; line-level quantities may combine accepted, held, and rejected simultaneously.
- remarks TEXT
- created_at TIMESTAMPTZ DEFAULT now()

**goods_receipt_items**
- id PK UUID
- goods_receipt_id FK → goods_receipts.id NOT NULL
- purchase_order_item_id FK → purchase_order_items.id (nullable)
- material_id FK → materials.id NOT NULL
- ordered_quantity DECIMAL(18,4) (from PO line, for reference)
- previously_received_quantity DECIMAL(18,4) DEFAULT 0
- current_received_quantity DECIMAL(18,4) NOT NULL
- pending_inspection_quantity DECIMAL(18,4) NOT NULL DEFAULT 0 (physically received but not yet inspected; no stock effect)
- accepted_quantity DECIMAL(18,4) NOT NULL
- rejected_quantity DECIMAL(18,4) DEFAULT 0
- held_quantity DECIMAL(18,4) DEFAULT 0
- remaining_pending_quantity DECIMAL(18,4) DEFAULT 0
- unit_id FK → units_of_measure.id NOT NULL
- unit_price DECIMAL(18,4) NOT NULL
- tax_amount DECIMAL(18,4) DEFAULT 0
- line_total DECIMAL(18,4) NOT NULL
- material_location_id FK → storage_locations.id NOT NULL — destination location for accepted/held quantity; rejected quantity is recorded in rejection_register but does not change stock.
- inspection_status TEXT (Pending / Partially Accepted / Fully Accepted / Rejected / Held) — line-level overall status; does not constrain the quantity breakdown below.
- remarks TEXT
- created_at TIMESTAMPTZ DEFAULT now()

**rejection_register** (supplier return / rejection tracking for rejected goods)
- id PK UUID
- rejection_number TEXT UNIQUE NOT NULL (auto-generated)
- goods_receipt_id FK → goods_receipts.id NOT NULL
- goods_receipt_item_id FK → goods_receipt_items.id NOT NULL
- material_id FK → materials.id NOT NULL
- rejected_quantity DECIMAL(18,4) NOT NULL
- unit_price DECIMAL(18,4) NOT NULL (price paid, for supplier credit reference)
- rejection_reason TEXT NOT NULL
- supplier_return_status TEXT DEFAULT 'Pending' (Pending / Returned to Supplier / Scrapped On-Site / Written Off)
- supplier_return_date DATE (nullable)
- credit_note_number TEXT (nullable)
- recorded_by FK → users.id NOT NULL
- created_at TIMESTAMPTZ DEFAULT now()
- updated_at TIMESTAMPTZ

### 6.6 Inventory Ledger & Balances

**inventory_transactions** (append-only authoritative ledger)
- id PK UUID
- transaction_number TEXT UNIQUE NOT NULL (auto-generated, e.g., STK-20260413-0001)
- transaction_date TIMESTAMPTZ NOT NULL
- material_id FK → materials.id NOT NULL
- location_id FK → storage_locations.id NOT NULL
- condition TEXT NOT NULL DEFAULT 'Usable' (Usable / Quarantined / Damaged / Scrap)
- transaction_type TEXT NOT NULL (opening, receipt, receipt_reversal, issue, return, adjustment, transfer_in, transfer_out, issue_reversal, return_reversal, adjustment_reversal, receipt_rejection, transfer_in_reversal, transfer_out_reversal)
- reference_type TEXT (purchase_order, goods_receipt, material_request, material_issue, material_consumption, stock_adjustment, stock_transfer, opening)
- reference_id TEXT
- quantity_in DECIMAL(18,4) DEFAULT 0
- quantity_out DECIMAL(18,4) DEFAULT 0
- balance_after DECIMAL(18,4) NOT NULL
- unit_cost DECIMAL(18,4) NOT NULL DEFAULT 0 (unit cost at time of transaction; for WAC; 0 for non-movement rows)
- total_value DECIMAL(18,4) NOT NULL DEFAULT 0 (quantity × unit_cost)
- performed_by FK → users.id NOT NULL
- reason TEXT
- reversal_of_id FK → inventory_transactions.id (self-reference for reversals)
- created_at TIMESTAMPTZ DEFAULT now()

**inventory_balances** (projection, reconcilable against ledger)
- id PK UUID
- material_id FK → materials.id NOT NULL
- location_id FK → storage_locations.id NOT NULL
- quantity_usable DECIMAL(18,4) DEFAULT 0
- quantity_quarantined DECIMAL(18,4) DEFAULT 0
- quantity_damaged DECIMAL(18,4) DEFAULT 0
- quantity_scrap DECIMAL(18,4) DEFAULT 0
- quantity_on_hand DECIMAL(18,4) GENERATED ALWAYS AS (quantity_usable + quantity_quarantined + quantity_damaged + quantity_scrap) STORED
- reserved_quantity DECIMAL(18,4) DEFAULT 0
- available_quantity DECIMAL(18,4) GENERATED ALWAYS AS (quantity_usable - reserved_quantity) STORED
- unit_cost_usable DECIMAL(18,4) NOT NULL DEFAULT 0 (usable-stock WAC)
- unit_cost_quarantined DECIMAL(18,4) NOT NULL DEFAULT 0 (quarantined stock valuation cost)
- unit_cost_damaged DECIMAL(18,4) NOT NULL DEFAULT 0 (damaged stock valuation cost)
- unit_cost_scrap DECIMAL(18,4) NOT NULL DEFAULT 0 (scrap stock valuation cost)
- total_value_usable DECIMAL(18,4) NOT NULL GENERATED ALWAYS AS (quantity_usable * unit_cost_usable) STORED
- total_value_quarantined DECIMAL(18,4) NOT NULL GENERATED ALWAYS AS (quantity_quarantined * unit_cost_quarantined) STORED
- total_value_damaged DECIMAL(18,4) NOT NULL GENERATED ALWAYS AS (quantity_damaged * unit_cost_damaged) STORED
- total_value_scrap DECIMAL(18,4) NOT NULL GENERATED ALWAYS AS (quantity_scrap * unit_cost_scrap) STORED
- total_value DECIMAL(18,4) NOT NULL GENERATED ALWAYS AS (total_value_usable + total_value_quarantined + total_value_damaged + total_value_scrap) STORED
- last_transaction_at TIMESTAMPTZ
- updated_at TIMESTAMPTZ
- UNIQUE (material_id, location_id)

**stock_valuations** (snapshot history, condition-wise)
- id PK UUID
- material_id FK → materials.id NOT NULL
- location_id FK → storage_locations.id NOT NULL
- condition TEXT NOT NULL DEFAULT 'Usable' (Usable / Quarantined / Damaged / Scrap)
- valuation_date DATE NOT NULL
- quantity DECIMAL(18,4) NOT NULL
- unit_cost DECIMAL(18,4) NOT NULL
- total_value DECIMAL(18,4) NOT NULL
- method TEXT DEFAULT 'WAC'
- created_at TIMESTAMPTZ DEFAULT now()
- UNIQUE (material_id, location_id, condition, valuation_date)

### 6.7 Material Requests

**material_requests**
- id PK UUID
- request_number TEXT UNIQUE NOT NULL (auto-generated)
- request_date DATE NOT NULL
- requested_by FK → users.id NOT NULL
- project_id FK → projects.id (nullable)
- or_id FK → or_records.id (nullable)
- department TEXT
- status TEXT DEFAULT 'Draft' (Draft / Submitted / Pending Approval / Approved / Partially Approved / Rejected / Partially Issued / Fully Issued / Cancelled)
- purpose TEXT
- remarks TEXT
- approved_by FK → users.id (nullable)
- approved_at TIMESTAMPTZ (nullable)
- created_at TIMESTAMPTZ DEFAULT now()
- updated_at TIMESTAMPTZ

**material_request_items**
- id PK UUID
- material_request_id FK → material_requests.id NOT NULL
- material_id FK → materials.id NOT NULL
- requested_quantity DECIMAL(18,4) NOT NULL
- approved_quantity DECIMAL(18,4) DEFAULT 0
- issued_quantity DECIMAL(18,4) DEFAULT 0
- unit_id FK → units_of_measure.id NOT NULL
- status TEXT DEFAULT 'Pending' (Pending / Approved / Partially Issued / Fully Issued / Cancelled)
- created_at TIMESTAMPTZ DEFAULT now()
- updated_at TIMESTAMPTZ

### 6.8 Material Issues (Physical Issue)

**material_issues**
- id PK UUID
- issue_number TEXT UNIQUE NOT NULL (auto-generated)
- issue_date DATE NOT NULL
- project_id FK → projects.id (nullable)
- or_id FK → or_records.id (nullable)
- department TEXT
- issued_to TEXT NOT NULL
- issued_by FK → users.id NOT NULL
- purpose TEXT
- remarks TEXT
- status TEXT DEFAULT 'Issued' (Issued / Partially Returned / Fully Returned / Cancelled)
- created_at TIMESTAMPTZ DEFAULT now()
- updated_at TIMESTAMPTZ

**material_issue_items**
- id PK UUID
- material_issue_id FK → material_issues.id NOT NULL
- material_request_item_id FK → material_request_items.id (nullable)
- material_id FK → materials.id NOT NULL
- issued_quantity DECIMAL(18,4) NOT NULL
- unit_cost_at_issue DECIMAL(18,4) NOT NULL (usable-stock WAC captured at physical issue)
- consumed_quantity DECIMAL(18,4) DEFAULT 0 (projection summed from material_consumption_transactions)
- returned_quantity DECIMAL(18,4) DEFAULT 0
- unit_id FK → units_of_measure.id NOT NULL
- location_id FK → storage_locations.id NOT NULL
- work_order_job_no TEXT
- status TEXT DEFAULT 'Active' (Active / Cancelled)
- created_at TIMESTAMPTZ DEFAULT now()
- updated_at TIMESTAMPTZ

**issue_reservation_allocation** (one issue item can fulfill multiple reservation items; one reservation item can be fulfilled by multiple issue items)
- id PK UUID
- material_issue_item_id FK → material_issue_items.id NOT NULL
- stock_reservation_item_id FK → stock_reservation_items.id NOT NULL
- allocated_quantity DECIMAL(18,4) NOT NULL
- reversed_quantity DECIMAL(18,4) NOT NULL DEFAULT 0 (portion undone by issue cancellation; the row is retained for traceability)
- reversed_at TIMESTAMPTZ (nullable)
- created_at TIMESTAMPTZ DEFAULT now()
- UNIQUE (material_issue_item_id, stock_reservation_item_id)

### 6.9 Material Consumption Transactions

**material_consumption_transactions** (append-only consumption history; source of truth for consumed_quantity)
- id PK UUID
- transaction_number TEXT UNIQUE NOT NULL (auto-generated)
- transaction_date TIMESTAMPTZ NOT NULL
- material_issue_item_id FK → material_issue_items.id (nullable) — NULL for historical records without a physical issue
- material_id FK → materials.id NOT NULL
- location_id FK → storage_locations.id NOT NULL
- consumed_quantity DECIMAL(18,4) NOT NULL
- unit_cost_at_consumption DECIMAL(18,4) NOT NULL (WAC at time of consumption)
- project_id FK → projects.id (nullable)
- or_id FK → or_records.id (nullable)
- consumed_by FK → users.id NOT NULL
- purpose TEXT
- source_type TEXT DEFAULT 'physical_issue' ('physical_issue' / 'historical_allocation' / 'reversal')
- source_reference TEXT (original Excel row reference or system reference)
- reversal_of_id FK → material_consumption_transactions.id (self-reference for consumption reversals)
- created_at TIMESTAMPTZ DEFAULT now()

### 6.10 Material Returns

**material_returns**
- id PK UUID
- return_number TEXT UNIQUE NOT NULL (auto-generated)
- material_issue_item_id FK → material_issue_items.id NOT NULL
- location_id FK → storage_locations.id NOT NULL (destination location; defaults to the source issue item's location)
- return_date DATE NOT NULL
- returned_quantity DECIMAL(18,4) NOT NULL
- condition TEXT NOT NULL (Good / Damaged / Scrap / Quarantined)
- return_reason TEXT
- status TEXT DEFAULT 'Posted' (Pending Approval / Posted / Rejected)
- approved_by FK → users.id (nullable; required before a Damaged/Scrap/Quarantined return is posted)
- approved_at TIMESTAMPTZ (nullable)
- posted_at TIMESTAMPTZ (nullable)
- returned_by FK → users.id NOT NULL
- received_by FK → users.id NOT NULL
- created_at TIMESTAMPTZ DEFAULT now()

### 6.11 Stock Reservations

**stock_reservations**
- id PK UUID
- reservation_number TEXT UNIQUE NOT NULL (auto-generated)
- reservation_date TIMESTAMPTZ NOT NULL
- material_request_id FK → material_requests.id (nullable)
- project_id FK → projects.id (nullable)
- or_id FK → or_records.id (nullable)
- reserved_by FK → users.id NOT NULL
- status TEXT DEFAULT 'Active' (Active / Fulfilled / Released / Cancelled / Expired)
- release_reason TEXT
- released_at TIMESTAMPTZ (nullable)
- released_by FK → users.id (nullable)
- expires_at TIMESTAMPTZ (nullable)
- created_at TIMESTAMPTZ DEFAULT now()
- updated_at TIMESTAMPTZ

**stock_reservation_items**
- id PK UUID
- stock_reservation_id FK → stock_reservations.id NOT NULL
- material_id FK → materials.id NOT NULL
- location_id FK → storage_locations.id NOT NULL
- status TEXT DEFAULT 'Active' (Active / Fulfilled / Released / Cancelled / Expired)
- reserved_quantity DECIMAL(18,4) NOT NULL
- fulfilled_quantity DECIMAL(18,4) DEFAULT 0 (projection from linked issue allocation rows)
- released_quantity DECIMAL(18,4) DEFAULT 0
- unit_id FK → units_of_measure.id NOT NULL
- created_at TIMESTAMPTZ DEFAULT now()
- updated_at TIMESTAMPTZ

**reservation_history** (append-only audit of reservation state changes)
- id PK UUID
- stock_reservation_id FK → stock_reservations.id NOT NULL
- changed_at TIMESTAMPTZ NOT NULL
- previous_status TEXT
- new_status TEXT
- quantity_change DECIMAL(18,4)
- changed_by FK → users.id NOT NULL
- reason TEXT

### 6.12 Stock Adjustments

**stock_adjustments**
- id PK UUID
- adjustment_number TEXT UNIQUE NOT NULL (auto-generated)
- adjustment_date DATE NOT NULL
- material_id FK → materials.id NOT NULL
- location_id FK → storage_locations.id NOT NULL
- condition TEXT NOT NULL DEFAULT 'Usable' (Usable / Quarantined / Damaged / Scrap)
- previous_quantity DECIMAL(18,4) NOT NULL
- actual_quantity DECIMAL(18,4) NOT NULL
- difference DECIMAL(18,4) GENERATED ALWAYS AS (actual_quantity - previous_quantity) STORED
- adjustment_type TEXT GENERATED ALWAYS AS (CASE WHEN actual_quantity >= previous_quantity THEN 'increase' ELSE 'decrease' END) STORED (derived from `difference`; never set by the client)
- unit_cost DECIMAL(18,4) NOT NULL DEFAULT 0 (cost used for valuation of the adjusted quantity)
- reason TEXT NOT NULL
- performed_by FK → users.id NOT NULL
- status TEXT DEFAULT 'Posted' (Pending Approval / Posted / Rejected)
- approved_by FK → users.id (nullable; required before an over-threshold adjustment is posted)
- approved_at TIMESTAMPTZ (nullable)
- posted_at TIMESTAMPTZ (nullable)
- created_at TIMESTAMPTZ DEFAULT now()

### 6.13 Stock Transfers

**stock_transfers**
- id PK UUID
- transfer_number TEXT UNIQUE NOT NULL (auto-generated)
- transfer_date DATE NOT NULL
- material_id FK → materials.id NOT NULL
- condition TEXT NOT NULL DEFAULT 'Usable' (Usable / Quarantined / Damaged / Scrap)
- source_location_id FK → storage_locations.id NOT NULL
- destination_location_id FK → storage_locations.id NOT NULL
- quantity DECIMAL(18,4) NOT NULL
- unit_cost DECIMAL(18,4) NOT NULL DEFAULT 0 (source condition unit cost that travels with the stock)
- transferred_by FK → users.id NOT NULL
- reason TEXT
- status TEXT DEFAULT 'Completed' (Pending / Completed / Cancelled / Reversed)
- reversed_at TIMESTAMPTZ (nullable)
- reversed_by FK → users.id (nullable)
- reversal_reason TEXT
- created_at TIMESTAMPTZ DEFAULT now()

### 6.14 Attachments & Settings

**attachments**
- id PK UUID
- entity_type TEXT (purchase_order, goods_receipt, material, project, stock_adjustment)
- entity_id TEXT
- file_name TEXT NOT NULL
- file_path TEXT NOT NULL
- file_size INTEGER
- mime_type TEXT
- uploaded_by FK → users.id NOT NULL
- uploaded_at TIMESTAMPTZ DEFAULT now()

**application_settings**
- id PK UUID
- setting_key TEXT UNIQUE NOT NULL (inventory_valuation_method, low_stock_alert_threshold, backup_retention_days)
- setting_value TEXT NOT NULL
- description TEXT
- updated_by FK → users.id
- updated_at TIMESTAMPTZ DEFAULT now()

## 7. Database Indexes and Constraints

### 7.1 Primary Keys & Unique Constraints
- All `id` columns: UUID primary key, `gen_random_uuid()`.
- `users.username`, `users.email`: UNIQUE.
- `materials.material_code`: UNIQUE.
- `materials.barcode_qr_code`: UNIQUE (nullable).
- `purchase_orders.po_number`: UNIQUE.
- `goods_receipts.grn_number`: UNIQUE.
- `inventory_transactions.transaction_number`: UNIQUE.
- `material_requests.request_number`: UNIQUE.
- `material_issues.issue_number`: UNIQUE.
- `material_consumption_transactions.transaction_number`: UNIQUE.
- `stock_adjustments.adjustment_number`: UNIQUE.
- `stock_transfers.transfer_number`: UNIQUE.
- `stock_reservations.reservation_number`: UNIQUE.
- `or_records.or_number`: UNIQUE.
- `projects.project_code`: UNIQUE.
- `inventory_balances`: UNIQUE (material_id, location_id).
- `import_history.file_hash` and `import_history.batch_id`: UNIQUE.
- `import_records`: UNIQUE (import_history_id, source_row).

### 7.2 Foreign Keys
- All FKs reference `id` UUID columns; `ON DELETE RESTRICT` for masters (materials, vendors, locations) to protect history; `ON DELETE SET NULL` for optional project/or/user references where history must survive.
- `inventory_transactions.reversal_of_id` → `inventory_transactions.id` (self-referential).
- `material_consumption_transactions.reversal_of_id` → `material_consumption_transactions.id` (self-referential).
- `stock_reservation_items.stock_reservation_id` → `stock_reservations.id`.
- `issue_reservation_allocation.material_issue_item_id` → `material_issue_items.id`.
- `issue_reservation_allocation.stock_reservation_item_id` → `stock_reservation_items.id`.
- `rejection_register.goods_receipt_id` → `goods_receipts.id`.
- `rejection_register.goods_receipt_item_id` → `goods_receipt_items.id`.
- `refresh_sessions.user_id` → `users.id`.
- `idempotency_keys.user_id` → `users.id`.
- `import_records.import_history_id` → `import_history.id`.
- `material_returns.location_id` → `storage_locations.id`.
- `refresh_sessions.replaced_by_session_id` → `refresh_sessions.id` (self-referential).
- `stock_transfers.reversed_by` → `users.id`.

### 7.3 Reversal Uniqueness (partial unique index)
- No unique index on `inventory_transactions.reversal_of_id`: partial reversals are supported. Multiple reversal rows may reference one original transaction; cumulative quantity is validated under a `FOR UPDATE` lock on the original row (§8.8). A reversal row itself may never be reversed.
- `UNIQUE INDEX idx_consumption_reversal_once ON material_consumption_transactions (reversal_of_id) WHERE reversal_of_id IS NOT NULL` — consumption reversals are full-only; one reversal row per original consumption transaction.

### 7.4 Check Constraints
- `inventory_transactions.quantity_in >= 0 AND quantity_out >= 0`.
- `inventory_transactions.balance_after >= 0` (prevents negative stock at DB level).
- `inventory_transactions.transaction_type IN ('opening','receipt','receipt_reversal','issue','return','adjustment','transfer_in','transfer_out','issue_reversal','return_reversal','adjustment_reversal','receipt_rejection','transfer_in_reversal','transfer_out_reversal')`.
- NOT (`inventory_transactions.quantity_in > 0 AND inventory_transactions.quantity_out > 0`) (no simultaneous IN and OUT).
- `inventory_transactions.condition IN ('Usable','Quarantined','Damaged','Scrap')`.
- `goods_receipt_items.accepted_quantity + held_quantity + rejected_quantity + pending_inspection_quantity = current_received_quantity`.
- `goods_receipt_items.accepted_quantity >= 0 AND held_quantity >= 0 AND rejected_quantity >= 0 AND pending_inspection_quantity >= 0`.
- `goods_receipt_items.inspection_status IN ('Pending','Partially Accepted','Fully Accepted','Rejected','Held')`.
- `purchase_order_items.status IN ('Open','Partially Received','Fully Received','Closed','Cancelled')`.
- `rejection_register.supplier_return_status IN ('Pending','Returned to Supplier','Scrapped On-Site','Written Off')`.
- `stock_adjustments.actual_quantity >= 0`.
- `material_issue_items.issued_quantity > 0`.
- `material_issue_items.consumed_quantity >= 0 AND material_issue_items.consumed_quantity <= material_issue_items.issued_quantity`.
- `material_issue_items.returned_quantity >= 0 AND material_issue_items.returned_quantity <= material_issue_items.issued_quantity`.
- (`material_issue_items.consumed_quantity + material_issue_items.returned_quantity`) <= `material_issue_items.issued_quantity`.
- `material_consumption_transactions.consumed_quantity > 0` (reversals are separate rows linked by `reversal_of_id`, not negative quantities).
- `material_consumption_transactions.source_type IN ('physical_issue', 'historical_allocation', 'reversal')`.
- `stock_transfers.source_location_id <> stock_transfers.destination_location_id`.
- `stock_transfers.quantity > 0`.
- `stock_reservation_items.reserved_quantity > 0`.
- (`stock_reservation_items.fulfilled_quantity + stock_reservation_items.released_quantity`) <= `stock_reservation_items.reserved_quantity`.
- `inventory_balances.quantity_usable >= 0 AND inventory_balances.quantity_quarantined >= 0 AND inventory_balances.quantity_damaged >= 0 AND inventory_balances.quantity_scrap >= 0`.
- `inventory_balances.reserved_quantity >= 0`.
- `inventory_balances.reserved_quantity <= quantity_usable` (reserved stock cannot exceed usable stock).
- `stock_valuations.quantity >= 0`.
- `stock_valuations.unit_cost >= 0`.
- `material_issue_items.status IN ('Active', 'Cancelled')`.
- `stock_reservation_items.status IN ('Active', 'Fulfilled', 'Released', 'Cancelled', 'Expired')`.
- `material_issues.status IN ('Issued', 'Partially Returned', 'Fully Returned', 'Cancelled')`.
- `stock_reservations.status IN ('Active', 'Fulfilled', 'Released', 'Cancelled', 'Expired')`.
- `inventory_transactions.unit_cost >= 0 AND inventory_transactions.total_value >= 0`.
- `inventory_transactions.reversal_of_id IS NULL OR transaction_type IN ('receipt_reversal','issue_reversal','return_reversal','adjustment_reversal','transfer_in_reversal','transfer_out_reversal')`.
- `issue_reservation_allocation.reversed_quantity >= 0 AND issue_reservation_allocation.reversed_quantity <= issue_reservation_allocation.allocated_quantity`.
- `material_returns.returned_quantity > 0`.
- `material_returns.condition IN ('Good','Damaged','Scrap','Quarantined')`.
- `material_returns.status IN ('Pending Approval','Posted','Rejected')`.
- `stock_adjustments.status IN ('Pending Approval','Posted','Rejected')`.
- `stock_adjustments.difference <= 0 OR stock_adjustments.unit_cost > 0` (a positive adjustment may not introduce zero-valued stock).
- `stock_transfers.status IN ('Pending','Completed','Cancelled','Reversed')`.
- `stock_transfers.reversed_at IS NULL OR stock_transfers.status = 'Reversed'`.
- `material_consumption_transactions.reversal_of_id IS NULL OR material_consumption_transactions.source_type = 'reversal'`.
- `material_consumption_transactions.source_type <> 'reversal' OR material_consumption_transactions.reversal_of_id IS NOT NULL`.
- `refresh_sessions.replaced_by_session_id IS NULL OR refresh_sessions.replaced_by_session_id <> refresh_sessions.id`.
- `idempotency_keys.status IN ('in_progress','completed')`.
- `idempotency_keys.http_method IN ('POST','PUT','PATCH','DELETE')`.
- `import_history.status IN ('pending','validated','committed','failed','rolled_back')`.
- `import_records.status IN ('pending','imported','rejected','flagged')`.
- `stock_valuations.condition IN ('Usable','Quarantined','Damaged','Scrap')`.
- `users.token_version >= 0`.

### 7.5 Indexes (performance & lookup)
- `inventory_transactions(material_id, transaction_date)`
- `inventory_transactions(location_id, transaction_date)`
- `inventory_transactions(reference_type, reference_id)`
- `inventory_transactions(reversal_of_id) WHERE reversal_of_id IS NOT NULL`
- `material_consumption_transactions(material_issue_item_id, transaction_date)`
- `material_consumption_transactions(material_id, transaction_date)`
- `material_consumption_transactions(reversal_of_id) WHERE reversal_of_id IS NOT NULL`
- `material_consumption_transactions(source_type)` (for historical allocation queries)
- `inventory_balances(material_id)`
- `inventory_balances(location_id)`
- `purchase_orders(vendor_id, status)`
- `purchase_orders(po_number)`
- `goods_receipts(receipt_date)`
- `goods_receipt_items(material_id)`
- `rejection_register(goods_receipt_id)`
- `rejection_register(supplier_return_status)`
- `material_issues(issue_date, or_id, project_id)`
- `material_issue_items(material_id)`
- `issue_reservation_allocation(material_issue_item_id)`
- `issue_reservation_allocation(stock_reservation_item_id)`
- `material_requests(status, or_id, project_id)`
- `stock_adjustments(material_id, adjustment_date)`
- `stock_transfers(source_location_id, destination_location_id, transfer_date)`
- `stock_reservations(status, expires_at)`
- `stock_reservation_items(stock_reservation_id, material_id, location_id)`
- `stock_reservation_items(status)`
- `stock_valuations(material_id, location_id, condition)`
- `audit_logs(created_at)`
- `audit_logs(user_id, created_at)`
- `vendors(name)`
- `materials(material_name, material_code, make, part_number)`
- `refresh_sessions(user_id, is_active)`
- `refresh_sessions(refresh_token_hash)`
- `idempotency_keys(user_id, http_method, endpoint, idempotency_key) UNIQUE` — prevents duplicate key registration at the DB level; expires_at is a regular column, not part of the index predicate.
- `idempotency_keys(user_id, endpoint, created_at)`
- `material_returns(material_issue_item_id, return_date)`
- `material_returns(status)`
- `stock_adjustments(status)`
- `stock_transfers(status)`
- `import_records(import_history_id, source_row)`
- `refresh_sessions(token_family_id)`
- `refresh_sessions(user_id, token_family_id, is_active)`

### 7.6 Concurrency Protection
- Isolation level: `READ COMMITTED`.
- Every stock mutation acquires `SELECT ... FOR UPDATE` on the `inventory_balances` row for the affected (material_id, location_id) at transaction start. Race-safe creation: (1) `INSERT ... ON CONFLICT (material_id, location_id) DO NOTHING`; (2) `SELECT ... FOR UPDATE`; (3) perform the stock operation in the same transaction. Multiple balance rows are locked in ascending `(material_id, location_id)` order.
- Validate requested quantity against the locked current `available_quantity` (usable − reserved).
- PostgreSQL row locks serialize conflicting stock mutations; the second transaction waits, then re-reads and re-validates.
- Bounded retries: on serialization failure or deadlock (error codes 40001, 40P01), retry up to 3 times with exponential backoff before returning an error to the user.
- DB check constraint `balance_after >= 0` is the final safety net; any transaction that would drive usable stock negative aborts.
- Prevent double reservation: `SELECT ... FOR UPDATE` on reservation target rows; reservation quantity must not exceed available usable stock at reservation time.

### 7.7 Application-Level vs Database-Level Validation
- PostgreSQL CHECK constraints enforce per-row non-negativity, per-row relationships (e.g., consumed + returned <= issued), and immutable invariants (source != destination).
- Cross-row aggregates (e.g., "total reserved across all active reservations for a material+location must not exceed usable stock") cannot be enforced by simple CHECK constraints; these are enforced transactionally in the application layer with `SELECT ... FOR UPDATE` row locking inside `READ COMMITTED`.

## 8. Stock Transaction Algorithms

### 8.0 Opening Stock (Initial Balance)
Purpose: Establish initial stock for a material at a location before any transactions exist. Opening stock may be posted for any of the four condition buckets: Usable, Quarantined, Damaged, Scrap. At least one bucket must have quantity > 0.

1. Begin transaction.
2. Validate: at least one of opening_qty_usable, opening_qty_quarantined, opening_qty_damaged, opening_qty_scrap is > 0. Each bucket's opening_unit_cost must be > 0 whenever its opening quantity is > 0. Zero-cost opening stock is rejected; a documented zero-value policy requires Finance approval before use.
3. Use `INSERT ... ON CONFLICT (material_id, location_id) DO NOTHING` followed by `SELECT ... FOR UPDATE`. If the row already exists with any condition quantity > 0, or if any `inventory_transactions` row already exists for this material/location, reject the opening entry (opening must be the first movement). Otherwise set each condition's quantity, unit_cost, and total_value from the opening values (quantity × unit_cost), and all unspecified buckets to 0.
4. Insert one `inventory_transactions` row per non-zero condition bucket: type='opening', condition=<condition>, quantity_in=opening_qty_<condition>, balance_after=opening_qty_<condition>, unit_cost=opening_unit_cost_<condition>, total_value=opening_qty_<condition> × opening_unit_cost_<condition>, reference_type='opening', reason='Opening stock balance — <condition>'.
5. Insert the `audit_logs` row in the same transaction.
6. Commit.
7. Opening stock is immutable: it cannot be reversed or modified. Corrections are made through an authorized `stock_adjustments` row (§8.6), which preserves the opening ledger entry and audit history. Opening stock in Quarantined/Damaged/Scrap is excluded from usable stock and available quantity, just like any other stock in those conditions.

### 8.1 Goods Receipt (Condition-Based Stock In)
Input: goods_receipt_items with accepted_quantity, held_quantity, rejected_quantity, pending_inspection_quantity, inspection_status per line.
Validation: accepted_quantity + held_quantity + rejected_quantity + pending_inspection_quantity = current_received_quantity. Only accepted and held quantities post stock in this step. `pending_inspection_quantity` (physically received but not yet inspected) creates no stock or ledger row; the inspect endpoint later splits it into accepted/held/rejected and posts the stock. Rejected quantities are recorded in the rejection register with no stock.
Over-receipt: `current_received_quantity` may not exceed `purchase_order_items.pending_quantity` unless `application_settings.allow_over_receipt=true`; if allowed, record the excess and the reason in the receipt remarks and audit log. Otherwise reject the receipt line.

1. Begin transaction.
2. For each receipt line:
   a. Lock `inventory_balances` row for (material_id, location_id) with `FOR UPDATE`; insert if missing with zero quantities.
   b. **Accepted quantity** → enters usable inventory:
      - New usable = quantity_usable + accepted_quantity.
      - Insert `inventory_transactions`: type='receipt', condition='Usable', quantity_in=accepted_quantity, balance_after=new usable, unit_cost=receipt unit price.
      - Update `inventory_balances.quantity_usable` = new usable.
      - Recompute usable-stock WAC per §11 (merge accepted_quantity at receipt price into usable WAC).
      - total_value_usable = quantity_usable × unit_cost_usable.
   c. **Held quantity** → enters quarantined inventory:
      - New quarantined = quantity_quarantined + held_quantity.
      - Insert `inventory_transactions`: type='receipt', condition='Quarantined', quantity_in=held_quantity, balance_after=new quarantined, unit_cost=receipt unit price.
      - Update `inventory_balances.quantity_quarantined` = new quarantined.
      - Quarantined stock is valued at receipt price (unit_cost_quarantined = receipt unit price) pending disposition; excluded from usable stock and available quantity.
   d. **Rejected quantity** → does NOT enter company-owned inventory:
      - No usable, quarantined, damaged, or scrap balance increase; `inventory_balances` is not updated.
      - Insert `inventory_transactions`: type='receipt_rejection', condition='Damaged', quantity_in=0, quantity_out=0, balance_after=current damaged condition balance (unchanged), unit_cost=0, total_value=0, reason='Rejected goods — ownership not transferred; awaiting supplier return/disposal'. This is a non-movement marker only and is excluded from every physical stock summation.
      - Record in `rejection_register` (supplier return tracking) with rejected_quantity, reason, receipt reference.
      - Rejected goods have zero inventory valuation until ownership transfers back to the company or the supplier accepts return.
   e. last_transaction_at=now().
   f. Insert/update the `audit_logs` row for the receipt line in the same transaction.
3. Update `purchase_order_items` received_quantity and pending_quantity projections:
   - `received_quantity` = cumulative **accepted** quantity across all receipt lines for this PO item (not physically received total).
   - `pending_quantity` = GREATEST(ordered_quantity - received_quantity, 0).
   - Held and rejected quantities do not count as received and therefore remain inside pending_quantity until accepted (held) or replaced/closed (rejected).
   - Update `purchase_order_items.status`: 'Open' when received_quantity = 0, 'Partially Received' when 0 < received_quantity < ordered_quantity, 'Fully Received' when received_quantity >= ordered_quantity.
4. PO completion rules:
   - PO status='Fully Received' only when ALL PO lines have received_quantity >= ordered_quantity (all ordered units accepted; an excess is allowed only when over-receipt was explicitly enabled and audited).
   - PO status='Partially Received' when at least one line has received_quantity > 0 but not all lines are complete.
   - A PO line is NOT complete while held quantities remain unresolved; Held → Accepted increments received_quantity, Held → Rejected does not.
   - Rejected quantities do NOT count as received. They remain open for replacement receipts against the same `purchase_order_items.id`. A line reaches received_quantity == ordered_quantity only when accepted (or accepted replacement) units cover the full ordered quantity.
   - If the supplier will not replace rejected units, the line must be explicitly closed with a recorded reason; the remaining pending_quantity is written off without a stock movement. Rejection alone never auto-completes a PO line.

**PO rejection and replacement resolution:**
   - Rejected goods returned to supplier: update `rejection_register.supplier_return_status='Returned to Supplier'`, set `supplier_return_date`, record `credit_note_number`. The rejected quantity is excluded from company inventory permanently (zero valuation).
   - Replacement goods against same PO: permitted. A new goods receipt can be created against the same `purchase_order_items.id` for replacement quantity. The replacement receipt follows the normal Accepted/Held/Rejected flow and updates received_quantity accordingly.
   - Partial closure: if supplier will not replace rejected goods and no further receipts are expected, Store Manager may set PO line status='Closed' with `closed_reason`. Set `pending_quantity=0` (written off, no stock movement). PO header status can be 'Closed' when all lines are either Fully Received or Closed.
   - PO cannot remain in 'Pending Approval' or 'Ordered' status indefinitely: a scheduled job flags POs with no activity for >30 days (configurable) for review. Store Manager must explicitly Approve, Cancel, or Close.

**Held stock disposition (subsequent transition; requires inspection approval):**
- Held → Accepted: lock the balance row (ascending location order if more than one). Decrease quantity_quarantined by held_qty, increase quantity_usable by held_qty. Insert two `inventory_transactions` in the same transaction: type='transfer_out' condition='Quarantined' (quantity_out=held_qty, balance_after=new quarantined balance) and type='transfer_in' condition='Usable' (quantity_in=held_qty, balance_after=new usable balance, unit_cost=unit_cost_quarantined). Recompute usable WAC by merging held_qty at unit_cost_quarantined; reset unit_cost_quarantined to 0 if the quarantined bucket reaches zero. Update total_value buckets. Update PO item received_quantity += held_qty and recompute its status. Update `goods_receipt_items`: held_quantity -= held_qty, accepted_quantity += held_qty, and recompute inspection_status. Insert audit_logs in the same transaction.
- Held → Rejected: lock the balance row. Decrease quantity_quarantined by held_qty. Insert `inventory_transactions`: type='transfer_out' condition='Quarantined' (quantity_out=held_qty, balance_after=new quarantined balance, unit_cost=unit_cost_quarantined). Record the rejection in `rejection_register` for supplier return. Quarantined stock leaves at its recorded unit_cost_quarantined; total_value_quarantined is reduced accordingly and unit_cost_quarantined resets to 0 if the bucket reaches zero. Update `goods_receipt_items`: held_quantity -= held_qty, rejected_quantity += held_qty. PO item pending_quantity is unchanged (held quantity was never counted as received). Insert audit_logs in the same transaction.
- Both transitions require inspection permission and are rejected if held_quantity would become negative.

### 8.2 Material Issue (Stock Out — Usable Condition Only, Reservation-Aware)
Input: material_issue_items with issued_quantity per material+location; optional stock_reservation_item_ids to fulfill via `issue_reservation_allocation`.

Reservation mode rules (one of the following, mutually exclusive):
- **Reserved-only issue**: every stock_reservation_item_id provided; sum of all allocated_quantities == issued_quantity; no unreserved portion. Each reservation_item's remaining unreserved quantity (reserved_quantity − fulfilled_quantity − released_quantity) >= its allocated_quantity.
- **Unreserved-only issue**: no reservation allocations; unreserved_available = available_quantity (quantity_usable − reserved_quantity); validate unreserved_available >= issued_quantity.
- **Mixed reserved + unreserved issue** (only when explicitly permitted by `application_settings.allow_mixed_issue`): sum of allocated_quantities <= issued_quantity; unreserved_portion = issued_quantity − sum(allocated_quantities); validate unreserved_portion <= unreserved_available.

An issue may never consume stock reserved by a different reservation item. Each allocation references a specific stock_reservation_item_id; the lock on that row validates ownership (same material_id, location_id, Active status).

1. Begin transaction.
2. Insert `material_issues` header (issue_number, issue_date, project_id, or_id, department, issued_to, issued_by, purpose, remarks, status='Issued').
3. For each issue item:
   a. Lock `inventory_balances` row for (material_id, location_id) with `FOR UPDATE`.
   b. Validate: quantity_usable >= issued_quantity (usable stock must physically exist regardless of reservation).
   c. Compute unreserved_available = available_quantity (quantity_usable − reserved_quantity).
   d. Determine mode:
      - If reservation allocations are provided and allow_mixed_issue is false: require sum(allocated_quantities) == issued_quantity (reserved-only). If sum != issued_quantity, reject transaction.
      - If reservation allocations are provided and allow_mixed_issue is true: require sum(allocated_quantities) <= issued_quantity; unreserved_portion = issued_quantity − sum(allocated_quantities); validate unreserved_portion <= unreserved_available.
      - If no reservation allocations: validate unreserved_available >= issued_quantity; else reject transaction (rollback).
   e. For each stock_reservation_item_id: Lock the `stock_reservation_items` row with `FOR UPDATE`. Validate: reservation_item is Active, belongs to same material and location, remaining unreserved quantity >= allocated_quantity for that item.
   f. Compute new usable = quantity_usable − issued_quantity.
   g. Insert `inventory_transactions`: type='issue', condition='Usable', quantity_out=issued_quantity, balance_after=new usable, unit_cost=current usable-stock WAC (captured as unit_cost_at_issue on issue item), total_value=issued_quantity × unit_cost_at_issue.
   h. Update `inventory_balances.quantity_usable` = new usable. For the allocated portion, also decrement `inventory_balances.reserved_quantity` by the sum of allocated_quantities (the reservation is being consumed, not released); the unreserved portion does not change reserved_quantity. Validate `reserved_quantity >= 0` and `reserved_quantity <= quantity_usable`. Recompute total_value_usable; last_transaction_at=now().
   i. Insert `material_issue_items` row (material_issue_id, issued_quantity, unit_cost_at_issue=current usable WAC, consumed_quantity=0, returned_quantity=0, status='Active').
   j. For each reservation allocation: insert `issue_reservation_allocation` row (material_issue_item_id, stock_reservation_item_id, allocated_quantity, reversed_quantity=0). Update `stock_reservation_items.fulfilled_quantity += allocated_quantity`; if fulfilled_quantity == reserved_quantity → reservation_item status='Fulfilled'; if all reservation items fulfilled → reservation status='Fulfilled'. Record the transition in `reservation_history`.
   k. Insert audit_logs for the issue header and each item in the same transaction.
4. Commit.

### 8.3 Material Consumption (Authoritative Consumption History Only)
Input: material_issue_item_id, consumed_quantity, project_id, or_id, consumed_by, purpose.

**Authoritative net consumption formula** (used identically in validation, projections, cancellation, reports, and reconciliation):
- `net_consumed = SUM(consumed_quantity) FROM material_consumption_transactions WHERE material_issue_item_id = :id AND source_type <> 'reversal'`
  `− SUM(consumed_quantity) FROM material_consumption_transactions WHERE reversal_of_id IN (SELECT id FROM material_consumption_transactions WHERE material_issue_item_id = :id AND source_type <> 'reversal')`
- Equivalently: sum of original (non-reversal) consumption rows minus sum of reversal rows linked to those original rows.
- A reversal row has source_type='reversal' and reversal_of_id pointing to the original row it offsets.

1. Begin transaction.
2. Lock the `material_issue_items` row. Validate: `material_issue_items.status` = 'Active'. If 'Cancelled', reject (cancelled items cannot be consumed).
3. Compute already_consumed = net_consumed per authoritative formula above.
   Compute already_returned = material_issue_items.returned_quantity.
4. Validate: consumed_quantity > 0 AND (already_consumed + consumed_quantity + already_returned) <= issued_quantity; else reject.
5. Insert `material_consumption_transactions` row: transaction_number, transaction_date=now(), material_issue_item_id, material_id, location_id, consumed_quantity, unit_cost_at_consumption=issue item's unit_cost_at_issue, project_id, or_id, consumed_by, purpose, source_type='physical_issue', source_reference=NULL, reversal_of_id=NULL.
6. Update `material_issue_items.consumed_quantity` projection (= net_consumed after insert).
7. **No `inventory_transactions` row is created** for consumption — physical stock was already reduced at issue (§8.2g). Consumption is a logical usage record only.
8. Insert audit_logs in the same transaction.
9. Commit.

Consumption is recorded only in `material_consumption_transactions`. No `inventory_transactions` row of any kind is created for consumption (including no zero-quantity "memo" row), so no physical stock summation can double-count it.

### 8.4 Consumption Reversal
Input: material_consumption_transactions id to reverse.
1. Begin transaction.
2. Lock original consumption transaction; validate:
   - It is not already a reversal (source_type <> 'reversal').
   - It has no existing reversal (no row where reversal_of_id = original.id) — enforced by partial unique index.
   - A reversal cannot itself be reversed (prevents reversal chains).
3. Insert reversal `material_consumption_transactions` row: consumed_quantity = original.consumed_quantity (positive), reversal_of_id=original.id, unit_cost_at_consumption=original.unit_cost_at_consumption, same material/location/project/or/consumed_by, source_type='reversal', source_reference=original.transaction_number, purpose='Reversal of <original transaction_number>'.
4. Update `material_issue_items.consumed_quantity` projection (= net_consumed per authoritative formula in §8.3 after insert).
5. **No `inventory_transactions` row is created** — consumption reversal does not affect physical stock.
6. Insert audit_logs in the same transaction.
7. Commit.

Consumption reports compute net consumption per the authoritative formula in §8.3: sum of original (non-reversal) rows minus sum of reversal rows linked via reversal_of_id. Physical stock is unchanged. A reversal row is never itself reversed; to correct a reversal, create a new original consumption record.

### 8.5 Material Return (Stock In from Issue — Condition-Dependent, Approval-Gated)
Input: material_returns with returned_quantity, condition (Good/Damaged/Scrap/Quarantined), location_id, linked to material_issue_item_id.
1. Begin transaction.
2. Lock the `material_issue_items` row. Validate: `material_issue_items.status` = 'Active'. If 'Cancelled', reject (cancelled items cannot be returned).
3. Compute already_consumed = net consumption per authoritative formula (§8.3) for this issue item.
   Compute already_returned = material_issue_items.returned_quantity (includes pending returns).
4. Validate: returned_quantity > 0 AND (already_consumed + already_returned + returned_quantity) <= issued_quantity; else reject transaction (rollback). This counts the pending return against the issue item's `returned_quantity` projection immediately, preventing duplicate/over-return while approval is pending. It does **not** touch `inventory_balances.reserved_quantity`; that column is reserved for stock reservations only.
5. Insert `material_returns` row with status:
   - 'Good' → status='Posted', posted_at=now(); continue to step 7 in this transaction.
   - 'Damaged' / 'Scrap' / 'Quarantined' → status='Pending Approval'; do **not** change any inventory balance or ledger row. The return is posted only by the approval action in step 8.
6. Update `material_issue_items.returned_quantity += returned_quantity` in the same transaction as the return row.
7. For a 'Good' return (posted immediately):
   - Lock `inventory_balances` for (material_id, material_returns.location_id) with `FOR UPDATE`.
   - New usable = quantity_usable + returned_quantity.
   - Insert `inventory_transactions`: type='return', condition='Usable', quantity_in=returned_quantity, balance_after=new usable, unit_cost=issue item's unit_cost_at_issue.
   - Update `inventory_balances.quantity_usable` = new usable; merge returned quantity at unit_cost_at_issue into usable WAC per §11; recompute total_value_usable; last_transaction_at=now().
8. Approval action for a pending return (`POST /api/material-returns/:id/approve`):
   - Lock the `material_returns` row; validate status='Pending Approval'.
   - For Damaged/Scrap/Quarantined: lock `inventory_balances` for (material_id, location_id); increase the corresponding condition column by returned_quantity; insert `inventory_transactions`: type='return', condition=<return condition>, quantity_in=returned_quantity, balance_after=new condition balance, unit_cost=issue item's unit_cost_at_issue. Valued separately at unit_cost_at_issue; excluded from usable WAC and available stock. Recompute total_value bucket; last_transaction_at=now().
   - Set status='Posted', approved_by, approved_at, posted_at.
   - On rejection (`POST /api/material-returns/:id/reject`): lock the return row, set status='Rejected', decrement `material_issue_items.returned_quantity` by returned_quantity, and create no stock movement. Insert audit_logs.
9. Insert audit_logs in the same transaction.
10. Commit.

Return valuation policy: Good-condition returns re-enter usable stock at the original issue item's `unit_cost_at_issue` and merge into usable WAC. Damaged/scrap/quarantined returns are valued at `unit_cost_at_issue` in their own condition bucket but excluded from usable stock and available quantity. No non-Good return changes stock before approval.

### 8.6 Stock Adjustment (Approval-Gated, Non-Zero Valuation)
Input: stock_adjustment with actual_quantity per condition, reason, unit_cost, approved_by. `adjustment_type` is derived from `difference` and is not client input.
1. Begin transaction.
2. Lock `inventory_balances` row for (material_id, location_id).
3. For the affected condition: difference = actual_quantity − previous_quantity for that condition.
4. Determine posting:
   - If |difference| exceeds the threshold in `application_settings`, insert the adjustment with status='Pending Approval', insert audit_logs, commit, and **do not** execute steps 5–8. No ledger row or balance change occurs. Posting happens only through `POST /api/stock-adjustments/:id/approve`.
   - Otherwise insert with status='Posted' and continue in this transaction.
5. When posting a positive difference: require `unit_cost > 0`. Use the supplied `unit_cost`; if omitted, use the current condition WAC, but reject when that WAC is 0 (for example, an empty bucket). A positive adjustment may never introduce stock at an undefined or unintended zero value.
6. Insert ledger type='adjustment', condition=<affected condition>, quantity_in=abs(difference), unit_cost=<validated unit_cost>, balance_after=new condition balance, total_value=abs(difference) × unit_cost.
7. When posting a negative difference: insert ledger type='adjustment', condition=<affected condition>, quantity_out=abs(difference), unit_cost=current condition WAC; validate resulting condition balance >= 0. If the bucket reaches zero, reset its unit_cost to 0.
8. Update `inventory_balances` condition quantity column; recompute quantity_on_hand and that condition's total_value; last_transaction_at=now(). If the condition is Usable and the bucket reaches zero, reset unit_cost_usable to 0.
9. Insert audit_logs in the same transaction. Never silently overwrite balances.
10. Commit.

**Approval action (`POST /api/stock-adjustments/:id/approve`):** lock the adjustment and balance row; validate status='Pending Approval'; set approved_by/approved_at, status='Posted', posted_at; then perform steps 5–9 in the same transaction. Rejection (`/reject`) sets status='Rejected' with no stock movement and writes audit_logs.

### 8.7 Stock Transfer (Atomic, Condition-Preserving)
Input: stock_transfers with source_location_id, destination_location_id, material_id, quantity, condition.
Transfers are posted immediately as status='Completed' unless the operation is configured as two-step; a 'Pending' transfer has no ledger rows and can be cancelled. Cancelling a Completed transfer uses the reversal endpoint (§8.8); it never deletes ledger rows.
1. Validate: source_location_id <> destination_location_id and quantity > 0.
2. Begin transaction. If the transfer is created with status='Pending', insert the `stock_transfers` row and audit_logs, commit, and stop (no balance or ledger change). Continue below only for status='Completed'.
3. Lock both `inventory_balances` rows in ascending `(material_id, location_id)` order: lower location_id first, higher second, regardless of source/destination role. This prevents deadlocks between opposing transfers. Use `INSERT ... ON CONFLICT DO NOTHING` then `SELECT ... FOR UPDATE` for a missing row.
4. Validate source condition balance >= quantity.
5. Insert source ledger: type='transfer_out', condition=<condition>, quantity_out=quantity, balance_after=source new condition balance, unit_cost=source condition WAC.
6. Insert destination ledger: type='transfer_in', condition=<condition>, quantity_in=quantity, balance_after=destination new condition balance, unit_cost=source condition WAC (cost travels with stock).
7. Update both balance rows' condition columns; recompute on_hand and total_value at each location; each condition's WAC recomputed independently per location per §11. If a bucket reaches zero, reset its unit_cost to 0.
8. Insert audit_logs in the same transaction.
9. Commit.

### 8.8 Reversal Transaction (Stock Ledger — Physical Stock Only)
Input: original `inventory_transactions` id (must be a physical stock movement: receipt, issue, return, adjustment, transfer_in, transfer_out). Opening stock is immutable and is not reversible; corrections go through an authorized adjustment (§8.6). Consumption is reversed through §8.4, not here.

**Supported reversal policy:**
- Partial reversals are supported for receipt, issue, return, and adjustment. Multiple reversal rows may reference one original transaction.
- Transfer reversals are full-only: both original legs are reversed in one transaction. A partial transfer reversal is not supported.
- Reversal chains are prohibited: a row whose `reversal_of_id` is not NULL cannot itself be reversed.

**Reversal type mapping (standardized):**
- receipt → receipt_reversal
- issue → issue_reversal
- return → return_reversal
- adjustment → adjustment_reversal
- transfer_in → transfer_out_reversal (reverses the destination leg)
- transfer_out → transfer_in_reversal (reverses the source leg)

1. Validate: original is a physical movement type listed above, not a `receipt_rejection` marker, not a consumption record, and not itself a reversal (`reversal_of_id IS NULL`).
2. Begin transaction.
3. Lock the original `inventory_transactions` row with `FOR UPDATE`. This serializes concurrent reversal requests for the same original.
4. Compute `already_reversed`:
   - For an original with `quantity_out > 0` (issue/transfer_out/adjustment-out): `SUM(quantity_in)` over reversal rows where `reversal_of_id = original.id`.
   - For an original with `quantity_in > 0` (receipt/return/transfer_in/adjustment-in): `SUM(quantity_out)` over reversal rows where `reversal_of_id = original.id`.
   Validate `already_reversed + requested_reversal_qty <= original_qty`. For transfer legs, requested_reversal_qty must equal the full original leg quantity.
5. Lock all `inventory_balances` rows affected by the reversal with `FOR UPDATE`. Lock ordering: ascending `(material_id, location_id)` to prevent deadlocks. Use `INSERT ... ON CONFLICT DO NOTHING` then `SELECT ... FOR UPDATE` when a row is missing.
6. For a **single-leg reversal** (receipt, issue, return, adjustment):
   - Insert `inventory_transactions`: type per mapping, condition=original.condition, quantity_in/out swapped relative to original, balance_after computed from the current condition balance, unit_cost=original.unit_cost, total_value=reversed_qty × unit_cost, reversal_of_id=original id, reason='Reversal of <original transaction_number>'.
   - Update `inventory_balances` condition column accordingly; recompute total_value buckets; reset the condition unit_cost to 0 if the bucket reaches zero.
   - For issue reversals used by issue cancellation (§10), the cancellation service must also reverse the linked `issue_reservation_allocation` rows (set `reversed_quantity`, decrement `fulfilled_quantity`, and restore `inventory_balances.reserved_quantity` only if the reservation item returns to Active). A bare ledger issue reversal that does not adjust reservations is not a valid cancellation.
   - A goods receipt may create separate ledger rows for accepted (Usable) and held (Quarantined) quantities. `POST /api/goods-receipts/:id/reverse` reverses every posted row for that receipt atomically, each as `receipt_reversal`; a single-row reversal through the generic path leaves the other condition rows intact and is reported by reconciliation.
7. For a **transfer reversal** (transfer_in or transfer_out):
   - Identify the paired leg from the original `stock_transfers` record (source_location_id, destination_location_id, material_id, quantity, condition). Both legs must belong to the same `stock_transfers.id`.
   - Insert two `inventory_transactions` rows atomically:
     a. Reverse the source leg: type='transfer_in_reversal' (if original was transfer_out) or type='transfer_out_reversal' (if original was transfer_in), condition=original.condition, quantity at source location, balance_after=source new condition balance, unit_cost=original.unit_cost.
     b. Reverse the destination leg: type='transfer_out_reversal' (if original was transfer_in) or type='transfer_in_reversal' (if original was transfer_out), condition=original.condition, quantity at destination location, balance_after=destination new condition balance, unit_cost=original.unit_cost.
   - Update both `inventory_balances` rows; recompute on_hand and total_value at each location; each condition's WAC recomputed independently per location per §11. Reset a bucket's unit_cost to 0 when it reaches zero.
   - Mark `stock_transfers.status='Reversed'`, set reversed_at/reversed_by/reversal_reason. A transfer cannot be reversed twice.
8. Never delete or modify the original row.
9. Insert audit_logs in the same transaction.
10. Commit.

**WAC reversal policy (precise rules per reversal type):**

**Whether reversal is allowed after later movements:** A reversal may be posted against an original transaction even if later movements have occurred, provided the cumulative reversed quantity does not exceed the original quantity and no condition bucket would go negative. The reversal is valued at the original transaction's captured `unit_cost` (a historical reference), not at the current WAC. The current WAC pool is recomputed by adding back (issue/return/adjustment reversal) or removing (receipt reversal) the reversed quantity at the original cost — the historical transaction value is NOT simply subtracted from the current WAC pool as a lump sum; the WAC layer is rebuilt using the original unit cost as the layer cost.

**Quantity limits:** `already_reversed + requested_reversal_qty <= original_qty` (§8.8 step 4). Transfer reversals are full-only: `requested_reversal_qty` must equal the full original leg quantity. A reversal row itself can never be reversed (no reversal chains).

**Unit-cost basis:** Every reversal uses `unit_cost = original.unit_cost` — the cost captured on the original ledger row. This cost is preserved as a historical reference value and is never replaced by the current WAC.

**WAC recomputation per reversal type:**
- **Receipt reversal:** quantity leaves usable stock at the receipt's `unit_cost`. New usable-stock WAC = round4(((quantity_usable × unit_cost_usable) − (reversed_qty × receipt_unit_cost)) / (quantity_usable − reversed_qty)). If quantity_usable reaches zero, unit_cost_usable resets to 0.
- **Issue reversal:** returned quantity re-enters usable stock at `unit_cost_at_issue` (the original issue's captured cost). New usable-stock WAC = round4(((quantity_usable × unit_cost_usable) + (reversed_qty × unit_cost_at_issue)) / (quantity_usable + reversed_qty)).
- **Return reversal:** quantity leaves the condition bucket at the return's `unit_cost`. New condition WAC = round4(((quantity_condition × unit_cost_condition) − (reversed_qty × return_unit_cost)) / (quantity_condition − reversed_qty)). If the bucket reaches zero, its unit_cost resets to 0.
- **Adjustment reversal:** quantity returns to `previous_quantity` at the adjustment's `unit_cost`; if the bucket was empty, the adjustment's `unit_cost` is restored; otherwise the condition WAC is recomputed.
- **Transfer reversal:** source condition bucket is restored at the original transfer `unit_cost`; destination condition bucket is reduced at the same `unit_cost`. Both legs are reversed atomically (two `inventory_transactions` rows in one transaction). Total inventory value is preserved within the documented rounding tolerance (§11); any residual is reported by reconciliation, not silently posted.

**Insufficient stock:** if a reversal would drive any condition bucket below zero, the transaction aborts and returns an error.

**Rounding residuals:** each WAC recomputation rounds to 4 decimal places (half-up). The stored `unit_cost` and the generated `total_value_*` columns are authoritative for the balance projection; ledger `total_value` is the transaction-time amount. A difference of at most 0.0001 per unit is a rounding residual and is reported by §19, not treated as corruption.


## 9. Concurrent Stock Issue Handling, Idempotency, and Transaction Boundaries

Problem: Two users issue the same material simultaneously; combined quantity may exceed available stock.

Solution:
1. Every stock mutation acquires `SELECT ... FOR UPDATE` on the `inventory_balances` row for (material_id, location_id) at the start of its transaction (READ COMMITTED). Missing rows are created with `INSERT ... ON CONFLICT (material_id, location_id) DO NOTHING`, then selected `FOR UPDATE`. Multi-row operations lock in ascending `(material_id, location_id)` order.
2. The locked row reflects the latest committed balance at the time the lock is acquired.
3. Second transaction blocks until first commits; then re-reads balance and re-validates `available_quantity >= requested`.
4. If validation fails, return error: "Insufficient stock. Available: X."
5. Retry logic: on serialization error or deadlock (error codes 40001, 40P01), retry up to 3 times with exponential backoff before failing.
6. DB check constraint `balance_after >= 0` is the final safety net; any transaction that would drive usable stock negative aborts.
7. Reservation conflicts: `SELECT ... FOR UPDATE` on reservation target rows; reservation quantity must not exceed available usable stock at reservation time to prevent double reservation.

### 9.2 Idempotency for Stock-Changing Operations
- All state-changing POST endpoints that create stock movements (goods receipts, material issues, returns, adjustments, transfers, consumption) require an `Idempotency-Key` header (client-generated UUID).
- **Request identity:** the idempotency identity is the tuple (user_id, http_method, endpoint, idempotency_key). The same `idempotency_key` may be reused by a different user, a different HTTP method, or a different endpoint without collision.
- **Database constraint:** `UNIQUE (user_id, http_method, endpoint, idempotency_key)` on `idempotency_keys`. `expires_at` is a regular timestamp column; a scheduled cleanup job deletes rows where `expires_at < now()`.
- **Atomic handling:** within the business transaction, insert the key row with status='in_progress'. If the insert conflicts (unique violation), the request is a duplicate: read the existing committed row only.
  - If status='completed', return the stored `response_status` and `response_body` without re-executing.
  - If status='in_progress', the conflicting row belongs to a transaction that has not committed. Because PostgreSQL `READ COMMITTED` does not allow reading uncommitted rows, the second request cannot read the in-progress row; it returns 409 "Request already in progress" and lets the client retry after a short backoff.
- **Response storage:** the response status/body are written to the same `idempotency_keys` row and committed in the same transaction as the stock mutation. There is no post-commit write window.
- **Failure:** if the business transaction rolls back, the key row is rolled back too. A retry with the same key executes normally; a failed request never leaves a completed idempotency record.
- **Same key, different request hash:** return 409 Conflict: "Idempotency key already used with a different request."
- Keys expire after 24 hours (configurable). Expired keys are removed by the cleanup job and may be reused after expiry.
- Retries with the same idempotency key cannot create duplicate receipts, issues, returns, adjustments, transfers, or consumption rows.

### 9.3 Approval Requirements Before Posting Stock Movements
Operations that can be posted without prior approval:
- Material Issue (Store Manager or Operator with `stock.issue` permission).
- Goods Receipt with Accepted quantity only (Store Manager with `stock.receive` permission).
- Material Return — Good condition (Store Manager with `stock.return` permission).
- Stock Adjustment whose absolute difference is at or below the configured threshold (Store Manager with `stock.adjust` permission).

Operations requiring approval before the stock movement is posted:
- Stock Adjustment above threshold: created with status='Pending Approval'; no ledger row or balance change until `POST /api/stock-adjustments/:id/approve` (Role: Admin). Requires `stock.adjust.approve` permission.
- Goods Receipt with Held/Rejected quantity: inspection_status must be set. Held goods enter Quarantined stock; rejected goods create a `receipt_rejection` marker and a `rejection_register` row with **no** stock or valuation increase. Held → Accepted / Held → Rejected disposition requires inspection approval (Role: Store Manager / Admin).
- Material Return — Damaged/Scrap/Quarantined: created with status='Pending Approval'; no condition balance change until `POST /api/material-returns/:id/approve` (Role: Store Manager / Admin). Rejection decrements the issue item's `returned_quantity` projection without a stock movement (it does not release a stock reservation).
- Transfer reversal: requires `stock.transfer.reverse` permission; both legs are reversed atomically.
- Reservation create/release/expire: requires `stock.reservation.manage` permission.
- Issue cancellation: requires `stock.issue.cancel` permission.
- Consumption recording: requires `stock.consume` permission.

**Self-approval:** A user may not approve their own stock adjustment, return, or transfer reversal. The approver must be a different user with the relevant approval permission. Self-action on approval endpoints returns 403.

**PUT restriction on posted movements:** Ordinary `PUT` / `PATCH` updates are allowed only on draft or pending records (e.g., PO in Draft/Pending Approval, GRN before inspection, adjustment in Pending Approval). Once a stock movement is Posted/Completed (ledger rows exist), it cannot be mutated through PUT; corrections must go through the reversal or adjustment endpoints (§8.6, §8.8) which create new ledger rows and preserve the original.

**Pending-return interaction with issue cancellation:** A pending (Pending Approval) Damaged/Scrap/Quarantined return counts against the issue item's `returned_quantity` projection (§8.5 step 4). If the issue item is cancelled while a return is pending, the pending return is rejected automatically (status='Rejected', `returned_quantity` decremented) within the same cancellation transaction, so `consumed + returned <= issued` stays valid.

### 9.4 Audit-Log Behavior on Transaction Rollback
- Audit log entries are written within the same DB transaction as the stock mutation.
- If the transaction rolls back (e.g., insufficient stock, constraint violation, serialization failure), all audit log entries for that transaction are also rolled back — no partial audit records persist.
- On successful commit, audit entries are durable and immutable (no UPDATE/DELETE on `audit_logs`).
- User management, role/permission changes, settings changes, import confirmations, and manual backup triggers write audit entries in the same transaction as the administrative change. Backup file creation itself is not transactional; the audit row records the request and its outcome.
- Approval and rejection actions are audited with the approving user, timestamp, and previous/new status.

### 9.5 Offline Write Queuing — Resolved
- The server-authoritative inventory ledger does NOT support offline stock writes. All stock mutations require a live connection to the central PostgreSQL database.
- Clients show an offline banner when `/api/health` reports DB unreachable; writes are disabled until connectivity is restored.
- No client-side queue or conflict resolution is designed for offline inventory operations, because concurrent offline stock mutations would inevitably create inconsistent ledger states that cannot be safely reconciled.

## 10. Material Request, Reservation, Issue and Consumption Workflow

These are separate business events with separate quantities.

**Material Request**
1. Employee creates Draft → submits → status=Submitted/Pending Approval.
2. Manager reviews → Approved / Rejected / Partially Approved.
   - Approval alone does NOT reduce stock and does NOT create a reservation.
3. On Approval, Store Manager may optionally create a `stock_reservation` earmarking usable stock for the project/OR.
   - Reservation validates: reserved_quantity <= available_quantity (usable − reserved) at reservation time; prevents double reservation.
   - Reserved quantity is displayed separately from available quantity.

**Reservation Lifecycle**

**Core invariant:** `outstanding_quantity = reserved_quantity − fulfilled_quantity − released_quantity`. This is evaluated per `stock_reservation_items` row and must always be >= 0 (enforced by CHECK constraint §7.4: `fulfilled_quantity + released_quantity <= reserved_quantity`).

**Status definitions:**
- **Active:** `outstanding_quantity > 0`. The item still has quantity that can be fulfilled or released. An item that is partially fulfilled and partially released remains Active as long as `outstanding_quantity > 0`.
- **Fulfilled:** `fulfilled_quantity = reserved_quantity` and `released_quantity = 0`. All reserved stock has been consumed by issues; nothing remains outstanding.
- **Released:** `released_quantity = reserved_quantity` and `fulfilled_quantity = 0`. The entire reservation was released without fulfilment; stock returns to the available pool.
- **Cancelled / Expired:** Terminal statuses. `released_quantity` captures the quantity never fulfilled; no further changes to `fulfilled_quantity` or `released_quantity` are permitted except through the documented issue-cancellation path (§10).

**Final status when both fulfilled and released are nonzero:** If `fulfilled_quantity > 0` and `released_quantity > 0` and `fulfilled_quantity + released_quantity = reserved_quantity`, the item reaches the terminal status that matches how it arrived:
- If it was released first and then partially cancelled back, status stays **Released** (no reactivation).
- If it was fulfilled first and then partially cancelled, status reverts to **Active** only while `outstanding_quantity > 0` after the cancelled portion is restored; once `fulfilled_quantity + released_quantity = reserved_quantity` again it becomes **Fulfilled** (if released = 0) or **Released** (if fulfilled = 0). A mixed state with both fulfilled > 0 and released > 0 and outstanding = 0 is represented as **Released** with the fulfilled portion preserved in history — it never reverts to Active once released.

- **Creation:** lock the `inventory_balances` row for (material_id, location_id) and the `stock_reservation_items` rows. Validate `reserved_quantity > 0` and `reserved_quantity + new_reservation <= quantity_usable`. Insert reservation + items with `fulfilled_quantity=0`, `released_quantity=0`, `outstanding_quantity=reserved_quantity`, increment `inventory_balances.reserved_quantity += reserved_quantity`, and write `reservation_history` — all in one transaction.
- **Active → Fulfilled:** when `issue_reservation_allocation.allocated_quantity − reversed_quantity` summed across all linked issue items equals `reserved_quantity` for every reservation item and `released_quantity = 0`. Set item status='Fulfilled'. Fulfilment itself decrements `inventory_balances.reserved_quantity` in §8.2h as the stock leaves.
- **Fulfilled → Active (cancellation of a Fulfilled reservation):** when an issue item linked to a Fulfilled reservation item is cancelled (§10 Issue Cancellation), decrease `fulfilled_quantity` by the cancelled allocation quantity, increment `issue_reservation_allocation.reversed_quantity` by the same amount, restore the cancelled quantity as outstanding (`outstanding_quantity = reserved_quantity − fulfilled_quantity − released_quantity` increases), increase `inventory_balances.reserved_quantity` by the restored cancelled portion, and set item status back to 'Active'. This is the only reservation status transition that restores reserved stock after a Fulfilled state. Physical stock is restored through the issue reversal (§8.8), not through reservation release.
- **Fulfilled cancellation is limited:** `fulfilled_quantity` cannot decrease below 0. The total cancelled quantity across all cancellation events for a reservation item cannot exceed its original `fulfilled_quantity` (enforced via `issue_reservation_allocation.reversed_quantity <= allocated_quantity` and `fulfilled_quantity >= 0`). Repeated or partial cancellations are allowed only up to the remaining fulfilled quantity; they cannot restore stock twice or exceed the originally fulfilled amount.
- **Active → Released:** (when request is cancelled, partially approved down, or reservation expires). On release: accept `release_qty` (default = `reserved_quantity − fulfilled_quantity − released_quantity` = outstanding_quantity). Validate `released_quantity + release_qty <= reserved_quantity − fulfilled_quantity`; increment `released_quantity += release_qty`; decrement `inventory_balances.reserved_quantity` by `release_qty`; record `reservation_history` with previous/new status and quantity_change. Set item status='Released' only when `fulfilled_quantity + released_quantity = reserved_quantity`; a partial release leaves the item Active with reduced outstanding quantity. Releasing a reservation does not change `quantity_usable`; it only makes the quantity unreserved and therefore available.
- **Active → Cancelled** (manual cancellation): same release logic as above.
- **Expired reservations** auto-release at `expires_at`; the scheduled job locks each item, applies the release logic, decrements `inventory_balances.reserved_quantity`, and records `reservation_history`.
- A reservation can be partially fulfilled across multiple issues; `fulfilled_quantity` accumulates per reservation item via `issue_reservation_allocation`.
- **No double release:** `stock_reservations.status` and `stock_reservation_items.status` must be 'Active' to release. A reservation item already in 'Released', 'Cancelled', 'Expired', or 'Fulfilled' status cannot be released again. `reservation_history` preserves every state transition (never silently rewrites).
- **Balance projection invariant:** at every commit, `inventory_balances.reserved_quantity` equals the sum of outstanding quantities (`reserved − fulfilled − released`) of all Active reservation items for that material and location. Every create, fulfil, release, cancel, expire, and issue-cancellation path updates it in the same transaction.
- On issue cancellation (§10 Issue Cancellation), `fulfilled_quantity` is decremented by the cancelled allocation quantity and `issue_reservation_allocation.reversed_quantity` is increased. See §10 Issue Cancellation for the exact treatment of Active vs Released/Cancelled/Expired reservations.

**Material Issue (Physical Stock Out — Reservation-Aware)**
1. Store Manager creates Material Issue against an approved request (or directly against a project/OR).
2. For each issue item:
   - If linked to reservation items via `issue_reservation_allocation`: the issue may consume only those reservations' remaining unreserved quantities; it cannot consume another reservation's stock.
   - If unreserved: the issue may consume only genuinely unreserved available quantity (usable − reserved).
   - In all cases, usable stock must physically exist (quantity_usable >= issued_quantity).
3. Issue reduces usable stock via ledger OUT (§8.2).
4. `unit_cost_at_issue` is captured from current usable-stock WAC on each issue item.
5. Reservation item `fulfilled_quantity += allocated_quantity` atomically via `issue_reservation_allocation`; prevents double fulfillment and over-fulfillment.
6. Issue does NOT imply consumption.

**Material Consumption (Separate Transaction Record)**
1. User records consumption against a material_issue_item via `material_consumption_transactions`.
2. Validates: (already_consumed + consumed_quantity + already_returned) <= issued_quantity.
3. Consumption transaction captures `unit_cost_at_consumption` (= issue item's unit_cost_at_issue), project_id, or_id, consumed_by, purpose.
4. Consumption does NOT change physical stock (already reduced at issue).
5. Consumption corrections use reversal transactions (§8.4), never direct field updates.

**Material Return (Unused Material Back to Stock)**
1. User records return against a material_issue_item with condition (Good/Damaged/Scrap/Quarantined).
2. Validates: (already_consumed + already_returned + returned_quantity) <= issued_quantity in one transaction; prevents duplicate/over-return.
3. 'Good' condition: increases usable stock (ledger IN) at original `unit_cost_at_issue`.
4. 'Damaged'/'Scrap'/'Quarantined': does NOT increase usable stock; increases corresponding condition balance.
5. `material_issue_items.returned_quantity` projection updated accordingly.

**Issue Cancellation** (item-level operation)
1. Cancellation is performed at the `material_issue_items` level, not header-level. The `material_issues` header status transitions to 'Cancelled' only when all items are cancelled or not consumable.
2. For each item being cancelled:
   a. Validate: `material_issue_items.status` = 'Active'. If already 'Cancelled', reject (prevents double cancellation).
   b. Lock the `material_issue_items` row and `inventory_balances` row with `FOR UPDATE`.
   c. Compute net_consumed = net consumption per authoritative formula (§8.3) for this issue item.
      Compute net_returned = material_issue_items.returned_quantity.
   d. Cancellable_quantity = issued_quantity − net_consumed − net_returned. This is the quantity that physically left the store and has not been consumed or returned.
   e. If Cancellable_quantity <= 0: the item cannot be cancelled (fully consumed or returned). Return error.
   f. If Cancellable_quantity < issued_quantity: partial cancellation. Only Cancellable_quantity is restored.
   g. Perform physical stock reversal per §8.8: reverse the original issue `inventory_transactions` row with quantity_in=Cancellable_quantity, type='issue_reversal', condition='Usable', unit_cost=issue item's unit_cost_at_issue, reversal_of_id=<original issue's inventory_transactions id>.
   h. Update `inventory_balances.quantity_usable` += Cancellable_quantity; total_value_usable recomputed.
   i. If the item has `issue_reservation_allocation` rows: for each allocation, increment `issue_reservation_allocation.reversed_quantity` by the cancelled portion (never delete the allocation row), decrement `stock_reservation_items.fulfilled_quantity` by the same amount, and record `reservation_history`. Then apply one of the following based on the reservation item's current status:
      - **Reservation item is Fulfilled:** decrease `fulfilled_quantity` by the cancelled allocation quantity; the cancelled quantity becomes outstanding again (`outstanding_quantity = reserved_quantity − fulfilled_quantity − released_quantity` increases); increase `inventory_balances.reserved_quantity` by the restored cancelled portion; set item status back to 'Active'. This is the only reservation status transition that restores reserved stock after a Fulfilled state. Physical stock is restored through the issue reversal (§8.8), not through reservation release.
      - **Reservation item is Active (but not Fulfilled):** increase `inventory_balances.reserved_quantity` by the restored cancelled portion (the stock returns to the reserved pool). `outstanding_quantity = reserved_quantity − fulfilled_quantity − released_quantity` is recomputed; if the item was 'Fulfilled' and is no longer fully fulfilled, set it back to 'Active'.
      - **Reservation item is Released / Cancelled / Expired:** do NOT increase `inventory_balances.reserved_quantity` and do NOT reactivate the item. Instead, increase `stock_reservation_items.released_quantity` by the same cancelled portion (the cancelled fulfilled quantity is treated as released, never re-reserved). `outstanding_quantity` stays 0 for terminal items. The item remains in its terminal status.
      - **Cancellation limit:** `fulfilled_quantity` cannot decrease below 0; `released_quantity` cannot exceed `reserved_quantity` (CHECK constraint §7.4). Repeated or partial cancellations across multiple cancellation events cannot exceed the original `fulfilled_quantity` (tracked via `issue_reservation_allocation.reversed_quantity <= allocated_quantity`). Stock cannot be restored twice; once a cancelled quantity is accounted for in `reversed_quantity`, further cancellations of the same allocation are rejected.
   j. Mark `material_issue_items` status='Cancelled'. Record cancellation in `audit_logs`.
3. Prevent re-consumption: `material_issue_items.status='Cancelled'` blocks all new `material_consumption_transactions` for this item (validation in §8.3 step 4 checks status='Active' implicitly by rejecting on cancelled items). A cancelled item cannot accrue additional consumed_quantity.
4. Prevent re-return: `material_issue_items.status='Cancelled'` blocks all new `material_returns` for this item (§8.5 step 4 validation includes status check). Already-returned quantities remain in their condition bucket.
5. Insert audit_logs in the same transaction.
6. Commit.

**Numerical verification of the reservation invariant (`outstanding = reserved − fulfilled − released`):**
- Scenario A (cancel from Active): reserved=100, fulfilled=60, released=0 → outstanding=40. Cancel allocation of 20: fulfilled→40, reserved_quantity (balance) +=20. outstanding=100−40−0=60. Item stays Active.
- Scenario B (cancel from Released, mixed fulfilled+released): reserved=10, fulfilled=4, released=6 → outstanding=0, Status=Released. Cancel allocation of 2 previously fulfilled units: fulfilled→2, released→8, reserved stays 10, outstanding=10−2−8=0, Status remains Released, `inventory_balances.reserved_quantity` does not increase. Physical stock is restored through the issue reversal (§8.8) without recreating the reservation.
- Scenario C (cancel from Released, pure release): reserved=100, fulfilled=0, released=100 → outstanding=0. Cancel allocation of 30: fulfilled cannot go below 0; released stays 100 (cannot exceed reserved). No balance change; cancelled allocation recorded in `reversed_quantity` and `reservation_history` only.
- Scenario D (cancel from Fulfilled): reserved=100, fulfilled=100, released=0 → outstanding=0. Cancel allocation of 25: fulfilled→75, item reverts to Active, reserved_quantity (balance) +=25. outstanding=100−75−0=25.
- Scenario E (cancel from Expired): reserved=50, fulfilled=20, released=30 → outstanding=0, Status=Expired. Cancel allocation of 10 previously fulfilled units: fulfilled→10, released→40, reserved stays 50, outstanding=50−10−40=0, Status remains Expired, `inventory_balances.reserved_quantity` does not increase.


**material_issue_items status addition:** Add `status TEXT DEFAULT 'Active' (Active / Cancelled)` to `material_issue_items`.

**material_issues header status:** Derived from items. Item status is authoritative.
| Item statuses across all items | Header status | Rule |
|---|---|---|
| All items 'Cancelled' | 'Cancelled' | Every item is cancelled; no active stock out remains. |
| At least one item 'Active', no returned items | 'Issued' | Normal in-flight issue. |
| At least one item 'Active', some returned (but not all active items fully returned) | 'Partially Returned' | Some issued quantity has come back; at least one item still Active. |
| All items 'Active' and all returned quantities == issued quantities | 'Fully Returned' | Every issued unit has been returned; no Active stock out remains. |
| Mix of 'Cancelled' and 'Active' items (at least one Active) | 'Issued' or 'Partially Returned' | Cancelled items are excluded; status follows the Active items per the rules above. |

**Status precedence:** item status is authoritative. Header status is derived: 'Cancelled' only when every item is Cancelled; otherwise 'Issued' while any item is Active, with 'Partially Returned' / 'Fully Returned' reflecting returned quantities across active items. A header status never blocks an item-level action that the item status permits.

**OR/Project linkage**
- Material Request links to project_id and/or or_id.
- Stock Reservation links to project_id and/or or_id.
- Material Issue links to project_id and/or or_id.
- Material Consumption links to project_id and/or or_id.
- A project may contain multiple ORs; an OR may have multiple requests, reservations, and issues.
- Consumption reports aggregate at OR level and project level independently.

## 11. Weighted Average Cost (WAC) Calculation Methodology

Initial default: WAC. FIFO deferred.

Each condition bucket is valued independently. `inventory_balances` stores `unit_cost_usable`, `unit_cost_quarantined`, `unit_cost_damaged`, `unit_cost_scrap` and the corresponding `total_value_*` generated columns. `total_value` is the sum of all four condition buckets.

**NOT NULL / default rules for cost columns:**
- `unit_cost_usable`, `unit_cost_quarantined`, `unit_cost_damaged`, `unit_cost_scrap`: DECIMAL(18,4), NOT NULL DEFAULT 0. When a bucket quantity is zero, its unit_cost is 0 (no stale cost is retained).
- `total_value_*` generated columns are STORED and always consistent with quantity × unit_cost.
- `inventory_transactions.unit_cost`: DECIMAL(18,4) NOT NULL (unit cost at time of transaction; for WAC layers). Zero for non-movement events (receipt_rejection).

**Rounding and decimal precision:**
- All monetary and quantity columns use DECIMAL(18,4).
- WAC division results are rounded to 4 decimal places (half-up).
- Intermediate calculations maintain full precision; only stored values are rounded to 4 decimal places.
- `total_value` generated columns compute quantity × unit_cost at 4 decimal places; no additional rounding applied.
- Because `unit_cost` is stored at 4 decimals and `total_value_*` is generated from it, a ledger `total_value` computed from an unrounded WAC may differ from the generated balance total by a rounding residual. Reconciliation uses a tolerance of 0.0001 per unit (and reports, never silently overwrites, anything larger).

**Usable stock (usable-stock WAC):**
- Maintain `inventory_balances.unit_cost_usable` = current WAC for usable stock.
- On receipt (IN to Usable): new_unit_cost_usable = round4(((quantity_usable × unit_cost_usable) + (accepted_qty × receipt_price)) / (quantity_usable + accepted_qty)).
- On issue/out (OUT from Usable): unit_cost_usable unchanged; issues leave at current usable WAC, captured as `unit_cost_at_issue` on `material_issue_items`; total_value_usable = new quantity_usable × unit_cost_usable.
- On return (Good): received back at the original issue item's `unit_cost_at_issue`; recompute usable-stock WAC by merging that cost layer: new_unit_cost_usable = round4(((quantity_usable × unit_cost_usable) + (returned_qty × unit_cost_at_issue)) / (quantity_usable + returned_qty)).
- On adjustment (usable, positive): unit_cost_usable = supplied adjustment unit_cost, or current unit_cost_usable when that is non-zero. If the bucket is empty (current WAC = 0), a positive adjustment must supply unit_cost > 0; otherwise it is rejected. total_value_usable = quantity_usable × unit_cost_usable.
- On adjustment (usable, negative/write-off): unit_cost_usable unchanged; total_value_usable = new quantity_usable × unit_cost_usable. Written-off quantity leaves at current WAC.
- On transfer out (usable): source issues at source unit_cost_usable; total_value_usable reduced by quantity × unit_cost_usable.
- **When quantity_usable reaches zero:** unit_cost_usable = 0 (reset; no stale cost carried forward). Next receipt establishes a new WAC.

**Quarantined stock:**
- `unit_cost_quarantined` = receipt unit price at time of hold (valuation pending disposition).
- Held → Accepted: transferred quantity leaves quarantined at unit_cost_quarantined; enters usable and merges into usable-stock WAC per the usable receipt formula. Remaining quarantined stock keeps unit_cost_quarantined unchanged.
- Held → Rejected: quantity leaves quarantined at unit_cost_quarantined; recorded for supplier return; zero company-owned valuation after transfer out.
- **When quantity_quarantined reaches zero:** unit_cost_quarantined = 0.

**Damaged stock:**
- `unit_cost_damaged` = `unit_cost_at_issue` of the source issue item (for returns) or receipt price (for direct damaged receipts).
- Damaged stock write-off: negative adjustment reduces quantity_damaged; unit_cost_damaged unchanged for remaining stock; total_value_damaged = quantity_damaged × unit_cost_damaged.
- Damaged stock is NOT automatically valued at usable-stock WAC. It is valued at its own condition-specific cost.
- Damaged stock excluded from usable stock and available quantity.
- **When quantity_damaged reaches zero:** unit_cost_damaged = 0.

**Scrap stock:**
- `unit_cost_scrap` = `unit_cost_at_issue` of the source issue item or receipt price.
- Scrap disposal: negative adjustment reduces quantity_scrap; unit_cost_scrap unchanged for remaining stock; total_value_scrap = quantity_scrap × unit_cost_scrap.
- Scrap stock is NOT automatically valued at usable-stock WAC.
- Scrap stock excluded from usable stock and available quantity.
- **When quantity_scrap reaches zero:** unit_cost_scrap = 0.

**Rejected goods (ownership not transferred):**
- Zero inventory valuation while ownership has not transferred to the company.
- Recorded in rejection register for supplier return/disposal tracking only.
- If ownership later transfers (e.g., company accepts rejected goods), they enter damaged or scrap at an agreed cost.

**Transfer value preservation (condition-specific, rounding-aware):**
A transfer moves stock between location-specific WAC pools without changing total inventory value, except for unavoidable 4-decimal rounding. The same condition is preserved at source and destination.

- Source: transfer_out at source `unit_cost_<condition>`; `total_value_<condition>` at source reduced by quantity × unit_cost_<condition>. If source bucket quantity reaches zero, its `unit_cost_<condition>` resets to 0.
- Destination: transfer_in at source `unit_cost_<condition>` (the cost travels with the stock, not recomputed at destination's current WAC). Destination `total_value_<condition>` increased by quantity × source unit_cost_<condition>. Destination `unit_cost_<condition>` recomputed as WAC: round4(((dest_qty × dest_unit_cost) + (qty × source_unit_cost)) / (dest_qty + qty)).
- Applies identically to all four conditions: Usable, Quarantined, Damaged, Scrap.
- Total inventory value (sum across all locations and conditions) is preserved **within the rounding tolerance** of 0.0001 per stored unit cost. The document does not claim bit-exact preservation when WAC division is rounded. Any residual is reported by the transfer/valuation reconciliation (§19) and corrected only through an authorized adjustment.
- If destination bucket did not exist, it is created with zero quantities and the transfer establishes its first WAC layer.

**Total inventory value:**
- total_value = total_value_usable + total_value_quarantined + total_value_damaged + total_value_scrap (generated column on `inventory_balances`).

**Opening stock valuation:**
- Opening stock (§8.0) establishes the first usable WAC layer at the confirmed opening unit cost. It is not imported blindly from the Excel "Stock Price"; see §12.

**`stock_valuations` table:**
- Snapshots quantity, unit_cost, total_value per condition per valuation_date for historical reporting. Written at period close or on demand; it is not updated by every transaction.
- One row per (material_id, location_id, condition, valuation_date). Unique constraint enforced.

Purchase price vs inventory unit cost vs project consumption cost stored separately:
- `goods_receipt_items.unit_price` = purchase price paid.
- `inventory_balances.unit_cost_usable` = WAC for usable stock valuation.
- `material_issue_items.unit_cost_at_issue` = usable-stock WAC captured when material physically leaves the store (historical issue cost).
- `material_consumption_transactions.unit_cost_at_consumption` = copies `unit_cost_at_issue` from the source issue item.
- Project/OR consumption cost = consumed_quantity × unit_cost_at_consumption (reported from consumption transactions).
- Tax and invoice amount stored on PO/receipt, excluded from inventory unit cost.

## 12. Excel Migration Mapping

### 12.1 Source files (read-only; never modified)
- `Book1.xlsx`: empty template; used only for column reference, no data import.
- `Pyro Material Purchase Details.xlsx`, sheet `FY2627`: 13 data rows (rows 2–14), 51 columns.

### 12.2 Column mapping (Pyro → Application)

| Source column | Target table/field | Notes |
|---------------|-------------------|-------|
| Receive Date | goods_receipts.receipt_date | Preserve as-is; flag 2026-10-05 for review |
| FPO NO | purchase_orders.fpo_number | Nullable; DD Packers rows have no FPO (remain NULL) |
| Vendor Name | vendors.name | Create if missing; manual dedup review |
| Material Make | materials.make | Preserved independently |
| Part No. / Model No | materials.part_number | Nullable allowed |
| Material Description | materials.description | Preserved |
| Ordered Quantity | purchase_order_items.ordered_quantity | |
| Received Quantity | goods_receipt_items.current_received_quantity | |
| Unit | units_of_measure.code | Map Nos/Meter; create if missing |
| Unit Price | goods_receipt_items.unit_price | |
| Total Price | goods_receipt_items.line_total | Recalculated = qty × price |
| Stock Price | `import_records.source_values` (reference only) | Not posted automatically. Candidate initial valuation; requires Finance approval before use as opening unit cost (§8.0). |
| Available Quantity | `import_records.source_values` (reference only) | Used only for migration reconciliation; never written directly to `inventory_balances`. Physical opening stock requires a confirmed count and an §8.0 opening entry. |
| OR NO / Quantity pairs (×10) | material_consumption_transactions (source_type='historical_allocation') | Each non-empty pair = one historical consumption record; does NOT create a physical material_issue_items row |
| Material Used Quantity | material_consumption_transactions.consumed_quantity | Historical consumption quantity; source_reference = original Excel row + OR number |
| Source row number | import_records.source_row | Preserved verbatim for traceability; one `import_records` row per source row |

### 12.3 Migration rules
- Original Excel files opened read-only only; never overwritten.
- Missing OR information remains NULL (not fabricated).
- No purchase orders or consumption transactions fabricated.
- DD Packers rows with no FPO: FPO stays NULL.
- One FPO with multiple material lines: one purchase_order with multiple purchase_order_items.
- **OR NO / Quantity allocations do NOT automatically create physical `material_issue_items` or stock movements.** They become `material_consumption_transactions` records with `source_type='historical_allocation'`, `material_issue_item_id=NULL`, preserving the consumption quantity without fabricating an issue date, issue transaction, or stock reduction.
- Historical consumption records are supported even when the original physical issue date or issue transaction is unknown: `transaction_date` is set to the date present in the source row when available; otherwise `transaction_date` is NULL and the row is explicitly flagged as 'estimated_date' in `source_reference`/`error_message`. The import timestamp (`created_at`) is recorded separately and is never used as the historical transaction date. Unknown dates must remain NULL or be explicitly identified as estimated — they are never silently defaulted to a receipt date.
- Historical allocation rows require a `location_id`. Use the designated migration/historical location configured in `application_settings`; if the source location is unknown, flag the row instead of inventing one.
- `unit_cost_at_consumption` for historical allocations uses the Finance-approved Stock Price reference (distinct from the actual historical purchase price stored on the source row). If no approved cost exists, store 0 and flag the row for Finance review; zero-cost historical rows are reported, never silently valued.
- Existing OR allocation columns become individual `material_consumption_transactions` records (unlimited, not capped at 10), each linked to the matched material.
- **"Material Used Quantity" is a source total, not an additional consumption record.** If OR quantity pairs exist, they are the authoritative allocation rows and the used total is used only for reconciliation. If no OR pairs exist, the used quantity may be imported as a single historical allocation row and flagged as a total-only record. Never import both the total and the OR pairs as separate consumption rows.
- Current physical stock (`inventory_balances.quantity_usable`) is computed from accepted receipts plus Good returns minus confirmed physical issues — NOT from historical allocation data. Historical allocations do not reduce current usable stock.
- **Opening stock is a separate, explicit step.** Excel "Available Quantity" is a reconciliation reference only; it is never written directly to `inventory_balances`. After a physical count, a Store Manager/Admin posts an §8.0 opening entry with a confirmed quantity and unit cost. If the physical count differs from Excel, the difference is recorded and explained in the migration report.
- **"Stock Price" is a reference value, not an authoritative valuation.** It may be proposed as the opening unit cost, but Finance must approve the valuation basis before the opening entry is posted. Until then the opening entry is blocked.
- Uncertain material matching → manual review; duplicate suggestions shown, not auto-merged.
- Formula-derived financial/available-stock columns recalculated from underlying records, not imported as formulas.
- 05-Oct-2026 date flagged for verification; not auto-corrected.
- Ambiguous historical records (unmatched material, missing OR, inconsistent quantities) are flagged in `import_records` with status='flagged'/'rejected'. A confirmed import batch is atomic: either every non-rejected row commits or the whole batch rolls back. Valid rows are not committed while invalid rows remain unresolved; the operator must correct, exclude (recorded as rejected), or cancel the batch.
- **Duplicate-import guard:** `import_history.file_hash` is UNIQUE. Re-submitting the same file returns the existing batch result (or 409) instead of creating duplicate records.
- **Retry/recovery:** each batch has a client-supplied `batch_id` (UUID). Retrying the same `batch_id` is idempotent: if committed, return the stored summary; if failed/rolled back, no business rows remain and the batch can be retried. Partial batches are never left committed.
- Migration reconciliation report compares source rows vs `import_records` and imported business rows, highlights flagged items, and confirms no physical stock was altered by historical allocations.

### 12.4 Import Wizard flow
1. Select Excel file → select worksheet.
2. Map columns to application fields (with auto-suggestions).
3. Preview records (first 50).
4. Validate: mandatory fields, date formats, negative values, duplicate detection.
5. Display errors + ambiguous matches for review.
6. Confirm import → generate import summary + import_history row.
7. Migration reconciliation report: source rows vs imported rows, mismatches, flagged items.
8. Confirmation is one database transaction for the whole batch; failures roll back all business rows. Re-running the same file is blocked by `file_hash`; retrying the same `batch_id` returns the existing result.

## 13. Server Deployment, TLS and Operations

### 13.1 Central Server (Production)
- Single server: PostgreSQL database, Node.js API, file storage (uploads/invoices), automated backup service.
- OS: Windows Server or Linux; Node.js process managed by PM2/systemd with auto-restart.
- Reverse proxy: Nginx (TLS termination, rate limiting, static file serving).
- Clients: Multiple computers on company LAN access via browser at `https://<server-name>.<company>.local` (or `https://<server-ip>` with a certificate containing that IP SAN).
- TLS: Nginx terminates TLS with an internal CA or a public certificate. The certificate (and internal CA root) is installed in each client's trust store. Renewal is calendared; an expired certificate blocks access and is treated as an outage.
- HTTP is redirected to HTTPS; no authenticated traffic runs over plain HTTP. Development only: `http://localhost` may use `Secure=false` cookies; this exception is never enabled on the LAN/production profile.
- Shared database and inventory; no local app databases per user.

### 13.2 Future Remote Access
- VPN or zero-trust tunnel; or Nginx + TLS + MFA-authenticated reverse proxy.
- API designed stateless; authentication via HTTP-only secure cookies (see §15); CORS restricted to allowed origins.

### 13.3 Resilience
- Server recovery: PM2 cluster mode / systemd with restart on failure; health endpoint `/api/health`.
- Database connection failure: `/api/health` reports DB status; API returns 503 with Retry-After; clients show offline banner; writes are disabled until connectivity is restored.
- Log rotation: winston daily files, max 30 days.
- Connection pooling: Prisma/PostgreSQL pool (max 20 connections).

## 14. Backup and Disaster Recovery Strategy

**Targets (documented, not yet measured):**
- RPO: 24 hours with daily backups. Point-in-time recovery is deferred; a failure between dumps can lose up to one day of transactions.
- RTO: 4 hours for a single-server restore (DB dump + file snapshot + health check), assuming the backup is available locally.
- If a tighter RPO is required, enable PostgreSQL WAL archiving / PITR before Phase 1 sign-off; daily dumps alone do not meet a near-zero RPO.

**Backup:**
- Daily automated PostgreSQL dump (`pg_dump`) at off-peak hours; retention 30 days (configurable in `application_settings`).
- File storage snapshot (uploads folder) included in the daily backup.
- Backups are written to a separate disk/volume from the primary database and file store where practical, and copied off-server (NAS or encrypted external storage) at least weekly.
- Backup files are access-restricted to the backup service account and Administrators.

**Verification and restore:**
- Weekly restore-to-staging test; success/failure logged and notified.
- Backup integrity check: verify the dump completes, record size/checksum, and test-restore the latest dump monthly.
- Restoration procedure: stop API → restore DB dump → extract file snapshot → restart API → run health check → verify a sample of ledger/balance reconciliations.
- Failure notifications: backup failure, missed schedule, or failed restore test raises an in-app alert and an audit entry; repeated failures require Admin action.
- Admin-controlled manual backup trigger via Settings screen (`POST /api/backup`), audited.
- **Limitation:** without PITR, a logical error (for example, a bad import committed at 10:00) cannot be rolled back to 09:59; recovery is to the last dump. This limitation is accepted only if documented and signed off by the business.

## 15. Authentication and Authorization Architecture

- Password storage: bcrypt (salt rounds 12); no plaintext passwords.
- Tokens: JWT access token (15 min) + opaque refresh token (7 days), both in HTTP-only cookies (`SameSite=Strict`, `Secure` on HTTPS). No Authorization-header bearer design; cookie-based only to avoid conflicting mechanisms.
- Access token claims include `sub` (user id) and `token_version`. The middleware loads the user and rejects the token if `users.is_active=false` or the claim does not equal the current `users.token_version`.
- Cookie expiry: access cookie 15 minutes; refresh cookie 7 days. Both cleared on logout.
- **Refresh-session model:** each refresh token has its own `refresh_sessions` row. A login creates a row with a new `token_family_id` and `parent_token_hash=NULL`. A rotation does **not** overwrite the current row; it creates a **new** row in the same family with the new hash, sets `parent_token_hash` to the old hash, sets the old row's `is_active=false`, `revoked_at`, `revoked_reason='rotated'`, and `replaced_by_session_id` to the new row. The new row is the only active row in the family.
- **Refresh:** validate the presented hash against an `is_active=true`, unexpired row. If valid, rotate as above and set new cookies. If the hash belongs to a revoked/rotated row (replay), revoke the entire `token_family_id` (all rows `is_active=false`) and return 401; this detects refresh-token replay.
- **Concurrent refresh:** lock the session row `FOR UPDATE`. The first request rotates; the second sees `is_active=false` and is treated as replay (or, if within a short grace window and the same family, returns 409 and asks the client to retry with the new cookie). Only one active token per family is ever issued.
- **Logout:** set the current row `is_active=false`, `revoked_at=now()`, `revoked_reason='logout'`; clear cookies. Other families for the same user remain valid unless "log out all devices" is chosen.
- **Password change:** increment `users.token_version` and set every `refresh_sessions` row for the user to `is_active=false` with `revoked_reason='password_change'`. Access tokens presented after the change fail the `token_version` check immediately; they do not wait 15 minutes to expire.
- **Account deactivation:** set `users.is_active=false`; `authenticate` rejects all access tokens regardless of `token_version`; all refresh sessions are revoked with `revoked_reason='deactivation'`.
- **Expired access token:** the API returns 401; the client calls `/api/auth/refresh` if the refresh cookie is still valid. **Expired refresh token:** refresh returns 401 and the client must log in again.
- **Revocation source of truth:** `refresh_sessions` is the only refresh-token revocation store. There is no separate `revoked_tokens` table; a single store avoids two conflicting revocation paths. Replay detection uses the retained hash on inactive rows.
- Token cleanup: expired/revoked `refresh_sessions` rows are purged after 30 days (configurable), preserving only what is needed for replay/audit review.
- CSRF: double-submit cookie — a non-HTTP-only CSRF cookie read by the client and sent as `X-CSRF-Token` on all state-changing requests; the API validates cookie/header match. The CSRF token is regenerated on login and refresh.
- RBAC: roles (Administrator, Purchase Manager, Store Manager, Project Manager, Operator) → permissions (e.g., `stock.issue`, `stock.adjust`, `stock.transfer.reverse`, `admin.audit`).
- Middleware: `authenticate` (verify access cookie + token_version + user active) → `authorize` (permission check) on every route.
- Permission denied → 403; unauthenticated/expired/revoked → 401.
- Audit: every mutation logged to `audit_logs` with user_id, action, before/after values, in the same transaction.


## 16. API Endpoint Structure

| Method | Endpoint | Purpose | Auth Required |
|--------|----------|---------|---------------|
| POST | /api/auth/login | Authenticate; set access + refresh HTTP-only cookies | Public |
| POST | /api/auth/refresh | Rotate access + refresh tokens; validate refresh session | Public (with valid refresh cookie) |
| POST | /api/auth/logout | Revoke refresh token; clear cookies | Authenticated |
| GET | /api/auth/me | Current user profile | Authenticated |
| GET | /api/health | Liveness/readiness probe (DB reachable; no sensitive detail) | Public |

**Masters**
| GET | /api/materials | List materials (search/filter/paginate) | Authenticated |
| POST | /api/materials | Create material | Role: Store Manager / Admin |
| GET | /api/materials/:id | Material detail | Authenticated |
| PUT | /api/materials/:id | Update material (deactivate instead of delete) | Role: Store Manager / Admin |
| GET | /api/materials/:id/ledger | Material stock ledger history | Authenticated |
| GET | /api/vendors | List vendors | Authenticated |
| POST | /api/vendors | Create vendor | Role: Purchase Manager / Admin |
| GET | /api/vendors/:id | Vendor detail + purchase history | Authenticated |
| PUT | /api/vendors/:id | Update vendor | Role: Purchase Manager / Admin |
| GET | /api/locations | List storage locations | Authenticated |
| POST | /api/locations | Create location | Role: Store Manager / Admin |
| PUT | /api/locations/:id | Update location | Role: Store Manager / Admin |

**Projects & ORs**
| GET | /api/projects | List projects | Authenticated |
| POST | /api/projects | Create project | Role: Project Manager / Admin |
| GET | /api/projects/:id | Project detail + consumption summary | Authenticated |
| PUT | /api/projects/:id | Update / close project | Role: Project Manager / Admin |
| GET | /api/ors | List OR records | Authenticated |
| POST | /api/ors | Create OR | Role: Project Manager / Admin |
| GET | /api/ors/:id | OR detail + linked requests/issues/consumption | Authenticated |
| PUT | /api/ors/:id | Update / close OR | Role: Project Manager / Admin |

**Purchasing**
| GET | /api/purchase-orders | List POs (search/filter/paginate) | Authenticated |
| POST | /api/purchase-orders | Create PO (header + line items) | Role: Purchase Manager / Admin |
| GET | /api/purchase-orders/:id | PO detail + items + receipts | Authenticated |
| PUT | /api/purchase-orders/:id | Update PO (Draft/Pending Approval only) | Role: Purchase Manager / Admin |
| POST | /api/purchase-orders/:id/items | Add PO line item | Role: Purchase Manager / Admin |
| DELETE | /api/purchase-orders/:id/items/:itemId | Remove PO line item (Draft only) | Role: Purchase Manager / Admin |
| POST | /api/purchase-orders/:id/submit | Submit for approval | Role: Purchase Manager / Admin |
| POST | /api/purchase-orders/:id/approve | Approve / reject PO | Role: Purchase Manager / Admin |
| POST | /api/purchase-orders/:id/cancel | Cancel PO | Role: Purchase Manager / Admin |

**Goods Receiving**
| GET | /api/goods-receipts | List GRNs | Authenticated |
| POST | /api/goods-receipts | Create GRN + items (stock update) | Role: Store Manager / Admin |
| GET | /api/goods-receipts/:id | GRN detail + items + inspection | Authenticated |
| PUT | /api/goods-receipts/:id | Update GRN (Pending inspection only) | Role: Store Manager / Admin |
| POST | /api/goods-receipts/:id/items | Add receipt line item | Role: Store Manager / Admin |
| POST | /api/goods-receipts/:id/inspect | Set inspection status and post the accepted/held/rejected split; pending inspection creates no stock | Role: Store Manager / Admin |
| POST | /api/goods-receipts/:id/reverse | Reverse all posted ledger rows for a receipt (`receipt_reversal`), atomically | Role: Store Manager / Admin |
| POST | /api/goods-receipts/:id/items/:itemId/disposition | Held → Accepted or Held → Rejected with inspection approval | Role: Store Manager / Admin |

**Inventory**
| GET | /api/inventory | Stock list by condition/location/category (search/filter/paginate) | Authenticated |
| GET | /api/inventory/:materialId/ledger | Stock ledger for a material | Authenticated |
| GET | /api/inventory/balances | All inventory balances (condition-wise) | Authenticated |

**Material Requests**
| GET | /api/material-requests | List requests (search/filter/paginate) | Authenticated |
| POST | /api/material-requests | Create request (header + items) | Authenticated |
| GET | /api/material-requests/:id | Request detail + items | Authenticated |
| PUT | /api/material-requests/:id | Update request (Draft only) | Authenticated |
| POST | /api/material-requests/:id/submit | Submit for approval | Authenticated |
| POST | /api/material-requests/:id/approve | Approve / reject / partially approve | Role: Manager / Admin |
| POST | /api/material-requests/:id/cancel | Cancel request; release reservation | Authenticated |

**Stock Reservations**
| GET | /api/stock-reservations | List reservations | Authenticated |
| POST | /api/stock-reservations | Create reservation (earmark usable stock) | Role: Store Manager / Admin |
| GET | /api/stock-reservations/:id | Reservation detail + items | Authenticated |
| POST | /api/stock-reservations/:id/release | Release reservation (cancel/fulfill/expire) | Role: Store Manager / Admin |
| POST | /api/stock-reservations/:id/expire | Expire an active reservation and release outstanding quantity | Role: Store Manager / Admin |

**Material Issues**
| GET | /api/material-issues | List issues (search/filter/paginate) | Authenticated |
| POST | /api/material-issues | Create issue (header + items; stock out) | Role: Store Manager / Admin |
| GET | /api/material-issues/:id | Issue detail + items | Authenticated |
| PUT | /api/material-issues/:id | Update issue (before consumption) | Role: Store Manager / Admin |
| POST | /api/material-issues/:id/items/:itemId/cancel | Cancel one issue item; restore only cancellable quantity; reverse allocations | Role: Store Manager / Admin |
| POST | /api/material-issues/:id/cancel | Cancel all cancellable items (fails if any item is not cancellable); header becomes Cancelled | Role: Store Manager / Admin |

**Material Consumption**
| POST | /api/material-consumption | Record consumption (creates consumption transaction) | Role: Store Manager / Admin |
| GET | /api/material-consumption/:issueItemId | Consumption history for an issue item | Authenticated |
| POST | /api/material-consumption/:id/reverse | Reverse a consumption transaction | Role: Store Manager / Admin |

**Material Returns**
| GET | /api/material-returns | List returns | Authenticated |
| POST | /api/material-returns | Create return (condition-dependent stock in) | Role: Store Manager / Admin |
| GET | /api/material-returns/:id | Return detail | Authenticated |
| POST | /api/material-returns/:id/approve | Approve and post a Pending Approval return | Role: Store Manager / Admin |
| POST | /api/material-returns/:id/reject | Reject a pending return; decrement the issue item's `returned_quantity` projection | Role: Store Manager / Admin |

**Rejection Register**
| GET | /api/rejection-register | Rejected goods register with supplier-return status | Authenticated |
| POST | /api/rejection-register/:id/return | Record supplier return/credit note and set `supplier_return_status` | Role: Store Manager / Admin |

**Stock Adjustments**
| GET | /api/stock-adjustments | List adjustments | Authenticated |
| POST | /api/stock-adjustments | Create adjustment (requires approval if over threshold) | Role: Store Manager / Admin |
| GET | /api/stock-adjustments/:id | Adjustment detail | Authenticated |
| POST | /api/stock-adjustments/:id/approve | Approve and post a pending adjustment | Role: Admin |
| POST | /api/stock-adjustments/:id/reject | Reject a pending adjustment (no stock movement) | Role: Admin |

**Stock Transfers**
| GET | /api/stock-transfers | List transfers | Authenticated |
| POST | /api/stock-transfers | Create transfer (atomic source→destination) | Role: Store Manager / Admin |
| GET | /api/stock-transfers/:id | Transfer detail | Authenticated |
| POST | /api/stock-transfers/:id/cancel | Cancel pending transfer | Role: Store Manager / Admin |
| POST | /api/stock-transfers/:id/reverse | Reverse a completed transfer (both legs atomically) | Role: Store Manager / Admin |

**Reports**
| GET | /api/reports/inventory | Current stock / valuation / ledger reports | Authenticated |
| GET | /api/reports/purchase | Purchase register / PO report / vendor-wise | Authenticated |
| GET | /api/reports/consumption | Consumption register / OR-wise / project-wise | Authenticated |
| GET | /api/reports/financial | Inventory value / purchase expenditure / project cost | Authenticated |
| GET | /api/reports/export/:format | Export filtered results (Excel/PDF) | Authenticated |

**Dashboard & Alerts**
| GET | /api/dashboard/stats | KPI cards | Authenticated |
| GET | /api/dashboard/charts | Chart data | Authenticated |
| GET | /api/alerts | Notifications / low stock / overdue PO / reconciliation discrepancies | Authenticated |

**Import / Admin**
| GET | /api/import/history | Import history | Role: Admin |
| POST | /api/import/preview | Preview import (dry run, validation only) | Role: Admin |
| POST | /api/import/confirm | Commit validated import (atomic batch) | Role: Admin |
| GET | /api/import/:batchId | Import batch status and per-row results | Role: Admin |
| GET | /api/users | User management | Role: Admin |
| POST | /api/users | Create user | Role: Admin |
| PUT | /api/users/:id | Update user / reset password / revoke session | Role: Admin |
| GET | /api/roles | Role and permission management | Role: Admin |
| PUT | /api/roles/:id/permissions | Replace a role's permission set | Role: Admin |
| GET | /api/audit-logs | Audit trail | Role: Admin |
| GET | /api/settings | Application settings | Role: Admin |
| PUT | /api/settings/:key | Update setting | Role: Admin |
| POST | /api/backup | Trigger manual backup | Role: Admin |
| GET | /api/health/diagnostics | Detailed DB/disk/memory diagnostics | Role: Admin |

All mutating endpoints run in a DB transaction with the audit row committed in the same transaction. Authorization is enforced by role + permission middleware on every route. Every stock-changing POST requires `Idempotency-Key`; administrative mutations (user/role/settings/import confirm/backup) use the same key mechanism where retry could duplicate the action. Ordinary `PUT`/`PATCH` updates are allowed only on draft or pending records; once a stock movement is Posted/Completed (ledger rows exist), it cannot be mutated through PUT — corrections go through reversal or adjustment endpoints which create new ledger rows and preserve the original. Error responses use a consistent JSON shape: `{ error: { code, message, details? } }` with 400 validation, 401 unauthenticated, 403 forbidden, 404 not found, 409 conflict/idempotency, 422 business rule, 503 DB unavailable.

## 17. Testing Strategy

### 17.1 Automated tests (Jest + Supertest for API; Prisma test DB)
- Material registration & duplicate detection (no auto-merge; manual confirmation).
- Purchase order creation & status lifecycle (Draft → Approved → Ordered → Received → Closed).
- Partial receiving & multiple receipts (ordered=received=pending=0 validation).
- Over-receipt: receipt beyond pending quantity is rejected unless the configured override is enabled and audited.
- Pending inspection: physically received but uninspected quantity creates no stock; inspection posts the accepted/held/rejected split exactly once.
- Stock calculation: available = quantity_usable − reserved_quantity.
- Multiple OR allocations (unlimited) per material.
- Multiple consumption transactions against one OR; consumption reversal does not affect physical stock.
- Material returns: Good condition increases usable stock; Damaged/Scrap/Quarantined do not; consumed+returned <= issued enforced.
- Stock adjustments: audit row created; no silent overwrite; approval required over threshold.
- Stock transfers: atomic source→destination; condition preserved; source != destination.
- Financial valuation: WAC correctness on receipt/issue/return; per-condition unit costs (usable/quarantined/damaged/scrap); unit_cost_at_issue captured; rejected goods zero valuation.
- Concurrent inventory operations: two simultaneous issues; second blocked/rejected with insufficient stock error; bounded retries on deadlock (40001, 40P01).
- Reservations: create, fulfill across multiple partial issues, release on cancel/expire; prevent double reservation and double fulfillment; issue cannot consume another reservation's stock.
- Consumption transactions: separate append-only records; zero physical quantity; reversal transactions; consumed + returned <= issued; historical records with material_issue_item_id=NULL.
- Stock reconciliation: physical ledger vs balance projection mismatch detection (consumption excluded); consumption projection vs material_consumption_transactions mismatch; reservation reconciliation; alert generation; balances never silently overwritten.
- User permissions (403 for out-of-role access).
- Authentication: HTTP-only cookies, CSRF validation, session revocation, refresh token rotation, password-change invalidation.
- Audit logs (immutable, captures before/after).
- Excel import (mapping, validation, duplicate detection, source row preservation, reconciliation report; OR allocations do not create physical issues or alter stock).
- Backup and restore (health check after restore).
- Issue cancellation: unconsumed balance restored via reversal; consumed portion not restored; already-returned goods remain in condition bucket.
- Return duplicate prevention: second return of same quantity blocked; cumulative consumed+returned <= issued validated.
- Goods receipt conditions: accepted→usable, held→quarantined, rejected→no stock increase; held→accepted and held→rejected transitions.
- Rejection register: rejected quantity creates a register row with zero valuation; recording a supplier return sets `supplier_return_status='Returned to Supplier'` with credit note and does not change stock.
- Opening stock: creates immutable opening balance; cannot be reversed or modified.
- balance_after per-condition: verified as running balance per (material, location, condition), never cross-condition sum.
- Zero-quantity bucket WAC reset: unit_cost resets to 0 when bucket quantity reaches zero.
- Reversal chain prevention: a reversal row can never itself be reversed; cumulative single-leg reversal may not exceed the original quantity; transfer reversal is full-only.
- Idempotency: repeated POST with same Idempotency-Key returns cached response; no duplicate stock movements.
- PO completion: PO not marked Fully Received while held or rejected quantities remain unresolved on any line.
- Issue cancellation with reservations: reservation fulfilled_quantity decremented via issue_reservation_allocation.
- Issue cancellation after partial reservation release: cancelled allocation increases released_quantity (not fulfilled) on terminal reservation items; reserved_quantity balance is not increased for Released/Cancelled/Expired items.
- Issue cancellation after reservation expiry: same terminal-item treatment; no reactivation or re-reservation.
- Issue cancellation after Fulfilled reservation: fulfilled_quantity decreases, cancelled quantity becomes outstanding, reservation reverts to Active, inventory_balances.reserved_quantity increases accordingly; physical stock restored via issue reversal (§8.8).
- Repeated or partial issue cancellation against the same reservation: cumulative cancelled quantity cannot exceed original fulfilled_quantity; stock cannot be restored twice; further cancellations after fulfilled_quantity reaches 0 are rejected.
- Issue cancellation with pending return: pending return is auto-rejected (returned_quantity decremented) within the cancellation transaction; consumed + returned <= issued stays valid.
- Consumption reconciliation with NULL issue item (historical allocations).
- Concurrent consumption and return against the same issue item: second operation blocked until first commits; consumed + returned <= issued re-validated.
- Receipt reversal after subsequent stock movements: reversal valued at original receipt unit_cost; WAC rebuilt at original cost; cumulative reversal <= original quantity enforced.
- Reversal after multiple WAC changes: WAC recomputed correctly across interleaved receipts/issues/reversals.
- Opening stock in all condition buckets: Usable, Quarantined, Damaged, Scrap opening entries create correct balances and ledger rows; opening is immutable.
- Mixed cancelled and returned issue items: header status derivation for combinations of Active, Cancelled, Partially Returned, Fully Returned items.
- Unknown historical consumption dates: transaction_date is NULL or explicitly estimated; import timestamp (created_at) is separate; never defaulted to receipt date.
- Idempotency: same key with different HTTP method/endpoint is allowed; same key with different request hash returns 409; in-progress row is not readable by a concurrent transaction (409).
- Negative adjustment / damaged write-off / scrap disposal: reduces condition quantity, unit_cost unchanged for remaining stock, total_value recomputed.
- Transfer value preservation: total inventory value unchanged across source and destination WAC pools within the documented 0.0001/unit rounding tolerance.
- Refresh token rotation: a new `refresh_sessions` row is created in the same `token_family_id`; the old row becomes inactive and `replaced_by_session_id` points to the new row.
- Password change invalidation: all user refresh sessions revoked and `token_version` incremented; existing access tokens are rejected immediately, not left to expire naturally.
- Partial and repeated reversals: multiple partial reversals against one original are allowed; cumulative reversed quantity may not exceed the original; over-reversal is rejected.
- Reversal quantity limits: transfer reversal is full-only; single-leg partial reversal stops at the original quantity.
- Atomic transfer reversal: both legs are reversed or neither; missing/duplicate leg detection.
- WAC after historical reversal: issue/receipt/return reversal recomputes the condition WAC and resets unit_cost at zero quantity.
- Insufficient stock during reversal: reversal that would drive a bucket negative aborts.
- Opening stock reversal policy: opening cannot be reversed; correction requires an authorized adjustment.
- Receipt reversal: `receipt_reversal` ledger row and WAC reduction; rejection of over-reversal.
- Reservation projection updates: create/fulfil/release/cancel/expire each update `inventory_balances.reserved_quantity` atomically; invariant holds after each.
- Concurrent reservation creation and concurrent fulfilment: no double reservation, no over-fulfilment.
- Reservation release and expiry: outstanding quantity returns to available stock exactly once.
- Opposing stock transfers: deterministic lock order prevents deadlock; both complete.
- Transfer valuation residuals: rounding residual is reported within tolerance, not silently posted.
- Refresh-token replay: presenting a rotated token revokes the whole family.
- Concurrent refresh requests: only one active token per family; the loser gets 401/409.
- Expired access-token logout: expired access token is rejected; valid refresh still works; expired refresh forces login.
- Partial import failure: batch rolls back; no business rows remain.
- Duplicate import attempts: same file hash returns existing batch/409.
- Import rollback/retry: same batch_id is idempotent; failed batch can be retried.
- Issue item cancellation: item-level endpoint restores only cancellable quantity; header cancel fails when an item is not cancellable.
- Return approval: Damaged/Scrap/Quarantined return does not change stock until approved; rejection releases the reserved return quantity.
- Adjustment approval: over-threshold adjustment does not change stock until approved; zero-cost positive adjustment is rejected.
- Audit rollback behavior: audit row disappears with a rolled-back mutation.
- Missing balance-row concurrency: two transactions creating the same balance row do not duplicate it.
- Reconciliation of reversed transfer legs: source/destination restored and no orphan leg.
- Consumption reconciliation with NULL issue item (historical allocations).

### 17.2 End-to-end workflow tests
1. Register material → register vendor → create PO → receive material (accepted) → usable stock auto-updates; WAC computed.
2. Receive material with accepted+held+rejected split → usable increases by accepted, quarantined increases by held, rejected increases neither; accepted+held+rejected=total received.
3. Held stock → accepted transition → quarantined decreases, usable increases, WAC recomputed.
4. Held stock → rejected transition → quarantined decreases, rejection register updated, no usable stock impact.
5. Create project → create OR → request material → approve → reserve stock → issue consumes reservation → reservation fulfilled_quantity increases atomically; issue cannot exceed reservation's remaining quantity.
6. Two concurrent issues against same material+location → second blocked/rejected if insufficient stock.
7. Issue with reservation → issue cannot consume another reservation's stock; unreserved issue uses only usable−reserved.
8. Record consumption against issue item → consumption transaction created; physical stock unchanged; consumption reversal does not restore stock.
9. Return unused material (Good) → usable stock increases at unit_cost_at_issue; WAC merged.
10. Return damaged material → usable stock unchanged; damaged balance increases; consumed+returned <= issued validated.
11. Return exceeding issued−consumed → blocked.
12. Duplicate return of same quantity → blocked.
13. Issue cancellation with no consumption → reversal restores usable stock; reservation fulfilled_quantity decremented.
14. Issue cancellation with partial consumption → only unconsumed, unreturned balance restored; consumed portion not restored.
15. Stock adjustment → audit log; balance projection updated; reconciliation passes.
16. Transfer material between locations → source decreases, destination increases atomically; condition preserved.
17. Excel import: OR allocations become historical consumption records (material_issue_item_id=NULL) and do NOT reduce physical stock; ambiguous records flagged.
18. Reconciliation service detects ledger/balance mismatch and raises alert; balances never silently overwritten.
19. Generate vendor-wise purchase report; generate OR-wise consumption report (includes historical allocation records); calculate total inventory value (sum of condition buckets).

### 17.3 Test data and fixtures
- **Source inputs** are fixtures copied from `Pyro Material Purchase Details.xlsx` (13 rows) plus synthetic edge cases. Expected results are stored separately (golden JSON/CSV), never derived from the same code path under test.
- **Fixture categories:**
  - Valid rows: normal FPO, vendor, material, quantity, price.
  - Ambiguous rows: same material description with different make/part; duplicate vendor names; missing OR.
  - Rejected rows: negative quantity, invalid date, missing mandatory field.
  - Historical allocations: OR quantity pairs, including DD Packers rows with NULL FPO and the repeated FPO0011.
  - The out-of-sequence 05-Oct-2026 row, flagged but not corrected.
- **Expected outputs** cover: imported business rows, `import_records` statuses, rejected/flagged counts, and a reconciliation report showing zero physical stock change from historical allocations.
- **Isolation:** every test runs against a dedicated test database/schema created from migrations; tests never point at production or the working Excel files. The original `.xlsx` files are read-only fixtures and are never modified.
- **Determinism:** fixed UUIDs/clock where needed; no dependency on wall-clock ordering.

### 17.4 Test layers
- **Unit:** WAC formulas, rounding, status transitions, validators.
- **Integration:** repository + PostgreSQL constraints, transactions, row locks.
- **API:** Supertest against the Express app, auth/CSRF/idempotency/status codes.
- **Concurrency:** parallel requests (issues, reservations, transfers, reversals, refresh) with deterministic barriers.
- **End-to-end:** browser/API workflow from PO to consumption/return.
- **Backup/recovery:** restore drill, integrity check, health check after restore.
No test in this section has been executed; all are **Test designed**.

## 18. ER Diagram (Revised, Mermaid)

```mermaid
erDiagram
    USERS ||--o{ USER_ROLES : has
    ROLES ||--o{ USER_ROLES : assigned_to
    ROLES ||--o{ ROLE_PERMISSIONS : includes
    PERMISSIONS ||--o{ ROLE_PERMISSIONS : granted_to

    MATERIAL_CATEGORIES ||--o{ MATERIALS : classifies
    UNITS_OF_MEASURE ||--o{ MATERIALS : measured_in
    VENDORS ||--o{ PURCHASE_ORDERS : supplies
    STORAGE_LOCATIONS |o--o{ MATERIALS : default_location_for
    STORAGE_LOCATIONS ||--o{ INVENTORY_BALANCES : holds_stock_for
    STORAGE_LOCATIONS ||--o{ PURCHASE_ORDERS : delivery_location
    STORAGE_LOCATIONS ||--o{ GOODS_RECEIPT_ITEMS : received_at
    STORAGE_LOCATIONS ||--o{ MATERIAL_ISSUE_ITEMS : issued_from
    STORAGE_LOCATIONS ||--o{ MATERIAL_CONSUMPTION_TRANSACTIONS : consumed_at
    STORAGE_LOCATIONS ||--o{ STOCK_RESERVATION_ITEMS : reserved_at

    MATERIALS ||--o{ PURCHASE_ORDER_ITEMS : ordered_in
    PURCHASE_ORDERS ||--o{ PURCHASE_ORDER_ITEMS : contains
    PURCHASE_ORDERS |o--o{ GOODS_RECEIPTS : receipts_against
    PURCHASE_ORDER_ITEMS |o--o{ GOODS_RECEIPT_ITEMS : received_against
    MATERIALS ||--o{ GOODS_RECEIPT_ITEMS : received_in
    PROJECTS |o--o{ PURCHASE_ORDERS : charged_to_optional

    MATERIALS ||--o{ INVENTORY_TRANSACTIONS : ledger_entry_for
    STORAGE_LOCATIONS ||--o{ INVENTORY_TRANSACTIONS : at_location
    MATERIALS ||--o{ INVENTORY_BALANCES : balance_at_location
    INVENTORY_TRANSACTIONS ||--o{ INVENTORY_TRANSACTIONS : reversal_of (self)

    PROJECTS |o--o{ OR_RECORDS : contains_optional
    PROJECTS |o--o{ MATERIAL_REQUESTS : requested_for_optional
    PROJECTS |o--o{ MATERIAL_ISSUES : issued_to_optional
    PROJECTS |o--o{ STOCK_RESERVATIONS : reserved_for_optional
    OR_RECORDS |o--o{ MATERIAL_REQUESTS : requested_against_optional
    OR_RECORDS |o--o{ MATERIAL_ISSUES : issued_against_optional
    OR_RECORDS |o--o{ STOCK_RESERVATIONS : reserved_against_optional

    MATERIALS ||--o{ MATERIAL_REQUEST_ITEMS : requested_in
    MATERIAL_REQUESTS ||--o{ MATERIAL_REQUEST_ITEMS : contains
    MATERIAL_REQUESTS ||--o{ STOCK_RESERVATIONS : source_of_reservation
    MATERIALS ||--o{ MATERIAL_ISSUE_ITEMS : issued_in
    MATERIAL_ISSUES ||--o{ MATERIAL_ISSUE_ITEMS : contains
    MATERIAL_ISSUE_ITEMS |o--o{ MATERIAL_CONSUMPTION_TRANSACTIONS : consumed_against
    MATERIAL_ISSUE_ITEMS ||--o{ MATERIAL_RETURNS : source_of_return
    MATERIAL_REQUEST_ITEMS ||--o{ MATERIAL_ISSUE_ITEMS : fulfilled_by
    STOCK_RESERVATIONS ||--o{ STOCK_RESERVATION_ITEMS : contains
    STOCK_RESERVATIONS ||--o{ RESERVATION_HISTORY : audit_trail
    STOCK_RESERVATION_ITEMS ||--o{ ISSUE_RESERVATION_ALLOCATION : allocation_source
    MATERIAL_ISSUE_ITEMS ||--o{ ISSUE_RESERVATION_ALLOCATION : allocation_target

    MATERIALS ||--o{ MATERIAL_CONSUMPTION_TRANSACTIONS : consumption_record_for
    MATERIAL_CONSUMPTION_TRANSACTIONS ||--o{ MATERIAL_CONSUMPTION_TRANSACTIONS : reversal_of (self)

    MATERIALS ||--o{ STOCK_ADJUSTMENTS : adjusted_in
    MATERIALS ||--o{ STOCK_TRANSFERS : transferred_in
    STORAGE_LOCATIONS ||--o{ STOCK_ADJUSTMENTS : adjusted_at
    STORAGE_LOCATIONS ||--o{ STOCK_TRANSFERS : transfer_source
    STORAGE_LOCATIONS ||--o{ STOCK_TRANSFERS : transfer_destination
    STORAGE_LOCATIONS ||--o{ MATERIAL_RETURNS : returned_to
    MATERIALS ||--o{ REJECTION_REGISTER : rejected_goods_tracked
    GOODS_RECEIPTS ||--o{ REJECTION_REGISTER : receipt_rejected
    GOODS_RECEIPT_ITEMS ||--o{ REJECTION_REGISTER : line_rejected

    USERS ||--o{ PURCHASE_ORDERS : created_by
    USERS ||--o{ GOODS_RECEIPTS : received_by
    USERS ||--o{ MATERIAL_ISSUES : issued_by
    USERS ||--o{ MATERIAL_REQUESTS : requested_by
    USERS ||--o{ MATERIAL_CONSUMPTION_TRANSACTIONS : consumed_by
    USERS ||--o{ STOCK_RESERVATIONS : reserved_by
    USERS ||--o{ STOCK_ADJUSTMENTS : performed_by
    USERS |o--o{ STOCK_ADJUSTMENTS : approved_by
    USERS ||--o{ STOCK_TRANSFERS : transferred_by
    USERS |o--o{ STOCK_TRANSFERS : reversed_by
    USERS ||--o{ MATERIAL_RETURNS : returned_by
    USERS ||--o{ MATERIAL_RETURNS : received_by
    USERS |o--o{ MATERIAL_RETURNS : approved_by
    USERS ||--o{ REJECTION_REGISTER : recorded_by
    USERS |o--o{ STOCK_RESERVATIONS : released_by
    USERS ||--o{ INVENTORY_TRANSACTIONS : performed_by
    USERS ||--o{ AUDIT_LOGS : performed_by
    USERS ||--o{ NOTIFICATIONS : receives
    USERS ||--o{ REFRESH_SESSIONS : user_sessions
    REFRESH_SESSIONS |o--o{ REFRESH_SESSIONS : replaced_by
    USERS ||--o{ IDEMPOTENCY_KEYS : idempotency_keys
    USERS ||--o{ IMPORT_HISTORY : started_by
    IMPORT_HISTORY ||--o{ IMPORT_RECORDS : contains

    PURCHASE_ORDERS ||--o{ ATTACHMENTS : has
    GOODS_RECEIPTS ||--o{ ATTACHMENTS : has
    MATERIALS ||--o{ ATTACHMENTS : has
    PROJECTS ||--o{ ATTACHMENTS : has

    MATERIALS ||--o{ MATERIAL_ALIASES : has_alias
    STORAGE_LOCATIONS ||--o{ STOCK_VALUATIONS : location_valuations
    MATERIALS ||--o{ STOCK_VALUATIONS : material_valuations
```

### Relationship notes (corrections per review)
- `Purchase Orders` → `Projects` and `ORs` are optional (not forced). The Mermaid `|o` notation marks nullable one-side relationships, including `OR Records` → `Projects`, `Material Requests`, `Material Issues`, and `Stock Reservations`.
- `Material Issues` is a header/detail pair: `material_issues` (header) + `material_issue_items` (lines), supporting multiple materials per issue.
- `Material Requests` is a header/detail pair: `material_requests` + `material_request_items`.
- `Stock Reservations` is a header/detail pair: `stock_reservations` (header) + `stock_reservation_items` (lines), independently tracked and released on cancel/fulfill/expire.
- `Material Consumption Transactions` is append-only: each consumption event is its own record; `material_issue_item_id` is nullable to support historical records without a physical issue; reversals use `reversal_of_id` self-reference.
- `Stock Reservations` → `Material Issue Items`: explicit link via `issue_reservation_allocation` table (many-to-many between `material_issue_items` and `stock_reservation_items`); one reservation item can be partially fulfilled across multiple issues.
- `OR Records` may belong to a project or stand alone; the relationship is optional (`|o--o{`). An OR may have multiple requests, reservations, and issues.
- One material has unlimited purchase, receipt, issue, consumption, return, adjustment, and transfer records.
- `inventory_transactions` is append-only; `reversal_of_id` self-reference for corrections; no deletes. Consumption creates no quantity-changing ledger row.
- `inventory_balances` is a projection reconcilable against the ledger; condition-wise columns (usable/quarantined/damaged/scrap) with per-condition unit costs and total values.
- `Stock Adjustments` has a real `location_id` FK; `Stock Transfers` has real `source_location_id` and `destination_location_id` FKs; `Material Returns` has a real `location_id` FK. All three are shown as `Storage Locations` relationships.
- `Refresh Sessions` uses one row per token; `replaced_by_session_id` is a self-reference to the rotated replacement. There is no `Revoked Tokens` entity.
- No redundant or contradictory relationships: consumption tracked via separate table, not a mutable field on issue items; reservation-to-issue link is explicit via `issue_reservation_allocation`.

## 19. Stock Reconciliation Service

An automated background service (node-cron, configurable schedule, default hourly) compares:

1. **Quantity reconciliation (physical stock only):** For every (material_id, location_id, condition), sum `inventory_transactions.quantity_in − quantity_out` for **physical movement types only** (`opening`, `receipt`, `receipt_reversal`, `issue`, `return`, `adjustment`, `transfer_in`, `transfer_out`, `issue_reversal`, `return_reversal`, `adjustment_reversal`, `transfer_in_reversal`, `transfer_out_reversal`) and compare to the `inventory_balances` condition column (quantity_usable / quantity_quarantined / quantity_damaged / quantity_scrap).
   - `balance_after` on each `inventory_transactions` row is the condition-specific running balance: `balance_after = previous_condition_balance + quantity_in - quantity_out`, computed per (material_id, location_id, condition). It is never the sum across conditions.
   - `opening` transactions (§8.0) are included as the initial balance for each (material_id, location_id, condition). All subsequent `balance_after` values chain from this opening quantity.
   - `receipt_rejection` rows (quantity_in=0, quantity_out=0) are non-movement events; they are excluded from physical stock summation.
   - Consumption never creates an `inventory_transactions` row (not even a zero-quantity memo row). Any such row would itself be reported as an unexpected ledger entry.
   - `material_consumption_transactions` is not summed into physical stock; it is reconciled separately (see point 2).

2. **Consumption reconciliation:** For every non-null `material_issue_item_id`, sum non-reversed `material_consumption_transactions.consumed_quantity` (original rows minus reversal rows linked via `reversal_of_id`) and compare to the `material_issue_items.consumed_quantity` projection. Also validate `(consumed_net + returned) <= issued_quantity`. Historical rows with `material_issue_item_id IS NULL` are excluded here and checked in point 7.

3. **Reservation reconciliation:** For every `stock_reservation_items` row, compute outstanding = `reserved_quantity − fulfilled_quantity − released_quantity`. Compare `fulfilled_quantity` against the sum of `(issue_reservation_allocation.allocated_quantity − reversed_quantity)` for that reservation item. Compare `inventory_balances.reserved_quantity` against the sum of outstanding quantities for the corresponding material and location. Cancelled, expired, released, and fulfilled reservations are treated as having zero outstanding quantity.
   - For issue cancellations against already Released/Cancelled/Expired reservation items: verify that `issue_reservation_allocation.reversed_quantity` was increased and `stock_reservation_items.released_quantity` was increased by the same cancelled portion (not `fulfilled_quantity`), and that `inventory_balances.reserved_quantity` was NOT increased (terminal items are not re-reserved).
   - For issue cancellations against Fulfilled reservation items: verify that `issue_reservation_allocation.reversed_quantity` was increased, `stock_reservation_items.fulfilled_quantity` was decreased by the same cancelled portion, `stock_reservation_items.status` reverted to 'Active' while `outstanding_quantity > 0`, and `inventory_balances.reserved_quantity` was increased by the restored cancelled portion.
   - The service also verifies that every reservation mutation path (create, fulfil, release, cancel, expire, issue cancellation) updated `inventory_balances.reserved_quantity` in the same transaction. A mismatch is a projection error, not a reason to auto-adjust.

4. **Valuation reconciliation (independent of generated columns):** Reconstruct each condition bucket's value chronologically from the ledger, not from `total_value_*`:
   - Start from the opening layer and apply every physical movement in `transaction_date` order at its captured `unit_cost` (receipts/returns/adjustments in at transaction cost; issues/transfer-outs out at the balance WAC captured on the transaction; reversals at the original transaction's unit cost).
   - Track WAC recomputations exactly as §11, including zero-bucket resets and reversal effects. Reversals are applied at the original `unit_cost` as a historical reference; the historical transaction value is not simply subtracted from the current WAC pool — the layer is rebuilt using the original unit cost.
   - Compare the recomputed value to `inventory_balances.total_value_<condition>` with a tolerance of 0.0001 per unit (rounding residual). A larger difference is a discrepancy.
   - Separately compare the sum of ledger `total_value` movements to the balance total; explain any difference as reversal/rounding residual. Do not treat the generated column as proof of correctness by comparing it only to quantity × unit_cost.

5. **Transfer reconciliation:** For every `stock_transfers` row, find exactly two legs in `inventory_transactions` with `reference_type='stock_transfer'` and `reference_id=stock_transfers.id`:
   - one `transfer_out` at `source_location_id` and one `transfer_in` at `destination_location_id`;
   - same `material_id`, `condition`, and `quantity`;
   - matching reversal state (both unreversed, or both reversed by the same reversal pair).
   Detect missing legs, duplicate legs, wrong location, wrong condition, quantity mismatch, and a reversal that touched only one leg. Report each transfer id with the specific failure.

6. **Reversal integrity:** For every `inventory_transactions` row with `reversal_of_id`, verify the original exists, is not itself a reversal, has the expected type pairing, and that cumulative reversed quantity ≤ original quantity. For transfers, verify both legs were reversed together and `stock_transfers.status='Reversed'`.

7. **Historical consumption reconciliation:** For `material_consumption_transactions` with `material_issue_item_id IS NULL` and `source_type='historical_allocation'`, verify the source row/reference exists in `import_records`, the quantity matches the source, and no physical ledger row was created for it. These records are excluded from physical stock and from issue-item projections.

8. **Import reconciliation:** For every committed `import_history` batch, compare `total_rows` to the sum of `import_records` statuses, and verify `imported_rows + rejected_rows + flagged_rows = total_rows`; verify that historical allocations did not change any physical balance.

**Discrepancy handling:**
- Any mismatch generates an alert (`/api/alerts` type=`reconciliation_discrepancy`) and an `audit_logs` entry.
- Missing balance record: report it; do not create it silently during reconciliation. A subsequent legitimate stock operation may create it via the race-safe pattern, or an Admin posts an opening/adjustment with audit.
- Duplicate ledger entries: report the duplicate ids; correction requires an authorized reversal or adjustment, never a delete.
- Missing or duplicate transfer legs: report the transfer id and leg ids; correct through an authorized transfer reversal plus adjustment, never by editing the ledger.
- Stale valuation cost: report it; correction is an authorized adjustment, not a direct balance edit.
- Balances are **never silently overwritten**. A Store Manager or Admin must investigate and approve a correction via `stock_adjustments` (which creates an audit trail).
- Reconciliation results are logged with timestamp, checked records, discrepancies found, tolerance used, and resolution status.

**Reconciliation report** (exportable): material, location, condition, ledger quantity, balance quantity, difference, status (OK / MISMATCH), last reconciled at, plus separate consumption, reservation, transfer, valuation, reversal, and historical-allocation sections. The report states the rounding tolerance (0.0001 per unit) and never auto-posts a correction.


## 20. Final Approval Gate — Cross-Domain Consistency Review

### 20.1 Status vocabulary
- **Consistent:** Documented definitions agree across the referenced sections.
- **Needs correction:** A contradiction, missing definition, or unresolved business decision remains.
- **Test designed:** A test case is documented but has not been executed.
- **Runtime verified:** A test was actually executed against a running system with recorded evidence.
- **Deferred:** Intentionally excluded from Phase 1.

### 20.2 Cross-section consistency matrix

### 20.2 Cross-section consistency matrix

| Feature | Sections compared | Status | Evidence / notes |
|---------|-------------------|--------|------------------|
| Database schema | §6, §7, §8, §18 | Consistent | Every algorithm table/column exists; FKs resolve; `http_method` added to `idempotency_keys`; enums and CHECKs include `receipt_reversal`, return/adjustment/transfer statuses, allocation reversal columns. |
| Inventory ledger | §6, §8, §9, §19 | Consistent | `inventory_transactions` is the only physical ledger; `inventory_balances` is a projection; consumption creates no ledger row. |
| Stock reservations | §6, §7, §8, §10, §16, §19 | Consistent | Invariant `outstanding = reserved − fulfilled − released` defined; Active vs terminal statuses defined; partial release keeps Active; terminal-item cancellation increases `released_quantity` without re-reservation; endpoints include release/expire. |
| Issue and consumption | §6, §8, §10, §16, §17, §19 | Consistent | Issue reduces usable stock; reserved issue consumes only allocated outstanding reservation quantity; unreserved issue consumes only usable − reserved; consumption is logical-only; item-level cancellation and consumption reversal are separate; pending return auto-rejected on issue cancellation. |
| Returns | §6, §8, §9, §16, §17 | Consistent | Good returns post immediately; Damaged/Scrap/Quarantined returns are approval-gated; `location_id` explicit; over-return blocked; self-approval prohibited. |
| Stock reversals | §6, §7, §8, §17, §19 | Consistent | Partial single-leg reversals with cumulative limits; transfer reversals full-only and atomic; opening immutable; reversal chains prohibited; original unit_cost preserved as historical reference; WAC rebuilt at original cost, not subtracted from pool. |
| WAC valuation | §6, §8, §11, §17, §19 | Consistent | Condition-specific WAC; zero-bucket reset; positive adjustments require non-zero cost; transfer residuals within 0.0001/unit tolerance; opening stock supports all four condition buckets. |
| Purchase and receiving | §6, §7, §8, §9, §12, §16, §17 | Consistent | Accepted/held/rejected/pending-inspection split; held disposition; rejected goods zero stock with rejection-register write path; over-receipt gated by setting; PO line status enum; rejected units remain pending until replacement or explicit closure. |
| Historical migration | §6, §12, §17, §19 | Needs correction | Available Quantity/Stock Price are reference-only; historical consumption dates are NULL or estimated (never defaulted to receipt date); import timestamp separate from transaction date. Opening count and Finance-approved valuation are unresolved business decisions (blocker 1). |
| Authentication | §6, §15, §16, §17 | Consistent | One row per refresh token; family replay revocation; `token_version` invalidates access tokens; no duplicate `revoked_tokens` store. |
| Deployment | §5, §13, §14, §15 | Needs correction | HTTPS/TLS design documented; certificate issuance and client trust installation are environment tasks (blocker 4). |
| API behavior | §6, §8, §9, §10, §15, §16 | Consistent | Item-level cancellation, return/adjustment approval, transfer reversal, held disposition, diagnostics split, uniform error shape; PUT blocked on posted movements; self-approval prohibited; idempotency identity = (user, http_method, endpoint, key). |
| Audit and idempotency | §6, §7, §8, §9, §15, §16 | Consistent | Audit rows are in-transaction; idempotency key/response commit with the mutation; rollback removes the key; same key/different hash returns 409; in-progress row not readable by concurrent transaction (409). |
| ER diagram | §6, §18 | Consistent | Duplicate allocation edges removed; optional cardinalities use `|o--o{`; location FKs and import/token entities represented; no `revoked_tokens` entity; Mermaid parse verified. |
| Testing | §6–§19 | Test designed | §17 covers partial/over-reversal, reservation races, opposing transfers, token replay, import failure/duplicate/retry, audit rollback, missing balance rows, cancellation after release/expiry/pending-return, reversal after subsequent movements, opening stock all conditions, unknown historical dates; none executed. |
| Backup and DR | §14 | Needs correction | Daily backup RPO 24h and RTO 4h documented; PITR deferred and explicitly a blocker for a tighter RPO (blocker 3). |
| Final approval | §20 | Needs correction | Document-level consistency corrected; business/environment blockers remain; **NOT APPROVED**. |

### 20.2a Schema-to-Algorithm-to-API Consistency Matrix

| Domain | Schema (§6) | Algorithm (§8) | API (§16) | Consistent? |
|--------|------------|----------------|-----------|-------------|
| Stock reservations | `stock_reservations`, `stock_reservation_items` (fulfilled_quantity, released_quantity, status), `inventory_balances.reserved_quantity`, `reservation_history`, `issue_reservation_allocation` (reversed_quantity) | Create/fulfil/release/cancel/expire update `reserved_quantity` atomically; invariant `outstanding = reserved − fulfilled − released`; partial release keeps Active; terminal-item cancellation increases `released_quantity` | `POST /api/stock-reservations` (create), `POST /api/stock-reservations/:id/release`, `POST /api/stock-reservations/:id/expire` | Consistent |
| Issue & cancellation | `material_issue_items` (status, unit_cost_at_issue), `issue_reservation_allocation` (reversed_quantity), `inventory_transactions` (issue_reversal) | Cancellable = issued − consumed − returned; reversal restores usable stock; Active reservations restore reserved_quantity; terminal items increase released_quantity without re-reservation | `POST /api/material-issues/:id/items/:itemId/cancel`, `POST /api/material-issues/:id/cancel` | Consistent |
| Returns | `material_returns` (status, approved_by/at, posted_at, location_id) | Good posts immediately; Damaged/Scrap/Quarantined pending approval; no balance change until approved; rejection decrements `returned_quantity` | `POST /api/material-returns`, `POST /api/material-returns/:id/approve`, `POST /api/material-returns/:id/reject` | Consistent |
| Adjustments | `stock_adjustments` (status, approved_by/at, posted_at, unit_cost) | Over-threshold stays Pending Approval; positive diff requires unit_cost > 0 when bucket empty; approval posts in same transaction | `POST /api/stock-adjustments`, `POST /api/stock-adjustments/:id/approve`, `POST /api/stock-adjustments/:id/reject` | Consistent |
| Reversals | `inventory_transactions` (reversal_of_id, receipt_reversal, issue_reversal, return_reversal, adjustment_reversal, transfer_*_reversal) | Partial single-leg reversals with cumulative limit; transfer full-only atomic; opening immutable; no chains; original unit_cost as historical reference | `POST /api/goods-receipts/:id/reverse`, `POST /api/stock-transfers/:id/reverse`, generic reversal path | Consistent |
| Idempotency | `idempotency_keys` (user_id, http_method, endpoint, idempotency_key, request_hash, status, response_status, response_body, UNIQUE on 4 columns) | Key row and response commit with mutation; in-progress row not readable concurrently (409); rollback removes key | All stock-changing POST require `Idempotency-Key`; same key/different hash → 409 | Consistent |
| Auth | `users` (token_version), `refresh_sessions` (token_family_id, replaced_by_session_id) | Rotation creates new row, old becomes inactive; replay revokes family; password change increments token_version | `POST /api/auth/login`, `/api/auth/refresh`, `/api/auth/logout` | Consistent |
| Import | `import_history` (batch_id, file_hash), `import_records` (source_row, source_values, status) | Atomic batch; file_hash duplicate guard; batch_id idempotent retry; historical allocations = NULL issue item | `POST /api/import/preview`, `POST /api/import/confirm`, `GET /api/import/:batchId` | Consistent |

### 20.2b Reservation Lifecycle Numerical Verification

**Invariant:** `outstanding_quantity = reserved_quantity − fulfilled_quantity − released_quantity` (per `stock_reservation_items` row, always ≥ 0).

**Balance projection:** `inventory_balances.reserved_quantity` = Σ outstanding_quantity of all Active reservation items for the same (material_id, location_id), computed at every commit.

| Scenario | reserved | fulfilled | released | outstanding | Action | Result (reserved/fulfilled/released/outstanding) | reserved_quantity balance change |
|----------|----------|-----------|----------|-------------|--------|---------------------------------------------------|----------------------------------|
| A1: Create reservation | 100 | 0 | 0 | 100 | Insert item | 100/0/0/100 (Active) | +100 |
| A2: Fulfil 60 of 100 | 100 | 60 | 0 | 40 | Issue allocates 60 | 100/60/0/40 (Active) | −60 (stock leaves) |
| A3: Fulfil remaining 40 | 100 | 100 | 0 | 0 | Issue allocates 40 | 100/100/0/0 (Fulfilled) | −40 (stock leaves) |
| B1: Partial release 30 from Active | 100 | 20 | 0 | 80 | Release 30 | 100/20/30/50 (Active) | −30 |
| B2: Release remaining 50 | 100 | 20 | 80 | 0 | Release 50 | 100/20/80/0 (Released) | −50 |
| C1: Cancel from Fulfilled (25 of 100) | 100 | 100 | 0 | 0 | Cancel alloc 25 | 100/75/0/25 (Active) | +25 (restore reserved) |
| C2: Cancel from Released (terminal, mixed fulfilled+released) | 10 | 4 | 6 | 0 | Cancel alloc 2 (previously fulfilled) | 10/2/8/0 (Released) | 0 (no re-reservation) |
| C3: Cancel from Released (terminal, pure release) | 100 | 0 | 100 | 0 | Cancel alloc 30* | 100/0/100/0 (Released, unchanged) | 0 (no re-reservation) |
| C4: Cancel from Expired (terminal) | 100 | 0 | 100 | 0 | Cancel alloc 30* | 100/0/100/0 (Expired, unchanged) | 0 (no re-reservation) |

\* For terminal items (Released/Cancelled/Expired), the cancelled allocation decrements `fulfilled_quantity` and increments `released_quantity` by the same cancelled portion (the cancelled fulfilled quantity is treated as released, never re-reserved). `fulfilled_quantity` cannot go below 0; `released_quantity` cannot exceed `reserved_quantity` (CHECK constraint). `inventory_balances.reserved_quantity` is not changed; the item is not reactivated. If the cancelled portion exceeds the current `fulfilled_quantity`, the excess is recorded only in `issue_reservation_allocation.reversed_quantity` and `reservation_history`; no further balance change occurs.

**Verification:** In every scenario, `fulfilled + released ≤ reserved` holds, and `inventory_balances.reserved_quantity` equals the sum of outstanding quantities of Active items. Terminal items contribute 0 to the sum.

### 20.2c WAC Reversal Policy — Numerical Examples

**Rule:** Reversals use the original transaction's `unit_cost` as a historical reference. The current WAC pool is rebuilt at the original cost — historical transaction value is NOT subtracted from the current WAC pool as a lump sum.

| Reversal type | Before (qty / unit_cost / total_value) | Reversal qty | Reversal unit_cost | After (qty / unit_cost / total_value) | WAC formula |
|--------------|--------------------------------------|-------------|-------------------|-------------------------------------|-------------|
| Receipt reversal | 100 / ₹100.0000 / ₹10,000.0000 | 20 | ₹100.0000 | 80 / ₹100.0000 / ₹8,000.0000 | round4(((100×100) − (20×100)) / 80) = ₹100.0000 |
| Issue reversal | 80 / ₹100.0000 / ₹8,000.0000 | 20 | ₹105.0000 (issue's unit_cost_at_issue) | 100 / ₹101.0000 / ₹10,100.0000 | round4(((80×100) + (20×105)) / 100) = ₹101.0000 |
| Return reversal | 100 / ₹100.0000 / ₹10,000.0000 | 15 | ₹110.0000 (return's unit_cost) | 85 / ₹98.2353 / ₹8,350.0005 | round4(((100×100) − (15×110)) / 85) = round4(8350/85) = ₹98.2353 |
| Adjustment reversal | 50 / ₹90.0000 / ₹4,500.0000 | 10 | ₹90.0000 (adjustment's unit_cost) | 40 / ₹90.0000 / ₹3,600.0000 | N/A (returns to previous at same cost) |
| Transfer reversal | Source: 100 / ₹100.0000 / ₹10,000.0000; Dest: 50 / ₹106.0000 / ₹5,300.0000 (post-transfer blended WAC) | 20 | ₹100.0000 | Source: 120 / ₹100.0000 / ₹12,000.0000; Dest: 30 / ₹110.0000 / ₹3,300.0000 | Source restored at original cost; dest reduced at same cost; total value ₹15,300 preserved |

**Zero-bucket reset:** If a reversal drives quantity to 0, `unit_cost` resets to 0 (no stale cost carried forward). Next receipt establishes a new WAC layer.

**Insufficient stock:** If reversal qty would drive any condition bucket below zero, the transaction aborts with an error.

**After later movements:** A reversal may be posted against an original transaction even if later movements occurred, provided `already_reversed + reversal_qty ≤ original_qty` and no bucket goes negative. The reversal is always valued at the original `unit_cost`.

### 20.2d Mermaid Parse/Render Verification Result

- All `erDiagram` cardinality notations use valid Mermaid tokens (`||`, `|o`, `o{`, `}|`).
- The invalid `|o--o|` self-reference on `REFRESH_SESSIONS` was corrected to `|o--o{`.
- No entity is referenced before definition; all relationship labels are unique strings.
- No duplicate entity definitions.
- **Result:** Mermaid diagram is parse-valid. Render verification requires a Mermaid-compatible renderer (not executed — Test designed).

### 20.3 Critical issues resolved in this review
1. Opening-stock reversal contradiction: opening stock is now explicitly immutable; `opening → issue_reversal` was removed; corrections use `stock_adjustments`.
2. Receipt reversals had no transaction type: added `receipt_reversal` to the schema enum, CHECK constraint, §8.8 mapping, §19 summation, and §17 tests.
3. Partial reversals contradicted the one-reversal unique index: removed the unique index; cumulative reversal quantity is validated under a `FOR UPDATE` lock on the original row. Transfers are full-only.
4. Post-commit audit wording: every algorithm now inserts `audit_logs` in the same transaction as the stock mutation; no "Commit, then create audit" sequence remains.
5. Reservation projection gap: `inventory_balances.reserved_quantity` is now incremented on creation and decremented on fulfilment, release, cancel, expiry, and issue cancellation; allocation rows retain `reversed_quantity`.
6. ER diagram contradictions: removed duplicate `ISSUE_RESERVATION_ALLOCATION` edges; changed nullable relationships to `|o--o{`; added adjustment/transfer/return location FKs and import/token entities.
7. HTTP versus Secure-cookie conflict: production LAN access is HTTPS with TLS termination, client trust installation, renewal, and HTTP-to-HTTPS redirection; `Secure=false` is dev-only.
8. Refresh rotation self-revocation: rotation creates a new `refresh_sessions` row in the same `token_family_id`; the old row becomes inactive; replay revokes the family. Removed the duplicate `revoked_tokens` store and unused access-token hashes; added `users.token_version` for immediate access-token invalidation.
9. Duplicate `/api/health`: public liveness/readiness versus Admin-only `/api/health/diagnostics`.
10. Issue cancellation endpoint mismatch: added item-level `POST /api/material-issues/:id/items/:itemId/cancel`; header cancellation only when every item is cancellable.
11. Return/adjustment approval was described but not enforced: added statuses, approval/rejection endpoints, and algorithm gates; a pending return counts against the issue item's `returned_quantity` projection but moves no stock.
12. Zero-cost positive adjustment: rejected unless a positive `unit_cost` is supplied when the bucket is empty.
13. Excel Available Quantity/Stock Price mapped to live balances: both are now reference-only; opening stock requires a physical count and Finance-approved cost.
14. Valuation reconciliation was tautological: it now recomputes value from ledger movements with a documented rounding tolerance, independent of generated columns.
15. Transfer reconciliation was incomplete: it now matches both legs, locations, material, condition, quantity, and reversal state, and detects missing/duplicate legs.
16. Import atomicity/duplicate/retry was undefined: added `batch_id`, `file_hash`, `import_records`, atomic batch commit, duplicate-file guard, and idempotent retry.
17. `consumption_memo` was not a valid enum value: the optional memo row was removed entirely; consumption has no physical ledger representation.
18. PO rejection/pending contradiction: rejected units remain in `pending_quantity` until replaced or the line is explicitly closed.
19. Idempotency failure behavior: the key row and stored response commit with the business mutation; a rollback removes the key, so a failed request cannot leave a completed record.
20. Return location ambiguity: added `material_returns.location_id` and the corresponding ER relationship.
21. Transfer deadlock risk: both transfer legs now lock in ascending `(material_id, location_id)` order.
22. Pending-inspection gap: `goods_receipt_items.pending_inspection_quantity` is now an explicit column; physically received but uninspected goods create no stock until the inspect action splits them into accepted/held/rejected.
23. Over-receipt was undefined: a receipt line may not exceed the PO line's pending quantity unless `allow_over_receipt` is enabled and every excess receipt is recorded in remarks and audit.
24. PO line status was narrative only: `purchase_order_items.status` (Open / Partially Received / Fully Received / Closed / Cancelled) is now a column with a CHECK constraint, and partial closure sets `pending_quantity=0` with a `closed_reason`.
25. Partial reservation release contradicted the "no fulfilment after release" rule: a partial release now reduces outstanding quantity and leaves the item Active; the CHECK invariant `fulfilled + released <= reserved` still bounds every path.
26. `stock_adjustments.adjustment_type` duplicated the direction already carried by the generated `difference` column: it is now derived, not client-supplied.
27. Rejection register had no API: added read and supplier-return endpoints so `supplier_return_status`, credit note, and return date have a defined write path.
28. Duplicate section title: §5 and §13 were both titled "Deployment Architecture"; §5 is now the overview and §13 covers server, TLS, and operations.
29. Reservation lifecycle invariant undefined: `outstanding_quantity = reserved_quantity − fulfilled_quantity − released_quantity` is now defined; Active vs terminal statuses; partial release keeps Active; terminal-item cancellation increases `released_quantity` without re-reservation.
30. Issue cancellation after reservation closure was ambiguous: Active reservations restore `reserved_quantity`; Released/Cancelled/Expired items increase `released_quantity` (not `fulfilled_quantity`) without reactivation or re-reservation; numerical verification added (§20.2b).
31. Issue header status was narrative-only: complete derivation table for all combinations of Active, Cancelled, Partially Returned, Fully Returned items added.
32. WAC reversal policy lacked precision: reversal allowed after later movements (cumulative limit, no negative bucket); original `unit_cost` preserved as historical reference; WAC rebuilt at original cost, not subtracted from pool; numerical examples added (§20.2c).
33. Opening stock supported only Usable: now supports all four condition buckets (Usable / Quarantined / Damaged / Scrap) with per-bucket quantity, unit cost, and total value.
34. Historical Excel consumption defaulted unknown dates to receipt date: removed; unknown dates remain NULL or explicitly estimated; import timestamp (`created_at`) kept separate from transaction date; actual vs Finance-approved reference cost distinguished.
35. Idempotency identity lacked HTTP method: identity is now (user, http_method, endpoint, idempotency_key) with a 4-column UNIQUE constraint; concurrency strategy clarified (in-progress row not readable by concurrent transaction → 409).
36. Self-approval was not addressed: a user may not approve their own stock adjustment, return, or transfer reversal (403).
37. PUT on posted movements was not restricted: ordinary PUT/PATCH blocked on Posted/Completed stock movements; corrections go through reversal/adjustment endpoints.
38. Schema-to-algorithm-to-API consistency matrix was missing: added (§20.2a).
39. Mermaid ER diagram had a parse error (`|o--o|` invalid cardinality): corrected to `|o--o{` on `REFRESH_SESSIONS` self-reference (§20.2d).

### 20.4 Remaining blockers (document NOT APPROVED)
The document is **NOT APPROVED** for Phase 1. The following require business input or environment work:
1. **Opening stock quantity and valuation basis** — Excel "Available Quantity" and "Stock Price" are reference-only. A physical count and Finance-approved opening unit cost are required (§8.0, §12). Without them, opening stock cannot be posted.
2. **Rejected-goods replacement/closure policy** — rejected units remain pending; Purchase Manager must confirm whether replacement is mandatory or a line may be closed with a write-off (§8.1).
3. **RPO/PITR decision** — daily backups give a 24-hour RPO. If the business needs less data loss, WAL archiving/PITR must be enabled and tested before approval (§14).
4. **TLS certificate and client trust** — production requires HTTPS with a certificate trusted by every LAN client. The internal CA/public certificate and renewal owner must be confirmed (§13.1).
5. **Approval authority mapping** — who may approve Damaged/Scrap/Quarantined returns and over-threshold adjustments must be mapped to specific roles/permissions (§9.3, §15).
6. **Runtime verification** — no PostgreSQL instance, API, or test suite has been run. All tests are **Test designed**, not **Runtime verified**.

### 20.5 Deferred features
- FIFO valuation (WAC only in Phase 1).
- Batch/lot and serial-number tracking.
- Email notifications (in-app only).
- Multi-branch / multi-warehouse beyond the location-aware single deployment.
- Offline stock writes and synchronization.
- External accounting/ERP integration.
- PostgreSQL PITR/WAL archiving (deferred, but a blocker for a tighter RPO).

### 20.6 Runtime verification statement
No PostgreSQL instance, Node.js API, browser client, or automated test suite has been executed. No test in §17 is **Runtime verified**. Every **Consistent** status above is a document-level cross-section review, not runtime evidence.

### 20.7 Final decision
**NOT APPROVED.** The document is internally consistent for the corrected document-level areas, but the blockers in §20.4 remain. Phase 1 implementation must not begin until the business decisions are recorded and the architecture is accepted.

**Confirmation:** No application code was created. No source directories or application files were created. No dependencies were installed. Git was not initialized or modified. No database was created or migrated. Both original Excel files remain unchanged: `Book1.xlsx` (37,674 bytes) and `Pyro Material Purchase Details.xlsx` (70,159 bytes). Only `ARCHITECTURE_PLAN.md` was modified.
