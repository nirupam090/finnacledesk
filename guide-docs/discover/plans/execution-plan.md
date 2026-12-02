# Module 1 Execution Plan: The Gemini Call

## Files to Change (in order)
1. **`gemini_client.py`** — Fill in the body of `call_gemini(message_text, system_instruction)` (and a small internal retry helper if needed) while keeping `MODEL_NAME`, `GeminiAPIError`, imports, and the `@traceable` decorator line untouched.

## Tests to Run (no new test files required)
- Locked regression suite: `uv run pytest tests/test_module1.py` (6 unit tests with `FakeClient`, 1 skipped live test).
- CLI verification: `uv run ask.py "What is FinnacleDesk?" --as E012`.
- Setup verification: `uv run check.py`.
- Chat route verification: `POST /api/chat` test via FastAPI `TestClient`.

## What We Will NOT Do
- Will **not** change any given files: `main.py`, `handler.py`, `ask.py`, `check.py`, `ui/`, `pyproject.toml`, or `tests/test_module1.py`.
- Will **not** remove or modify `@traceable`, `MODEL_NAME`, or `GeminiAPIError` in `gemini_client.py`.
- Will **not** open, print, log, or write `.env` or any API keys.
- Will **not** build features beyond `call_gemini()` (no RAG, tools, or conversation history in Module 1).
