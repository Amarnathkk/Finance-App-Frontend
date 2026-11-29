# Finance App — Frontend

> **Multi-Tenant Local Finance & Lending SaaS** — Single-User Owner-Operator MVP  
> Built for ₹0/month: **Vercel Hobby** (`bom1` Mumbai) · **MongoDB Atlas M0** (`ap-south-1`) · **Cloudinary Free**

---

## 🧱 Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js (App Router) + Strict TypeScript |
| UI Components | `shadcn/ui` + Tailwind CSS |
| State & Caching | TanStack Query + IndexedDB persistence |
| Auth | Stateless `jose` JWT |
| Database ODM | Mongoose (via API routes) |
| Media | Cloudinary (client-side direct upload) |
| Hosting | Vercel Hobby — Mumbai (`bom1`) |
| PWA | Installable (`display: standalone`) |

---

## 🏗️ Architecture — 4-Layer Modular Monolith

```
src/
├── domain/           # Pure TypeScript — zero framework imports
│   ├── money.ts                    # Integer Paise math (₹1 = 100 paise)
│   ├── ist-calendar.ts             # Asia/Kolkata strict calendar math
│   ├── reducing-interest.engine.ts
│   ├── fixed-installment.engine.ts
│   └── eod-reconciliation.engine.ts
│
├── services/         # Application services
│   ├── MongoDB ACID transactions (session.startTransaction())
│   ├── Idempotency-Key deduplication
│   ├── Optimistic locking (__v)
│   ├── AuditLog before/after snapshots
│   └── Dual-Trigger Daily Sync (Vercel Cron + Morning Lazy Sync)
│
├── infrastructure/   # DB, Auth, Storage adapters
│   ├── connection.ts               # globalThis cached Mongoose connector
│   ├── withTenant(tenantId)        # Scoped repository wrapper — NEVER raw unscoped queries
│   ├── 9 strictly indexed models   # Using .lean() and .select()
│   ├── jose JWT auth               # Stateless
│   └── Cloudinary adapter          # Signing & cleanup
│
└── app/              # Thin Route Handlers + Mobile-Primary UI
    ├── Zod-validated API routes    # Returns { success, data, error, requestId }
    └── Mobile-first UI components
```

---

## 📱 UI / UX Standards

- **Mobile-Primary** — fixed 4-tab bottom nav (`Home`, `Daily`, `Customers`, `EOD`) + quick `+` sheet; adapts to a slim desktop sidebar
- **PWA** — installable with cold-launch `SplashScreen` from `localStorage` (600ms–1.2s, once per `sessionStorage`)
- **Bilingual** — real-time `EN / தமிழ்` toggle
- **Theming** — 90/10 monochromatic design, `next-themes` Light/Dark/System; tenant HEX injected into `--primary`, `--primary-foreground`, `--ring`
- **Accessibility** — minimum `44px` tap targets, `tabular-nums` on all ₹ values, `inputMode="numeric"` on amounts, `inputMode="tel"` on phones, `capture="environment"` on photo slots
- **Optimistic UI** — 0ms via TanStack Query + IndexedDB (1-tap Daily Vasool with 5-second `Sonner` Undo toast)

---

## 💰 Fintech Rules (Non-Negotiable)

- **Integer Paise only** — all currency stored and calculated as integer paise. No floating-point rupee math.
- **Unified Configurable Schedules** — both `REDUCING_INTEREST` and `FIXED_INSTALLMENT` (Vasool) loans support 1-day, 7-day, 15-day, 30-day, custom days, and monthly same-date intervals.
- **Optional Penalties (3-Level)** — global `penaltyRules.enabled` defaults to `false`; supports per-loan `penaltyExempt` and collection-time Waive.
- **Single Payment Mode & Net Cash Drawer** — `CASH` vs `DIGITAL` (+ configurable UTR) per receipt; EOD deducts `netDisbursedAmount`.
- **Zero Base64 images in MongoDB** — client-side compress (~120 KB) → direct Cloudinary upload.
- **No heavy/paid deps** — no Puppeteer, no Socket.IO, no direct WhatsApp/SMS APIs.

---

## 🚀 Getting Started

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Type-check
npx tsc --noEmit

# Run tests
npm test

# Production build
npm run build
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## ✅ Verification Mandate

After every phase, all three must pass with zero errors before finishing:

```bash
npx tsc --noEmit && npm test && npm run build
```

---

## 📁 Related

- **Backend repo:** [Finance-App-Backend](https://github.com/Amarnathkk/Finance-App-Backend)
- **Hosting:** [Vercel](https://vercel.com) — Mumbai region (`bom1`)
- **Database:** MongoDB Atlas M0 — `ap-south-1`
- **Media:** Cloudinary Free tier
