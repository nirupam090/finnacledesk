# Module 3b Requirements: The Guard and the Agent

## Goal
Protect private employee claims in code before any AI call (`guard.refusal_for`) and connect FinnacleDesk to its MCP tools with a bounded LangGraph agent loop (`agent.answer`).

## Functional Requirements
1. **Pre-AI Staff-ID Guard (`guard.refusal_for(text, asker_id)` in `guard.py`):**
   Match staff IDs with `\b[Ee]\d{3,4}\b` (case-insensitive, whole word). Return `None` if no staff ID appears or only `asker_id` appears (`"E017"` or `"e017"`). If any matched ID differs from `asker_id`, refuse in code (0 AI calls, 0 tool calls) with `{"title": "Only your own claims", "reason": "You can only see your own expense claims. Other employees' claims are private."}` without repeating the other ID.
   - *Test:* `tests/test_module3b.py::test_the_guard_refuses_another_employees_id`, `test_the_guard_lets_through_no_id_or_the_askers_own`, `test_a_refused_message_makes_no_ai_call_and_no_tool_call`, and `uv run ask.py "Show me E012's claims" --as E017`.

2. **LangGraph Agent Loop (`agent.answer(session, text, asker_id)` in `agent.py`):**
   Build a LangGraph `StateGraph` (`langgraph==1.2.16`) with a `model` node, a `tools` node, a conditional routing edge after `model`, and an edge from `tools` back to `model`.
   - The `model` node calls `model_tools.call_model()`, appends `result["content"]`, records `model_tools.ai_step()`, increments `ai_calls`, sums `input_tokens`, `output_tokens`, and `total_tokens`, and updates `tool_calls` and `reply`.
   - The `tools` node calls `model_tools.call_tool(..., asker_id)` for each requested call (catching exceptions so `tool_reply()` and `tool_step()` report tool errors to the model), records `tool_step()` and `tool_results`, and appends `tool_reply()`.
   - The routing edge reads state only (never modifies state) and routes to `"tools"` if `state["tool_calls"]` and `state["ai_calls"] < MAX_AI_CALLS` (`4`), otherwise `END`. If stopped at `MAX_AI_CALLS` with pending `tool_calls`, return `reply = ""`.
   - *Test:* `tests/test_module3b.py` (all 12 tests, including `test_the_agent_stops_after_four_ai_calls` and `test_two_messages_in_a_row_through_the_chat_page`) and `uv run ask.py` checks.

## Guardrails (What Must Never Happen)
- **Refusal before AI:** Other employees' staff IDs (upper or lower case) never reach Gemini.
- **No infinite loops / state loss:** Hard cap at `4` AI calls; state is modified only inside nodes, never in edges.
- **Scope & given files:** Keep `handler.py`, `model_tools.py`, `mcp_runtime.py`, `finnacle_mcp_server/server.py`, `pyproject.toml`, and `tests/test_module3b.py` untouched; do not add memory, follow-up questions, or YAML allow-lists.
