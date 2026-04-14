# Architecture — Signal Lab

---

## Module map

```
signal-lab/                          # PROJECT_ROOT = /Users/fenix_systems/Desktop/signal-lab
├── apps/
│   ├── frontend/                    # Next.js 16 (App Router), port 3000
│   │   └── src/
│   │       ├── app/                 # App Router pages
│   │       ├── components/          # Feature components + shadcn/ui
│   │       └── lib/                 # API client, query config
│   └── backend/                     # NestJS 11, port 3001
│       ├── prisma/                  # Prisma schema lives HERE (not at repo root)
│       │   ├── schema.prisma        # ScenarioRun model
│       │   └── migrations/          # Prisma migrations
│       └── src/
│           ├── scenarios/           # Scenario domain (controller, service, dto, module)
│           ├── metrics/             # Prometheus metrics (service, controller, module)
│           ├── health/              # Health check module
│           ├── prisma/              # PrismaClient singleton service
│           ├── common/              # Global filters, interceptors
│           └── main.ts              # Bootstrap + Sentry init
├── docker/
│   ├── grafana/
│   │   ├── provisioning/            # Grafana datasources + dashboard provisioning
│   │   └── dashboards/              # Dashboard JSON files (auto-provisioned on start)
│   ├── prometheus/
│   │   └── prometheus.yml           # Scrape config targeting backend:3001/metrics
│   ├── loki/
│   │   └── loki-config.yaml         # Loki retention config
│   └── promtail/
│       └── promtail.yml             # Log shipping config to Loki
├── docker-compose.yml               # Orchestrates all 8 services
├── .env.example                     # All env vars with placeholder values
├── .cursor/                         # Cursor AI layer
│   ├── rules/                       # Stack constraints, conventions
│   ├── skills/                      # Custom skills incl. orchestrator
│   ├── commands/                    # Workflow commands
│   └── settings.json
└── README.md
```

---

## Data flow

```
Frontend (Next.js)
  └── POST /api/scenarios/run  ──→  ScenarioController
                                        └── ScenarioService
                                              ├── PrismaService     → PostgreSQL
                                              ├── MetricsService    → prom-client counters/histograms
                                              ├── Logger (JSON)     → stdout → Promtail → Loki
                                              └── Sentry.captureException()  (system_error only)

Frontend (Next.js)
  └── GET /api/scenarios  ──→  ScenarioController → PrismaService → PostgreSQL

Prometheus  ──→  GET /metrics  ──→  MetricsController (prom-client default registry)

Grafana  ──→  Prometheus datasource  ──→  dashboards
Grafana  ──→  Loki datasource  ──→  log explorer
```

---

## Key boundaries

- Frontend never imports from backend source code
- ScenarioController is HTTP-only: delegates all logic to ScenarioService
- MetricsService owns all prom-client metric instances — no inline `new Counter()` elsewhere
- PrismaService is a singleton injected by NestJS DI — never instantiate PrismaClient directly
- Sentry is initialized once in `main.ts` — not imported in feature modules
