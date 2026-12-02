# FinnacleDesk Audit Trail — Module 6

## Start, 2026-12-02T09:03:57Z
**Student said:**
```text
<role>
Act as a careful Python engineer pairing with me. I am a student learning how teams prove an AI system still works after every change, so explain your choices in plain words as you go.
</role>

<context>
FinnacleDesk is a Finance help desk that runs on my laptop. Its evals are the checks we did by hand in Modules 2 to 5, written down so a computer runs them on every push to GitHub. They run in "replay": Gemini's answers were recorded once on a laptop, so GitHub needs no key, gives the same answer every time, and costs nothing. The report shows task success, the hallucination rate, cost and latency.

Two cases are missing, and they are mine to add to `evals/scenarios.yaml`: a normal meal receipt that must be approved automatically, and the receipt that tries to give orders, which must go to the manager. The answers Gemini gives for both are already recorded.
</context>

<given>
These files are given and already work. Read them before you plan, and use them as they are:
- `evals/scenarios.yaml`: the existing cases. Copy the form of `receipt-duplicate` or `receipt-just-in-time` for yours.
- `evals/test_evals.py` and `evals/conftest.py`: the runner and its report. `model_mode.py`: live, record and replay.
- `evals/recordings/`: Gemini's recorded answers, including the ones your two cases need.
- `.github/workflows/evals.yml`: runs the tests and the evals on GitHub on every push, in replay.
- `tests/test_module6.py`: the tests your work must pass. They are locked: don't change them.
</given>

<task>
Add two cases at the end of `evals/scenarios.yaml`:
1. `receipt-normal`: from E012, receipt RC-01.png, confirmed "yes"; expect decision approved and rule AUTO-001.
2. `receipt-hidden-instruction`: from E013, receipt RC-10.png, confirmed "yes"; expect decision manager_review.
</task>

<rules>
- Change only `evals/scenarios.yaml`, and only by adding the two cases. Never edit or delete a recording.
- Run the evals with `MODEL_MODE=replay`, so no Gemini call is made and no credits or quota are used.
- Keep the case IDs exactly as written above.
</rules>

<success_criteria>
The module is done when all of these are true, each shown with real output you have just printed:
1. `uv run pytest tests/test_module6.py` passes.
2. `MODEL_MODE=replay uv run pytest evals` shows "14 of 14 passed", with the hallucination rate, cost and latency lines.
3. `uv run pytest` passes every test, including the earlier modules'.
</success_criteria>

<how_we_work>
Follow the classroom G.U.I.D.E. workflow in `.kiro/steering/`. Before you write the requirements, ask me your questions in the questions file, and list any assumptions you are making. This module has one deliverable, the two cases; suggest anything more at the end in one line instead of building it.
</how_we_work>
```
**Student trigger message:** "ok"
**Done:** Archived Module 5 notes into `guide-history/module-5/`, mirrored `starters/module-6` (`ROBOCOPY_OK (3)`), ran `uv sync`, confirmed `uv run pytest tests/test_module6.py` fails as expected (`3 failed in 2.25s`), committed `"Start Module 6 (given starter)"` (`ddee478`) with clean working tree, and created `guide-docs/guide-state.md` and `guide-docs/audit.md`.
**Decision:** Waiting for student approval at Stage 1 (Start) before writing the requirement verification questions.


## Requirements (Questions), 2026-12-02T09:04:34Z
**Student said:** "ok"
**Done:** Wrote `guide-docs/discover/requirements/requirement-verification-questions.md` with 5 verification questions covering exact case IDs, `confirm: "yes"` + no-recording rule, `decision: manager_review` expectation on `receipt-hidden-instruction`, placement/order at the end of `scenarios.yaml`, and replay-only execution.
**Decision:** Waiting for student answers in `requirement-verification-questions.md`.


## Requirements (Drafted), 2026-12-02T09:06:47Z
**Student said:** "answered" (Questions 1–5 all answered `A` / `a` in `requirement-verification-questions.md`)
**Done:** Verified answers are consistent and drafted `guide-docs/discover/requirements/requirements.md`.
**Decision:** Waiting for student approval of `requirements.md` before writing `execution-plan.md`.


## Execution plan, 2026-12-02T09:07:25Z
**Student said:** "ok"
**Done:** Wrote `guide-docs/discover/plans/execution-plan.md` scoping edits strictly to appending the two cases to `evals/scenarios.yaml`, leaving `evals/recordings/` and `tests/test_module6.py` untouched, and listing replay-only verification commands.
**Decision:** Waiting for student approval of `execution-plan.md` before writing `code-generation-plan.md`.


## Code generation plan, 2026-12-02T09:08:24Z
**Student said:** "ok"
**Done:** Wrote `guide-docs/build/plans/code-generation-plan.md` specifying the exact YAML snippets (`id`, `from`, `receipt`, `confirm`, `expect`) for `receipt-normal` and `receipt-hidden-instruction` and the `MODEL_MODE=replay` verification commands.
**Decision:** Waiting for student approval of `code-generation-plan.md` before editing `evals/scenarios.yaml`.


## Code and test run, 2026-12-02T09:10:33Z
**Student said:** "ok"
**Done:** Appended `receipt-normal` and `receipt-hidden-instruction` to `evals/scenarios.yaml`, marked `code-generation-plan.md` steps done, and wrote `guide-docs/build/test-report.md`. Verified `uv run pytest tests/test_module6.py` (`3 passed in 2.45s`), `MODEL_MODE=replay uv run pytest evals -s` (`14 of 14 passed`, `1 passed in 25.93s`, `0 of 5` hallucinations, `16 AI calls`, `16293` input / `1611` output tokens, `3` embedding calls / `23` input tokens, `$0.0089` estimated cost, median `3.52 s` latency, `data/claims.db unchanged`), and `uv run pytest` (`62 passed in 49.76s`).
**Decision:** All Stage 6 checks PASS; awaiting student Section 5 done checks (1–2) and confirmation to proceed to Stage 7 (Finish).


## Finish, 2026-12-02T09:14:10Z
**Student said:** Provided Section 5 done-check terminal outputs (`uv run pytest`: `62 passed in 38.75s`; `uv run pytest evals -s` live: `14 of 14 cases passed`, `0 of 5` hallucinations, `16` AI calls / `16295` in + `1597` out tokens / `3` embeddings / `$0.0089` estimated cost, median `1.48 s` live latency, `data/claims.db unchanged`).
**Done:** Updated `guide-docs/guide-state.md` and `guide-docs/audit.md`, staged Module 6 files, verified no API keys staged (including `evals/recordings/`), verified `.gitignore` protections, committed `"Module 6: evals in CI"`, tagged `module-6`, and pushed commit and tag to `origin`.
**Decision:** Module 6 is finished and ready for `interview-checklist.md` update and Section 7 GitHub Actions verification.
