# Module 4 Requirements: Deciding a Claim in Code

## Goal
Implement `decide_claim(claim, rules, earlier_claims, today)` in `claim_rules.py` as a pure Python function that evaluates FinWorks' three claim rules deterministically without AI, files, database access, or the system clock.

## Functional Requirements
Always evaluate and record all three checks in order (`FIN-001`, `FIN-003`, `FIN-008`), each as `{"rule_id", "name", "checked", "passed"}` with plain-English comparison descriptions (whole rupees with commas, e.g. `"₹1,200 against the grade 3 limit of ₹2,500"`):
1. **FIN-001 Meal Limit:** Look up `rules["meal_limit"]` for `claim["grade"]`. A claim at or under the limit passes (`limit is not None and amount <= limit`); one rupee over, or a grade with no limit, fails and goes to `"manager_review"` (`decided_by = ""`), never `"approved"`.
   - *Test:* `tests/test_module4.py::test_exactly_at_the_meal_limit_passes`, `test_one_rupee_over_the_meal_limit_goes_to_the_manager_not_approval`, `test_the_limit_depends_on_the_grade`, `test_no_known_limit_for_the_grade_goes_to_the_manager`.
2. **FIN-003 Submission Deadline:** Compare `today` and `date.fromisoformat(claim["expense_date"])` as `datetime.date` objects (`age = (today - expense_date).days`). `0 <= age <= rules["max_age_days"]` passes (`30` days passes; `31` days fails).
   - *Test:* `tests/test_module4.py::test_thirty_days_old_passes` and `test_thirty_one_days_old_is_refused_by_fin_003`.
3. **FIN-008 Duplicate Check:** Normalize vendor names (collapse whitespace, strip, lowercase) and build a `set` of `(vendor, expense_date)` pairs once from `earlier_claims` for `O(1)` lookup.
   - *Test:* `tests/test_module4.py::test_a_duplicate_is_refused_by_fin_008` and `test_same_vendor_on_another_day_is_not_a_duplicate`.
4. **Decision Precedence:**
   - Duplicate → `"refused"`, `decided_by = "FIN-008"` (wins over late deadline).
   - Else late → `"refused"`, `decided_by = "FIN-003"`.
   - Else all three pass → `"approved"`, `decided_by = "AUTO-001"`.
   - Else → `"manager_review"`, `decided_by = ""`.
   - *Test:* `tests/test_module4.py::test_a_claim_that_passes_all_three_rules_is_approved`, `test_a_duplicate_wins_over_the_deadline`, `test_each_check_says_what_was_compared`, and `uv run ask.py --receipt receipts/RC-14.png --as E012` + `"Yes, file it"`.

## Guardrails (What Must Never Happen)
- **Pure code only:** No AI calls, file I/O, DB calls, or `datetime.now()`/`date.today()` inside `decide_claim()`.
- **Fail safe:** Any uncertain/over-limit/unknown-grade claim goes to `"manager_review"`, never `"approved"`.
- **Scope:** Change only `claim_rules.py`; leave given files and locked `tests/test_module4.py` untouched.
