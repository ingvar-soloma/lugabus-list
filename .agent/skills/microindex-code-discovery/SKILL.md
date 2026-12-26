---
name: microindex-code-discovery
description: 4-step AST-first code discovery runbook using MicroIndex MCP (search_code and get_code_chunk) to minimize token usage before analyzing, exploring, editing, or debugging code.
---

# MicroIndex Code Discovery Runbook

Execute these 4 steps before analyzing, auditing, writing code, fixing bugs, or proposing architectural changes:

## Step 1: Orient & Run Semantic/Symbol AST Lookup

If `.microindex/REPO_MAP.md` exists, read it once on unfamiliar multi-service repos for high-level module orientation. Then run `search_code(query="<describe behavior, error, symbol, or config key>", top_k=5)` on the MicroIndex MCP server (passing `project_dir` when using a centralized global server).

- Inspect the returned `file_path`, `start_line..end_line`, `node_type`, and `score`.
- For cross-stack tasks (e.g., frontend component -> backend API -> worker), run 1 focused `search_code` per layer.

## Step 2: Narrow File Inspection (`get_code_chunk`)

If a promising indexed source file (> 120 lines) needs additional context (e.g., another method in the same class or Vue `<template>` + `<script>`):

- Never issue an unbounded full-file `read_file` on indexed source files (`.py`, `.ts`, `.tsx`, `.js`, `.jsx`, `.php`, `.vue`) over 120 lines — always call `get_code_chunk(file_path="<exact/relative/path>", summary_only=True)` for a compact symbol/line-range skeleton (or `node_type=""` for full chunks) first.
- Filter with `node_type` (for example `method`, `function`, `class`, or `vue_script`) whenever you only need specific constructs.
- Small files (≤ 120 lines) may be read directly.

## Step 3: Targeted Line-Range Verification

If you must inspect lines not covered by `get_code_chunk` (e.g., top-level imports/constants) or read large non-indexed docs/configs (`.md`, `.json`, `.yml`, `Makefile`):

- Pass explicit `start_line..end_line` bounds (with at most ±10–20 lines of margin) instead of dumping entire files into context, and batch 2–4 already-located fragments in parallel in a single turn rather than serial single-step reads.
- For one-off unindexed repos or unsupported formats (`.smali`, `.xml`, `.tf`, generated code), fall back to a disciplined `rg -n` + `read_file` bounded to ±30 lines around the match.
- Only read a large file in full when the task explicitly requires a complete line-by-line audit (and read it once rather than slicing into multiple 100-line `read_file` calls).
- Use targeted `grep` inside that single file only after AST search, exclusively to verify exact call sites or literals.
- Never bypass `***REDACTED***` masks by reading raw `.env` files directly.

## Step 4: Implement Cleanly, Cap Output & Keep Sessions Lean

- Batch multiple edits to the same file into a single multi-edit call rather than issuing serial single-line edits (`>= 4` edits in one turn).
- Compress `run_command` output via `rtk` (if installed) or `scripts/mi-run` (caps > 80 lines to `head -n 40` + `tail -n 30`, adds `--tb=short -q` for `pytest`; pass `--full` only when raw output is needed), or use `--quiet` / `-q` / `--maxfail=3` directly.
- Keep sessions focused (wrap up / handoff before context grows past ~80k tokens), and refresh the incremental index (`make index TARGET=<project>`) after major file additions or refactors.
