# Module 4: Requirement Verification Questions

Please fill in your answer after each `[Answer]:` line, save the file, and reply with `I've answered all the questions. Please continue.`.

## Assumptions I am making

- `decide_claim()` in `claim_rules.py` stays completely pure: no AI calls, no file reads, no database access, and no system clock (`datetime.now()` / `date.today()`). Everything it needs arrives via `(claim, rules, earlier_claims, today)`.
- `claim_decision.py`, `receipt_reader.py`, `receipt_flow.py`, `claims_store.py`, `handler.py`, `labs/four_ways.py`, `data/rule_card.csv`, and `tests/test_module4.py` remain untouched.

---

## Question 1: How should a claim's age be calculated and checked for `FIN-003`?

- **A)** Convert `expense_date` with `datetime.date.fromisoformat()` and compare `(today - expense_date).days` as `datetime.date` objects (never as strings): `0 <= age <= rules["max_age_days"]` passes (so 30 days passes, 31 fails and is refused under `FIN-003`). **(Recommended)** — _Why:_ Comparing `datetime.date` objects handles month boundaries cleanly and matches the `30` passes / `31` fails contract.
- **B)** Compare `expense_date` and `today` as lexicographical text strings (`<=`).
- **C)** Fail at 30 days (`age < 30`) instead of 31 days.
- **D)** Read `datetime.date.today()` from the computer's clock instead of using the `today` argument.
- **E)** Other (please describe)

[Answer]: A

---

## Question 2: How should vendor names and duplicate checks (`FIN-008`) work?

- **A)** Normalize vendor names by collapsing whitespace and lowercasing (ignoring capitals and extra spaces), build a `set` of `(vendor, expense_date)` pairs once from `earlier_claims`, and look up the new claim in one `O(1)` lookup. **(Recommended)** — _Why:_ A `set` lookup checks duplicates in constant time regardless of claim count and catches `"Cafe  Aroma "` vs `"CAFE AROMA"`.
- **B)** Loop over `earlier_claims` comparing raw `c["vendor"] == claim["vendor"]` case-sensitively.
- **C)** Match duplicates by vendor name alone, ignoring `expense_date`.
- **D)** Query `claims_store.find_duplicates()` directly inside `decide_claim()`.
- **E)** Other (please describe)

[Answer]: A

---

## Question 3: Should all three rules always be evaluated and recorded, and what if a claim is both duplicate and late?

- **A)** Yes, always evaluate and record all three checks (`FIN-001`, `FIN-003`, `FIN-008`) in order; if a claim is both a duplicate and past the deadline, refuse it under `FIN-008` (the more serious reason). **(Recommended)** — _Why:_ Recording all three checks gives a complete audit trail, and `FIN-008` precedence ensures duplicates are always flagged as duplicates.
- **B)** Stop evaluating after the first failing rule so later checks are omitted.
- **C)** Refuse under `FIN-003` instead of `FIN-008` when both fail.
- **D)** Send duplicates to `manager_review` instead of refusing them.
- **E)** Other (please describe)

[Answer]: A

---

## Question 4: What are the exact boundaries for `FIN-001` approval vs. `manager_review`?

- **A)** A claim exactly at the meal limit (`amount <= limit`) passes; one rupee over (`amount > limit`) goes to `manager_review` (`decided_by = ""`), and a grade with no limit in `rules["meal_limit"]` also goes to `manager_review` — neither is ever approved. **(Recommended)** — _Why:_ Failing safe ensures anything not clearly within policy goes to a human manager rather than automatic approval.
- **B)** Approve claims within 10% over the limit, or default unknown grades to Grade 1's limit.
- **C)** Refuse over-limit claims (`"refused"`) instead of sending them to `manager_review`.
- **D)** Approve exact-limit claims only if strictly less (`amount < limit`).
- **E)** Other (please describe)

[Answer]: A

---

## Question 5: What should each check's `checked` description string say?

- **A)** Describe what was compared in plain words, formatting rupee amounts as whole rupees with commas (for example `'₹1,200 against the grade 3 limit of ₹2,500'`). **(Recommended)** — _Why:_ Plain-English comparison descriptions show clearly in the UI's `"Checks made"` list and manager inbox.
- **B)** Leave `checked` as `"ok"` or `"failed"`.
- **C)** Include the employee's secret or internal database row ID.
- **D)** Format amounts without currency or commas.
- **E)** Other (please describe)

[Answer]: A

---

## Question 6: What should `decided_by` be when all three rules pass?

- **A)** `"AUTO-001"`. **(Recommended)** — _Why:_ Matches FinWorks' automatic approval rule ID (`AUTO-001`) expected by `claim_decision.py` and `tests/test_module4.py`.
- **B)** `"FIN-001"`.
- **C)** `"Gemini"`.
- **D)** `""` (empty string).
- **E)** Other (please describe)

[Answer]: A
