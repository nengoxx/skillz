---
name: audit-rotation
description: Run ONE quota-gated audit-and-fix cycle against the next subsystem in a rotation. Audits a different subsystem each invocation (rotating through all of them, then restarting the cycle), then — if usage quota allows — fixes the most important findings one at a time, committing after each, until the 5-hour quota block reaches a cost cap (~80% of plan). Use this when the user wants an automated, rotating codebase-hardening loop. Designed to be driven by `/loop` (self-paced) so it repeats across cycles.
license: MIT
---

# Audit Rotation

One invocation = **one cycle**: pick the next subsystem in the rotation, audit it,
then fix as many top findings as the quota budget allows (one commit each), then
advance the rotation. Driven by `/loop` (self-paced), it walks every subsystem,
restarts when the rotation completes, and pauses fixing whenever quota is spent.

This skill **orchestrates** three existing skills — it does not reimplement them:
`audit` (writes the report), `claude-audit` (headless pass that fixes ONE finding),
`commit-after-fix` (one clean commit). Bookkeeping and the quota gate live in
`rotation.py` next to this file; never hand-roll ccusage parsing or cursor math.

All paths below are relative to the repo root. The helper is
`.agents/skills/audit-rotation/rotation.py` (run with the repo's
`.venv\Scripts\python.exe` or any Python 3.11+).

## Procedure (one cycle)

### 0. Quota pre-check — bail early if spent

```
python .agents/skills/audit-rotation/rotation.py quota --json
```

- Exit **0** (under cap): proceed to step 1.
- Exit **1** (at/over cap): do **not** audit or fix this iteration. Report that
  quota is spent, note the `block_end` from the JSON, and end the cycle. If driven
  by `/loop`, schedule the next wake near `block_end` (the 5-hour block reset),
  not sooner — auditing also costs quota.
- Exit **2** (unknown — ccusage failed): treat as spent. Skip fixing; you may
  still run the audit if the user wants read-only progress, but default to
  pausing and report the error.

### 1. Pick the scope

```
python .agents/skills/audit-rotation/rotation.py next --json
```

Gives `{name, paths, note}` for the subsystem to audit now (this does **not**
advance the cursor — that happens in step 5, so an interrupted cycle resumes on
the same scope).

### 2. Audit (read-only)

Invoke the **`audit`** skill scoped to exactly `paths`. It writes
`docs/audit/<scope>_audit_<YYYYMMDD>.md`. Use the scope `name` as the report's
scope so filenames stay stable across cycles (a same-day re-audit gets `_v2` per
the audit skill's rule). Do not fix anything in this step.

Commit the report on its own:

```
git add docs/audit/<scope>_audit_<date>.md
git commit -m "docs(audit): <scope> rotation audit <date>"
```

If the audit found **no actionable findings** (only N/design notes), skip to
step 5 with `--fixed 0`.

### 3. Fix loop — most important first, quota-gated

Repeat until the quota gate trips or findings run out:

1. **Re-check quota:** `rotation.py quota`. If exit ≠ 0, stop the loop.
2. **Fix one finding:** invoke the **`claude-audit`** skill against the report
   from step 2. It selects and fixes the single highest-severity open finding by
   ID, in a headless `claude -p` subprocess, and verifies. One finding per pass.
3. **Verify + commit:** after the subprocess returns, confirm the fix yourself
   (re-read the diff; run the relevant tests — full suite for trading-path
   changes) and commit it via the **`commit-after-fix`** flow (one fix = one
   commit, message references the finding ID). Never weaken a safety check to
   make a fix land.
4. **Mark the finding resolved** in the report so the next pass (and the
   `debug-rotation` skill) skip it. Append a RESOLVED marker to the finding's
   heading, matching the existing reports' convention:
   `### H2 — …existing title… — RESOLVED <YYYY-MM-DD> (fix <short-hash>)`.
   A finding is **open** until its heading/block carries `RESOLVED` (or a
   `**Resolution:**` line). Stage that edit with the fix commit.
5. If no open findings remain (`rotation.py findings` is empty), stop the loop.

Keep a count of findings fixed this cycle.

### 4. (handled inside the loop) — nothing extra here

### 5. Advance the rotation

```
python .agents/skills/audit-rotation/rotation.py complete --report docs/audit/<scope>_audit_<date>.md --fixed <N>
```

This records history and advances the cursor (wrapping to the next cycle when the
last subsystem is done). Commit the state bump on its own:

```
git add .agents/skills/audit-rotation/state.json
git commit -m "chore(audit-rotation): advance past <scope> (cycle <c>, fixed <N>)"
```

### 6. Report the cycle

State: which scope was audited, the report path, severity counts, which findings
were fixed (by ID) with commit hashes, how many were left unfixed and why
(quota vs none-actionable), current quota (`$cost / $cap`), and the next scope.

If driven by `/loop`: when quota is healthy, self-pace a short delay before the
next cycle; when quota tripped mid-cycle, self-pace a long wait until `block_end`.

## Configuration

- **Cost cap (the "~80% quota" gate):** edit `cost_cap_usd` in
  `state.json`, or set `AUDIT_ROTATION_COST_CAP` in the environment. It is the
  USD consumption *within the active 5-hour block* at which fixing stops. Set it
  to roughly 80% of your plan's 5-hour limit. The gate reads live consumption via
  `ccusage`; it cannot know your plan's exact ceiling, so this number is your
  knob.
- **Rotation scopes:** the 12 subsystems live in `state.json` under `scopes`
  (seeded from `DEFAULT_SCOPES` in `rotation.py`). Add/remove/re-path freely;
  `cursor` and `cycle` adapt to the list length. `rotation.py status` shows where
  you are.

## Boundaries

- **One fix per commit; audit before fix; never weaken validation, sizing caps,
  or `require_sl`/`require_tp`.** These come straight from the project's safety
  constraints and the underlying skills — do not relax them to make progress.
- **The quota gate is the stop condition for *fixing*, not a license to ignore
  it.** When over cap, pause; do not keep spending to "finish the cycle".
- **Don't commit secrets or noise** (`.env`, sessions, logs, caches). The report,
  each fix, and the state bump are the only things this cycle should commit.
- Requires a clean-ish working tree on a version-controlled branch and the
  `claude` CLI on PATH (for `claude-audit`). If the tree has unrelated
  uncommitted changes, stop and report rather than sweeping them into commits.
