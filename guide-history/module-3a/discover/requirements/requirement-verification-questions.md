# Module 3a: Requirement Verification Questions

Please fill in your answer after each `[Answer]:` line, save the file, and reply with `I've answered all the questions. Please continue.`.

## Assumptions I am making

- `mcp_runtime.py`, `handler.py`, `tools_check.py`, `data/expense_claims.csv`, `data/employees.csv`, and `tests/test_module3a.py` remain unchanged, and `mcp` stays pinned at `1.30.0`.
- The MCP server runs over stdio, so all logging uses `logger` (standard error) and `print()` is never called.
- `ctx.request_context.meta` is an object, not a dictionary, so `asker_id` is read with `getattr(ctx.request_context.meta, "asker_id", None)` (or the given `asker_id_from(ctx)` helper).

---

## Question 1: What should each claim contain, and how should dates, amounts, and empty `decided_by` be formatted?

- **A)** Return every column from `data/expense_claims.csv` (`claim_id`, `employee_id`, `expense_date`, `vendor`, `category`, `amount`, `status`, `decided_by`, `submitted_on`), keeping dates as `YYYY-MM-DD`, amounts as numbers in rupees with no `₹` sign, and empty `decided_by` as an empty string `""`. **(Recommended)** — _Why:_ `tests/test_module3a.py` checks that all columns are present with `YYYY-MM-DD` dates, and keeping `decided_by` as `""` avoids missing-field issues on pending claims.
- **B)** Omit `decided_by` when a claim is pending and format amounts as `"₹4,200"`.
- **C)** Return only `claim_id`, `status`, and `amount`.
- **D)** Convert dates to `DD/MM/YYYY` format.
- **E)** Other (please describe)

[Answer]: A

---

## Question 2: Which date should `"newest first"` sort by?

- **A)** Sort descending by `expense_date` (`YYYY-MM-DD`), so `"my last claim"` is always the first item. **(Recommended)** — _Why:_ Employees think of their latest expense by when they incurred it (`expense_date`), and ISO `YYYY-MM-DD` strings sort chronologically.
- **B)** Sort descending by `submitted_on`.
- **C)** Sort ascending by `claim_id` (CSV file order).
- **D)** Do not sort; return rows in the order they appear in `data/expense_claims.csv`.
- **E)** Other (please describe)

[Answer]: A

---

## Question 3: What error should be raised when there is no `asker_id` in `_meta`?

- **A)** Raise an error whose message explicitly names `"asker"`, such as `"No asker_id in request metadata: the desk must send asker_id."`. **(Recommended)** — _Why:_ `tests/test_module3a.py::test_a_call_with_no_asker_is_refused` asserts that `"asker"` appears in the returned error message.
- **B)** Raise `"Authentication required: unable to determine user identity."` (does not contain `"asker"`).
- **C)** Return an empty JSON list `[]` instead of raising an error.
- **D)** Fall back to `"E012"` when `asker_id` is missing.
- **E)** Other (please describe)

[Answer]: A

---

## Question 4: Should `get_my_expense_claims` accept any inputs from the model (such as `employee_id` or a date range)?

- **A)** No inputs at all: the tool only takes `ctx: Context`, reads `asker_id` strictly from `_meta`, and checks the empty input with a Pydantic model that accepts no fields (`extra="forbid"`). **(Recommended)** — _Why:_ The AI model writes tool arguments, so having zero input properties guarantees no prompt can make the model query someone else's claims.
- **B)** Accept an optional `employee_id` argument defaulting to `asker_id`.
- **C)** Accept `from_date` and `to_date` filter arguments.
- **D)** Accept `status` filter as a required parameter.
- **E)** Other (please describe)

[Answer]: A

---

## Question 5: Should `data/expense_claims.csv` be read on every call or cached in memory at startup?

- **A)** Read `data/expense_claims.csv` fresh on every tool call. **(Recommended)** — _Why:_ The file is small and reading on every call ensures responses always reflect the current data.
- **B)** Load `data/expense_claims.csv` once into a module-level global list at import time.
- **C)** Cache results per `asker_id` indefinitely.
- **D)** Copy `expense_claims.csv` into ChromaDB at startup.
- **E)** Other (please describe)

[Answer]: A

---

## Question 6: What should the tool return for an employee who has no claims or is unknown (e.g., `E999`)?

- **A)** Return an empty JSON list `"[]"`. **(Recommended)** — _Why:_ Returning an empty list cleanly represents zero claims and passes `tests/test_module3a.py::test_an_unknown_employee_gets_no_claims`.
- **B)** Raise `ValueError("Unknown employee")`.
- **C)** Return `null` (`None`) instead of a list.
- **D)** Return `{"error": "No claims found"}`.
- **E)** Other (please describe)

[Answer]: A
