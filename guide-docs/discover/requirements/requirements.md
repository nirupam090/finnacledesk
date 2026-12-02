# Module 1 Requirements: The Gemini Call

## Goal
Implement `call_gemini(message_text, system_instruction)` in `gemini_client.py` so FinnacleDesk can send a question to Gemini, retry transient failures reliably, report exact token counts to LangSmith, and measure end-to-end call duration.

## Functional Requirements
1. **Model Call:** Send `message_text` and `system_instruction` to `MODEL_NAME` (`gemini-3.5-flash-lite`) via `genai.Client(api_key=os.getenv("GEMINI_API_KEY"))` and `client.models.generate_content(..., config=types.GenerateContentConfig(system_instruction=system_instruction))`. Return `response.text` (or `""` if empty/None) as `reply`.
   - *Test:* `tests/test_module1.py::test_it_returns_the_answer` and `test_it_sends_the_question_and_the_instruction`.
2. **Real Token Usage:** Read `prompt_token_count`, `candidates_token_count`, and `total_token_count` directly from `response.usage_metadata` and return them mapped to `input_tokens`, `output_tokens`, and `total_tokens` in `usage_metadata`. Never estimate or invent counts.
   - *Test:* `tests/test_module1.py::test_it_returns_the_real_token_counts` and `uv run ask.py "What is FinnacleDesk?" --as E012`.
3. **Retries & Error Handling:** Retry any exception from `generate_content` up to 3 total attempts using exponential backoff (`stop_after_attempt(3)` and `wait_exponential(multiplier=1, min=1, max=4)`, waiting 1s then 2s). After 3 failed attempts, raise `GeminiAPIError` with a short message (e.g., `"Failed to reach Gemini after 3 attempts"`), which `handler.py` converts into a friendly reply.
   - *Test:* `tests/test_module1.py::test_a_failure_is_retried` and `test_it_gives_up_after_three_attempts`.
4. **End-to-End Duration:** Measure `duration` from before the first attempt until completion, including all retries and backoff waits.
   - *Test:* `tests/test_module1.py::test_it_reports_how_long_the_call_took`.

## Guardrails (What Must Never Happen)
- **Secrets stay in `.env`:** `GEMINI_API_KEY` and `LANGSMITH_API_KEY` are read from `.env` only and are never printed, logged, returned, or written to any file.
- **Preserved Tracing & Scope:** Keep the `@traceable` decorator on `call_gemini()`, `pyproject.toml` versions, given files, and locked `tests/test_module1.py` unchanged.
  - *Verification:* `uv run check.py` and `uv run pytest tests/test_module1.py`.
