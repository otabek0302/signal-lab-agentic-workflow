# Patterns — Signal Lab

Builders read this before implementing. QA appends new patterns after approving tasks.

---

## NestJS scenario service method

Each scenario type is handled in ScenarioService. Always record metrics + logs + persist.

```ts
async runScenario(dto: RunScenarioDto): Promise<ScenarioRunResult> {
  const start = Date.now();
  const run = await this.prisma.scenarioRun.create({
    data: { type: dto.type, status: 'running' },
  });
  try {
    // ... scenario logic
    const duration = Date.now() - start;
    await this.prisma.scenarioRun.update({
      where: { id: run.id },
      data: { status: 'completed', duration },
    });
    this.metrics.scenarioRunsTotal.inc({ type: dto.type, status: 'completed' });
    this.metrics.scenarioRunDuration.observe({ type: dto.type }, duration / 1000);
    this.logger.log({ message: 'scenario completed', scenarioType: dto.type, scenarioId: run.id, duration });
    return { id: run.id, status: 'completed', duration };
  } catch (err) {
    await this.prisma.scenarioRun.update({
      where: { id: run.id },
      data: { status: 'failed', error: err.message },
    });
    this.metrics.scenarioRunsTotal.inc({ type: dto.type, status: 'failed' });
    this.logger.error({ message: 'scenario failed', scenarioType: dto.type, scenarioId: run.id, error: err.message });
    throw err;
  }
}
```

---

## TanStack Query mutation with invalidation

After a mutation succeeds, always invalidate the runs list query.

```tsx
const queryClient = useQueryClient();
const mutation = useMutation({
  mutationFn: (data: RunScenarioInput) => api.runScenario(data),
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ['scenario-runs'] });
    toast.success('Scenario completed');
  },
  onError: (err) => toast.error(err.message),
});
```

---

## React Hook Form + shadcn Select

Forms always use RHF Controller for shadcn components that don't forward refs natively.

```tsx
<Controller
  name="type"
  control={control}
  render={({ field }) => (
    <Select onValueChange={field.onChange} defaultValue={field.value}>
      <SelectTrigger><SelectValue placeholder="Select scenario" /></SelectTrigger>
      <SelectContent>
        <SelectItem value="success">Success</SelectItem>
        <SelectItem value="system_error">System Error</SelectItem>
      </SelectContent>
    </Select>
  )}
/>
```

---

## UI async state matrix

Every data-fetching component handles all four states explicitly.

```tsx
if (isLoading) return <Skeleton className="h-32 w-full" />;
if (error) return <p className="text-destructive">Failed to load runs.</p>;
if (!runs?.length) return <p className="text-muted-foreground">No runs yet.</p>;
return <RunList runs={runs} />;
```

---

## Prometheus metric registration

All metrics registered once in MetricsService constructor. Never create metrics inline.

```ts
this.scenarioRunsTotal = new Counter({
  name: 'scenario_runs_total',
  help: 'Total scenario runs by type and status',
  labelNames: ['type', 'status'],
});
register.registerMetric(this.scenarioRunsTotal);
```

---

## Global NestJS interceptor registration

Use `APP_INTERCEPTOR` token (not `useGlobalInterceptors`) to register interceptors via DI so they have access to injected services.

```ts
// app.module.ts
import { APP_INTERCEPTOR } from '@nestjs/core';
import { MetricsInterceptor } from './common/interceptors/metrics.interceptor';

@Module({
  providers: [
    { provide: APP_INTERCEPTOR, useClass: MetricsInterceptor },
  ],
})
export class AppModule {}
```

---

## MetricsController — bypass global API prefix

The `/metrics` endpoint must NOT be under `/api`. Use empty path controller without prefix inheritance.

```ts
// metrics.controller.ts
import { Controller, Get, Res } from '@nestjs/common';
import type { Response } from 'express';  // MUST be `import type` for isolatedModules
import { register } from 'prom-client';

@Controller('metrics')  // resolves to /metrics, not /api/metrics
export class MetricsController {
  @Get()
  async getMetrics(@Res() res: Response): Promise<void> {
    res.set('Content-Type', register.contentType);
    res.end(await register.metrics());
  }
}
```

---

## Prisma schema location

Prisma schema lives at `apps/backend/prisma/schema.prisma` — NOT at the repo root.
Docker build context for backend is `./apps/backend/`, so the Dockerfile copies `./prisma/` which maps to `apps/backend/prisma/`.

```dockerfile
COPY prisma ./prisma/
RUN npm ci && npx prisma generate
```

The `CMD` runs migrate before starting:
```dockerfile
CMD ["sh", "-c", "npx prisma migrate deploy && node dist/main"]
```

---

## Prisma on Alpine Linux — required system packages

**Discovered from production fix (signal-lab, April 2026).**

`node:20-alpine` does NOT include OpenSSL or glibc by default. Prisma's query engine binary requires both. Without them the container crashes at startup with a `libc.so.6` or `libssl` not found error.

Add to BOTH the builder and production stages of the Dockerfile:

```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
RUN apk add --no-cache openssl libc6-compat
# ... rest of builder stage

FROM node:20-alpine AS production
WORKDIR /app
RUN apk add --no-cache openssl libc6-compat
# ... rest of production stage
```

This must come before `npm ci` so `prisma generate` (which runs during install postinstall) can resolve the native binary.

---

## Loki WAL + compactor — required for boltdb-shipper storage

**Discovered from production fix (signal-lab, April 2026).**

When using `store: boltdb-shipper`, Loki requires a Write-Ahead Log (WAL) and compactor config to start without errors and persist data correctly. Without WAL, Loki may fail to start or silently drop logs on restart.

Add to `docker/loki/loki-config.yaml` under `ingester:`:

```yaml
ingester:
  lifecycler:
    # ... existing config
    final_sleep: 0s
  wal:
    enabled: true
    dir: /loki/wal          # must be a writable volume path
  chunk_idle_period: 5m
  chunk_retain_period: 30s
```

And add a top-level `compactor:` section:

```yaml
compactor:
  working_directory: /loki/compactor
  shared_store: filesystem
```

Both `/loki/wal` and `/loki/compactor` are written inside the Loki container — they are covered by the same named volume that mounts `/loki`.

---

## NestJS 11 — compatible package versions

**Discovered from Docker build failure (signal-lab-2, April 2026).**

Several common NestJS packages only declare peer support up to NestJS 10. Using them with NestJS 11 causes `ERESOLVE` on `npm ci`.

Always use these versions when targeting NestJS 11:

| Package | Wrong version | Correct version |
|---------|--------------|-----------------|
| `@nestjs/swagger` | `^8.x` | `^11.0.0` |
| `@nestjs/config` | `^3.x` | `^4.0.0` |

Rule: when `@nestjs/common` is `^11.0.0`, all first-party `@nestjs/*` packages must also be `^11.0.0`, and third-party NestJS plugins must be checked for NestJS 11 peer support before pinning.

---

## Next.js Docker — standalone output + public directory

**Discovered from Docker build failure (signal-lab-2, April 2026).**

The standard Next.js Docker pattern copies `.next/standalone` in the production stage. This directory is only generated when `output: 'standalone'` is set in `next.config.ts`. Without it the build succeeds but the Docker copy step fails at image assembly time.

Additionally, Next.js does not scaffold a `public/` directory for minimal installs — the Dockerfile must only copy it if it exists, or the project must create it.

**next.config.ts:**
```ts
const nextConfig: NextConfig = {
  output: 'standalone',
};
```

**Dockerfile (frontend):**
```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine AS production
WORKDIR /app
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public
ENV PORT=3000
CMD ["node", "server.js"]
```

Create an empty `public/` directory (with a `.gitkeep`) if the project has no static assets, so the Dockerfile COPY step doesn't fail.

---

## package-lock.json must be committed for Docker builds

**Discovered from Docker build failure (signal-lab-2, April 2026).**

`npm ci` requires a `package-lock.json` with `lockfileVersion >= 1`. Builder agents that write `package.json` but never run `npm install` will produce a repo without a lock file — the Docker build fails immediately.

**Rule:** After writing or modifying `package.json`, always run `npm install` locally to generate the lock file and commit both files together. Never commit `package.json` without `package-lock.json` in a project that uses `npm ci` in Docker.
