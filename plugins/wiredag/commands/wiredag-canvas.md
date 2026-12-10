---
description: Wire this project's pipeline into a WireDag experiment DAG and open the canvas · 用 WireDag 把处理步骤连成实验图并打开画布
---

Work on this project's experiment DAG with WireDag, following the `wiredag` skill and the tools on the WireDag MCP server:

1. Look for a `*.wiredag.yaml` experiment in the workspace. If there is one, call `wiredag_inspect_dag` with `depth: 1` (pass `expPath` when there is more than one) and drill into a group only when needed. If there is none, find the multi-step data, search or ML pipeline in this project (its scripts and the order they run in) and wire it into an experiment: `wiredag_search` and `wiredag_module_card` for existing modules, `wiredag_pack_init` and `wiredag_smoke_test` for steps that need a new module.
2. Call `wiredag_diagnose` once and note its errors and the `not_checked` leakage items.
3. Call `wiredag_open` with `expPath` set to the experiment file. It shows the canvas inline in the chat when Cursor can render MCP Apps, and opens it in the browser otherwise.
4. Tell the user in two or three sentences how many modules and stage groups the experiment has, what `wiredag_diagnose` found, and where the canvas opened. Do not paste the graph, module sources, tables or the full tool output into the chat.

A green run only means the modules finished; it is not proof that the results are correct.
