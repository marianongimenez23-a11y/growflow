# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

GrowFlow is a personal cannabis grow diary PWA (Progressive Web App) built with React 19 + Vite + Supabase. The frontend lives in `app/`, the database schema in `supabase/migrations/`, and the production nginx config in `deploy/`.

The package name is `canntrace-app` (legacy) — the app is being rebranded as GrowFlow.

## Commands

All commands run from the `app/` directory.

```bash
cd app

npm run dev          # Start Vite dev server
npm run build        # tsc -b && vite build
npm run lint         # ESLint check
npm run test:e2e     # Playwright E2E tests
```

To run a single Playwright test file:
```bash
npx playwright test tests/my-test.spec.ts
```

## Environment Variables

Copy `.env.example` to `.env` in `app/`. Required vars:
- `VITE_SUPABASE_URL` — Supabase project URL
- `VITE_SUPABASE_ANON_KEY` — Supabase anon key

Optional:
- `VITE_CHAT_WEBHOOK_URL` — AI chat webhook. Receives `{"messages":[...]}`, must return `{"reply":"..."}`. The entire AI chat feature is disabled if this is absent.
- `VITE_LOGIN_ALIAS` — Quick-login shortcut (format: `user:pass`)
- `VITE_APP_NAME`, `VITE_APP_VERSION`, `VITE_APP_ENV`

## Architecture

### Data Layer

**Supabase** (PostgreSQL + Auth + Storage) is the only backend. The main tables are `geneticas`, `plantas`, `eventos`, `cosechas`, plus a `resumen_plantas` view. See `supabase/migrations/` for the full schema.

All CRUD lives in `src/lib/cultivo.ts` as a singleton `cultivoService`. This is the authoritative source for data-fetching patterns — check it before writing new queries.

**TanStack Query** (`@tanstack/react-query`) manages server state. The QueryClient in `src/lib/queryClient.ts` is configured with `staleTime: 30s`, `gcTime: 5m`, and no refetch-on-focus. Supabase real-time updates invalidate the cache via `src/hooks/useRealtimeInvalidation.ts`.

**Dexie** (`dexie` + `dexie-react-hooks`) provides an offline sync queue backed by IndexedDB. See `src/lib/offlineDb.ts`.

### Routing

React Router v7. All pages are in `src/pages/` as `Pagina*.tsx` and are lazy-loaded via `src/lib/lazyWithRetry.ts`. Routes are defined in `src/App.tsx` wrapped in an authenticated `Layout` (sidebar + bottom nav).

### Auth

`src/hooks/useAuth.ts` wraps the Supabase session. An optional PIN lock (`src/lib/pin.ts`) can gate the entire app.

### State Management

| Concern | Mechanism |
|---|---|
| Server / async | TanStack Query |
| Auth session | `useAuth` hook (Supabase) |
| Confirmation dialogs | `useConfirm` context (`src/hooks/useConfirm.tsx`) |
| Offline queue | Dexie IndexedDB |
| Dark mode | `useDarkMode` hook |

### PWA / Offline

VitePWA + Workbox is configured in `vite.config.ts`. Key rules:
- `index.html` is **never cached** (prevents stale versions)
- `/assets/` → StaleWhileRevalidate
- Supabase API → NetworkFirst with 5 s timeout
- Service worker updates are surfaced to the user as a Sonner toast (see `src/lib/pwa.ts`)

### UI Stack

- **shadcn/ui** ("new-york" style, slate base, lucide icons) — components live in `src/components/ui/`
- **Tailwind CSS 4** with CSS variables; dark theme base is `#0a0a0f`, primary accent is lime `#a3e635`
- **Framer Motion** for animations, **Sonner** for toasts, **Vaul** for drawers
- Path alias `@/` maps to `src/` — always use this in imports

### Visualization / Heavy Libs

Bundle is split into manual Vite chunks (see `vite.config.ts`): `exceljs`, `bwip-js`, `pdf-libs`, `reactflow`, `bpmn`, `nivo`, `fullcalendar`. Keep this split in mind when adding new heavy dependencies — add a chunk entry if the new dep is large and page-specific.

### AI Chat

Optional webhook integration. Components: `ChatAgent`, `ChatGuiado`, `ChatOperacion`, `InputLibreAI` (all in `src/components/chat/`). The feature tree-shakes away entirely when `VITE_CHAT_WEBHOOK_URL` is not set.

## Key Conventions

- **Spanish naming throughout**: variables, functions, component names, and UI strings are all in Spanish. Follow this convention when adding code.
- Pages follow the `Pagina*.tsx` naming pattern and must be lazy-loaded via `lazyWithRetry`.
- Forms use **React Hook Form + Zod** (`@hookform/resolvers/zod`). Schemas live in `src/lib/schemas.ts`.
- `noUnusedLocals` and `noUnusedParameters` are enforced by TypeScript — clean up unused identifiers before building.
