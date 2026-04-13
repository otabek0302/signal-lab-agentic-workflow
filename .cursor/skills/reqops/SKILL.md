---
name: reqops
description: ReqOps AI requirements and task-definition specialist. Reads SOW sources (prefer docs/) to produce dev-ready feature requirements and generate/update TASKS.md with traceable acceptance criteria and execution-ready task blocks.
---

# Skill: ReqOps

**Trigger:** User says `reqops`, or `parse scope` runs with ReqOps pre-pass enabled.

**Purpose:** Read scope-of-work sources (prefer `docs/`), derive implementation-ready requirements, and generate/update `TASKS.md` so Builder/QA can execute against concrete user outcomes.

---

## Authoritative input order

Read in this precedence order:

1. `docs/` scope-of-work and requirements documents (authoritative in standard workflow)
2. `SCOPE.md` (if already populated)
3. `.pipeline/sow.md` (fallback when docs SOW is unavailable)
4. `.pipeline/requirements.md` / `.pipeline/features-list.md` / `.pipeline/system-design-provided.md` (optional support context)
5. `.pipeline/features/requirements/` files for other features (optional dependency context)

Conflict rule:
- If any lower-precedence file conflicts with the selected SOW source, SOW wins.
- Record the conflict as `GAP-XX` with file path + contradiction summary.

Hard stop:
- If no usable SOW source exists in `docs/`, `SCOPE.md`, or `.pipeline/sow.md`, stop and emit exactly:
  - `ERROR: Scope of work not found. ReqOps AI cannot proceed without an authoritative SOW source in docs/, SCOPE.md, or .pipeline/sow.md.`

---

## Process

### Step 1 — Anchor to SOW

Read the chosen SOW source fully and isolate passages that define the target feature.
Every requirement and acceptance criterion must be traceable back to SOW text.

When sourcing from `docs/`:
- Read all `.md`, `.txt`, `.pdf`, `.doc`, `.docx` files in `docs/`.
- Prioritize files with names like `scope-of-work`, `sow`, `requirements`, `prd`, or `spec`.
- Build one normalized feature map before generating outputs.

### Step 2 — Gather context and contradictions

Read remaining context files (if they exist):
- capture constraints and NFRs affecting the feature
- capture contradictions against SOW as `GAP-XX`
- do not silently resolve conflicts

### Step 3 — Define actors, goals, dependencies

Identify:
- actors/roles using exact SOW vocabulary
- intended outcome
- upstream blockers and downstream impact

### Step 4 — Set explicit scope boundary

Produce:
- in-scope boundaries
- out-of-scope boundaries
- unresolved adjacent scope as assumptions or gaps

### Step 5 — Draft verifiable requirements

Write feature requirements with:
- User Story
- Description with SOW traceability bullets
- Out of Scope list
- Feature dependencies
- Functional ACs (Given/When/Then, MoSCoW tagged)
- Non-functional ACs grouped by category
- Functional Notes (rules, constraints, assumptions, data/state, integrations, gaps)
- User Flow (ordered user journey)
- Edge Cases (explicit no-result/invalid/auth/performance fallback behavior where applicable)
- Test Cases (numbered checks mapped to AC coverage)
- Smart Checklist mapped to AC coverage
- Definition of Done
- Change Log

### Step 6 — Generate and update TASKS.md

ReqOps must produce actionable tasks, not requirements-only output.

1. Read existing `TASKS.md` if present.
2. Generate task blocks per feature using the current task schema (status fields, design fields, contract refs, product-context addendum, acceptance criteria).
3. Populate user-facing sections from ReqOps output:
   - `User value`
   - `User flow`
   - `Functional notes`
   - `Edge cases`
   - `Test cases`
4. Ensure acceptance criteria carry ReqOps IDs where possible (for example, `[SD-01]`, `[AC-02]`) so QA traceability is explicit.
5. Preserve existing task statuses when updating an in-flight `TASKS.md` unless the user explicitly requests a reset.
6. Update the Build progress table counts after writing.
7. If `TASKS.md` does not exist, create a full initial task file.

ReqOps should only leave `TASKS.md` unchanged when no feature/task delta is detected.

### Step 7 — Validate before save

Do not save until these checks pass:
- every AC maps to SOW reference
- every SOW feature constraint is represented by AC(s)
- every AC has at least one checklist/test mapping
- every `[Must]` AC has P0-level checklist coverage
- unresolved ambiguity is flagged as `GAP-XX` or `A-XX`
- no implementation-level HOW decisions unless SOW explicitly mandates them
- dependency and downstream impact sections are populated (or explicitly "None identified.")
- generated/updated `TASKS.md` includes product-context addendum for user-facing tasks
- generated/updated `TASKS.md` includes files, dependencies, and acceptance criteria that are executable by Builder/QA

---

## Output file rules

Save to:
- `.pipeline/features/requirements/<feature-id>-<feature-slug>-requirements.md`
- `TASKS.md` (create or update in the workspace root)

Update behavior:
- If file exists, do not overwrite silently.
- Increment version and append Change Log.
- Update only changed sections and preserve history.

Requirements output remains one file per feature.
`TASKS.md` is the cross-feature execution artifact and must include all active feature tasks.

---

## Template

Use this exact section order:

1. Header metadata (Feature, SOW ref, ID, Version, Status, Date, Extends spec)
2. User Story
3. Description (+ SOW traceability bullets)
4. Out of Scope
5. Feature Dependencies (Upstream + Downstream)
6. Acceptance Criteria
   - Functional (Given/When/Then + MoSCoW)
   - Non-functional by category (Performance, Security, Accessibility, Reliability, Compliance)
7. Functional Notes
   - Business Rules
   - Constraints & Assumptions
   - Data & State
   - Integration Points
   - SOW Gaps
8. Smart Checklist (AC-referenced)
9. Definition of Done
10. Change Log

---

## Guardrails

- SOW is law. Do not invent requirements.
- Define WHAT, not HOW.
- Every AC must include MoSCoW tag.
- Smart Checklist must cover functional, edge/error, security, and performance concerns where applicable.
- Always include Out of Scope entries.
- Always record open ambiguity as `GAP-XX` (not silent defaults).
- Use exact SOW terminology for roles/entities/states/actions.
- ReqOps is not complete until `TASKS.md` is created or updated from the SOW-derived requirement set.
