# Blueprint: [App Name]
Version: 1
Locked: [date] after Gate 0. Do not modify after locking. Use Change Log only.

---

## Objective
[One paragraph. What it does, who uses it, what "done" means for this build.]

---

## Stack (locked)
Runtime: Node [version] (pinned via .nvmrc + package.json engines field)
Framework:
Database:
Auth:
Deploy target:
Key libraries: [name@exact-version, name@exact-version]
Package manager: npm [version]

---

## Constraints
Consistency model: [e.g. eventual is fine for feed, strong required for auth + payments]
Scale target: [e.g. <1000 concurrent users, single-region, single instance]
Failure mode: [e.g. if DB is down, return 503, no queue, no retry]
Data residency: [e.g. US-only, or EU-required]

---

## Performance Budget
Lighthouse performance: ≥ [N] (mobile, simulated 4G)
Core page LCP: < [N]s
API p95 response: < [N]ms (k6, [N] concurrent users)
JS bundle: < [N]kb gzipped

---

## SLO (Service Level Objectives)
Target uptime: [e.g. 99% = ~7h downtime/month acceptable]
Error rate threshold: < [N]% 5xx responses
Rollback trigger: error rate > [N]% for [N] minutes OR health check fails

---

## External Dependencies
Must be provisioned BEFORE Gate 2. Gate 2 does not pass until all are checked.
- [ ] [Service name]: [what's needed — API key, webhook URL, OAuth app, bucket name]
- [ ] [Service name]: [...]

Secrets management:
- Storage: [e.g. Vercel env vars, 1Password]
- Rotation policy: [e.g. rotate annually, rotate on any suspected exposure]
- DB user permissions: SELECT/INSERT/UPDATE/DELETE only on required tables. No DDL.

---

## File Structure
[Top-level directory layout. Claude agents must not deviate from this.]

```
[app-name]/
  app/              # Next.js app router pages + API routes
  lib/              # Pure business logic, no framework dependencies
    shared.ts       # Shared utilities stub — check here before creating any utility
  types/
    index.ts        # ALL shared types live here. Seeded from CONTRACTS.md schema.
  db/
    migrations/     # Sequential numbered files only (001_, 002_...). All sealed.
  components/       # UI components
  memory/
    PROJECT.md      # Append-only agent memory log
  .claude/
    BLUEPRINT.md    # This file
    STATE.md        # Human-maintained pipeline state
    CONTRACTS.md    # API + schema contracts. Sealed at Gate 2.
    CHECKPOINT.md   # Coder session recovery (per active subtask branch)
```

---

## Naming Conventions
Files: [e.g. kebab-case]
Functions: [e.g. camelCase]
DB tables: [e.g. snake_case, plural]
Components: [e.g. PascalCase]
Environment variables: [e.g. SCREAMING_SNAKE_CASE]

---

## Error Contract
All API errors return:
```json
{ "error": { "code": "ERROR_CODE", "message": "Human readable", "details": {} } }
```
HTTP status mapping:
- 400: validation errors
- 401: not authenticated
- 403: not authorized
- 404: not found
- 422: business logic error
- 500: unexpected server error (no stack trace in response)

---

## Out of Scope (explicit)
These will NOT be built in this version. Do not implement without instruction.
- [feature]
- [feature]
- [feature]

---

## Domain Compliance
[ ] Standard web app — no special compliance required
[ ] Healthcare (HIPAA) — audit logs, data encryption at rest, BAAs required
[ ] Payments (PCI-DSS) — cardholder data handling, network segmentation required
[ ] EU users (GDPR) — data residency, right to deletion, consent management required
[ ] Accessibility (WCAG 2.1 AA) — required

---

## Change Log
<!-- APPEND ONLY after Gate 2. Never modify sections above. -->
<!-- Format:
[YYYY-MM-DD] [Gate X.Y] Changed: [what]. Reason: [why].
Affected subtasks: [list]. Action per subtask: [redo/continue/skip].
-->
