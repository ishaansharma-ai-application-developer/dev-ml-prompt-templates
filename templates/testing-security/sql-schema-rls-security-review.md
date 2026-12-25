# SQL, schema & RLS security review

Audit data access boundaries, policies, grants, RPCs and migration safety without assuming security.

## Prompt

```text
Review the SQL schema, migrations, RPC functions, grants, and Row Level Security policies as a security-focused database engineer. Map each table and operation to intended roles. Check default-deny behavior, SELECT/INSERT/UPDATE/DELETE policy coverage, ownership checks, cross-tenant access, SECURITY DEFINER search_path safety, function EXECUTE grants, anon/authenticated exposure, and migration rollback/locking risks. Provide concrete abuse cases and severity-ranked findings with exact SQL evidence. Propose minimal corrective SQL and tests for both allowed and denied access. Never assume a policy is safe from its name alone. Flag anything that requires a live database check.

Schema, policies and functions:
[paste SQL]

Roles and intended access rules:
[describe expectations]
```
