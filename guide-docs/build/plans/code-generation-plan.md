# Module 4 Code Generation Plan: `claim_rules.py`

## Steps

- [x] **Step 1: Add pure vendor-normalization helper and build the duplicate lookup `set` in `claim_rules.py`**
  - Import `re` (no AI, file, DB, or clock imports).
  - Define a small local helper `key(vendor: str, day: str) -> tuple[str, str]` returning `(re.sub(r"\s+", " ", vendor.strip()).lower(), day)`.
  - Build `seen = {key(c["vendor"], c["expense_date"]) for c in earlier_claims}` once before checking `duplicate = key(claim["vendor"], claim["expense_date"]) in seen` (`O(1)` lookup).

- [x] **Step 2: Parse values and evaluate all three rules in order (`FIN-001`, `FIN-003`, `FIN-008`)**
  - Parse `amount = float(claim["amount"])`, `expense_date = date.fromisoformat(claim["expense_date"])` (comparing dates as `datetime.date`, never text), and `limit = rules["meal_limit"].get(str(claim.get("grade") or ""))`.
  - Compute `age = (today - expense_date).days`.
  - Record all three checks in order, each with `rule_id`, `name`, `checked` (plain words with whole rupees and commas, e.g. `f"₹{amount:,.0f} against the grade ... limit of ₹{limit:,.0f}"`), and `passed`:
    - `FIN-001`: `limit is not None and amount <= limit`
    - `FIN-003`: `0 <= age <= rules["max_age_days"]`
    - `FIN-008`: `not duplicate`

- [x] **Step 3: Return the fail-safe decision with `FIN-008` > `FIN-003` precedence**
  - If `duplicate`: return `{"decision": "refused", "decided_by": "FIN-008", "checks": checks}`.
  - Else if `not checks[1]["passed"]`: return `{"decision": "refused", "decided_by": "FIN-003", "checks": checks}`.
  - Else if `checks[0]["passed"]`: return `{"decision": "approved", "decided_by": "AUTO-001", "checks": checks}`.
  - Otherwise (over meal limit or unknown grade): return `{"decision": "manager_review", "decided_by": "", "checks": checks}`.

- [x] **Step 4: Run verification suite**
  - Run `uv run pytest tests/test_module4.py`, `uv run pytest` (full suite), `uv run ask.py --receipt receipts/RC-14.png --as E012` then `uv run ask.py "Yes, file it" --as E012`, and `uv run check.py`.
