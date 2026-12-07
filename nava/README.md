# NAVA — bilingual luxury-commerce system

**Status: In Development.** Building the production **Next.js 16 (App Router)** + **React 19** + **TypeScript (strict)** + **Prisma 7** + **PostgreSQL 16** + **Tailwind v4** + **Zod** + **`jose` JWT** storefront and owner admin suite (with Vitest + Playwright tests) from the approved brand system, build specification, and 13 HTML mockups.

![Arabic home](../screenshots/nava-home-arabic.png)

## The problem

A two-person fashion brand in Egypt sells clothing through Instagram with no system behind it: no
catalogue, no orders, no stock control, and no way to change the homepage without a developer. Their
customers browse on a phone, in Arabic, and buy cash-on-delivery.

## Architecture & design foundation

**The brand and design system** — palette, type scale, spacing and sizing system, component rules,
product photography direction, and the tone of the Arabic copy. Written down, not implied.

**Thirteen rendered HTML mockups** covering the whole product, in the order a customer meets it:
storefront home (English and Arabic), shop, product detail, cart, checkout, order confirmation; then
the admin: dashboard, products, product edit, orders, content. These were authored upfront as the
visual contract driving the Next.js 16 + Tailwind v4 implementation.

![Home](../screenshots/nava-home.png)

**A build specification & test plan** — data model, routes, out-of-scope register, and a numbered
decision log covering stack, auth, money representation, and order lifecycle, tested end-to-end with
Vitest and Playwright.

## Decisions worth reading

**Money is integer piastres, never a float.** Every price is an integer number of piastres. Float
currency bugs are not a risk to be managed; they are removed by the type.

**Stock lives on the variant, never on the product.** A product is a garment; a variant is one size and
colour with its own SKU and its own count. Putting stock on the product is the mistake that forces a
rewrite the first time a size sells out.

**Order status is a state machine.** `PENDING → SHIPPED → DELIVERED`, and `PENDING → CANCELLED`.
Delivered and cancelled are terminal. The database schema enforces valid state transitions below the
admin UI.

**Guest checkout with an upserted customer.** No accounts for shoppers. The order's phone number
upserts a customer record, because requiring a signup to buy one dress is how the sale is lost.

**Collections replace categories.** Merchandising groups are how the brand thinks, so the data model
says collection, not category.

**The scope register is a feature.** Returns, wishlist, reviews, multi-currency, customer accounts,
card payments, dark mode and email notifications are each written down as deliberately out of v1, with
the reason. A spec that only lists what is in is a spec that will grow forever.

## The stack

Next.js 16 (App Router) and React 19 in strict TypeScript with one codebase for storefront and admin;
PostgreSQL 16 with Prisma 7; Tailwind CSS v4; Zod request validation; custom `jose` JWT session auth
for the owner admin; integer piastres; Arabic and English as peers, with RTL as a layout direction
rather than a stylesheet patch; Vitest and Playwright for automated verification.

![Product detail](../screenshots/nava-product.png)

## Design-system screenshots

| | |
|---|---|
| ![Checkout](../screenshots/nava-checkout.png) | ![Admin](../screenshots/nava-admin.png) |
| Guest checkout, cash on delivery, Arabic | Admin overview from the approved design-system mockups |
