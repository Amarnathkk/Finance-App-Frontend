# Project Architecture & Engineering Rules

You are building a Multi-Tenant Local Finance & Lending SaaS (Single-User Owner-Operator MVP, zero Phase 2 features) engineered strictly for ₹0/month on Vercel Hobby (`bom1` Mumbai) + MongoDB Atlas M0 (`ap-south-1` Mumbai) + Cloudinary Free.

## 1. Strict 4-Layer Modular Monolith (Next.js App Router + Strict TypeScript)
- `src/domain/`: PURE TypeScript ONLY. Zero imports from Next.js, Mongoose, React, or `fetch`. Houses integer Paise math (`money.ts`), strict `Asia/Kolkata` IST calendar math (`ist-calendar.ts`), `reducing-interest.engine.ts`, `fixed-installment.engine.ts`, and `eod-reconciliation.engine.ts`. Shared by both backend services and frontend live previews.
- `src/services/`: Application services enforcing MongoDB ACID transactions (`session.startTransaction()`), `Idempotency-Key` deduplication, optimistic locking (`__v`), `AuditLog` before/after snapshots, and Dual-Trigger Daily Sync (Vercel Cron + Morning Lazy Sync).
- `src/infrastructure/`: `globalThis` cached Mongoose connector (`connection.ts`), enforced `withTenant(tenantId)` scoped repository wrapper (NEVER run raw unscoped Mongoose queries), 9 strictly indexed models using `.lean()` and `.select()`, stateless `jose` JWT auth, and Cloudinary signing/cleanup adapter.
- `src/app/`: Thin Zod-validated Route Handlers (returning `{ success, data, error, requestId }`) and Mobile-Primary UI.

## 2. Non-Negotiable Fintech & Zero-Cost Laws
- **Integer Paise Only:** Store and calculate all currency as integer Paise (₹1 = 100 paise). Never use floating-point rupee math.
- **Unified Configurable Schedules:** Both `REDUCING_INTEREST` and `FIXED_INSTALLMENT` (Vasool) loans support configurable `DAYS` and `MONTHS` intervals (1-day, 7-day, 15-day, 30-day, custom days, monthly same-date). Fixed-installment loans run 365 days/year with zero leaves or holidays.
- **Optional Penalties (3-Level):** Global `penaltyRules.enabled` defaults to `false`; support per-loan `penaltyExempt` and collection-time Waive.
- **Single Payment Mode & Net Cash Drawer:** Track `CASH` vs `DIGITAL` (+ configurable UTR) per receipt. EOD Expected Drawer Cash MUST deduct `netDisbursedAmount` (never face value on upfront-deducted loans).
- **Zero Base64 Images in MongoDB:** Compress client-side (~120 KB) and upload directly from browser to Cloudinary (`type: "authenticated"` for KYC/handover/collateral; public `upload` CDN for Tenant Logo).
- **Forbidden Heavy/Paid Dependencies:** No Puppeteer, no Socket.IO, no direct borrower WhatsApp/SMS APIs. Use dynamically imported client-side `jsPDF` + `exceljs`, and free `wa.me` links strictly for personal EOD backups and Guarantor escalations.

## 3. Mobile-Primary UI Standards (`shadcn/ui` + Tailwind CSS)
- Neat, clean, uncluttered 90/10 monochromatic design (`next-themes` Light/Dark/System) with tenant HEX color injected into `--primary`, `--primary-foreground`, and `--ring`. Real-time `EN / தமிழ்` bilingual toggle.
- Installable PWA (`display: "standalone"`) + cold-launch `SplashScreen` reading the Settings-configured tenant logo synchronously from `localStorage` (600ms–1.2s, once per `sessionStorage`).
- Fixed 4-tab mobile bottom nav (`Home`, `Daily`, `Customers`, `EOD`) + quick `+` sheet, adapting to a slim desktop sidebar.
- Minimum `44px` tap targets, `tabular-nums` on all `₹` values, `inputMode="numeric"` on amounts, `inputMode="tel"` on phones, and `capture="environment"` on mobile photo evidence slots.
- 0ms Optimistic UI via TanStack Query + IndexedDB persistence (especially for 1-tap Daily Vasool collection with 5-second `Sonner` Undo toast).

## 4. Verification Mandate
- After every phase, run `npx tsc --noEmit`, `npm test`, and `npm run build` in the terminal and fix all errors before finishing.