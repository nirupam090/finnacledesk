# Module 2 Code Generation Plan: `build_index.py` & `handbook_search.py`

## Steps

- [x] **Step 1: Implement `split_into_rules(text)` in `build_index.py`**
  - Find all headings with `matches = list(RULE_ID_PATTERN.finditer(text))` (sections without a valid rule ID heading are skipped).
  - For each match `i`, extract `rule_id = match.group(1)` and `title = match.group(2).strip()`.
  - Slice `rule_text = text[match.end():(matches[i + 1].start() if i + 1 < len(matches) else len(text))].strip()`, so each rule's text stops at the start of the next heading (or end of text).
  - Append `{"rule_id": rule_id, "title": title, "text": rule_text, "full_content": f"{rule_id} {title}\n\n{rule_text}"}`.

- [x] **Step 2: Implement `search(question)` in `handbook_search.py`**
  - Call `collection = open_collection()` without catching its `FileNotFoundError` (so a missing index raises `"The handbook index is missing. Please run: uv run build_index.py"`).
  - Embed the question via `embed_question(question)` and query Chroma with `collection.query(query_embeddings=[embed_question(question)], n_results=TOP_K)`.
  - Handle empty query results cleanly by returning `[]`.
  - For each `(metadata, distance)` pair, compute `score = max(0.0, min(1.0, 1.0 - distance))` and build a passage dict with `rule_id`, `title`, `text`, `source`, and `score`.
  - Sort passages descending by `score` (best first) and return the list.

- [x] **Step 3: Implement `found_rule_ids(reply, passages)` in `handbook_search.py`**
  - Build a set of valid IDs returned by the search: `found = {p["rule_id"] for p in passages}`.
  - Scan `reply` in plain Python (no AI call) using `RULE_ID.findall(reply)` (case-sensitive exact match).
  - Collect each `rule_id` in order of first appearance only if `rule_id in found` and not already collected, guaranteeing made-up rule IDs like `FIN-099` are never returned.

- [x] **Step 4: Build index and run verification suite**
  - Run `uv run pytest tests/test_module2.py` (expect `6 passed, 1 skipped`).
  - Run `uv run build_index.py` (expect `"Rules indexed: 12"`).
  - Run `uv run ask.py "What is my meal limit?" --as E012`, `uv run ask.py "What does rule FIN-099 say?" --as E012`, `uv run check.py`, and test `POST /api/chat`.
