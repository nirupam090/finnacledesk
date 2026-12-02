# Module 1: Requirement Verification Questions

Please fill in your answer after each `[Answer]:` line, save the file, and let me know when you are ready (`I've answered all the questions. Please continue.`).

## Assumptions I am making
- `GEMINI_API_KEY` and `LANGSMITH_API_KEY` are configured only in `.env`, loaded via `load_dotenv()`, and are never printed, logged, or returned.
- Only the body of `call_gemini(message_text, system_instruction)` in `gemini_client.py` will be implemented; `MODEL_NAME`, `GeminiAPIError`, `@traceable`, `handler.py`, `main.py`, `ask.py`, `check.py`, `ui/`, and `tests/test_module1.py` remain untouched.
- `genai.Client(api_key=os.getenv("GEMINI_API_KEY"))` and `client.models.generate_content(model=MODEL_NAME, contents=message_text, config=types.GenerateContentConfig(system_instruction=system_instruction))` are used for the model call.

---

## Question 1: Which errors should be retried, and with what retry schedule?
- **A)** Retry any error raised by the `generate_content` call, making at most 3 attempts in all with exponential backoff waiting 1 second, then 2 seconds (`stop_after_attempt(3)` and `wait_exponential(multiplier=1, min=1, max=4)`). **(Recommended)** — *Why:* `tests/test_module1.py` raises `RuntimeError` in its retry tests and expects up to 3 total attempts with growing waits so a busy service has time to recover while keeping latency within seconds.
- **B)** Retry only HTTP 429 and 503 errors, failing immediately on all other exceptions.
- **C)** Retry forever until Gemini succeeds, using `wait_exponential(multiplier=1, min=1, max=4)`.
- **D)** Do not retry at all; raise `GeminiAPIError` on the first failure.
- **E)** Other (please describe)

[Answer]:A

---

## Question 2: What should `call_gemini()` return in `reply` if Gemini returns no text (`None` or empty)?
- **A)** Return the empty string `""` as it is. **(Recommended)** — *Why:* The `call_gemini()` docstring explicitly specifies `"" if there is none`, so callers get a predictable string type.
- **B)** Raise `GeminiAPIError` whenever `response.text` is empty.
- **C)** Return a placeholder string like `"(no response)"`.
- **D)** Retry the call until Gemini returns non-empty text.
- **E)** Other (please describe)

[Answer]:A

---

## Question 3: Should `duration` include the retries and backoff waits?
- **A)** Yes: measure the total elapsed seconds from before the first attempt until the final response (or failure), including retries and waits. **(Recommended)** — *Why:* The `call_gemini()` docstring states `the seconds the call took, including any retries`, which reflects real end-to-end wait time for the user.
- **B)** No: measure only the single successful attempt's API call time, excluding failed attempts and waits.
- **C)** Return `0.0` whenever retries occurred.
- **D)** Estimate `duration` from the number of attempts without using a clock.
- **E)** Other (please describe)

[Answer]:A

---

## Question 4: What should happen after the 3rd failed attempt?
- **A)** Raise `GeminiAPIError` with a short message (for example `"Failed to reach Gemini after 3 attempts"`), without logging the key or settings; `handler.py` turns it into a friendly reply. **(Recommended)** — *Why:* Tenacity raises its own `RetryError` by default unless converted to `GeminiAPIError`, which `handler.py` and `tests/test_module1.py` expect.
- **B)** Let tenacity's `RetryError` propagate directly to `handler.py`.
- **C)** Return an apology string inside `reply` instead of raising an exception.
- **D)** Log `os.environ` details and exit the server process.
- **E)** Other (please describe)

[Answer]:A

---

## Question 5: How should token counts be read and named in the returned `usage_metadata`?
- **A)** Read `prompt_token_count`, `candidates_token_count`, and `total_token_count` directly from `response.usage_metadata`, mapped to `input_tokens`, `output_tokens`, and `total_tokens` (never estimated). **(Recommended)** — *Why:* LangSmith cost tracking and `tests/test_module1.py` require these exact keys populated from Gemini's actual reported counts.
- **B)** Estimate token counts from character or word count (`len(text) // 4`).
- **C)** Keep Gemini's original attribute names (`prompt_token_count`, `candidates_token_count`, `total_token_count`) in the returned dict.
- **D)** Return only `total_tokens` and omit `input_tokens` and `output_tokens`.
- **E)** Other (please describe)

[Answer]:A

---

## Question 6: Should each retry or missing `usage_metadata` field have extra handling or logging?
- **A)** Do not add extra per-retry logging or special `usage_metadata` fallbacks; read the three token counts directly from `response.usage_metadata`, rely on `@traceable` for call tracing, and never log the API key or settings. **(Recommended)** — *Why:* `@traceable` already records the LLM span in LangSmith, and avoiding extra logging keeps secrets safe and code minimal.
- **B)** Log the full request payload and environment variables on every retry attempt.
- **C)** Print the `GEMINI_API_KEY` prefix on startup to verify it loaded.
- **D)** Estimate missing token counts using word count if `usage_metadata` is absent.
- **E)** Other (please describe)

[Answer]:A
