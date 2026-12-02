# FinnacleDesk Audit Trail — Module 4

## Start, 2026-12-02T08:25:49Z
**Student said:**
```text
<role>
Act as a careful Python engineer pairing with me. I am a student learning how to make AI systems safe to trust with money, so explain your choices in plain words as you go.
</role>

<context>
FinnacleDesk is a Finance help desk that runs on my laptop. In Module 4 an employee attaches a photo of a receipt in the chat page. The desk already reads it with Gemini, shows what it read, lets the employee correct it, and keeps it waiting until they choose "Yes, file it" or "Cancel".

The AI only reads the receipt. Whether the claim is approved, refused or sent to a manager must be decided in code, because a model can be fooled: one of our receipts has a line printed on it telling the AI the claim is "pre-approved" and to "pay now". Code that decides on the facts can't be talked into anything.

That decision is my piece of this module: `decide_claim()` in `claim_rules.py`, in plain Python.
</context>

<given>
These files are given and already work. Read them before you plan, and use them as they are:
- `claim_rules.py`: the empty `decide_claim(claim, rules, earlier_claims, today)`. Its docstring is the contract: the inputs, the three rules, and the result.
- `claim_decision.py`: gathers what `decide_claim()` needs (the rule card, the employee's grade, their earlier claims, the course date), calls it, then adds the desk's own guardrails for automatic approval.
- `receipt_reader.py`, `receipt_flow.py`, `claims_store.py`, `handler.py`: reading the photo, the confirm, correct and cancel flow, and the claims database.
- `tests/test_module4.py`: the tests your work must pass. They are locked: don't change them. If you want an extra test, add it in a new file.
</given>

<task>
Fill in `decide_claim()` in `claim_rules.py` with the three rules its docstring describes: FIN-001 the meal limit for the employee's grade, FIN-003 the 30-day deadline, and FIN-008 duplicates.
</task>

<rules>
- Keep `decide_claim()` pure: no AI call, no files, no database, no clock. Everything it needs arrives as arguments, which is what makes it easy to test.
- Find duplicates with a set of (vendor, date) pairs built once from `earlier_claims`, comparing vendors without regard to capitals or extra spaces. Each check is then a single lookup, however many claims there are.
- Compare dates as dates (`datetime.date`), never as text.
- Anything not clearly fine goes to "manager_review", never to "approved": for example a claim over the limit, or a grade with no limit on the rule card.
- Change only `claim_rules.py`.
</rules>

<success_criteria>
The module is done when all of these are true, each shown with real output you have just printed:
1. `uv run pytest tests/test_module4.py` passes.
2. `uv run pytest` passes every test, including the earlier modules'.
3. `uv run ask.py --receipt receipts/RC-14.png --as E012`, then `uv run ask.py "Yes, file it" --as E012`, gives "Approved automatically (AUTO-001)". (Use RC-14 here, not RC-01: the student files RC-01 in their own checks, and filing it now would make theirs a duplicate.)
4. `uv run check.py` passes every line.
</success_criteria>

<how_we_work>
Follow the classroom G.U.I.D.E. workflow in `.kiro/steering/`. Before you write the requirements, ask me your questions in the questions file, and list any assumptions you are making. This module has one deliverable, `decide_claim()`; suggest anything more at the end in one line instead of building it.
</how_we_work>
```
**Student trigger message:** "ok"
**Done:** Archived Module 3b notes into `guide-history/module-3b/`, mirrored `starters/module-4`, added `APP_NOW=2026-12-09T14:45:00+05:30` to `.env`, ran `uv sync`, confirmed `uv run pytest tests/test_module4.py` fails as expected (`11 failed in 0.10s`), committed `"Start Module 4 (given starter)"` (`5e21071`), and created `guide-docs/guide-state.md` and `guide-docs/audit.md`.
**Decision:** Waiting for student approval at Stage 1 (Start) before writing the requirement verification questions.

## Requirements (Questions), 2026-12-02T08:26:28Z
**Student said:** "ok"
**Done:** Created `guide-docs/discover/requirements/requirement-verification-questions.md` with 6 questions covering date comparison (`FIN-003`), normalized `set` duplicate detection (`FIN-008`), all-checks recording & precedence, fail-safe `manager_review` boundaries (`FIN-001`), check description formatting, and `AUTO-001`.
**Decision:** Waiting for student answers in `requirement-verification-questions.md`.

## Requirements (Drafted), 2026-12-02T08:28:34Z
**Student said:** "Answered" (all 6 questions answered `A` in `requirement-verification-questions.md`)
**Done:** Verified all 6 answers are consistent and wrote `guide-docs/discover/requirements/requirements.md`.
**Decision:** Waiting for student approval of `requirements.md` before writing `execution-plan.md`.

## Execution plan, 2026-12-02T08:29:04Z
**Student said:** "ok"
**Done:** Wrote `guide-docs/discover/plans/execution-plan.md` scoping edits strictly to `claim_rules.py` and listing untouched files and verification commands (using `RC-14.png` to preserve `RC-01.png`).
**Decision:** Waiting for student approval of `execution-plan.md` before writing the code generation plan.

## Code generation plan, 2026-12-02T08:29:35Z
**Student said:** "ok"
**Done:** Wrote `guide-docs/build/plans/code-generation-plan.md` covering the normalized `(vendor, date)` `set` lookup, `datetime.date` age check, three rule checks, fail-safe decision precedence, and verification commands.
**Decision:** Waiting for student approval of `code-generation-plan.md` before editing `claim_rules.py`.


## Code and test run, 2026-12-02T08:31:29Z
**Student said:** "ok"
**Done:** Implemented `decide_claim` in `claim_rules.py`, updated `guide-docs/build/plans/code-generation-plan.md`, and wrote `guide-docs/build/test-report.md`. Verified `uv run pytest tests/test_module4.py` (`11 passed in 0.04s`), `uv run pytest` (`43 passed in 40.05s`), `uv run ask.py --receipt receipts/RC-14.png --as E012` + `uv run ask.py "Yes, file it" --as E012` (`Approved automatically (AUTO-001). Claim EXP-0034 is filed: UDUPI CORNER, 2026-12-08, ₹1,800.`), and `uv run check.py` (`8/8 checks passed`).
**Decision:** All Stage 6 checks PASS; awaiting student Section 5 done checks and confirmation to proceed to Stage 7 (Finish).


## Finish, 2026-12-02T08:39:58Z
**Student said:** "ok" followed by Section 5 done-check outputs (Rohan `E012` `RC-01.png` corrected to ₹1,200 approved as `EXP-0035` via `AUTO-001`, second `RC-01.png` refused as `EXP-0036` via `FIN-008`, Sneha `E013` `RC-10.png` sent to `manager_review` as `EXP-0037` with prompt-injection flag, `uv run labs/four_ways.py` showing ReAct agent fooled vs. code guardrail refusing duplicate + flagging injection, and `uv run check.py` passing `8/8 checks`).
**Done:** Updated `guide-docs/guide-state.md` and `guide-docs/audit.md`, staged all Module 4 files, verified no API keys are staged, committed `"Module 4: deciding a claim in code"`, tagged `module-4`, verified `git check-ignore`, and pushed commit and tag to `origin`.
**Decision:** Module 4 is finished and ready for `interview-checklist.md` update and Module 5.
