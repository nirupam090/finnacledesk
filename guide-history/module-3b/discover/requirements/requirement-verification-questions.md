# Module 3b: Requirement Verification Questions

Please fill in your answer after each `[Answer]:` line, save the file, and reply with `I've answered all the questions. Please continue.`.

## Assumptions I am making

- `handler.py`, `model_tools.py`, `mcp_runtime.py`, `finnacle_mcp_server/server.py`, and `tests/test_module3b.py` remain unchanged, and `langgraph` stays pinned at `1.2.16`.
- Conversation memory, follow-up questions back to the user, and a YAML allow-list belong to the facilitator's full build only and will not be added here.
- `agent.py` uses only `model_tools.list_tools()`, `model_tools.call_model()`, `model_tools.call_tool()`, `model_tools.tool_reply()`, `model_tools.ai_step()`, and `model_tools.tool_step()`, without avoiding or duplicating Gemini calls.

---

## Question 1: How strict should the staff ID pattern be in `guard.refusal_for()`, and what if a message contains multiple staff IDs?

- **A)** Match the letter `E` (upper or lower case) followed by 3 or 4 digits as a whole word (`\b[Ee]\d{3,4}\b`), refusing if _any_ matched staff ID differs from `asker_id` (case-insensitively), and running in plain Python before any AI call. **(Recommended)** — _Why:_ It catches both `"E012"` and `"e012"` (even alongside the asker's own ID) without refusing harmless text like `"E1"` or `"E99"`.
- **B)** Match `E` followed by 1 or more digits (`\b[Ee]\d+\b`).
- **C)** Match uppercase `E` only, or refuse only if _all_ IDs differ from `asker_id`.
- **D)** Ask Gemini in a prompt whether the message asks about another employee.
- **E)** Other (please describe)

[Answer]: A

---

## Question 2: What title and reason should `guard.refusal_for()` return when refusing?

- **A)** Return `{"title": "Only your own claims", "reason": "You can only see your own expense claims. Other employees' claims are private."}` without repeating the other employee's ID. **(Recommended)** — _Why:_ Matches the exact refusal notice expected by the UI and done checks while avoiding echoing sensitive IDs.
- **B)** Include the other employee's ID and claim status in the refusal reason.
- **C)** Raise a `PermissionError` exception instead of returning a dict.
- **D)** Return `{"title": "Blocked", "reason": "Unauthorized"}`.
- **E)** Other (please describe)

[Answer]: A

---

## Question 3: When should the routing edge stop the loop vs. go to the tool step, and where is `ai_calls` counted?

- **A)** The `model` node increments `ai_calls` in state; the routing edge runs right after the `model` node, only reads state, and goes to `"tools"` if `state["tool_calls"]` is non-empty and `state["ai_calls"] < MAX_AI_CALLS` (4), otherwise `END`. After `"tools"`, always go back to `"model"`. **(Recommended)** — _Why:_ Checking `< MAX_AI_CALLS` right after the model node stops cleanly at 4 AI calls without running a wasted 4th tool call whose result can never be answered, and never mutates state inside an edge (which LangGraph ignores).
- **B)** Check the 4-call limit after the `"tools"` node instead of after `"model"`.
- **C)** Set `reply` or update `ai_calls` inside the routing function.
- **D)** Allow unlimited AI calls until the model stops requesting tools.
- **E)** Other (please describe)

[Answer]: A

---

## Question 4: What should happen when `MAX_AI_CALLS` (4) is reached while the model is still asking for tools?

- **A)** Stop immediately and return `reply = ""` (along with the recorded `steps`, summed tokens, `ai_calls = 4`, and `tool_results`); the given `handler.py` turns an empty `reply` into `"I couldn't answer that here. Please contact the Finance team."`. **(Recommended)** — _Why:_ Returning `""` when stopped mid-way guarantees a confused model stops spending money and delegates the fallback wording cleanly to `handler.py`.
- **B)** Make a 5th AI call without tools to summarize.
- **C)** Raise `RuntimeError("Max iterations reached")`.
- **D)** Return the raw JSON of the last tool result as `reply`.
- **E)** Other (please describe)

[Answer]: A

---

## Question 5: What should the agent's LangGraph `State` keep?

- **A)** `messages` (conversation as `types.Content` objects), `steps` (`ai_step()` and `tool_step()` entries in order), `tool_results` (`{"name", "data"}` dicts), `tool_calls`, `ai_calls`, `input_tokens`, `output_tokens`, `total_tokens`, and `reply` — updated step by step inside the nodes only. **(Recommended)** — _Why:_ Keeping every required output and counter in state inside nodes ensures nothing is lost or out of order.
- **B)** Keep only `messages` in state and recalculate steps and tokens in the routing edge.
- **C)** Store conversation history in a module-level global list across messages.
- **D)** Keep only text strings in `messages` instead of Gemini's `types.Content` objects (dropping `thought_signature`s).
- **E)** Other (please describe)

[Answer]: A

---

## Question 6: What should the tool step do if a tool call raises an exception?

- **A)** Catch the exception inside the tool step and pass it to `model_tools.tool_reply()` and `model_tools.tool_step()` so the model hears about the failure and the step is recorded as failed. **(Recommended)** — _Why:_ The given `tool_reply()` and `tool_step()` helpers already handle `Exception` instances cleanly so the agent can recover or explain.
- **B)** Let the exception crash `agent.answer()` immediately.
- **C)** Silently ignore the failed tool call and omit it from `messages` and `steps`.
- **D)** Retry the tool call in an infinite loop inside the tool step.
- **E)** Other (please describe)

[Answer]: A
