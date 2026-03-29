# Gate 1 — Spec Approval
Estimated review time: 20 minutes
Read: memory/PROJECT.md → [PM] Spec section

Decision: move to Gate 2 (approve) OR reject (revise or restart)

---

## Checklist

### Spec Quality
- [ ] Problem statement is specific — not generic ("users need to do X" beats "it's a platform")
- [ ] Every major feature has at least one Given/When/Then acceptance criterion
- [ ] Every acceptance criterion is measurable (response code, latency, specific output)
- [ ] Every major feature has at least one failure-path criterion
- [ ] Edge cases documented for each core feature (empty state, concurrency, external failure, boundary)

### Scope
- [ ] IN SCOPE list is explicit — no ambiguous items
- [ ] OUT OF SCOPE list matches BLUEPRINT.md + any additions discovered during spec
- [ ] No success criterion requires an out-of-scope feature to function

### External Dependencies
- [ ] All external dependencies listed
- [ ] Each dependency is provisionable before Gate 2 (no dependency on services you don't have access to)
- [ ] Manual setup steps identified (OAuth apps, webhook registrations, etc.)

### Feasibility Signal
- [ ] Estimated subtask count ≤ 8 (if > 8, scope reduction required before Gate 2)

---

## Decision

### Approve
- Move STATE.md Gate to: 1 approved
- Run Architect Agent session (architect.md)

### Reject — Revise
- Append to memory/PROJECT.md: `## [Human] Gate 1 Feedback — [date]` with specific issues
- Re-run PM Agent with your feedback as additional context
- Architecture is NOT affected — PM reruns only

### Reject — Restart
- Objective was fundamentally wrong
- Update BLUEPRINT.md objective
- Full PM Agent rerun
