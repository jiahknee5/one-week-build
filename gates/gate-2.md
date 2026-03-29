# Gate 2 — Architecture Approval
Estimated review time: 45 minutes
This is the point of no return. Dev agents start after this. Read carefully.
Read: memory/PROJECT.md → [Architect] Tech Plan section + CONTRACTS.md

Decision: approve (dev starts) OR reject (architect reruns) OR restart (stack wrong)

---

## Checklist

### External Dependencies (must be provisioned NOW — not later)
- [ ] Every external service listed in BLUEPRINT.md has credentials/keys in hand
- [ ] All API spikes are specified (what will be called, what a passing response looks like)
- [ ] Manual setup steps are complete (OAuth apps created, webhooks registered, buckets created)
- [ ] No dependency remains on a service you don't have access to yet

### Subtask Quality
- [ ] Subtask 0 (Infra) is clearly defined and builds the complete foundation
- [ ] Every subtask has an intent statement (one sentence: builds X, enables criterion Y)
- [ ] Every subtask touches ≤5 non-trivial files
- [ ] Total subtask count ≤8
- [ ] Subtask dependencies are explicit (no implicit ordering assumptions)
- [ ] No two subtasks own the same file

### File Classification
- [ ] Sealed files list is complete (package.json, schema, types/index.ts, layout, CONTRACTS.md)
- [ ] Append-safe files are identified
- [ ] Owned files for each subtask are listed and non-overlapping
- [ ] lib/shared.ts stub is planned (lists available shared utilities)

### CONTRACTS.md
- [ ] Every API endpoint has: method, path, exact request schema, exact response schema, error codes
- [ ] DB schema is fully specified (no TBD columns, no open types)
- [ ] All TypeScript types defined (to be seeded into types/index.ts before parallel dev)
- [ ] Auth contract specified (token storage method recorded and matches BLUEPRINT.md)
- [ ] Error envelope format consistent with BLUEPRINT.md error contract

### Test Strategy
- [ ] Test framework specified
- [ ] Critical paths requiring tests identified
- [ ] Coverage floor defined (minimum % for lib/, API routes)
- [ ] E2E decision made (yes/no, which flows if yes)
- [ ] Test environment parity requirement recorded (test DB from migrations, same runtime)

### Build Environment
- [ ] .nvmrc planned (Node version matches deploy target)
- [ ] package.json engines field planned
- [ ] Runtime version matches deploy platform

### Stack Validity
- [ ] Stack matches BLUEPRINT.md exactly
- [ ] No new libraries introduced without being in BLUEPRINT.md
- [ ] Any unworkable stack decision from BLUEPRINT.md is flagged (do NOT unilaterally change)

---

## After Approval: Unlock Sequence

Do NOT start parallel dev immediately. Follow this sequence:

1. Approve Gate 2 → update STATE.md Gate: 2 approved
2. Run Infra subtask (coder.md, Subtask 0) on its own branch
3. Gate 2.5 micro-check: infra branch merges to main, you verify:
   - `npm run build` passes from clean checkout
   - Server starts and health endpoint responds
   - DB schema matches CONTRACTS.md
   - types/index.ts seeded with all types from CONTRACTS.md
4. Update STATE.md: `infra_merged: true`
5. Run pre-dev verification session: one session, all subtask agents state their intent in one sentence each. You approve. Takes 10 minutes.
6. THEN: parallel dev sessions begin (one per subtask, each on its own branch)

---

## Decision

### Approve
- Update STATE.md Gate: 2 approved
- Begin unlock sequence above

### Reject — Revise
- Append: `## [Human] Gate 2 Feedback — [date]` to memory with specific issues
- Architect Agent reruns affected sections only
- Note affected subtasks in Change Log
- Affected subtasks must re-state intent after revision

### Reject — Restart
- Stack decision in BLUEPRINT.md is fundamentally wrong
- Update BLUEPRINT.md stack (with change log entry)
- Full Architect Agent rerun
