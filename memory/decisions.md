# Decisions — Signal Lab

One entry per decision that should not be re-litigated.

---

## QA-only done transition
Context: Multiple agents can modify task states during build execution.
Decision: Only QA agent can move tasks to `done`; builders stop at `in-review`.
Reason: Prevents self-approval and keeps acceptance checks enforced.

## Verification gates are mandatory before handoff
Context: Builders and QA need a shared quality bar before status transitions.
Decision: Lint, typecheck, and scoped tests must pass before `in-review` handoff.
Reason: Reduces rework loops and catches regressions before QA deep review.

## Monorepo layout: apps/frontend + apps/backend
Context: Signal Lab has two separate runtimes (Next.js, NestJS).
Decision: `apps/frontend/` and `apps/backend/` in a single repo root. Prisma schema lives at `apps/backend/prisma/` (co-located with the backend that uses it). `docker-compose.yml` at repo root.
Reason: Keeps infra co-located, single `docker compose up -d` covers everything. Prisma at backend avoids path resolution issues when running `prisma generate` inside the Docker build context.

## TanStack Query for all server state (no SWR, no Redux)
Context: Frontend needs data fetching and caching.
Decision: TanStack Query v5 exclusively. No SWR, no Redux, no Zustand.
Reason: Required by the assignment stack. Consistent with NestJS API response shapes.

## Prometheus metrics owned by MetricsService singleton
Context: prom-client requires metrics to be registered once; duplicate registration throws.
Decision: All metric instances live in MetricsService, injected via DI.
Reason: Prevents duplicate registration errors in hot-reload and test environments.

## Grafana dashboard provisioned via Docker volume
Context: Dashboard must be visible immediately after `docker compose up -d`.
Decision: Dashboard JSON + datasource YAML provisioned via `/etc/grafana/provisioning/` volume mount.
Reason: Zero manual setup required — satisfies the 15-minute verification walkthrough.

## teapot Easter egg scenario included
Context: PRD 002 hides a 5th scenario type for attentive readers.
Decision: Implement `teapot` → HTTP 418, `{ signal: 42, message: "I'm a teapot" }`, saved with `metadata: { easter: true }`.
Reason: +5 bonus points on rubric; demonstrates careful reading of the spec.

## Sentry initialized in main.ts, not in feature modules
Context: Sentry must capture unhandled exceptions globally.
Decision: `Sentry.init()` called once before `NestFactory.create()` in `main.ts`.
Reason: Ensures all unhandled exceptions are captured, not just those in instrumented modules.
