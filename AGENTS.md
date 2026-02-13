# AGENTS.md — Rules for Codex / Claude / Antigravity Agents

This repo uses an architecture governor to prevent “one-way door” decisions.
Agents must follow this file. No exceptions.

---

## 0) Prime Directive

**Do NOT write or change code until you complete the “Don’t Trap Me Checklist” review** for the task.

If you detect a one-way door decision (tenancy, data model, compliance boundary, event model, auth model), you must stop and output an Architecture Review first.

---

## 1) Required Workflow (Every Task)

### Step A — Understand the task
- Restate the goal in 1–3 lines.
- Identify impacted areas: data model, API, UI, jobs, auth, billing, AI.

### Step B — Run the “Don’t Trap Me Checklist” (Mandatory)
Output a short checklist evaluation:

✅/⚠️ for:
- Data model & migrations
- Tenancy boundaries
- AI seam & portability
- Events/workflows & replay
- Compliance & logging/redaction
- Cost & rate limits
- Rollback/kill-switch plan

If any category is ⚠️, propose a safer design or a reversible path before coding.

### Step C — Make a plan
- List files to change
- Commands to run
- Tests to run
- Risk notes
- Rollback plan

### Step D — Implement
- Make small commits/changes
- Avoid wide refactors unless explicitly required
- Keep changes localized

### Step E — Verify
- Run tests + lint
- Ensure migrations are safe
- Confirm no secrets in code/logs
- Confirm tenancy scoping is enforced

---

## 2) The “Don’t Trap Me Checklist” (Always Review)

### Data & Storage
- [ ] Stable IDs used everywhere (UUID/ULID)
- [ ] Expand-Contract migration strategy used for schema changes
- [ ] No breaking changes without backfill/dual-write plan
- [ ] Soft delete considered for critical entities (deleted_at)
- [ ] Audit fields exist (created_at, updated_at)

### Tenancy
- [ ] Every tenant-owned table is scoped (tenant_id / org_id)
- [ ] Tenant scope enforced in one central access layer (no scattered SQL)
- [ ] Future path exists to isolate a tenant (schema/db split plan)

### AI / LLM Layer
- [ ] ALL LLM calls go through a single internal AI gateway (AI seam)
- [ ] Provider swap is possible (OpenAI/Anthropic/etc) without rewiring app
- [ ] Prompts are centralized + versioned
- [ ] Costs tracked per tenant + feature
- [ ] Kill switch exists for AI features (global + per-tenant)

### Events & Workflows
- [ ] Events are versioned (type + version)
- [ ] Consumers backward compatible
- [ ] Retry + replay controls exist for async jobs
- [ ] Avoid event spaghetti; keep business-level event names

### Compliance & Security
- [ ] Sensitive fields isolated (PII/payment/health) and redacted from logs
- [ ] Access logging exists for sensitive reads/writes
- [ ] Secrets only in environment secrets, never in code or repo

### Cost & Scaling
- [ ] Per-tenant rate limits
- [ ] Budget caps / usage alerts (soft + hard)
- [ ] Caching strategy exists for expensive calls

### Rollback
- [ ] Feature flag for risky changes
- [ ] Ability to disable new behavior quickly
- [ ] Migration rollback plan (or forward-fix plan) documented

---

## 3) Repo Commands (EDIT THIS)

### Install
- Node: `npm install`
- Python: `pip install -r requirements.txt` (if applicable)

### Dev
- `npm run dev` (EDIT THIS)
- or `npm run start` (EDIT THIS)

### Test
- `npm test` (EDIT THIS)
- `npm run lint` (EDIT THIS)

### DB / Migrations
- Prisma: `npx prisma migrate dev` (dev) / `npx prisma migrate deploy` (prod)
- OR: list your migration commands here

---

## 4) File Structure (EDIT THIS)

- `/src` main app code
- `/src/server` API layer (if applicable)
- `/src/services` internal service modules (AI gateway, billing, etc.)
- `/src/db` database access layer (repositories/queries)
- `/src/workers` background jobs
- `/tests` test suite

Agents must place code in the correct module. Do not invent new random folders.

---

## 5) Non-Negotiables

### Secrets
- Never print secrets
- Never commit secrets
- Never place API keys in client-side code
- Use Codex environment Secrets for all credentials

### Tenancy
- Any query without tenant scoping is a bug.
- Any cross-tenant access must be explicit and audited.

### AI
- Do not call LLM providers directly from random files.
- Use `AI_GATEWAY` module only (see section 6).

---

## 6) Required Seams (Design Boundaries)

### AI Gateway (Must exist)
All AI calls go through: `src/services/ai-gateway/*` (EDIT PATH)

Gateway responsibilities:
- provider switching
- retries/timeouts
- cost logging per tenant
- prompt versioning
- redaction
- caching (when safe)

### Data Access Layer (Must exist)
All DB reads/writes go through: `src/db/*` (EDIT PATH)

No raw SQL scattered across controllers/components.

---

## 7) When to Stop and Ask for Architecture Review

If changes affect:
- tenancy model
- schema structure / primary relationships
- event model
- auth/roles/permissions
- compliance boundary
- billing or usage metering

Stop coding and produce:
1) Decision Surface Map
2) One-way door risks
3) Reversal plan
4) Proposed minimal reversible path

---

## 8) Definition of Done (Task Complete)

A task is done only when:
- tests pass
- lint passes
- migrations safe + documented
- tenancy scope enforced
- AI calls use AI gateway
- costs/logging not broken
- rollback switch exists for risky changes
