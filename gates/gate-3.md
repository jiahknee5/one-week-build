# Gate 3 — Ship Approval
Estimated review time: 45 minutes
Read: the combined PR diff + memory/PROJECT.md → [Review] Findings + [Test] Results sections
Review the DEPLOY PREVIEW URL — do not approve visual features from reading JSX alone.

Decision: approve (deploy) OR reject (targeted subtask reruns)

---

## Checklist

### Acceptance Criteria (from Gate 1 spec)
- [ ] Every Given/When/Then criterion in the PM spec is implemented and working
- [ ] Every failure-path criterion is handled correctly
- [ ] Edge cases documented in spec are addressed

### Review Agent Findings
- [ ] All hard blockers from Review Agent are resolved (or explicitly accepted with justification)
- [ ] Security checklist: all 10 items passed
- [ ] File ownership compliance: no unauthorized file touches
- [ ] Contract compliance: all API responses match CONTRACTS.md
- [ ] npm audit: no critical or high CVEs

### Test Results
- [ ] All tests pass (exit 0)
- [ ] Coverage meets floor defined in test strategy
- [ ] DB rollback test: passed (up → down → up cycle verified)
- [ ] Load test: p95 latency within BLUEPRINT.md performance budget
- [ ] No untestable items without justification

### Automated Eval
- [ ] `tsc --noEmit` exits 0
- [ ] Lint exits 0
- [ ] `npm run build` exits 0
- [ ] Bundle size within BLUEPRINT.md budget
- [ ] Lighthouse performance ≥ BLUEPRINT.md budget (mobile, simulated 4G)
- [ ] `npm audit --production --audit-level=high` exits 0

### Deploy Preview
- [ ] Preview URL reviewed (not just diff)
- [ ] Primary user flow works in preview
- [ ] No obvious UI regressions

### Security
- [ ] HTTPS enforcement confirmed in preview
- [ ] No `http://` URLs in codebase (except localhost)
- [ ] Auth token storage matches BLUEPRINT.md decision
- [ ] No secrets in codebase

### Environment
- [ ] All env vars in .env.example are present in production deploy target
- [ ] .nvmrc Node version matches deploy platform

### Observability
- [ ] Error tracking (Sentry or equivalent) configured
- [ ] Uptime monitoring configured (Medulla or external)
- [ ] RUNBOOK.md written

### Rollback Readiness (confirm before approving)
- [ ] Previous git SHA recorded in STATE.md
- [ ] Previous deploy URL recorded in STATE.md
- [ ] Down migration command recorded and tested
- [ ] Rollback decision rule defined (at what error rate/duration do you trigger rollback)

---

## Decision

### Approve
- Update STATE.md Gate: 3 approved
- Run Deploy Agent session (deployer.md)

### Reject — Targeted Fix
- Identify which specific subtasks produced the failing items
- Only those subtasks rerun (other work preserved)
- Review + Test cycle repeats on updated PR
- Do NOT rerun the full pipeline

### Never
- Do not approve Gate 3 with unresolved hard blockers
- Do not approve without reviewing the deploy preview URL
- Do not approve without rollback info in STATE.md
