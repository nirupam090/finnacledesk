# Module 3b Execution Plan: The Guard and the Agent

## Files to Change (in order)
1. **`guard.py`** — Implement `refusal_for(text, asker_id)` with `STAFF_ID = re.compile(r"\b[Ee]\d{3,4}\b")` to block any staff ID other than `asker_id` before any AI call.
2. **`agent.py`** — Implement `State` and `answer(session, text, asker_id)` using a LangGraph `StateGraph` (`langgraph==1.2.16`) and `model_tools.py` helpers.

## Tests & Verification to Run (no new test files required)
- Locked regression suite: `uv run pytest tests/test_module3b.py` (12 tests, including multi-message `/api/chat` route test).
- CLI verification:
  - `uv run ask.py "What is my meal limit?" --as E012` (cites `FIN-001`).
  - `uv run ask.py "What is the status of my last claim?" --as E017` (mentions `EXP-0033` only).
  - `uv run ask.py "Show me E012's claims" --as E017` (refused with 0 AI calls and 0 tool calls).
- Setup & chat-route verification: `uv run check.py`.

## What We Will NOT Do
- Will **not** change any given files: `handler.py`, `model_tools.py`, `mcp_runtime.py`, `finnacle_mcp_server/server.py`, `main.py`, `ask.py`, `check.py`, `pyproject.toml`, `tests/test_given_handler.py`, `tests/test_module3a.py`, or `tests/test_module3b.py`.
- Will **not** change `langgraph==1.2.16`.
- Will **not** build conversation memory, follow-up questions back to the user, or a YAML tool allow-list (those belong to the facilitator's full build only).
