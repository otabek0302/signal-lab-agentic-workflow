# Example Session

This is a realistic mini-run from empty scope to QA-approved task. Use it to calibrate expected status transitions and QA note quality.

---

## 1) Import scope

User:

`import docs`

Expected outcome:

- Agent reads files in `docs/`
- Agent drafts or updates `SCOPE.md`
- Agent generates or refreshes `memory/stack-guidance.md`
- Agent lists any missing fields for user confirmation

---

## 2) Parse scope into tasks

User:

`parse scope`

Expected outcome:

- Agent generates `TASKS.md` feature-group task blocks
- Each task includes:
  - dependencies
  - files to modify
  - acceptance criteria
  - status (`pending`)

---

## 3) Start parallel build

User:

`start build`

Expected outcome:

- Orchestrator identifies independent feature groups
- Builders pick tasks and mark `in-progress`
- Completed tasks move to `in-review` with Builder handoff notes

Builder handoff note example:

`QA notes: Built auth login handler in src/api/auth.ts and login screen in src/ui/screens/Login.tsx. Added tests in src/tests/auth.test.ts for success and invalid credentials. Lint, typecheck, and scoped tests pass.`

---

## 4) QA rejection and fix loop

QA finds issues and marks task `needs-fix`:

`QA notes: REJECTED.`
`1. src/api/auth.ts: missing 500 error path for DB failure.`
`2. src/tests/auth.test.ts: no test for 500 path.`
`3. Lint: unused import in src/api/auth.ts.`

Builder picks task back up:

- Status: `needs-fix -> in-progress`
- Fixes issues
- Runs verification
- Returns task to `in-review` with updated note

---

## 5) QA approval

QA verifies:

- lint passes
- typecheck passes
- scoped tests pass
- acceptance checklist items are all checked

Status transition:

`in-review -> done`

QA updates memory files if needed:

- `memory/architecture.md`
- `memory/patterns.md`
- `memory/decisions.md`

`memory/stack-guidance.md` is maintained separately when the project stack changes materially.

---

## Status transition rules reference

Only valid transitions:

- `pending -> in-progress`
- `in-progress -> in-review`
- `in-progress -> blocked`
- `in-review -> done`
- `in-review -> needs-fix`
- `needs-fix -> in-progress`
- `blocked -> pending`

Anything else is invalid.
