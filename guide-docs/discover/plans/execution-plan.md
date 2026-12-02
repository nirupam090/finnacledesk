# Module 4 Execution Plan: Deciding a Claim in Code

## Files to Change (in order)
1. **`claim_rules.py`** — Implement `decide_claim(claim, rules, earlier_claims, today)` in pure Python.

## Tests & Verification to Run (no new test files required)
- Locked regression suite for Module 4: `uv run pytest tests/test_module4.py` (11 tests).
- Full test suite across all modules: `uv run pytest` (earlier modules + `test_given_receipts.py` + `test_module4.py`).
- Receipt CLI check (using `RC-14.png`, leaving `RC-01.png` for the student's browser done checks):
  - `uv run ask.py --receipt receipts/RC-14.png --as E012`
  - `uv run ask.py "Yes, file it" --as E012` (expect `"Approved automatically (AUTO-001)"`).
- Setup & chat-route verification: `uv run check.py`.

## What We Will NOT Do
- Will **not** change any given files: `claim_decision.py`, `receipt_reader.py`, `receipt_flow.py`, `claims_store.py`, `app_now.py`, `handler.py`, `main.py`, `ask.py`, `check.py`, `labs/four_ways.py`, `data/rule_card.csv`, or `tests/test_module4.py`.
- Will **not** add AI calls, file reads, database access, or system clock lookups inside `claim_rules.py`.
- Will **not** file `receipts/RC-01.png` during verification (so it stays clean for the student's browser done checks).
