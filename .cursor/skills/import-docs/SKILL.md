# Skill: Import Docs

**Trigger:** User says `import docs`

**Purpose:** Read one or more requirement/design documents from `docs/`, extract high-fidelity project scope plus end-to-end app flow details, draft a production-ready `SCOPE.md`, and generate `memory/stack-guidance.md` after user confirmation.

This skill must produce SOW quality that is execution-ready for `parse scope` and `start build`, not a vague summary.

---

## Quality bar (non-negotiable)

When source docs include user journeys, flows, or screen specs:

1. Capture role-based app flow (Parent/Tutor/Admin, etc.) explicitly.
2. Capture screen-level actions in `Element -> Action -> Destination` form (table or bullet).
3. Capture lifecycle transitions and timers (expirations, lockouts, deadlines, retries).
4. Capture error/empty/edge states for each critical flow.
5. Preserve source-grounded details; mark assumptions as `INFERRED:` when unavoidable.

---

## Supported formats

| Format | How it's read |
|--------|---------------|
| `.pdf` | Read directly |
| `.docx` | Convert first (see Step 1) |
| `.doc` | Convert first (see Step 1) |
| `.txt` / `.md` | Read directly |

---

## Steps

### Step 1 — Scan `docs/` and prepare readable files

List files in `docs/`.

If empty:
- Tell user to place documents in `docs/`, then rerun `import docs`.
- Stop.

If `.docx` / `.doc` files exist:
- Check `pandoc --version`.
- If available, convert each file to markdown in `docs/`:
  ```bash
  pandoc docs/input.docx -o docs/input-converted.md
  ```
- If not available, tell user to export to PDF or install pandoc (`brew install pandoc`), then continue with other readable files.

### Step 2 — Read all sources before extracting

Read every readable file in full before drafting anything.

Build a source ledger while reading:
- `source_type`: scope-of-work, system-design, app-flow, API spec, design notes
- `trust_level`: authoritative, supplemental, ambiguous
- `key_sections_found`: goals, architecture, stack, features, flows, endpoints, models, NFRs

### Step 3 — Normalize extracted information

Map content to `SCOPE.md` sections and also build an internal `Flow Matrix` for quality checks.

#### 3A) SCOPE mapping

| SCOPE section | Extract from docs |
|---------------|-------------------|
| 1. Project Overview | summary, outcomes, target users |
| 2. System Architecture | frontend/backend/db/auth/services/deploy |
| 3. Tech Stack | framework/library/tooling choices |
| 4. MCP URLs | Figma, OpenAPI, plugin export, design tokens |
| 5. Feature Breakdown | capabilities, screens, endpoints, models, dependencies |
| 6. Out of Scope | exclusions, future phases |
| 7. Non-Functional Requirements | performance, security, accessibility, error conventions |

#### 3B) Flow Matrix (required when flow content exists)

For each role and major journey, extract:
- `entry_points` (login, signup, deep link, admin portal)
- `ordered_screens`
- `actions` (button/link/system events)
- `destinations` (next screens/states)
- `state_logic` (pending, approved, declined, expired, locked, etc.)
- `time_rules` (OTP expiry, lockout windows, response deadlines)
- `payment_or_status_lifecycle` (if applicable)
- `edge_cases` (no results, no availability, failed payment, expired token)

If flow details are absent, note this in gaps explicitly.

### Step 4 — Draft `SCOPE.md` with app-flow-aware feature blocks

Keep `SCOPE.md` template structure intact. Replace placeholders with extracted content only.

For each feature, produce concrete, implementation-ready blocks:

```markdown
### Feature: [Source-grounded feature name]

**Description:**
[What this feature does, who uses it, and important business rules.]

**Screens / Pages:**
- [Screen]: [Primary action] -> [Destination]
- [Screen]: [Primary action] -> [Destination]

**API Endpoints:**
- [METHOD] [path] — auth: [public/protected], input: [...], output: [...], errors: [...]

**Data Models:**
- [Entity]: [key fields + important status enums]

**MCP URL:**
[URL or blank]

**Figma node IDs (optional):**
[IDs if present]

**Plugin export link/path (optional):**
[link/path if present]

**Design system token source (optional):**
[source if present]

**Depends on features:**
[feature dependencies or none]
```

Feature splitting guidance:
- Split by user-facing vertical flow (e.g., `Auth`, `Parent Booking`, `Tutor Session Execution`, `Admin Review`).
- Do not collapse unrelated role flows into one mega-feature if dependencies differ.
- When an action changes status across actors (e.g. parent books -> tutor accepts), include that transition in the relevant feature description.

### Step 4.5 — Add explicit app-flow evidence in the draft response

Before any file write, include a concise `Flow coverage report` in chat:
- Roles found
- Total screens found
- Cross-role transitions captured
- Critical timers/rules captured
- Known missing flow data

Also include one compact lifecycle snippet for each critical cross-role flow (booking, approval, payout, etc.).

Example:
```text
Flow coverage report:
- Roles: Parent, Tutor, Admin
- Screens captured: 42
- Cross-role transitions: booking pending -> accepted/declined/timeout
- Timers captured: OTP 5m, login lockout 15m, tutor response 24h
- Missing: cancellation policy not fully specified for tutor-side edge cases
```

### Step 5 — Flag gaps and ambiguities (structured)

After drafting, report gaps with severity:

```text
Gaps found:
1. [HIGH] Auth strategy unclear: JWT vs session cookie not specified.
2. [MEDIUM] Feature "Dashboard" has screens but no endpoint contracts.
3. [MEDIUM] Tutor approval flow missing rejection-retry behavior.
4. [LOW] No Figma node IDs provided for key screens.
```

Rules:
- Ask specific questions, not generic "please clarify".
- If conflicting sources exist, cite both and recommend which to treat as source of truth.

### Step 6 — Confirm before saving

Show user:
1. Extraction summary (`features`, `screens`, `endpoints`, `models`, `roles`).
2. Flow coverage report (Step 4.5).
3. Gap list (Step 5).
4. Ask for explicit confirmation to write files.

Do not write `SCOPE.md` or `memory/stack-guidance.md` until user confirms.

### Step 7 — Write `SCOPE.md`

After user confirmation:
1. Write final `SCOPE.md`.
2. Generate `memory/stack-guidance.md` from confirmed `SCOPE.md` sections 2 and 3.
3. Tell user what was written and what gaps still need manual input.

### Step 7.5 — Generate `memory/stack-guidance.md`

Required sections:
- `## Status`
- `## Stack summary`
- `## Architectural defaults`
- `## File and module conventions`
- `## Data, state, and API guidance`
- `## UI and UX guidance`
- `## Testing guidance`
- `## Avoid`

Rules:
- Use declared stack only (no invented frameworks).
- Provide stack-specific defaults (not generic advice).
- Keep it concise, operational, reusable.
- If stack detail is incomplete, state what must be filled before build.

---

## Multi-document precedence

When multiple docs overlap:
- `scope/SOW` is primary for goals, business scope, out-of-scope.
- `system design` is primary for architecture, contracts, data shape.
- `app flow` is primary for role journeys, screen transitions, state behavior.
- `figma` / design sources are primary for screen naming and visual hierarchy.

If contradictions remain unresolved, report them in gaps and do not silently merge conflicting facts.

---

## App-flow extraction examples (for consistency)

Use this style when source material supports it:

```markdown
**Screens / Pages:**
- Login: User submits credentials -> Role-based Home or error state.
- OTP Verification: User enters 6-digit code -> Profile Setup on success.
- Pending Tutor Response: Payment authorized -> waits up to 24h for tutor action.
```

```markdown
**API Endpoints:**
- POST /auth/login — auth: public, input: { email, password }, output: { token, role }, errors: invalid_credentials, account_locked
- POST /bookings/:id/accept — auth: tutor, input: none, output: { status: "confirmed" }, errors: booking_not_found, booking_expired
```

```text
Lifecycle snippet:
booking_created -> pending_tutor_confirmation -> confirmed | declined | auto_cancelled
```

Use `INFERRED:` prefix only when deriving a missing detail from strong context.

---

## Output

1. Draft review response with extraction summary, flow coverage report, and structured gaps.
2. Confirmed write to `SCOPE.md`.
3. Updated `memory/stack-guidance.md`.
