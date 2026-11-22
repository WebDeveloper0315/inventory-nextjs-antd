# Inventory Management

A multi-user inventory system for tracking stock across locations — purchases, sales, returns, and profit reporting — built with the Next.js App Router and Ant Design.

**Stack:** Next.js 16 · React 18 · TypeScript · Ant Design 5 · Redux Toolkit · MongoDB (Mongoose) · Chart.js

---

## Features

Access is per-user: each account is granted only the areas it needs, and every API route enforces that server-side.

| Area | Permission | What it does |
| --- | --- | --- |
| **New Product** | `newProduct` | Register a product (code, image, price, location, market) or record a purchase of more units. Purchases update the weighted-average cost. |
| **Sold** | `sold` | Look a product up by code and record a sale. Refuses to sell more units than are in stock. |
| **Item Return** | `returning` | Return units to stock or write them off as lost, and review selling history over a date range. |
| **Query** | `query` | Reporting: per-product metrics, monthly/yearly totals with PDF export, and stock by location (including renaming locations). |
| **Add User** | `addUser` | Create accounts and choose which of the above each user can reach. |

---

## Quick start

**Prerequisites:** Node.js 20.9+ (24 recommended) and a MongoDB instance — local or Atlas.

```bash
git clone https://github.com/WebDeveloper0315/inventory-nextjs-antd.git
cd inventory-nextjs-antd
npm install
```

**1. Configure the environment.** Copy the example and fill it in:

```bash
cp .env.example .env.local
```

```ini
DB_URI=mongodb://127.0.0.1:27017/inventory-nextjs-antd
JWT_SECRET=            # generate one: openssl rand -base64 48
NEXT_PUBLIC_IMAGES_PATH=/productImage
```

`.env.local` is git-ignored. **Never commit real credentials**, and never put secrets in `next.config.js` — anything in its `env` block is inlined into the browser bundle.

**2. Create the first admin.** There is no default account and no self-service signup, so this step is required before you can log in:

```bash
ADMIN_NAME=admin ADMIN_PASSWORD='choose-a-strong-password' \
DB_URI='mongodb://127.0.0.1:27017/inventory-nextjs-antd' \
npm run seed:admin
```

**3. Run it.**

```bash
npm run dev
```

Open <http://localhost:3000> and sign in. From **Add User** you can create the rest of the accounts.

---

## Scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Development server |
| `npm run build` / `npm start` | Production build and serve |
| `npm test` | Run the test suite |
| `npm run test:watch` | Tests in watch mode |
| `npm run typecheck` | Type-check the app *and* the dev-only code (tests, scripts) |
| `npm run lint` | ESLint (flat config, `eslint.config.mjs`) |
| `npm run seed:admin` | Create the initial admin account |
| `npm run migrate:money` | Migrate legacy float prices to `Decimal128` (see below) |

---

## Testing

```bash
npm test                                                  # helpers + auth routes
TEST_DB_URI='mongodb://127.0.0.1:27017/inv-test' npm test # everything
```

Two kinds of tests:

- **`tests/routes.auth.test.ts`** needs no database. Auth is checked before any DB access, so this suite verifies that every protected endpoint rejects missing, malformed, forged and expired tokens.
- **`tests/routes.integration.test.ts`** exercises the routes against a real MongoDB — login, permissions, money storage, date ranges. Point `TEST_DB_URI` at a throwaway database; without it these tests **skip** rather than fail.

The remaining suites cover the money, date, JWT and validation helpers in isolation.

---

## How it works

**Authentication.** A signed JWT in an `httpOnly` cookie. `proxy.ts` verifies the signature on every request (Next 16 renamed the `middleware` convention to `proxy`), and *in addition* each route handler calls `requireUser` / `requirePermission`. That duplication is deliberate: Server Functions are not separate routes, so a matcher change can silently drop proxy coverage — authorization is enforced where the work happens.

**Money.** Prices are stored as MongoDB `Decimal128` and all arithmetic goes through `decimal.js` (`lib/money.ts`), so repeated purchases and profit calculations don't accumulate floating-point error. Values convert to plain numbers only at the JSON boundary. `lib/metrics.ts` holds the reporting math as a pure, tested module.

**Dates.** `createdAt` is the authoritative UTC timestamp. Date-only range bounds are inclusive of both days — a `start` snaps to `00:00:00.000Z` and an `end` to `23:59:59.999Z` (`lib/dates.ts`). The legacy `createdTime` string field is still read for older records.

**Validation.** Request bodies are validated with `zod` (`helpers/validate.ts`); failures return `400` with a specific message, auth failures return `401`, and internal errors never leak details to the client.

### Upgrading an existing database

If you have records created before the money change, prices are still stored as floats. Convert them:

```bash
DB_URI='…' npm run migrate:money              # dry run — reports, writes nothing
DB_URI='…' npm run migrate:money -- --commit  # apply (back up first)
```

The script is idempotent and supports `--rollback`. Run it against a copy before production.

---

## Deployment

Deployable to any Node host. For Vercel:

1. **Node.js version** — set to **24.x** in *Settings → General*. Older projects pinned to 18 will fail immediately.
2. **Environment variables** — add `DB_URI`, `JWT_SECRET` and `NEXT_PUBLIC_IMAGES_PATH` for Production and Preview. Use a different `JWT_SECRET` than your local one.
3. **Atlas network access** — serverless functions have dynamic IPs, so allow `0.0.0.0/0` or use the Atlas Vercel integration.

> ### ⚠️ Known limitation: image uploads
>
> Product images are written to `public/productImage` on the local filesystem. That works when self-hosting, but **not on Vercel or any serverless platform**, where the filesystem is read-only and per-invocation. Product registration with an image will fail there.
>
> Moving uploads to object storage (Vercel Blob, S3, Cloudinary) is required before the hosted deployment is fully usable. It affects `app/api/products/saveImage/route.ts`, `app/api/image/route.ts`, and the image `src` in the components.

---

## Project structure

```
app/            App Router pages and API route handlers
component/      Shared UI (layout shell, forms, charts)
lib/            jwt · money · dates · metrics
helpers/        auth guards and request validation
models/         Mongoose schemas
config/         cached database connection
redux/          Redux Toolkit store and slices
scripts/        admin seeding and the money migration
tests/          unit and route tests
proxy.ts        request guard (verifies the session cookie)
```

Additional notes live in `DEEP_CHECK_REPORT.md` (audit findings), `SECURITY_FIXES.md` and `FOLLOWUP_FIXES.md` (what changed and why).

---

## License

```
MIT License

Copyright (c) 2023 Blackghost

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
