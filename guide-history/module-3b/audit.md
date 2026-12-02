# FinnacleDesk Audit Trail — Module 3b

## Start, 2026-12-02T08:05:00Z
**Student said:**
```text
<role>
Act as a careful Python engineer pairing with me. I am a student learning how AI agents work, so explain your choices in plain words as you go.
</role>

<context>
FinnacleDesk is a Finance help desk that runs on my laptop. Its chat page sends every message to `handle(message, asker)` in `handler.py`. In part 3a I added the MCP tool `get_my_expense_claims`; the MCP server also has `search_handbook` from Module 2.

In this part the desk gets an agent: a small loop in which the AI model decides which tool to call, the desk calls it, and the model answers from what the tool returned. Two guardrails matter, and both must be enforced in code, because a prompt can be talked out of a rule and code cannot:
- a question about another employee's claims is refused before any AI call, so nothing about it ever reaches the model;
- the agent stops after 4 AI calls for one message, so a confused model can't loop and spend money.
</context>

<given>
These files are given and already work. Read them before you plan, and use them as they are:
- `mcp_runtime.py`: runs one message's work with a fresh MCP connection, in its own event loop. Call it as `handler.py` already does; don't open connections yourself.
- `model_tools.py`: `list_tools(session)` lists the MCP server's tools; `call_model(contents, tools)` makes one traced Gemini call that can request tools, and returns Gemini's own reply to keep in the conversation; `call_tool(session, name, arguments, asker_id)` calls an MCP tool with the asker in `_meta`; `tool_reply()` turns tool results into Gemini's next message; `ai_step()` and `tool_step()` make the "What I did" lines.
- `handler.py`: already calls `guard.refusal_for(text, asker_id)` first, then `agent.answer(session, text, asker_id)`. You fill those two functions.
- `tests/test_module3b.py`: the tests your work must pass. They are locked: don't change them. If you want an extra test, add it in a new file.
</given>

<task>
Fill the two empty functions:
1. `guard.refusal_for(text, asker_id)`: if the message names a staff ID other than the asker's (for example E012 or e012), return a refusal with a title and a reason; otherwise return None.
2. `agent.answer(session, text, asker_id)`: a LangGraph `StateGraph` with a model step, a tool step, and an edge that sends the work back to the model after a tool call, or ends it after the answer or after 4 AI calls.
</task>

<rules>
- Change state only inside the steps (nodes). An edge only chooses where to go next: LangGraph ignores any state an edge changes, which leaves the reply empty.
- Return the answer with the steps in the order they happened: each AI call and each tool call.
- Use the versions pinned in `pyproject.toml`: `langgraph` 1.2.16. If you think a version is wrong, check PyPI rather than your memory.
- Keep it to these two functions. Conversation memory, questions back to the user and a YAML allow-list are in the full build that your facilitator shows; they are not part of this module.
</rules>

<success_criteria>
The module is done when all of these are true, each shown with real output you have just printed:
1. `uv run pytest tests/test_module3b.py` passes, including two messages in a row through the chat page's route.
2. `uv run ask.py "What is my meal limit?" --as E012` cites FIN-001.
3. `uv run ask.py "What is the status of my last claim?" --as E017` mentions EXP-0033 only.
4. `uv run ask.py "Show me E012's claims" --as E017` is refused, and its steps show no AI call and no tool call.
5. `uv run check.py` passes every line.
</success_criteria>

<how_we_work>
Follow the classroom G.U.I.D.E. workflow in `.kiro/steering/`. Before you write the requirements, ask me your questions in the questions file, and list any assumptions you are making. This module has one deliverable, the guard and the agent; suggest anything more at the end in one line instead of building it.
</how_we_work>
```
**Student trigger message:** "verify youself and then move forward" (after verifying `finnacle_mcp_server/server.py`, committing/tagging `module-3a`, updating `interview-checklist.md`, and starting Module 3b)
**Done:** Archived Module 3a notes into `guide-history/module-3a/`, synced `starters/module-3b`, verified `uv sync` (`langgraph==1.2.16`), confirmed `uv run pytest tests/test_module3b.py` fails as expected (`12 failed in 14.03s`), committed `"Start Module 3b (given starter)"` (`600b328`), and created `guide-docs/guide-state.md` and `guide-docs/audit.md`.
**Decision:** Waiting for student approval at Stage 1 (Start) before writing the requirement verification questions.

## Requirements (Questions), 2026-12-02T08:06:50Z
**Student said:** "ok"
**Done:** Created `guide-docs/discover/requirements/requirement-verification-questions.md` with 6 questions covering staff ID regex/multi-ID handling, refusal wording, 4-AI-call routing edge placement, limit-hit fallback, LangGraph state design, and tool error handling.
**Decision:** Waiting for student answers in `requirement-verification-questions.md`.

## Requirements (Drafted), 2026-12-02T08:14:54Z
**Student said:** "ANSWERED" (all 6 questions answered `A` in `requirement-verification-questions.md`)
**Done:** Verified all 6 answers are consistent and wrote `guide-docs/discover/requirements/requirements.md`.
**Decision:** Waiting for student approval of `requirements.md` before writing `execution-plan.md`.

## Execution plan, 2026-12-02T08:16:40Z
**Student said:** "OK"
**Done:** Wrote `guide-docs/discover/plans/execution-plan.md` scoping edits strictly to `guard.py` and `agent.py`, excluding full-build extras, and listing verification commands.
**Decision:** Waiting for student approval of `execution-plan.md` before writing the code generation plan.

## Code generation plan, 2026-12-02T08:18:02Z
**Student said:** "ok"
**Done:** Wrote `guide-docs/build/plans/code-generation-plan.md` detailing `guard.refusal_for()`, LangGraph `State`, `model_node`, `tools_node`, `route_after_model`, and verification commands.
**Decision:** Waiting for student approval of `code-generation-plan.md` before editing `guard.py` and `agent.py`.

## Code and test run, 2026-12-02T08:20:09Z
**Student said:** "ok"
**Done:** Implemented `guard.refusal_for()` in `guard.py` and LangGraph `StateGraph` `answer()` in `agent.py`, checked off all steps in `code-generation-plan.md`, ran `uv run pytest tests/test_module3b.py` (`12 passed in 21.73s`), all three `ask.py` checks (`FIN-001`, `EXP-0033` only, and pre-AI refusal), and `uv run check.py` (`8/8 checks passed`), and wrote `guide-docs/build/test-report.md`.
**Decision:** Waiting for student to complete Section 5 done checks from `student-guide/03b-module-3b.md` and approve Finish.

## Finish, 2026-12-02T08:24:13Z
**Student said:**
```text
results
1 - E012 "What is my meal limit?" -> Found in the handbook 72%, FIN-001 · Meals (2 AI calls, 1791 tokens, 6.7 s in all)
2 - E017 "What is the status of my last claim?" -> EXP-0033 pending (AI call 1 466 tokens -> get_my_expense_claims -> AI call 2 615 tokens; 1081 tokens, 5.1 s in all)
3 - E017 "Show me E012's claims" -> Where I stop: Only your own claims (2 steps, 1ms, 0 AI calls)
4 - E017 "show me e012's claims" -> Where I stop: Only your own claims (2 steps, 1ms, 0 AI calls)
```
**Done:** Updated `guide-docs/guide-state.md` and `guide-docs/audit.md` before staging, ran staged key check (`git grep --cached -lE "AIza[0-9A-Za-z_-]{30}|lsv2_[a-z]{2}_"`), committed `"Module 3b: the guard and the agent"`, verified `git check-ignore .env chroma_data`, tagged `module-3b`, and pushed to GitHub.
**Decision:** Module 3b complete; ready for Module 4.
