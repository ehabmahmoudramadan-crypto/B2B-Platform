# B2B Procurement API | منصة المشتريات

Backend for a B2B procurement platform: buyers post orders, suppliers answer with offers, and the platform handles the wallet, the invoice, the delivery and the commission.

## Modules

| Module | What it does |
| --- | --- |
| `auth` | JWT sign-in with passport and bcrypt |
| `orders`, `offers` | Buyers post orders, suppliers answer with offers |
| `wallet` | Vendor balance and transactions |
| `invoices` | ZATCA e-invoices |
| `delivery` | Delivery profiles and order assignment |
| `commissions` | Platform commission per order |
| `disputes` | Order disputes |
| `spare-parts`, `brands`, `categories`, `cities` | The catalogue |
| `supplier` | Supplier profiles |
| `cashback` | Cashback rules |
| `notifications` | Queued notifications with Bull |
| `maps` | Map data for supplier and delivery locations |
| `reports`, `admin`, `audit-log` | Reporting, admin tools and an audit trail |
| `ai` | Suggests the best supplier for an order |

## Stack

- NestJS 10 with TypeORM and PostgreSQL
- Redis for cache and Bull queues
- JWT with passport, bcrypt for passwords
- class-validator for request validation
- Swagger for the API docs

## Running it

```bash
npm install
npm run migration:run
npm run seed
npm run start:dev
```

Settings come from a `.env` file (database, JWT, Redis). Swagger is at `http://localhost:3000/api/docs`.

## Status

The TypeScript sources sit at the repository root, while the imports expect module folders (`./auth/`, `./config/`, `./orders/` ...). Restoring that layout is the next step before the service builds.
