# Module 1 Code Generation Plan: `gemini_client.py`

## Steps

- [x] **Step 1: Add an internal retried call helper `_generate_with_retry(client, message_text, system_instruction)`**
  - Decorate with tenacity `@retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=1, max=4), reraise=True)` so any error from the API call is retried up to 3 total attempts (waiting 1s then 2s between failures).
  - Inside the helper, call `client.models.generate_content(model=MODEL_NAME, contents=message_text, config=types.GenerateContentConfig(system_instruction=system_instruction))`.

- [x] **Step 2: Preserve the given module structure and `@traceable` decorator**
  - Keep imports, `MODEL_NAME`, `GeminiAPIError`, and the exact `@traceable(run_type="llm", name="gemini_call", metadata={"ls_provider": "google_genai", "ls_model_name": MODEL_NAME})` decorator above `call_gemini(message_text: str, system_instruction: str) -> dict` unchanged.

- [x] **Step 3: Implement `call_gemini()` timing, client creation, and `GeminiAPIError` handling**
  - Record `start_time = time.monotonic()` **before** the first attempt so `duration` includes all retries and backoff waits.
  - Create the client via `genai.Client(api_key=os.getenv("GEMINI_API_KEY"))` (never print or log the key).
  - Call `_generate_with_retry(...)` inside `try / except Exception as e:` and raise `GeminiAPIError("Failed to reach Gemini after 3 attempts") from e` if all 3 attempts fail (turning tenacity's exhaustion into `GeminiAPIError` without leaking keys or settings).

- [x] **Step 4: Extract reply and exact token counts from `response.usage_metadata`**
  - Set `reply = response.text or ""` (empty string if Gemini returns `None` or empty).
  - Read `usage = response.usage_metadata` and map:
    - `"input_tokens": usage.prompt_token_count`
    - `"output_tokens": usage.candidates_token_count`
    - `"total_tokens": usage.total_token_count`
  - Compute `duration = time.monotonic() - start_time` and return `{"reply": reply, "usage_metadata": ..., "duration": duration}`.

- [x] **Step 5: Run verification suite**
  - Run `uv run pytest tests/test_module1.py`, `uv run ask.py "What is FinnacleDesk?" --as E012`, `uv run check.py`, and test `POST /api/chat` via FastAPI `TestClient`.
