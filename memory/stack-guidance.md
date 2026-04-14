# Stack Guidance — Signal Lab

Generated from SCOPE.md. Builders read this before implementing.

---

## Stack summary

- **Frontend**: Next.js 16 (App Router), TypeScript, shadcn/ui, Tailwind CSS v3, TanStack Query v5, React Hook Form v7
- **Backend**: NestJS 11, TypeScript strict
- **Database**: PostgreSQL 16 via Prisma 5
- **Auth**: None
- **Observability**: prom-client (Prometheus), Sentry SDK, Grafana, Loki, Promtail
- **Infra**: Docker Compose v2

---

## Project root

`PROJECT_ROOT` = `/Users/fenix_systems/Desktop/signal-lab-2`

All file paths in `TASKS.md` (`apps/frontend/...`, `apps/backend/...`, `docker/...`) are relative to `PROJECT_ROOT`.
Builders must resolve every file path against `PROJECT_ROOT` before reading or writing.

---

## Architectural defaults

- Monorepo: `apps/frontend/` (Next.js) + `apps/backend/` (NestJS), with Prisma schema at `apps/backend/prisma/`
- Frontend → Backend communication: REST over HTTP (`http://localhost:3001`)
- Backend ports: API on 3001, metrics on 3001/metrics
- Frontend port: 3000
- Grafana: 3200, Prometheus: 9090, Loki: 3100
- All services orchestrated by `docker-compose.yml` at `PROJECT_ROOT`

## File and module conventions

**Backend (NestJS):**
```
apps/backend/src/
  scenarios/
    scenario.controller.ts   ← HTTP layer only
    scenario.service.ts      ← business logic + observability signals
    scenario.dto.ts          ← request/response DTOs with class-validator
    scenario.module.ts
  metrics/
    metrics.module.ts        ← prom-client setup, custom metrics
    metrics.service.ts
    metrics.controller.ts    ← GET /metrics (bypasses /api prefix)
  prisma/
    prisma.service.ts        ← PrismaClient singleton
  health/
    health.controller.ts     ← GET /api/health
    health.module.ts
  common/
    filters/                 ← global exception filter
    interceptors/            ← metrics interceptor (APP_INTERCEPTOR)
  main.ts

apps/backend/prisma/           ← Prisma schema lives here (NOT at repo root)
  schema.prisma
  migrations/
```

**Frontend (Next.js App Router):**
```
apps/frontend/src/
  app/
    page.tsx                 ← main page (scenario runner + history + obs links)
    layout.tsx
  components/
    scenario-form.tsx        ← React Hook Form + TanStack Query mutation
    run-history.tsx          ← TanStack Query list with auto-refresh
    obs-links.tsx            ← static observability links card
    ui/                      ← shadcn/ui re-exports
  lib/
    api.ts                   ← typed fetch wrapper
    query-client.ts          ← TanStack Query client config
```

---

## Data, state, and API guidance

- **Server state** (scenario runs list, mutations): always TanStack Query — `useQuery` for reads, `useMutation` for writes. Never use `useState` + `useEffect` for data fetching.
- **Form state**: always React Hook Form — never controlled inputs with `useState`.
- **Local UI state** (open/close, tabs): `useState` is fine.
- **API response envelope**: `{ data: T }` on success, `{ error: string, statusCode: number }` on failure.
- After `useMutation` success → `queryClient.invalidateQueries(['scenario-runs'])` to refresh history.

---

## Observability conventions

**Metrics naming (prom-client):**
- `scenario_runs_total` — Counter, labels: `{ type, status }`
- `scenario_run_duration_seconds` — Histogram, labels: `{ type }`
- `http_requests_total` — Counter, labels: `{ method, path, status_code }`
- All metric names: snake_case, prefixed with domain (`scenario_`, `http_`)

**Structured logging:**
- JSON format: `{ timestamp, level, message, context, scenarioType, scenarioId, duration?, error? }`
- Use NestJS Logger with custom JSON transport
- Log levels: `success` → info, `validation_error` → warn, `system_error` → error, `slow_request` → warn

**Sentry:**
- Initialize in `main.ts` before app bootstrap
- Only `system_error` scenario captures exceptions via `Sentry.captureException()`
- DSN from env var `SENTRY_DSN`

---

## UI conventions

- All UI components from shadcn/ui — Button, Card, Input, Select, Badge, Toast (Sonner)
- Tailwind for layout and spacing only — no custom CSS files
- Loading states: spinner on Button during mutation, skeleton for list
- Status Badge colors: `success` → green, `validation_error` → yellow, `system_error` → red, `slow_request` → orange

---

## Testing guidance

- Backend: Jest unit tests for `scenario.service.ts`, Supertest e2e for controllers
- Frontend: not required for this assignment (observability verification is manual)
- At minimum: service-layer happy path + error path per scenario type

---

## Anti-patterns to avoid

- No `axios` — use native `fetch` in frontend
- No `redux`, `zustand`, `recoil` — TanStack Query manages server state
- No `SWR` — TanStack Query only
- No raw SQL — Prisma only
- No hardcoded secrets — all via `.env`
- No `any` TypeScript — strict mode enforced
- No inline styles — Tailwind only
