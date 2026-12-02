# Module 1 Test Report

**Timestamp (UTC):** `2026-12-02T06:40:20Z`

## 1. Unit Tests (`uv run pytest tests/test_module1.py`)
```text
......s                                                                  [100%]
6 passed, 1 skipped in 4.67s
```

## 2. CLI Check (`uv run ask.py "What is FinnacleDesk?" --as E012`)
```json
{
  "reply": "I am FinnacleDesk, the FinWorks employee service desk assistant. I am here to help you with your HR, IT, and internal service inquiries. How can I assist you today?",
  "steps": [
    {
      "kind": "ai",
      "title": "Asked Gemini",
      "seconds": 2.27,
      "tokens": 82
    }
  ],
  "usage": {
    "ai_calls": 1,
    "input_tokens": 44,
    "output_tokens": 38,
    "total_tokens": 82,
    "seconds": 2.27
  }
}
```

## 3. Setup & Chat Route Verification (`uv run check.py`)
Includes `TestClient` checks on `GET /`, `GET /api/employees`, and `POST /api/chat`.
```text
============================================================
FinnacleDesk Module 1 - Setup Verification
============================================================

PASS: All .env settings have values

PASS: GET / returns the chat page

PASS: GET /api/employees returns staff list

PASS: POST /api/chat returns reply, steps, usage

PASS: Gemini answers test question

PASS: LangSmith tracing is configured

PASS: handle() returns a reply

============================================================

Results: 7/7 checks passed

✓ All checks passed! FinnacleDesk is ready to use.
```
