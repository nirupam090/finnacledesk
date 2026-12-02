# Module 2 Execution Plan: RAG Over the Handbook

## Files to Change (in order)
1. **`build_index.py`** — Fill in `split_into_rules(text)` only, using the given `RULE_ID_PATTERN`.
2. **`handbook_search.py`** — Fill in `search(question)` and `found_rule_ids(reply, passages)` only, using the given `open_collection()`, `embed_question()`, `TOP_K`, and `RULE_ID`.

## Tests & Verification to Run (no new test files required)
- Locked regression suite: `uv run pytest tests/test_module2.py` (6 unit tests with saved handbook + fake embedder + throwaway Chroma collection; 1 skipped live test).
- Index build: `uv run build_index.py` (verify `"Rules indexed: 12"`).
- CLI verification:
  - `uv run ask.py "What is my meal limit?" --as E012` (cites `FIN-001`, citations list only rules named in the reply).
  - `uv run ask.py "What does rule FIN-099 say?" --as E012` (shows no citation for `FIN-099`).
- Setup & chat-route verification: `uv run check.py` (includes `GET /`, `GET /api/employees`, and `POST /api/chat`).
- Missing-index error check: verify `search()` surfaces `FileNotFoundError` when `chroma_data` is absent.

## What We Will NOT Do
- Will **not** change any given parts: `download_handbook()`, `clean_markdown()`, `embed_passages()`, or `build_index()` in `build_index.py`; `open_collection()`, `embed_question()`, or `_fix_windows_stream_limit()` in `handbook_search.py`; `handler.py`, `main.py`, `ask.py`, `check.py`, `gemini_client.py`, `ui/`, `pyproject.toml`, or `tests/test_module2.py`.
- Will **not** downgrade or change `chromadb==1.5.9`.
- Will **not** open, print, or log `.env` or any API keys.
