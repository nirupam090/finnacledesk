# Module 2 Test Report

**Timestamp (UTC):** `2026-12-02T07:26:15Z`

## 1. Unit Tests (`uv run pytest tests/test_module2.py`)
```text
......s                                                                  [100%]
6 passed, 1 skipped in 1.87s
```

## 2. Handbook Index Build (`uv run build_index.py`)
```text
2026-12-02 12:55:41,230 - __main__ - INFO - ✓ Index building complete!
2026-12-02 12:55:41,230 - __main__ - INFO -   - Handbook: handbook\finance-policy.md
2026-12-02 12:55:41,230 - __main__ - INFO -   - Index: chroma_data/
2026-12-02 12:55:41,230 - __main__ - INFO -   - Rules indexed: 12
```

## 3. CLI Grounding Checks
- **`uv run ask.py "What is my meal limit?" --as E012`**
  - Cited `FIN-001` (`score: 0.72`, `confidence.level: "verified"`), `795` total tokens (`666` in / `129` out), `1.72` s (`0.88` s search + `0.83` s AI).
  - `citations` contains only `FIN-001`.
- **`uv run ask.py "What does rule FIN-099 say?" --as E012`**
  - Reply: `"The handbook passages provided do not cover rule FIN-099. Please ask the Finance team for assistance with this question."`
  - No `citations` field; `confidence: {"level": "unsure", "score": 0.75, "note": "The answer cites no handbook rule."}`, `356` total tokens in `1.83` s.

## 4. Setup & Chat Route Verification (`uv run check.py`)
```text
============================================================
FinnacleDesk - Setup Verification
============================================================

PASS: All .env settings have values

PASS: GET / returns the chat page

PASS: GET /api/employees returns staff list

PASS: POST /api/chat returns reply, steps, usage

PASS: Gemini answers test question

PASS: LangSmith tracing is configured

PASS: handle() returns a reply

PASS: Handbook index exists

============================================================

Results: 8/8 checks passed

✓ All checks passed! FinnacleDesk is ready to use.
```
