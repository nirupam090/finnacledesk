# FinnacleDesk Audit Trail — Module 5

## Start, 2026-12-02T08:42:57Z
**Student said:**
```text
<role>
Act as a careful Python engineer pairing with me. I am a student learning how a person stays in charge of an AI system's decisions, so explain your choices in plain words as you go.
</role>

<context>
FinnacleDesk is a Finance help desk that runs on my laptop. In Module 4, claims that can't be approved automatically are marked for the manager's review. In this module the manager decides them, by opening an Approve or a Reject link and pressing Confirm.

Two things must be true, and both are enforced in code. A link can't be forged or altered: each one carries an HMAC-SHA256 signature made with a secret key that only the desk holds, so changing a single character breaks it. And only the first decision counts: if the manager clicks Approve twice, or Approve and then Reject, the second click changes nothing, even if both arrive at the same moment.

Those two pieces are mine: four functions in `links.py`.
</context>

<given>
These files are given and already work. Read them before you plan, and use them as they are:
- `links.py`: the four empty functions, `sign()`, `make_token()`, `check_token()` and `record_decision()`. Their docstrings are the contract, including the token's exact form.
- `approvals.py`: holds the secret key in `data/approval.key`, stores each link's expiry, and calls your functions. Its commands `uv run approvals.py list` and `uv run approvals.py decide "<link>"` test the links from the terminal.
- `approval_pages.py`: the manager's pages, `/manager` and `/approve`.
- `tests/test_module5.py`: the tests your work must pass. They are locked: don't change them. If you want an extra test, add it in a new file.
</given>

<task>
Fill in the four functions in `links.py`.
</task>

<rules>
- Use Python's `hmac` and `hashlib` modules for the signature, and compare signatures with `hmac.compare_digest`, never `==`, so the time taken doesn't reveal how much of a forged signature was right.
- "First click wins" is one guarded UPDATE whose WHERE clause includes `status = 'manager_review'`; its row count says whether this click was first. Don't read the status first and then write: two clicks at the same moment could both pass the read.
- `record_decision()` doesn't commit; `approvals.py` runs it inside its own transaction.
- Never print, log or commit the key. `data/approval.key` is already in `.gitignore`.
- Change only `links.py`.
</rules>

<success_criteria>
The module is done when all of these are true, each shown with real output you have just printed:
1. `uv run pytest tests/test_module5.py` passes.
2. `uv run pytest` passes every test, including the earlier modules'.
3. `uv run approvals.py list` shows a waiting claim with an Approve and a Reject link (Sneha's RC-10, filed in Module 4's done checks). If the list is empty because you already decided that claim earlier in this module, don't file anything: quote the output you printed then. Only if no claim has been waiting at any point, file it first: `uv run ask.py --receipt receipts/RC-10.png --as E013`, then `uv run ask.py "Yes, file it" --as E013`.
4. `uv run approvals.py decide "<the Approve link>"` prints "Decision recorded: approved", and running it again prints "Decision already recorded".
5. `uv run check.py` passes every line.
</success_criteria>

<how_we_work>
Follow the classroom G.U.I.D.E. workflow in `.kiro/steering/`. Before you write the requirements, ask me your questions in the questions file, and list any assumptions you are making. This module has one deliverable, the four functions in `links.py`; suggest anything more at the end in one line instead of building it.
</how_we_work>
```
**Student trigger message:** "ok"
**Done:** Archived Module 4 notes into `guide-history/module-4/`, mirrored `starters/module-5` (`ROBOCOPY_OK (3)`), ran `uv sync`, confirmed `uv run pytest tests/test_module5.py` fails as expected (`9 failed in 0.10s`), committed `"Start Module 5 (given starter)"` (`5e69bb7`) with clean working tree, and created `guide-docs/guide-state.md` and `guide-docs/audit.md`.
**Decision:** Waiting for student approval at Stage 1 (Start) before writing the requirement verification questions.


## Requirements (Questions), 2026-12-02T08:43:36Z
**Student said:** "ok"
**Done:** Wrote `guide-docs/discover/requirements/requirement-verification-questions.md` with 5 verification questions covering boundary expiry (`now >= expires_at`), validation order + `hmac.compare_digest` timing safety, strict `EXP-\d+.(approve|reject).\d+.hex64` token format, atomic guarded `UPDATE` without `commit()`, and key secrecy / test scope.
**Decision:** Waiting for student answers in `requirement-verification-questions.md`.


## Requirements (Verification Check), 2026-12-02T08:46:58Z
**Student said:** "answered"
**Done:** Read `guide-docs/discover/requirements/requirement-verification-questions.md`. Questions 2–5 were answered `A`, while Question 1 was answered `B` (`now > expires_at` is expired).
**Decision:** Flagged conflict before writing `requirements.md`: Question 1 option `B` directly contradicts locked test `tests/test_module5.py:48` (`check_token(make_token(..., NOW, KEY), KEY, NOW)[0] == "expired"`), `links.py` docstring, `approvals.py:185`, `checklists/module-5.md`, and Question 2 option `A` (`now >= expires_at`). Waiting for student confirmation on Question 1.


## Requirements (Drafted), 2026-12-02T08:47:35Z
**Student said:** "ok"
**Done:** Confirmed Question 1 as `A` (`now >= expires_at`), recorded it in `requirement-verification-questions.md`, and drafted `guide-docs/discover/requirements/requirements.md`.
**Decision:** Waiting for student approval of `requirements.md` before writing `execution-plan.md`.


## Execution plan, 2026-12-02T08:48:07Z
**Student said:** "ok"
**Done:** Wrote `guide-docs/discover/plans/execution-plan.md` scoping edits strictly to `links.py`, keeping all given files and locked tests untouched, and listing all verification commands.
**Decision:** Waiting for student approval of `execution-plan.md` before writing `code-generation-plan.md`.


## Code generation plan, 2026-12-02T08:48:43Z
**Student said:** "ok"
**Done:** Wrote `guide-docs/build/plans/code-generation-plan.md` detailing HMAC-SHA256 token creation, strict regex + `hmac.compare_digest()` verification before expiry check, one guarded atomic `UPDATE ... WHERE claim_id = ? AND status = 'manager_review'` without `commit()`, and verification steps.
**Decision:** Waiting for student approval of `code-generation-plan.md` before editing `links.py`.


## Code and test run, 2026-12-02T08:51:00Z
**Student said:** "ok"
**Done:** Implemented `sign()`, `make_token()`, `check_token()`, and `record_decision()` in `links.py`, marked `code-generation-plan.md` steps done, and wrote `guide-docs/build/test-report.md`. Verified `uv run pytest tests/test_module5.py` (`9 passed in 0.05s`), `uv run pytest` (`59 passed in 41.30s`), `uv run approvals.py list` (`EXP-0037 Sneha Patil (E013)` with signed links), `uv run approvals.py decide` twice (`Decision recorded: approved`, then `Decision already recorded: approved. Nothing was changed.`), and `uv run check.py` (`9/9 checks passed`).
**Decision:** All Stage 6 checks PASS; awaiting student Section 5 done checks and confirmation to proceed to Stage 7 (Finish).


## Finish, 2026-12-02T08:58:54Z
**Student said:** Provided Section 5 done-check results: Ishaan (`E015`) `RC-14.png` filed `EXP-0038` (`UDUPI CORNER`, `2026-12-08`, `₹1,800`) to `manager_review`; before confirming showed `"waiting for your manager's review"`; after Confirming showed `"approved by your manager"`; re-opening link showed `"Decision already recorded: approved. Nothing was changed."`; `uv run approvals.py list` printed `"No claims are waiting for the manager."`; `uv run check.py` passed `9/9 checks`.
**Done:** Updated `guide-docs/guide-state.md` and `guide-docs/audit.md`, staged Module 5 files, checked staged files for secrets and `data/approval.key` ignore status, committed `"Module 5: the manager decides"`, tagged `module-5`, and pushed commit and tag to `origin`.
**Decision:** Module 5 is finished and ready for `interview-checklist.md` update and Module 6.
