---
description: Check your changes against KeepFix bugfix guards and open the guard panel · 用 KeepFix 核对改动有没有删掉历史修复并打开护栏面板
---

Check the changes in this project against KeepFix's bugfix guards, following the `keepfix` skill:

1. Call `keepfix_check`, passing `repo` as the absolute path of the project folder. No ledger or no matching guard is a normal result: say so and stop; do not invent guards.
2. For every guard reported as `violated`: if the defensive logic was removed by accident, restore it, then run `keepfix_check` again. Only if the new code strictly preserves the original invariant in a cleaner way, call `keepfix_rebind` with the load-bearing expressions and a clear reason. Never edit, truncate or retire entries in `.keepfix/seals.jsonl`.
3. Call `keepfix_open` with the same `repo` to show the guard panel (it needs a Git repository; without Git, skip this step and say so).
4. Tell the user in one or two sentences how many guards are intact, which ones you restored or rebound, and whether any warnings remain. Do not paste the ledger, the diff or the guard list into the chat.
