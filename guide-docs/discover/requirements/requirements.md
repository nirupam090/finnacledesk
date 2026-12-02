# Module 3a Requirements: The Claims Tool

## Goal
Add the `get_my_expense_claims` MCP tool to `finnacle_mcp_server/server.py` so an employee can retrieve only their own expense claims, newest first, without the AI model ever choosing whose claims to read.

## Functional Requirements
1. **Zero-Input Tool Schema:** Declare `@mcp.tool() def get_my_expense_claims(ctx: Context) -> str:` taking no model-supplied parameters at all (`inputSchema` has no `properties`), validated with a Pydantic `NoInput(BaseModel)` model (`extra="forbid"`). Describe in the docstring that it takes no input and list every returned field and format (`YYYY-MM-DD` dates, amounts in rupees).
   - *Test:* `tests/test_module3a.py::test_the_tool_exists` and `test_the_tool_takes_no_inputs`.
2. **System-Supplied Identity (`_meta`):** Read `asker_id` strictly from `ctx.request_context.meta` via `getattr(ctx.request_context.meta, "asker_id", None)` (never as a dictionary). If `asker_id` is missing or empty, raise `ValueError` whose message explicitly names `"asker"`.
   - *Test:* `tests/test_module3a.py::test_a_call_with_no_asker_is_refused`.
3. **Filtered, Sorted Claims Output:** On every call, read `data/expense_claims.csv` fresh, keep only rows where `row["employee_id"] == asker_id`, preserve all nine CSV columns (`decided_by` stays `""` when empty, `expense_date`/`submitted_on` stay `YYYY-MM-DD`, `amount` is a numeric rupee amount with no `₹` sign), sort descending by `expense_date` (newest first), and return JSON (`"[]"` if none).
   - *Test:* `tests/test_module3a.py::test_an_employee_sees_only_their_own_claims`, `test_claims_come_newest_first`, `test_each_claim_has_the_described_fields`, `test_an_unknown_employee_gets_no_claims`, `uv run tools_check.py --as E017`, and `uv run tools_check.py --as E012`.

## Guardrails (What Must Never Happen)
- **No cross-employee access:** The tool takes no `employee_id` input; identity comes only from `_meta`.
- **Clean stdio transport:** Log via `logger` (standard error) only; never call `print()` in the MCP server.
- **Unchanged given code & versions:** Keep `mcp==1.30.0`, `mcp_runtime.py`, `handler.py`, `tools_check.py`, `.env`, and locked `tests/test_module3a.py` untouched.
