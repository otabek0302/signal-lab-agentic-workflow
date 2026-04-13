# Skill: Fetch MCP

**Triggered by:** Builder or Design Agent when a task has a non-empty `MCP URL:` field

**Purpose:** Fetch machine-readable context (Figma/OpenAPI/custom), normalize it for implementation, and cache concise artifacts in `memory/mcp-cache/` for Builders and QA.

---

## Steps

### Step 1 — Check cache first

Before fetching anything:
1. Determine cache filenames:
   - Core cache: `memory/mcp-cache/{feature-slug}-{type}.md`
   - Design artifact cache (if Figma): `memory/mcp-cache/{feature-slug}-design-artifacts.md`
2. If core cache exists and is non-empty, reuse it.
3. If task requests a forced refresh, refetch and overwrite.
4. If cache is missing, continue.

### Step 2 — Identify source type

From URL/pattern:

| URL pattern | Type | Expected extraction |
|------------|------|---------------------|
| `figma.com/file/...` or `figma.com/design/...` | Figma file | frame map, components, tokens, constraints, breakpoints, state matrix |
| `figma.com/...node-id=...` | Figma node | focused node/component data + variants + local tokens |
| `*.openapi.json`, `*/openapi.json`, `*/swagger.json` | OpenAPI | endpoints, request/response schemas, auth requirements |
| custom MCP URL | custom | server-provided structures relevant to task scope |

### Step 3 — Fetch source payload

**Figma:**
- Primary: use official `plugin-figma-figma` MCP server.
- Call `get_design_context` and `get_metadata` for file/node scope.
- If node ID provided, prioritize node subtree and parent style references.
- Fallback only on primary failure: use Framelink MCP path to avoid blocking.

**OpenAPI:**
- Fetch and parse JSON/YAML.
- Extract only feature-relevant paths/tags.

**Custom:**
- Call MCP tool and keep scoped subset relevant to task.

If fetch fails:
- Mark task `blocked`.
- Record exact URL and error in task notes.
- Stop.

### Step 4 — Normalize extraction (codegen-grade)

Do not store raw payloads. Produce normalized sections.

#### For Figma (required sections)
1. **Frame hierarchy**
   - screen/frame names and node IDs
   - parent-child hierarchy
2. **Component inventory**
   - component names, variants, key props, instance usage
3. **Constraints and responsive hints**
   - auto-layout direction/spacing rules
   - min/max behavior and alignment constraints
   - breakpoint-relevant layout notes
4. **Token map**
   - colors (name/value/usage)
   - typography (family/size/weight/line-height)
   - spacing/radius/shadow/elevation
5. **State matrix**
   - required states by component: default, hover, focus, disabled, loading, error, empty (if present)
6. **Interaction notes**
   - critical interaction behavior referenced in design
7. **Asset references**
   - named icons/images used by the feature

#### Optional plugin artifact protocol
If task or scope includes plugin exports:
1. Read artifact links/paths from `Plugin export` fields.
2. Parse code snippets/CSS/token files.
3. Classify each fragment:
   - `compatible`: can be merged into scaffold
   - `partial`: useful structure only
   - `rejected`: incompatible quality/stack mismatch
4. Store classification in design artifact cache.
5. Add `Plugin artifact refs` entry path so Builder and QA can consume it.

#### For OpenAPI/custom
Keep existing endpoint/type extraction with feature scoping.

### Step 5 — Write cache files

Write normalized output to:
- `memory/mcp-cache/{feature-slug}-{type}.md`

If Figma, also write:
- `memory/mcp-cache/{feature-slug}-design-artifacts.md`
  - component hierarchy
  - token/state/breakpoint summaries
  - plugin artifact classification (if present)
- `memory/mcp-cache/{feature-slug}-plugin-artifacts.md`
  - artifact sources
  - compatibility classification
  - merge recommendations for target stack

Header format:
```markdown
# MCP Cache: [Feature] — [Type]
Fetched: [date]
Source URL: [url]
Mode: normalized
```

### Step 6 — Confirm handoff

Return concise handoff message:
- cache files created/updated
- key sections available (tokens, states, breakpoints, components)
- whether plugin artifacts were merged, partial, or rejected
- extraction path used (official server vs fallback)

---

## Do not include

- Full raw payload dumps
- unrelated frames/endpoints
- binary blobs or opaque asset IDs without semantic names
- plugin code fragments that conflict with stack conventions

---

## Output

Implementation-ready MCP caches that Builders/Design Agent can consume directly.
