# Module 3a Execution Plan: The Claims Tool

## Files to Change (in order)
1. **`finnacle_mcp_server/server.py`** — Add `NoInput`, `CLAIMS_FILE`, and the `@mcp.tool()` function `get_my_expense_claims(ctx: Context) -> str`, keeping `search_handbook`, `asker_id_from()`, and stderr-only logging intact.

## Tests & Verification to Run (no new test files required)
- Locked regression suite: `uv run pytest tests/test_module3a.py` (7 tests calling the real stdio MCP server).
- Tool CLI checks:
  - `uv run tools_check.py --as E017` (lists `EXP-0033` only).
  - `uv run tools_check.py --as E012` (lists `EXP-0031`, then `EXP-0027`).
  - `uv run tools_check.py --as E999` (returns 0 claims).
- Setup & chat-route verification: `uv run check.py` (includes `GET /`, `GET /api/employees`, and `POST /api/chat`).

## What We Will NOT Do
- Will **not** change any given files: `mcp_runtime.py`, `handler.py`, `tools_check.py`, `main.py`, `ask.py`, `check.py`, `finnacle_mcp_server/__main__.py`, `data/expense_claims.csv`, `data/employees.csv`, `pyproject.toml`, or `tests/test_module3a.py`.
- Will **not** change `mcp==1.30.0` in `pyproject.toml`.
- Will **not** add `print()` statements to `finnacle_mcp_server/server.py` (stdout is reserved for MCP JSON-RPC).
- Will **not** build the Module 3b agent or guard here.
