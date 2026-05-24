---
name: audit-only-rotation
description: Run ONE audit pass against the next subsystem in the rotation — audit only, no fixing. Audits a different subsystem each invocation (rotating through all of them, then restarting the cycle), writes a findings report to docs/audit/, and advances the rotation. Quota-gated so it pauses when the 5-hour block hits the cost cap. Use this when the user wants to build up audit reports without touching code; pair with `debug-rotation` to fix them later, or use `audit-rotation` to do both in one cycle. Designed to be driven by `/loop` (self-paced).
license: MIT
---

# Audit-Only Rotation

The **read-only** half of the rotation trio. One invocation = audit the next
subsystem and write its report; **never edit code**. It walks every subsystem,
restarts when the rotation completes, and pauses when quota is spent.

Companions (same family, shared helper + scope state):
`audit-rotation` (audit **and** fix), `debug-rotation` (fix existing reports).
All three share `rotation.py` and `state.json` in the **`audit-rotation`** skill
folder, so the scope cursor stays coherent no matter which you run.

Helper: `.agents/skills/audit-rotation/rotation.py` (run with the repo's
`.venv\Scripts\python.exe` or any Python 3.11+). Paths are relative to repo root.

## Procedure (one pass)

### 0. Quota pre-check

```
python .agents/skills/audit-rotation/rotation.py quota --json
```

Auditing costs quota too. Exit **0**: proceed. Exit **1** (over cap) or **2**
(ccusage failed): do nothing this iteration; report and, under `/loop`, schedule
the next wake near `block_end` (the 5-hour reset).

### 1. Pick the scope

```
python .agents/skills/audit-rotation/rotation.py next --json
```

Gives `{name, paths, note}` (does not advance — step 3 does, so an interrupted
pass resumes on the same scope).

### 2. Audit (read-only)

Invoke the **`audit`** skill scoped to exactly `paths`, using `name` as the
report scope. It writes `docs/audit/<scope>_audit_<YYYYMMDD>.md` (same-day
re-audit → `_v2`). **Do not fix anything.** Leave every finding open (no
`**Resolution:**` lines) so `debug-rotation` / `audit-rotation` can act on them.

Commit the report on its own:

```
git add docs/audit/<scope>_audit_<date>.md
git commit -m "docs(audit): <scope> rotation audit <date>"
```

### 3. Advance the rotation

```
python .agents/skills/audit-rotation/rotation.py complete --report docs/audit/<scope>_audit_<date>.md --fixed 0
```

(`--fixed 0` always — this variant never fixes.) Commit the state bump:

```
git add .agents/skills/audit-rotation/state.json
git commit -m "chore(audit-rotation): advance past <scope> (audit-only, cycle <c>)"
```

### 4. Report

State the scope audited, report path, severity counts, current quota
(`$cost / $cap`), and the next scope. Under `/loop`: self-pace a short delay when
quota is healthy; a long wait until `block_end` when the cap tripped at step 0.

## Boundaries

- **Audit, never fix.** This variant must not edit, stage, or commit any code —
  only the report and the state bump. If you find yourself wanting to fix
  something, that's `debug-rotation`'s or `audit-rotation`'s job.
- Shares scope state with the other two variants: running this advances the same
  cursor `audit-rotation` uses. That's intended.
- Don't commit secrets or noise (`.env`, sessions, logs, caches).
