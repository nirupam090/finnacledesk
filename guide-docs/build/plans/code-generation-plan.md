# Module 3a Code Generation Plan: `finnacle_mcp_server/server.py`

## Steps

- [x] **Step 1: Add imports, `CLAIMS_FILE`, and `NoInput` model in `finnacle_mcp_server/server.py`**
  - Import `csv` (keeping existing imports, `mcp`, `asker_id_from()`, and `search_handbook` unchanged, and keeping `mcp==1.30.0` in `pyproject.toml`).
  - Define `CLAIMS_FILE = handbook_search.PROJECT_FOLDER / "data" / "expense_claims.csv"`.
  - Define `class NoInput(BaseModel): model_config = {"extra": "forbid"}` accepting zero fields.

- [x] **Step 2: Declare `@mcp.tool() def get_my_expense_claims(ctx: Context) -> str:`**
  - Give it `ctx: Context` as its only parameter (zero model-supplied inputs).
  - Write the tool docstring for the AI model describing: what it returns (JSON list of the asking employee's expense claims, newest `expense_date` first, `"[]"` if none), that it takes no input, and every field and format (`claim_id`, `employee_id`, `expense_date` as `YYYY-MM-DD`, `vendor`, `category`, `amount` in rupees, `status`, `decided_by`, `submitted_on` as `YYYY-MM-DD`).

- [x] **Step 3: Read `asker_id` from `_meta` and validate empty input**
  - Read `asker_id = asker_id_from(ctx)` (which calls `getattr(ctx.request_context.meta, "asker_id", None)` on the metadata object).
  - Log the call using `logger.info(...)` (stderr only; never use `print()`).
  - If `not asker_id`, raise `ValueError("No asker in the request's _meta: the desk must send asker_id.")`.
  - Call `NoInput()` to enforce the zero-input Pydantic model.

- [x] **Step 4: Read `data/expense_claims.csv`, filter, sort, and return JSON**
  - Open `CLAIMS_FILE` fresh on each call with `csv.DictReader`, filter `row["employee_id"] == asker_id`, convert `amount` to `float(row["amount"])` (or whole number/number in rupees without `₹`), keep `decided_by` as `""` when empty, sort descending by `expense_date`, and return `json.dumps(claims, ensure_ascii=False)`.

- [x] **Step 5: Run verification suite**
  - Run `uv run pytest tests/test_module3a.py`, `uv run tools_check.py --as E017`, `uv run tools_check.py --as E012`, `uv run tools_check.py --as E999`, and `uv run check.py`.
