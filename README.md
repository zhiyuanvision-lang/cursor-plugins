# Zhiyuan Vision · Cursor plugins

Cursor Marketplace plugins by [Zhiyuan Vision](https://zhiyuanv.com): local-first tools for AI coding agents. Each plugin runs on your machine and reads your project locally.

| Plugin | What it does | Version | Source |
| --- | --- | --- | --- |
| [Markdown Notes & Agent Memory · BothPage](plugins/bothpage) | Local Markdown + Git notes co-maintained by developers, ML researchers & AI agents. Unlike cloud docs (Notion/Docs) cut off from your IDE, agents auto-recall context & distill 30s-read insights. | 0.3.0 | [zhiyuanvision-lang/BothPage](https://github.com/zhiyuanvision-lang/BothPage) |
| [Git Diff & AI Code Review · ClaimDiff](plugins/claimdiff) | Git diff & AI code review built for coding agents: group massive multi-file git diffs by feature, catch unimplemented claims and silent edits 100% locally, then commit, revert, or send feedback one feature at a time. | 0.2.0 | [zhiyuanvision-lang/ClaimDiff](https://github.com/zhiyuanvision-lang/ClaimDiff) |
| [Markdown Mindmap · Inkmap](plugins/inkmap) | Turn long, messy AI Markdown into a clear, editable mind map, visual Mermaid flowchart & clipboard paste-image (.assets/) MCP App. | 0.3.35 | [zhiyuanvision-lang/InkMap](https://github.com/zhiyuanvision-lang/InkMap) |
| [Bugfix Regression Guard · KeepFix](plugins/keepfix) | Keep every bug fix alive: pin historical bugfixes to your AST and stop AI coding agents from accidentally deleting edge-case guards during refactors. Works with DeepSeek Harness, Cursor, Claude Code & VS Code. | 0.1.0 | [zhiyuanvision-lang/KeepFix](https://github.com/zhiyuanvision-lang/KeepFix) |
| [AI Context & Session Memory · WarmPass](plugins/warmpass) | AI context & session memory across Cursor, Claude Code, Codex & VS Code: skip cold starts and 100k-token chat pastes by distilling local logs into <1,500-token capsules so your next agent resumes instantly, 100% locally. | 0.1.3 | [zhiyuanvision-lang/WarmPass](https://github.com/zhiyuanvision-lang/WarmPass) |
| [Visual Workflow & Experiment DAG · WireDag](plugins/wiredag) | Wire polyglot modules into layered experiment DAGs with smart caching, visual status tracking, and AI agent bug & data-leakage auditing. | 0.2.0 | [zhiyuanvision-lang/WireDag](https://github.com/zhiyuanvision-lang/WireDag) |

This repository follows the [Cursor plugin template](https://github.com/cursor/plugin-template) layout: `.cursor-plugin/marketplace.json` lists the plugins under `plugins/`. It is generated from each product's public repository after a release; open issues in the product's own repository.

Each plugin is licensed under the `LICENSE.md` in its folder.
