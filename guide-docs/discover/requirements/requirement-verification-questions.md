# Module 2: Requirement Verification Questions

Please fill in your answer after each `[Answer]:` line, save the file, and reply with `I've answered all the questions. Please continue.`.

## Assumptions I am making

- The given helpers (`download_handbook`, `clean_markdown`, `embed_passages`, `build_index` in `build_index.py`; `open_collection`, `embed_question`, `TOP_K`, `RULE_ID` in `handbook_search.py`), `handler.py`, `main.py`, `ui/`, and `tests/test_module2.py` stay untouched.
- `chromadb` remains pinned at `1.5.9` in `pyproject.toml`, and keys remain in `.env` only.
- `split_into_rules()` uses the given `RULE_ID_PATTERN` and skips any section without a valid rule ID heading.

---

## Question 1: Where does each rule's text end in `split_into_rules(text)`, and what about sections with no valid rule ID?

- **A)** Each rule's text runs from the end of its heading (matched by `RULE_ID_PATTERN`) to the start of the next rule heading (or to the end of the handbook), trimmed of leading/trailing whitespace; sections without a valid rule ID heading are skipped. **(Recommended)** — _Why:_ Stopping at the next heading guarantees no rule swallows the next one and yields the 12 clean rules expected by `tests/test_module2.py`.
- **B)** Run until the next `##` section header only, grouping multiple rules together.
- **C)** Include the intro paragraph before `FIN-001` as a 13th passage.
- **D)** Split strictly by blank lines (`\n\n`).
- **E)** Other (please describe)

[Answer]: A

---

## Question 2: How should Chroma's cosine distance be turned into `score`, and in what order should passages be returned?

- **A)** Compute `1.0 - distance`, clamped between `0.0` and `1.0`, and return up to `TOP_K` passages sorted best first (highest score first, matching Chroma's order). **(Recommended)** — _Why:_ Chroma returns cosine distance (smaller = closer), whereas `handler.py` and `tests/test_module2.py` expect similarity scores in `[0, 1]` with the best match first.
- **B)** Return Chroma's raw distance as `score` without subtracting from `1.0`.
- **C)** Return passages in handbook order instead of similarity order.
- **D)** Normalize scores relative to the worst match in the batch.
- **E)** Other (please describe)

[Answer]: A

---

## Question 3: How should `search(question)` behave when the search finds nothing vs. when the handbook index hasn't been built?

- **A)** Return an empty list `[]` only when Chroma returns no matching passages; if the index hasn't been built, do not catch `open_collection()`'s `FileNotFoundError` (`"The handbook index is missing. Please run: uv run build_index.py"`) so the caller sees it. **(Recommended)** — _Why:_ Hiding a missing index behind `[]` masks a broken setup, whereas letting `open_collection()` raise tells the user to run `build_index.py`.
- **B)** Catch `FileNotFoundError` inside `search()` and return `[]` in both cases.
- **C)** Automatically call `build_index.main()` from inside `search()`.
- **D)** Raise `RuntimeError` even when Chroma simply returns zero matches.
- **E)** Other (please describe)

[Answer]: A

---

## Question 4: How should `found_rule_ids(reply, passages)` handle repeated rule IDs and rule IDs not in `passages`?

- **A)** Plain Python with no AI call: keep each rule ID at most once, in the order `reply` first names it, and keep **only** IDs that appear in `passages` (so made-up IDs like `FIN-099` are never returned). **(Recommended)** — _Why:_ Deterministic filtering prevents hallucinated rule IDs from ever appearing as verified sources in the UI.
- **B)** Return every rule ID mentioned in `reply`, even if it wasn't in `passages`.
- **C)** Ask Gemini in a second call which rule IDs it cited.
- **D)** Return all rule IDs from `passages` regardless of whether `reply` mentioned them.
- **E)** Other (please describe)

[Answer]: A

---

## Question 5: Should rule IDs in `found_rule_ids()` match case-sensitively?

- **A)** Yes, exact case-sensitive match using the given `RULE_ID` regex (`\b[A-Z]+-\d{3}\b`) in `handbook_search.py`. **(Recommended)** — _Why:_ Rule IDs in FinWorks' handbook and tests are strictly uppercase (`FIN-001`, `AUTO-001`), matching `RULE_ID` as given.
- **B)** Match case-insensitively (`fin-001` or `FIN-001`).
- **C)** Convert the entire `reply` to lowercase before matching.
- **D)** Match only `FIN-` prefixes and ignore `AUTO-` prefixes.
- **E)** Other (please describe)

[Answer]: A

---

## Question 6: Should `search()` use the given `embed_question()` and `open_collection()` helpers?

- **A)** Yes, call `open_collection()` and `embed_question(question)` directly, then `collection.query(query_embeddings=[...], n_results=TOP_K)` so `tests/test_module2.py`'s monkeypatches and the pinned embedding config work identically. **(Recommended)** — _Why:_ Both helpers use the matching `gemini-embedding-2` model and task type, and the locked tests monkeypatch them directly.
- **B)** Create a new `genai.Client` and `chromadb.PersistentClient` inside `search()`.
- **C)** Pass `query_texts=[question]` to Chroma's default embedder instead of `embed_question()`.
- **D)** Cache embeddings in a global dictionary across runs.
- **E)** Other (please describe)

[Answer]: A
