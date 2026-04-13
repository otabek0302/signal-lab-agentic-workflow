# docs/

Place your project documents here before running `import docs`.

## Supported files

| File type | Notes |
|-----------|-------|
| `.pdf` | Supported directly — no conversion needed |
| `.docx` / `.doc` | Requires `pandoc` installed (`brew install pandoc`) or save as PDF instead |
| `.txt` / `.md` | Supported directly |

## What to put here

- **Scope of work** — project overview, goals, feature list, out of scope
- **System design doc** — architecture, tech stack, data models, API contracts
- **Requirements doc** — user stories, functional requirements, NFRs
- **Any combination** — the agent reads all files in this folder and merges them

## Example

```
docs/
  scope-of-work.pdf
  system-design.pdf
```

Then say `import docs` in Cursor chat.

## After import

The agent fills in `SCOPE.md` from your documents, generates `memory/stack-guidance.md` for Builders, and lists any gaps it could not find.
You review, fill the gaps, then say `parse scope` to generate tasks.

## Workflow improvement plan

For a concrete, prioritized hardening plan for this template, see:

- `docs/workflow-gap-matrix.md`
