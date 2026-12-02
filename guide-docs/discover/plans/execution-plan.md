# Module 6 Execution Plan

## Files to Change
- **`evals/scenarios.yaml` only** — append `receipt-normal` and `receipt-hidden-instruction` at the end of the `cases` list without altering existing cases.

## Untouched Files (Given / Locked)
- `evals/recordings/` (and `evals/recordings/index/`) — no files added, edited, or deleted.
- `tests/test_module6.py` — locked test suite.
- `evals/test_evals.py`, `evals/conftest.py`, `model_mode.py`, `.github/workflows/evals.yml`, and all earlier module files.

## Verification Plan
1. `uv run pytest tests/test_module6.py` — all 3 locked Module 6 tests pass in replay.
2. `MODEL_MODE=replay uv run pytest evals -s` — prints `14 of 14 passed` with hallucination rate, cost, and latency lines.
3. `uv run pytest` — full test suite across Modules 1–6 passes.
