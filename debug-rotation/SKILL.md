---
name: debug-rotation
description: Quota-gated loop that fixes the open findings already written in docs/audit/ reports — fix only, no auditing. Each pass picks the single most important unresolved finding across all reports, fixes it with a headless claude-audit pass, verifies, and commits, then re-checks quota; it keeps going until the 5-hour block hits the cost cap or no open findings remain. Use this when the user wants to drain the audit backlog without generating new reports; pair it with `audit-only-rotation` (which produces the reports) or use `audit-rotation` to do both in one cycle. Designed to be driven by `/loop` (self-paced).
license: MIT
---

# Debug Rotation

The **fix-only** half of the rotation trio. It never audits and never picks a
subsystem scope — it consumes the findings that already exist in
`docs/audit/*.md`, fixing the most important open one each pass, committing each,
until quota runs out or the backlog is empty.

Companions (shared helper + quota gate):
`audit-only-rotation` (writes the reports), `audit-rotation` (audit **and** fix).
This skill orchestrates `claude-audit` (headless one-finding fix) and
`commit-after-fix` (one clean commit) — it does not reimplement them.

Helper: `.agents/skills/audit-rotation/rotation.py`. Paths are relative to repo
root; run the helper with the repo's `.venv\Scripts\python.exe` or any Python 3.11+.

## What counts as "open"

A finding is **open** unless its heading or block carries a `RESOLVED` marker or a
`**Resolution:**` line. `rotation.py findings` already applies this and returns
open findings **most-important-first** (Critical → High → Medium → Low → Nit,
then by report). Trust it instead of grepping yourself.

## Procedure (one pass = one fix)

### 0. Quota pre-check

```
python .agents/skills/audit-rotation/rotation.py quota --json
```

Exit **0**: proceed. Exit **1** (over cap) or **2** (ccusage failed): fix nothing
this iteration; report and, under `/loop`, schedule the next wake near
`block_end` (the 5-hour reset).

### 1. Pick the most important open finding

```
python .agents/skills/audit-rotation/rotation.py findings --json
```

Exit **1** / empty list → **no backlog**: report "no open findings" and stop the
loop (under `/loop`, this is the natural end — wait for `audit-only-rotation` /
`audit-rotation` to produce more, or end). Otherwise take the **first** entry:
`{report, id, severity, title, line}`.

### 2. Fix exactly that finding

Invoke the **`claude-audit`** skill, but pin it to the specific `report` and `id`
from step 1 (do not let it re-pick across the file) — fix ONLY that finding ID,
in a headless `claude -p` subprocess, and have it verify. One finding per pass.
Respect every project safety constraint (never weaken validation, sizing caps, or
`require_sl`/`require_tp`); do not let the subprocess edit the report.

### 3. Verify + commit

After the subprocess returns, confirm the fix yourself: re-read the diff, run the
relevant tests (full suite for trading-path changes — parser, execution,
backtest, optimizer, routing, sizing). Then commit via the **`commit-after-fix`**
flow — one fix, one commit, subject referencing the finding ID.

### 4. Mark the finding resolved

Append the RESOLVED marker to that finding's heading so the scanner skips it next
pass, matching the existing report convention:

```
### H2 — …existing title… — RESOLVED <YYYY-MM-DD> (fix <short-hash>)
```

Stage this report edit **with the fix commit** (step 3), so code + record land
together.

### 5. Loop

Go back to step 0. Stop when quota trips (exit 1/2) or `findings` is empty.

### 6. Report

Per pass and at the end: which findings were fixed (ID + report + commit hash),
how many open remain (`rotation.py findings` count), and current quota
(`$cost / $cap`). Under `/loop`: short self-paced delay when quota is healthy and
backlog remains; long wait until `block_end` when the cap tripped; end the loop
when the backlog is empty.

## Boundaries

- **Fix only — never audit.** This variant does not run the `audit` skill or
  create reports. If there are no open findings, it stops; it does not go looking
  for new things to audit.
- **One fix per commit; never weaken a safety check** to make a fix or test pass.
- **Most-important-first.** Always take the top of `rotation.py findings`; don't
  cherry-pick easy ones.
- Don't commit secrets or noise (`.env`, sessions, logs, caches). Only the fix +
  the report's RESOLVED marker should be committed each pass.
- Requires the `claude` CLI on PATH and a version-controlled, clean-ish tree.
