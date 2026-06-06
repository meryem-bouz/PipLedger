# PipLedger

A professional trading journal SaaS app where traders log, analyze, and improve their trades with auto P&L calculation, equity charts, and AI-powered insights.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080, proxied at /api)
- `pnpm --filter @workspace/pip-ledger run dev` — run the frontend (proxied at /)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string
- Required env: `OPENAI_API_KEY` — for Elite plan AI trade insights (set as a Secret)
- Required env: `SESSION_SECRET`, `CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`, `VITE_CLERK_PUBLISHABLE_KEY` — Clerk auth

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite, Tailwind CSS v4, Clerk auth, React Query, Recharts, wouter, react-hook-form
- API: Express 5 + @clerk/express
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `lib/api-spec/openapi.yaml` — single source of truth for all API contracts
- `lib/api-client-react/src/generated/` — generated hooks and schemas (do not edit manually)
- `lib/db/src/schema.ts` — database schema (usersTable, tradesTable)
- `artifacts/pip-ledger/src/` — React frontend
  - `App.tsx` — Clerk wiring, router, all routes
  - `pages/` — Landing, Dashboard, Journal, Pricing
  - `components/` — Layout (sidebar), TradeModal
  - `lib/userContext.tsx` — plan/userId context
  - `index.css` — dark fintech CSS variables
- `artifacts/api-server/src/routes/` — Express routes (users, trades, dashboard, ai, health)
- `artifacts/api-server/src/middlewares/requireAuth.ts` — Clerk auth + auto user creation

## Architecture decisions

- **Contract-first API**: OpenAPI spec defines all routes; Orval generates typed hooks. Never add routes without updating the spec first.
- **Server-side P&L**: Profit/loss, win/loss, and R:R ratio are calculated on the backend when a trade is created or updated — never on the frontend.
- **Auto user provisioning**: `requireAuth` middleware auto-creates a DB user on first Clerk login. The frontend also calls `upsertUser` (PUT /users/me) on sign-in to sync email/displayName.
- **Free plan enforcement**: Server-side check in POST /trades rejects with 403 when free users exceed 20 trades.
- **Dark-only theme**: CSS variables in `:root` and `.dark` are identical — the app is dark-mode-only. `document.documentElement.classList.add("dark")` is set in main.tsx.

## Product

- **Trade Journal**: Log every trade with asset, type (buy/sell), entry/exit price, lot size, date, strategy, notes.
- **Dashboard**: KPI cards (total trades, win rate, P&L, balance), equity curve chart, asset breakdown, recent trades table.
- **Pricing plans**: Free (20 trades), Pro ($19/mo, unlimited + charts), Elite ($49/mo, AI insights + discipline report).
- **AI Insights** (Elite): Per-trade AI feedback via OpenAI API; trading discipline score report.

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- Run `pnpm --filter @workspace/api-spec run codegen` after any change to `openapi.yaml`.
- Run `pnpm --filter @workspace/db run push` after any schema change in `lib/db/src/schema.ts`.
- Do not run `pnpm dev` at the workspace root — use individual workflow commands or `restart_workflow`.
- The Clerk `publishableKeyFromHost` call is required for Replit-managed Clerk to work in both dev and prod.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
- See the `clerk-auth` skill for Clerk Replit-managed setup details
