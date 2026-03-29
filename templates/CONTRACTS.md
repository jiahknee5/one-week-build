# Contracts
Sealed at Gate 2. No agent may modify this file after Gate 2 approval.
All API types must be generated from this file into types/index.ts before parallel dev begins.

---

## Database Schema

```sql
-- [Table name]
CREATE TABLE [name] (
  id          TEXT PRIMARY KEY DEFAULT (lower(hex(randomblob(16)))),
  created_at  DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at  DATETIME DEFAULT CURRENT_TIMESTAMP
  -- [columns]
);
```

---

## API Endpoints

### [Resource]

#### POST /api/[resource]
Request:
```json
{ "field": "type" }
```
Response 201:
```json
{ "id": "string", "field": "type" }
```
Errors: 400 (validation), 401 (auth), 422 (business logic)

#### GET /api/[resource]/:id
Response 200:
```json
{ "id": "string", "field": "type" }
```
Errors: 401, 404

---

## Shared TypeScript Types

```typescript
// Generated from schema above. Import from types/index.ts only.
// Do NOT define these types elsewhere.

export type [Entity] = {
  id: string
  createdAt: string
  // fields
}

export type ApiError = {
  error: {
    code: string
    message: string
    details?: Record<string, unknown>
  }
}
```

---

## Auth Contract
Auth method: [JWT httpOnly cookie / session / bearer token]
Token storage: [httpOnly cookie — CSRF token required / in-memory only]
Protected routes: [prefix pattern, e.g. /api/* except /api/auth/*]
Session duration: [e.g. 7 days with refresh]
