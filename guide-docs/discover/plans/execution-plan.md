# Module 5 Execution Plan

## Files to Change
- **`links.py` only** — implement `sign()`, `make_token()`, `check_token()`, and `record_decision()`.

## Untouched Files (Given / Locked)
- `approvals.py` — key management (`data/approval.key`), expiry lookup, DB transactions, CLI (`list` / `decide`).
- `approval_pages.py` — FastAPI HTML routes (`/manager`, `/approve`).
- `tests/test_module5.py` — locked test suite (no edits; no extra test file needed per approved requirements).
- All other files from Modules 1–4 (`claims_store.py`, `claim_rules.py`, `claim_decision.py`, `handler.py`, `agent.py`, `main.py`, etc.).

## Verification Plan
1. `uv run pytest tests/test_module5.py` — all 9 tests pass.
2. `uv run pytest` — full test suite across Modules 1–5 passes.
3. `uv run approvals.py list` — shows waiting claim (Sneha's `RC-10.png` / `EXP-0037` from Module 4 done checks) with Approve and Reject links.
4. `uv run approvals.py decide "<Approve link>"` — prints `Decision recorded: approved`; running the same command again prints `Decision already recorded`.
5. `uv run check.py` — all checks report `PASS`.
