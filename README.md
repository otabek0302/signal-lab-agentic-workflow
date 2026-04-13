# Agentic Workflow Template

A project template where you describe what to build — architecture, tech stack, features, design URLs — and Cursor builds the entire project autonomously using parallel sub-agents and a QA gate.

---

## Quick start

**Option A — You have PDF or Word documents (scope of work, system design):**
```
1. Drop docs into docs/   ← PDF, .docx, or .txt
2. "import docs"          ← agent reads docs, fills SCOPE.md, generates stack guidance, lists gaps
3. Fill any gaps          ← review and complete SCOPE.md
4. Add Figma node URLs    ← per feature in SCOPE.md (plus plugin exports if any)
5. "parse scope"          ← agent generates TASKS.md
6. "figma ingest"         ← auto-inject plugin-first design fields into UI tasks
7. Review TASKS.md        ← adjust if needed (design/checklist/plugin refs)
8. "start build"          ← parallel builders + QA run until done
```

**Option B — You fill SCOPE.md manually:**
```
1. Fill in SCOPE.md       ← your only manual step
2. Add Figma node URLs    ← for each UI feature
3. "parse scope"          ← agent generates TASKS.md
4. "figma ingest"         ← plugin-first design artifact injection
5. Review TASKS.md        ← adjust if needed
6. "start build"          ← parallel builders + QA run until done
```

---

## Trigger phrases

Say these in Cursor chat to drive the workflow:

| Phrase | What happens |
|--------|-------------|
| `import docs` | Reads all files in `docs/` (PDF, Word, text), extracts content, fills `SCOPE.md`, and generates `memory/stack-guidance.md` for Builder stack-specific defaults. Lists gaps for you to complete. |
| `figma ingest` | Uses official `plugin-figma-figma` MCP to extract Figma design + plugin artifacts and auto-inject task design fields in `TASKS.md`. |
| `parse scope` | Reads `SCOPE.md`, runs ReqOps requirements pre-pass when `.pipeline/sow.md` exists, then generates `TASKS.md` grouped by feature with stronger Builder/QA criteria. Asks to review before saving. |
| `start build` | Orchestrator spawns dynamic parallel Builder agents for all independent ready chains and keeps Builder+QA running in a loop until all tasks are `done` (or blocked). |
| `resume build` | Re-reads `TASKS.md`, restores in-flight task states, and continues the same scheduler loop from where it stopped. |
| `qa only` | Runs QA agent on all `in-review` tasks without starting new builds. |
| `show status` | Summarizes TASKS.md: done / in-progress / blocked counts. |

---

## How to fill in SCOPE.md

`SCOPE.md` is the only file you write manually. The richer it is, the better the tasks.

- **System architecture** — describe how the frontend, backend, DB, and auth connect. A short paragraph or a list is fine.
- **Tech stack** — one line per layer (frontend, backend, DB, auth, testing).
- **Feature breakdown** — for each feature: screens, API endpoints, data models, MCP URL.
- **Optional pipeline SOW mode** — if `.pipeline/sow.md` exists, `parse scope` first generates per-feature requirements in `.pipeline/features/requirements/` using ReqOps and then derives task ACs from those requirements.
- **MCP URLs** — paste your Figma file URL, OpenAPI URL, or any custom MCP server URL next to the relevant feature. The agent fetches and caches these before building.
- **For UI fidelity** — add Figma node IDs, optional plugin export links, and design token source for each UI feature. This unlocks unified `figma ingest` artifacts and integrated QA design-fidelity checks.

See the comments inside `SCOPE.md` for the full template.

---

## How sub-agents work

```
Orchestrator (1)
├── reads TASKS.md
├── runs figma-plugin-ingest on UI tasks (when needed)
├── identifies independent feature groups
├── spawns Builder per group (parallel)
│   └── each Builder: fetch MCP/design artifacts → implement → hand to QA
└── QA Agent (shared)
    ├── lint + typecheck + tests + acceptance criteria check
    ├── UI design-fidelity checks for Figma-backed tasks
    ├── approve → mark done, update memory/
    └── reject → write fix notes, Builder retries
```

Nothing is marked `done` until QA approves.

---

## File map

```
docs/                       ← drop your PDF / Word / text docs here
SCOPE.md                    ← filled by import-docs or manually
TASKS.md                    ← agent generates and tracks
AGENTS.md                   ← agent roles and orchestration rules
memory/
  architecture.md           ← living module map (agent-maintained)
  patterns.md               ← reusable code patterns (agent-maintained)
  decisions.md              ← key decisions log (agent-maintained)
  stack-guidance.md         ← stack-specific builder playbook generated from SCOPE.md
  mcp-cache/                ← fetched MCP context cached here
.cursor/
  rules/                    ← non-negotiable conventions
  skills/
    import-docs/            ← reads docs/ → fills SCOPE.md
    reqops/                 ← SOW-grounded feature requirements pre-pass
    figma-plugin-ingest/    ← plugin-first Figma extraction + auto task enrichment
    parse-scope/            ← SCOPE.md → TASKS.md
    orchestrate/            ← fans out builders in parallel
    build-task/             ← builder: implement one task
    qa/                     ← qa: review + approve/reject
    fetch-mcp/              ← fetch Figma/OpenAPI/custom MCP, cache it
```

---

## Figma plugin-first flow

Use this flow when UI must match design closely:

1. Put Figma MCP URL in feature/task and include node IDs.
2. Run `figma ingest` for that feature/task.
3. Review generated artifacts:
   - `memory/mcp-cache/{feature}-figma.md`
   - `memory/mcp-cache/{feature}-codegen.md`
   - `memory/mcp-cache/{feature}-plugin-artifacts.md`
4. Start or resume build; Builder implements from codegen artifact first.
5. QA runs standard checks plus integrated design-fidelity checks for UI tasks.

Design drift is treated as a failure until token/state/responsive criteria pass.

Fallback path: if `figma ingest` cannot extract enough context, fix node IDs/MCP URL and rerun `figma ingest`.

---

## Why this is faster and more reliable

- **Parallel builds**: independent features built simultaneously
- **QA gate**: every task reviewed before dependent tasks start
- **MCP cache**: design/API context fetched once, reused across tasks
- **memory/ files**: agents read small curated docs instead of replaying chat history → fewer tokens per session
- **Acceptance criteria**: every task has a checklist — agent cannot mark done without all items green

---

## Workflow maturity roadmap

If you want to harden this template from "good scaffold" to "production workflow engine", use:

- `docs/workflow-gap-matrix.md` — concrete gap analysis, file-by-file implementation map, and priority order based on the bolder template baseline.
- `docs/EXAMPLE-SESSION.md` — a full mini workflow cycle showing build, QA rejection, fix, and approval.
