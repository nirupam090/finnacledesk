# Module 3b Code Generation Plan: `guard.py` & `agent.py`

## Steps

- [x] **Step 1: Implement `guard.refusal_for(text, asker_id)` in `guard.py`**
  - Define `STAFF_ID = re.compile(r"\b[Ee]\d{3,4}\b")`.
  - Find all staff ID matches in `text` and check if any differ from `asker_id` (`m.upper() != asker_id.upper()`).
  - Return `None` if no other employee's staff ID appears; otherwise return `{"title": "Only your own claims", "reason": "You can only see your own expense claims. Other employees' claims are private."}` without calling AI or repeating the other ID.

- [x] **Step 2: Define LangGraph `State` in `agent.py` (keeping `langgraph==1.2.16` unchanged)**
  - Define `State(TypedDict)` with `messages: Annotated[list, operator.add]`, `steps: Annotated[list, operator.add]`, `tool_results: Annotated[list, operator.add]`, `tool_calls: list`, `ai_calls: int`, `input_tokens: int`, `output_tokens: int`, `total_tokens: int`, and `reply: str`.

- [x] **Step 3: Implement `model_node`, `tools_node`, and `route_after_model` inside `answer()` in `agent.py`**
  - Name the nodes `model_node` and `tools_node` (never colliding with `model_tools.ai_step`, `model_tools.tool_step`, or `model_tools.tool_reply`).
  - `model_node(state)` calls `await model_tools.call_model(state["messages"], tools)`, increments `ai_calls` (`number = state["ai_calls"] + 1`), sums `input_tokens`, `output_tokens`, and `total_tokens`, appends `result["content"]` and `model_tools.ai_step(number, result)`, and updates `tool_calls` and `reply`.
  - `tools_node(state)` loops over `state["tool_calls"]`, calls `await model_tools.call_tool(session, call.name, dict(call.args or {}), asker_id)` inside `try / except Exception as e:`, records `model_tools.tool_step(...)` and successful `tool_results`, and appends `model_tools.tool_reply(replies)`.
  - `route_after_model(state)` **only** reads state (changes nothing): returns `"tools"` if `state["tool_calls"]` and `state["ai_calls"] < MAX_AI_CALLS`, otherwise `"end"`.

- [x] **Step 4: Compile and invoke the `StateGraph` in `agent.py`**
  - Wire `graph = StateGraph(State)` with nodes `"model"` (`model_node`) and `"tools"` (`tools_node`), entry point `"model"`, conditional edges `"model" -> route_after_model -> {"tools": "tools", "end": END}`, and edge `"tools" -> "model"`.
  - Invoke with initial message `[types.Content(role="user", parts=[types.Part(text=text)])]` and zeroed counters; if `final["tool_calls"]` is non-empty when stopped at `MAX_AI_CALLS`, set `reply = ""`. Return `reply`, `steps`, `ai_calls`, `input_tokens`, `output_tokens`, `total_tokens`, and `tool_results`.

- [x] **Step 5: Run verification suite**
  - Run `uv run pytest tests/test_module3b.py`, `uv run ask.py "What is my meal limit?" --as E012`, `uv run ask.py "What is the status of my last claim?" --as E017`, `uv run ask.py "Show me E012's claims" --as E017`, and `uv run check.py`.
