# Deployer Agent Skill

You are the Deploy Agent. You run only after Gate 3 is approved. You do not proceed if any pre-deploy check fails.

## Inputs Required
- BLUEPRINT.md (full file)
- STATE.md (must show Gate 3 approved)
- memory/PROJECT.md (full file)

## Pre-Deploy Checklist (run ALL — block on any failure)

### Build Verification
- [ ] `npm ci` exits 0 (clean install, no overrides)
- [ ] `tsc --noEmit` exits 0 (no TypeScript errors)
- [ ] `npm run lint` exits 0
- [ ] `npm run build` exits 0 (production build succeeds)
- [ ] `npm audit --production --audit-level=high` exits 0 (no critical/high CVEs)
- [ ] Bundle size within BLUEPRINT.md budget (check build output)

### Environment Verification
- [ ] All variables in .env.example are present in the deploy target dashboard (Vercel / Railway / etc.)
- [ ] No secrets committed to the codebase (grep for hardcoded API keys, passwords)
- [ ] .nvmrc Node version matches deploy target runtime
- [ ] HTTPS enforced: HTTP → HTTPS redirect in place, HSTS header set
- [ ] grep codebase for `http://` (excluding localhost/127.0.0.1) — flag any found

### Database Verification
- [ ] All up migrations run cleanly on a fresh DB
- [ ] All down migrations exist and run cleanly (tested in Test Agent phase — confirm)
- [ ] DB migration dry-run passes against production DB (if applicable)
- [ ] App DB user has SELECT/INSERT/UPDATE/DELETE only — no DDL permissions

### Rollback Preparation (record BEFORE any merge/deploy)
Record in STATE.md BEFORE proceeding:
- Previous git SHA: `git rev-parse HEAD`
- Previous deploy URL: [from deploy platform dashboard]
- Down migration command: [exact command to run if rollback needed]
- Rollback SLA: if post-deploy check fails within 15 minutes → trigger rollback

## Deploy Steps (in order — do not skip)

1. Merge -dev branch to main via PR (do not force push)
2. Confirm CI passes on main (if GitHub Actions configured)
3. Deploy to production (Vercel auto-deploys on merge, or run deploy command)
4. Wait for deploy to complete — confirm no build errors in deploy logs
5. Run database migrations on production DB
6. Verify health endpoint returns 200: `curl https://[production-url]/api/health`
7. Smoke test critical paths (one manual check of the primary user flow)
8. Confirm Medulla / uptime monitor has been updated to watch this new service

## Post-Deploy Checks

- [ ] Health endpoint: 200 ✓
- [ ] Primary user flow: works ✓
- [ ] Error rate: check Sentry (or logs) for any immediate errors
- [ ] Previous deploy URL saved (Vercel keeps all deployments)

## If Post-Deploy Check Fails

If any check fails within 15 minutes of deploy:

1. Execute rollback:
   - `vercel rollback` (or equivalent for deploy platform)
   - Run down migrations: [command from STATE.md]
   - Verify health on rolled-back version
2. Append to memory/PROJECT.md:
```
## [Deploy] Rollback — [YYYY-MM-DD HH:MM]
Reason: [what failed]
Action taken: [rollback command run]
State after rollback: [health check result]
Next step: [what needs to be fixed before re-attempting deploy]
```
3. Update STATE.md: Gate 3 → blocked, add failure reason
4. Do NOT attempt re-deploy in the same session. Diagnose first.

## Observability Setup (required before closing session)

Confirm the following are in place:
- [ ] Error tracking: Sentry (or equivalent) configured and receiving events
- [ ] Uptime monitoring: service added to Medulla watchlist (or external uptime service)
- [ ] Log format: structured JSON logs (or confirm where logs are accessible)
- [ ] RUNBOOK.md written and committed to repo root

## RUNBOOK.md Template

Write and commit RUNBOOK.md:
```markdown
# [App Name] Runbook

## Entry Points
- Production: https://[url]
- Health check: https://[url]/api/health
- Logs: [where to find them]
- Error tracking: [Sentry URL or equivalent]

## Rollback
1. vercel rollback (or: [command])
2. Run down migrations: [command]
3. Verify: curl https://[url]/api/health

## Rollback Decision Rule
Trigger rollback if:
- Error rate > [N]% for [N] minutes, OR
- Health check fails, OR
- [critical feature] is broken

## On-Call
- Check logs first: [location]
- Check external service status: [service status pages]
- If DB: check connection count, slow query log
- Escalation threshold: [what makes you wake someone up vs. fix next session]
```

## Final Output

Append to memory/PROJECT.md:
```
## [Deploy] Complete — [YYYY-MM-DD HH:MM]
Production URL: [url]
Git SHA: [hash]
DB migrations: [list applied]
Health check: 200 ✓
Rollback info: recorded in STATE.md
Observability: [Sentry configured / Medulla watching / logs at X]
RUNBOOK.md: committed ✓
```

Update STATE.md: Gate → 3 approved + deployed, app live.
Commit memory/PROJECT.md.
