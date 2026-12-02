# FinnacleDesk Audit Trail — Module 2

## Start, 2026-12-02T07:17:14Z
**Student said:**
```text
<role>
Act as a careful Python engineer pairing with me. I am a student learning how retrieval-augmented generation (RAG) works, so explain your choices in plain words as you go.
</role>

<context>
FinnacleDesk is a Finance help desk that runs on my laptop. Module 1 works: every message reaches `handle(message, asker)` in `handler.py`, which asks Gemini and shows the reply with its token counts.

In this module the desk answers Finance questions from the company's handbook instead of from Gemini's memory. A finance team must be able to check every answer, so the desk finds the handbook rules closest to the question, gives them to Gemini, and shows as sources only the rules that the search really found. A rule ID that Gemini makes up, such as FIN-099, must never appear as a source.
</context>

<given>
These files are given and already work. Read them before you plan, and use them as they are:
- `build_index.py`: downloads the handbook (falling back to the saved copy in `handbook/`), cleans it, embeds each rule with Gemini (one `types.Content` per text) and stores it in Chroma. Only `split_into_rules()` is yours; it uses the given `RULE_ID_PATTERN`.
- `handbook_search.py`: `open_collection()` opens the index, and `embed_question()` turns a question into a vector. `search()` and `found_rule_ids()` are yours.
- `handler.py`: searches the handbook, gives the passages to Gemini, and uses `found_rule_ids()` to decide which rules to show as sources.
- `tests/test_module2.py`: the tests your work must pass. They use the saved handbook, a fake embedder and a throwaway index, so they need no key. They are locked: don't change them. If you want an extra test, add it in a new file.
</given>

<task>
Fill three functions, as their docstrings describe:
1. `split_into_rules(text)` in `build_index.py`: one passage per rule, with rule_id, title, text and full_content.
2. `search(question)` in `handbook_search.py`: the TOP_K closest passages, best first, each with a score from 0 to 1.
3. `found_rule_ids(reply, passages)` in `handbook_search.py`: the rule IDs the reply names that the search found, in the order the reply first names them.
</task>

<rules>
- A rule's text runs from the end of its heading to the start of the next heading, so no rule swallows the next one.
- The score is 1 minus the cosine distance that Chroma returns, kept between 0 and 1.
- `found_rule_ids()` is plain Python: no AI call. An ID the search didn't find is never returned.
- Don't change the given helpers, the download or the embedding, and keep `chromadb` at 1.5.9 as pinned. If you think a version is wrong, check PyPI rather than your memory.
- Keys stay in `.env`; never print them.
</rules>

<success_criteria>
The module is done when all of these are true, each shown with real output you have just printed:
1. `uv run pytest tests/test_module2.py` passes (the live test is skipped).
2. `uv run build_index.py` ends with "Rules indexed: 12".
3. `uv run ask.py "What is my meal limit?" --as E012` cites FIN-001, and its citations list only FIN-001 or other rules the reply names.
4. `uv run ask.py "What does rule FIN-099 say?" --as E012` shows no citation for FIN-099.
5. `uv run check.py` passes every line.
</success_criteria>

<how_we_work>
Follow the classroom G.U.I.D.E. workflow in `.kiro/steering/`. Before you write the requirements, ask me your questions in the questions file, and list any assumptions you are making. This module has one deliverable, the three functions; suggest anything more at the end in one line instead of building it.
</how_we_work>
```
**Student trigger message:** "start"
**Done:** Archived Module 1 notes into `guide-history/module-1/`, copied `starters/module-2`, committed `"Start Module 2 (given starter)"` (`0e1056f`), synced `uv` (`chromadb==1.5.9`), verified `tests/test_module2.py` fails as expected (`6 failed, 1 skipped`), and created `guide-docs/guide-state.md` and `guide-docs/audit.md`.
**Decision:** Waiting for student approval at Stage 1 (Start) before writing the requirement verification questions.

## Requirements (Questions), 2026-12-02T07:19:42Z
**Student said:** "ok"
**Done:** Created `guide-docs/discover/requirements/requirement-verification-questions.md` with 6 questions covering rule splitting, distance-to-score conversion, missing-index error propagation, `found_rule_ids()` grounding, case sensitivity, and helper reuse.
**Decision:** Waiting for student answers in `requirement-verification-questions.md`.

## Requirements (Drafted), 2026-12-02T07:22:45Z
**Student said:** "answered" (all 6 questions answered `A` in `requirement-verification-questions.md`)
**Done:** Verified all 6 answers are consistent and wrote `guide-docs/discover/requirements/requirements.md`.
**Decision:** Waiting for student approval of `requirements.md` before writing `execution-plan.md`.

## Execution plan, 2026-12-02T07:23:24Z
**Student said:** "ok"
**Done:** Wrote `guide-docs/discover/plans/execution-plan.md` scoping edits strictly to `split_into_rules()` in `build_index.py` and `search()` / `found_rule_ids()` in `handbook_search.py`.
**Decision:** Waiting for student approval of `execution-plan.md` before writing the code generation plan.

## Code generation plan, 2026-12-02T07:24:25Z
**Student said:** "ok"
**Done:** Wrote `guide-docs/build/plans/code-generation-plan.md` covering `split_into_rules()`, `search()`, `found_rule_ids()`, index build, and verification runs.
**Decision:** Waiting for student approval of `code-generation-plan.md` before editing `build_index.py` and `handbook_search.py`.

## Code and test run, 2026-12-02T07:26:15Z
**Student said:** "ok"
**Done:** Implemented `split_into_rules()` in `build_index.py` and `search()` / `found_rule_ids()` in `handbook_search.py`; checked off all steps in `code-generation-plan.md`; ran `uv run pytest tests/test_module2.py` (`6 passed, 1 skipped in 1.87s`), `uv run build_index.py` (`Rules indexed: 12`), both `ask.py` grounding checks, and `uv run check.py` (`8/8 checks passed`); wrote `guide-docs/build/test-report.md`.
**Decision:** Waiting for student to complete Section 5 done checks from `student-guide/02-module-2.md` and approve Finish.

## Finish, 2026-12-02T07:30:52Z
**Student said:**
```text
approved - results -
What is my meal limit? -> Found in the handbook 72%, FIN-001 · Meals (750 tokens, 2.2s)
What does rule FIN-099 say? -> Not covered by the handbook, The answer cites no handbook rule, 75% (356 tokens, 1.4s)
Can I claim a client dinner? -> Found in the handbook 76%, FIN-007 · Client entertainment & FIN-001 · Meals (816 tokens, 2.1s)
Who won the cricket match yesterday? -> Not covered by the handbook, 49% (699 tokens, 1.6s)
```
**Done:** Updated `guide-docs/guide-state.md` and `guide-docs/audit.md` before staging, ran staged key check (`git grep --cached -lE "AIza[0-9A-Za-z_-]{30}|lsv2_[a-z]{2}_"`), committed `"Module 2: answers from the handbook"`, verified `git check-ignore .env chroma_data`, tagged `module-2`, and pushed to GitHub.
**Decision:** Module 2 complete; ready for Module 3a.
