---
name: keepfix
description: Guard load-bearing historical bugfixes against accidental AI regressions. Use before refactoring unfamiliar files to inspect active bugfix invariants, after fixing a bug to seal the defensive logic, and before finishing code edits to verify no historical fix was broken.
---

# KeepFix Skill

> **Keep every bug fix alive.** Never tear down Chesterton's fence without knowing why it was built.

## Workflow Rules for Coding Agents

1. **Before Refactoring or Simplifying Code**:
   - Check `.keepfix/seals.jsonl` (or call `keepfix_hints` when MCP is active) for active guards on the target files.
   - Treat every active `FixSeal` invariant as a mandatory behavioral constraint, even if a regex, fallback, or edge-case check looks unusual at first glance.
2. **Before Completing Any Code Task**:
   - Run `keepfix_check` (or `npx keepfix-mcp check` via CLI if MCP is not mounted) against current `git diff`.
   - If a seal is marked **`violated`**:
     - **Accidental removal**: Restore the defensive logic immediately before finishing.
     - **Intentional equivalent refactor**: Only if your new code strictly preserves the original bugfix invariant in a cleaner way, call `keepfix_rebind` with a 1-sentence explanation of how the invariant is preserved so the human can review it in the KeepFix panel. Never retire a seal without explicit user instruction.
3. **After Fixing a Non-Trivial Bug**:
   - Call `keepfix_seal` (or append a concise entry via CLI) recording: `file`, `symbolPath`, `why` (`<= 100` chars symptom & root cause), `invariant` (`<= 120` chars load-bearing rule), and `guardSnippets` (minimal load-bearing expressions).

## Local Panel, Hooks & MCP Setup

To enable local MCP tools (`keepfix_hints`, `keepfix_check`, `keepfix_seal`, `keepfix_rebind`, `keepfix_scan`, `keepfix_open`), automatic file-edit hooks, and the interactive KeepFix panel in Claude Code or Cursor, run:

```bash
npx -y keepfix-mcp@latest install --claude
```
