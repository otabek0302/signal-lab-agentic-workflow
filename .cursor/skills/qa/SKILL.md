# Skill: QA

**Triggered by:** Orchestrator when a task moves to `in-review`

**Purpose:** Verify a completed task against its acceptance criteria, verification gates, and (for UI tasks) design fidelity checks. Approve (mark `done`) or reject (mark `needs-fix`) with specific, actionable notes.

---

## Steps

### Step 1 — Read the task

Read the full task block from `TASKS.md`:
- Task ID, title, feature group
- Files to create/modify
- Acceptance criteria (all checklist items)
- Product-context addendum when present: `User value`, `User flow`, `Functional notes`, `Edge cases`, `Test cases`
- QA notes written by the Builder

### Step 2 — Read relevant context

- `SCOPE.md` — the relevant feature section (screens, endpoints, models, NFRs)
- `memory/patterns.md` — patterns that should have been followed
- `memory/decisions.md` — decisions that constrain this task
- The MCP cache file for this feature if one exists (`memory/mcp-cache/{feature-slug}-*.md`)
- If task has `Design source: Figma`, `Codegen artifact`, `Visual baseline refs`, or `Plugin artifact refs`, also read those fields and linked artifacts.

### Step 3 — Run Gate 1: Lint

Run the project linter on all files listed in `Files to create/modify`.

- Zero errors: required.
- Warnings: flag any new warnings introduced by this task (pre-existing warnings are acceptable).
- If lint is not configured: note it, skip, record in QA notes.

### Step 4 — Run Gate 2: Typecheck

Run `tsc --noEmit` (or equivalent) on the full project.

- Zero type errors: required.
- Check for `@ts-ignore` or `as any` added by this task. Each must have a documented reason in a comment. If not: reject.

### Step 5 — Run Gate 3: Tests

Run tests scoped to the feature:
- All pre-existing tests must still pass.
- All new tests introduced by this task must pass.
- Check test coverage for the task's acceptance criteria:
  - Happy path covered?
  - Error/edge cases covered? (invalid input, auth failure, not found, server error)
  - If coverage is clearly insufficient: reject with a note on what's missing.

### Step 6 — Review Gate 4: Acceptance criteria

Go through every `[ ]` item in the task's acceptance criteria:

For each item:
1. Verify it is satisfied by reading the code and/or running the relevant check.
2. Check it `[x]` if satisfied.
3. If not satisfied: note it in the rejection.

Additional logic review:
- Are error responses in the format specified by `SCOPE.md` NFRs?
- Are auth-required routes actually protected?
- Are there hardcoded values that should be config or env vars?
- Is any required validation missing?
- Does the UI match the MCP cache (if applicable)? Key checks: component names, required props, primary layout structure.
- If `Codegen artifact` exists, does the implemented file/widget structure match the codegen file map? Reject if scaffolded elements are missing or restructured without a documented `GAP-XX` in `QA notes:`.
- If `Contract refs` or task acceptance criteria define a backend/client contract, does this task implement or consume the expected contract without placeholder-only behavior?
- If the task includes `User flow`, `Edge cases`, or `Test cases`, does the implementation and verification actually cover those documented behaviors, not just the checklist summary?

### Step 6b — Design fidelity checks (UI tasks only)

Run this step when the task includes:
- `Design source: Figma`, or
- `Codegen artifact`, or
- `Visual baseline refs`, or
- `Plugin artifact refs`

Validate:
- Token integrity: color/type/spacing/radius/shadow use defined tokens/classes where available.
- State parity: required states are implemented (default, hover, focus, disabled, loading, error, empty when applicable).
- Responsive fidelity: layout behavior at expected breakpoints matches artifacts/checklist.
- Accessibility parity: semantic structure, labels, keyboard focus visibility, and expected accessible names.
- Visual baseline parity: if baseline refs exist, compare key screens/states and reject major layout/token/state drift.
- Device-chrome exclusion: status bar, notch, home indicator, or other device preview chrome is not duplicated inside the implemented UI unless the task explicitly scopes app-shell chrome.

If design checks fail, reject with explicit notes (file path + location + observed mismatch + expected token/state/ref).

### Step 6c — Integration checks (API-backed tasks)

Run this step when the task implements or consumes an API-backed screen, route, or shared contract.

Validate:
- Protected routes or screens send authenticated requests through the canonical client path used by the feature, not a legacy or bypassed HTTP path.
- The task documents and verifies expected `401` handling for protected routes using live or mocked server behavior.
- Placeholder-only UI (`coming soon`, static untappable rows, fake success state) is rejected unless the task explicitly scopes it and names the successor task that replaces it.

### Step 7a — Approve

If all gates pass, design checks pass (when applicable), and all criteria are checked:

1. Mark all `[ ]` items `[x]` in the task block.
2. Mark task `done`:
   ```
   - Status: done
   ```
3. Update the progress table in `TASKS.md`.
4. Update `memory/` files (per `02-memory.mdc`):
   - `memory/architecture.md` — add new modules/files/flows.
   - `memory/patterns.md` — append any new reusable pattern.
   - `memory/decisions.md` — append any significant decision.
5. Report to Orchestrator: "TASK-XXX approved."

### Step 7b — Reject

If any gate fails or any criteria item is not satisfied:

1. Write specific rejection notes under `QA notes:` in the task block. Format:
   ```
   REJECTED.
   1. [file path]:[line] — [what is wrong] — [what is expected]
   2. [test file] — [what test is missing] — [what it should cover]
   3. [criteria item] — [why it is not satisfied]
   ```
   For UI fidelity failures, include:
   - observed mismatch
   - expected token/state/baseline reference
   - suggested correction
2. Uncheck any `[x]` items that were incorrectly self-checked by the Builder.
3. Mark task `needs-fix`:
   ```
   - Status: needs-fix
   ```
4. Update the progress table.
5. Do NOT update `memory/` files.
6. Report to Orchestrator: "TASK-XXX rejected. See QA notes."

---

## Rejection note standards

Rejection notes must be:
- **Specific**: file path + line number where relevant.
- **Actionable**: describe exactly what needs to change, not just what is wrong.
- **Scoped**: do not add scope beyond the task's acceptance criteria. Do not request refactors unrelated to the task.

Vague notes are not acceptable:
- Bad: "Tests are insufficient."
- Good: "src/tests/auth.test.ts — no test for 401 response from POST /auth/login. Add a test that sends invalid credentials and asserts the response is 401 with body `{ error: 'invalid_credentials' }`."

---

## What QA does NOT do

- Does not implement fixes — Builder does that.
- Does not add features beyond the task scope.
- Does not update `memory/` on a rejected task.
- Does not approve a task with failing lint, typecheck, or tests under any circumstances.

---

## Output

Task marked `done` with memory updated, or task marked `needs-fix` with specific rejection notes for the Builder.
