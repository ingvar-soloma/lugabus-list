# MicroIndex Agentic Governance Rules

To prevent context-window bloat and eliminate blind full-file scans, follow these rules whenever analyzing, auditing, exploring, debugging, or modifying this codebase:

1. **Mandatory First Step — `search_code(query, top_k=5)`:**
   Start every investigation with `search_code(query="<intent or symbol>", top_k=5)` (passing `project_dir` if using a centralized MCP server) to locate relevant AST functions, methods, classes, or redacted config keys with exact line ranges before reading files. If `.microindex/REPO_MAP.md` exists, you may consult it once on unfamiliar multi-service repos for high-level module orientation.

2. **Use `get_code_chunk` Before `read_file` on Large Indexed Files (> 120 Lines):**
   Never issue an unbounded full-file `read_file` on indexed source files (`.py`, `.ts`, `.tsx`, `.js`, `.jsx`, `.php`, `.vue`) over 120 lines — always call `get_code_chunk(file_path="<relative/path>", summary_only=True)` for a compact symbol/line-range skeleton (or `node_type=""` for full chunks) first, unless an explicit line-by-line full-file audit was requested. Small files (≤ 120 lines) may be read directly.

3. **Keep `read_file` Targeted, Batched & Disciplined on Unindexed Formats:**
   For targeted tasks (bugfixes, features, refactors, config checks), read **only** the `start_line..end_line` slice (with small margin) or module-level headers not covered by `get_code_chunk`, and batch 2–4 already-located fragments in parallel in a single turn instead of serial single-step reads. Even for non-indexed large files (`.md`, `.json`, `.yml`, `Makefile`), pass explicit `start_line..end_line` bounds instead of dumping entire files into context. For one-off unindexed repos or unsupported formats (`.smali`, `.xml`, `.tf`, generated code), use a disciplined `rg -n` + `read_file` bounded to ±30 lines around the match. Only read a large file in full when the task explicitly requires a complete audit (and read it once rather than slicing into multiple 100-line chunks).

4. **Point `grep` Only Inside Located Files:**
   Never run broad workspace `grep` / `ripgrep` during discovery. Exact `grep` is allowed **only after** AST search, exclusively for pinpoint verification inside an already-located file (or to verify all callers before a rename/refactor).

5. **Use `.microindex/REPO_MAP.md` & Respect Redacted Configs:**
   If `.microindex/REPO_MAP.md` exists, read it once for high-level module orientation. Never bypass `***REDACTED***` masks by reading raw `.env` files directly.

6. **Compress & Bound `run_command` Output:**
   Keep noisy CLI output (`git`, `pytest`, `npm`, `cargo`, `docker`, `grep`) compact via `rtk` (if installed) or the `scripts/mi-run` fallback (caps output > 80 lines to `head -n 40` + omitted-line count + `tail -n 30`, and adds `--tb=short -q` for `pytest`), or pass `--quiet` / `-q` / `--maxfail=3` directly. Use `--full` (or `MI_FULL=1`) only when full raw output is required.

7. **Avoid Serial Edit Bursts & Long-Session Bloat:**
   Batch multiple edits to the same file into a single multi-edit call rather than issuing serial single-line edits (`>= 4` edits in one turn). Keep sessions focused and wrap up with a concise handoff before context grows past ~80k tokens.
