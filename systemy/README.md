# Systemy — offline-first shop management for Egyptian micro-merchants

**Status:** Pre-launch
**Role:** Co-founder & Full-Stack Engineer
**Stack:** TypeScript · Next.js · PostgreSQL (RLS) · Cloudflare Workers · Tailwind v4 · shadcn · Vitest

## The problem

A shop with one counter keeps its books on paper, in a notebook, or in a WhatsApp chat with itself.
The bookkeeping that actually matters to that shop is small and specific: who owes me, what did I sell,
what did I spend, and does the drawer match at the end of the day.

Every existing option loses on one of three things. Accounting suites are built for a bookkeeper, not
a shop owner. POS apps need a stable connection and a monthly card payment. And Arabic is treated as
a translation layer bolted onto an English product.

## What we built

An offline-first, bilingual (Arabic and English) shop-management **web app** for Egyptian
micro-merchants, designed around the phone browser the shop owner already carries.

Core workflows include daily sales, expenses, the customer and supplier debt ledger, cash-drawer
reconciliation, inventory and pricing by weight, work tickets, field-agent commission, plan payments,
reports, and a support inbox — unified under a single Tailwind v4 and shadcn design system.

## Screenshots

Captured from the project's own demo environment — local Postgres, the web build, and the local
Worker — with transactions recorded directly through the UI rather than painted into a mockup.

| | |
|---|---|
| ![Home](../screenshots/systemy-home.png) | ![Reports](../screenshots/systemy-reports.png) |
| Daily home: sales net of expenses, trial state, plan | Reports: period filter, net, sales/expense bars |
| ![Day close](../screenshots/systemy-day-close.png) | ![Records](../screenshots/systemy-records.png) |
| Cash-drawer close, broken down per payment method | The ledger: sales, expenses, customers, in one stream |
| ![Arabic](../screenshots/systemy-home-arabic.png) | ![Phone](../screenshots/systemy-phone.png) |
| Same screen in Arabic — the layout mirrors, it is not a translation overlay | Phone width is the primary target, not an afterthought |

![Landing](../screenshots/systemy-landing-arabic.png)

## Decisions worth reading

**Phone-first web architecture with Arabic RTL parity.** The product runs as a responsive web
application tailored for mobile viewports first, with Arabic and English treated as peers and RTL
built into the layout system rather than patched on afterward.

**Offline-capable shop operations.** Shop owners work in spots with unstable connectivity, so daily
sales, expenses, debt entries, and cash-drawer reconciliation continue working offline in the browser
and sync back when a connection returns.

**Tenant isolation enforced at the API and database layers.** Requests resolve authorization from the
signed-in session and shop membership rather than trusting a client-supplied shop ID, backed by
PostgreSQL row-level security policies.

**Append-only financial ledger.** Database guards prevent silent overwrites or deletions of recorded
ledger entries so daily shop books stay auditable.

**Database-backed order and payment transitions.** Lifecycle checks live in the database layer
alongside UI state so invalid transitions cannot be bypassed from client requests.

## Where it stands

Systemy is **pre-launch**. Automated typechecking, test suites, and pre-launch verification passes are
used to gate changes ahead of hosted database migration and production release.
