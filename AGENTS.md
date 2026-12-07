# AGENTS.md: AOD Inventory / Asset Management System

School project (2 weeks, solo). A demo, not production, but it should look and work like a polished product.

## Stack

- Frontend (/frontend): React + Vite, Tailwind, shadcn/ui, Framer Motion, React Router
- Backend (/backend): Django + Django REST Framework, JWT auth (simplejwt)
- Database: Oracle via python-oracledb (local: Oracle XE/Free in Docker)
- Hosting (free): Vercel/Netlify, Render/Railway, Oracle Cloud Always Free

## Roles

- Admin: full access (users, categories, suppliers, delete items, reports)
- Staff: view items, record stock in/out, check assets out/in, see low-stock alerts
- No Viewer role.

## Scope

Core: login, dashboard, items CRUD, categories, suppliers, stock in/out with movement history, asset check-out/check-in, low-stock alerts, reports + CSV export.
Extras (only when asked): public homepage, PDF export, purchase orders.
Out of scope: audit history, barcode scanning, locations, integrations.

## Data model

User, Category, Supplier, Item (sku, name, category, supplier, quantity, reorder_level, price, is_asset), StockMovement (item, type IN/OUT, quantity, reason, user, created_at), AssetCheckout (item, borrower, checked_out_at, due_at, returned_at).
Low stock is a query (quantity <= reorder_level), not a table.

## Business rules

- Stock movements run in a DB transaction and never make quantity negative.
- An asset can't be checked out twice at once.
- Staff can't delete items or manage users, categories, or suppliers. Enforce this in the backend, not only the UI.

## Conventions

- Backend: one Django app per domain, DRF serializers + viewsets, permissions in a shared permissions.py. Keep the Oracle quirks in mind (identifier length, reserved words).
- Frontend: feature folders, shadcn components, one API client file, loading/empty/error states on every page.
- Secrets only in .env (never commit it); keep .env.example updated.

## How to work

- Build one vertical slice at a time (model, API, UI), then stop so I can test.
- Don't add features, packages, or files I didn't ask for.
- Keep code simple and readable. Explain non-obvious decisions briefly.
- After each task, tell me: what changed, how to run/test it, and anything I must do manually.

## Commands

(Fill in after Day 1: run backend, run frontend, migrate, seed, test.)

## Status

(Update as you go: Day 1 done / current task / known issues.)
