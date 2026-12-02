# Module 2 Requirements: RAG Over the Handbook

## Goal
Ground FinnacleDesk's answers in the FinWorks Finance Policy handbook (`handbook/finance-policy.md`) by splitting the handbook into rule passages, retrieving the closest passages via Chroma vector search, and filtering sources so only rules actually found by the search can be cited.

## Functional Requirements
1. **Rule Splitting (`split_into_rules(text)` in `build_index.py`):**
   Split the cleaned handbook at headings matched by `RULE_ID_PATTERN` into one dict per rule (`12` rules in handbook order), each containing `rule_id`, `title`, `text` (from the end of its heading to the start of the next rule heading or end of the handbook, whitespace trimmed), and `full_content = f"{rule_id} {title}\n\n{text}"`. Skip any section without a valid rule ID heading.
   - *Test:* `tests/test_module2.py::test_the_handbook_splits_into_its_12_rules`, `test_each_rule_has_its_id_title_and_text`, and `uv run build_index.py` ending with `"Rules indexed: 12"`.

2. **Semantic Search (`search(question)` in `handbook_search.py`):**
   Call the given `open_collection()` and `embed_question(question)` helpers, query Chroma for up to `TOP_K` (`5`) passages, convert cosine distance to similarity `score = 1.0 - distance` clamped to `[0.0, 1.0]`, and return dicts (`rule_id`, `title`, `text`, `source`, `score`) sorted best first. Return `[]` if Chroma finds no passages, and do **not** catch `open_collection()`'s missing-index `FileNotFoundError` (`"The handbook index is missing. Please run: uv run build_index.py"`).
   - *Test:* `tests/test_module2.py::test_the_closest_rule_comes_first` and `test_passages_are_best_first_with_all_their_fields`.

3. **Citation Grounding (`found_rule_ids(reply, passages)` in `handbook_search.py`):**
   In plain Python with no AI call, scan `reply` case-sensitively with `RULE_ID` and return each matching rule ID once, in the order first named, **only** if that ID appears in `passages`.
   - *Test:* `tests/test_module2.py::test_only_rule_ids_the_search_found_are_kept`, `test_a_made_up_rule_is_never_shown_as_a_source`, and `uv run ask.py "What does rule FIN-099 say?" --as E012`.

## Guardrails (What Must Never Happen)
- **No fabricated citations:** A rule ID not present in retrieved `passages` (such as `FIN-099`) must never be returned by `found_rule_ids()` or shown as a source.
- **No hidden missing-index errors:** `search()` must let `open_collection()`'s `"run build_index.py"` error surface.
- **Unchanged given code & versions:** Keep `chromadb==1.5.9`, all given helpers, `handler.py`, `main.py`, `ui/`, `.env`, and locked `tests/test_module2.py` untouched.
