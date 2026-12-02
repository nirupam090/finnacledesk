# Module 5 Requirements — Signed Links and "First Click Wins"

## Goal
Implement the four plain-Python functions in `links.py` (`sign`, `make_token`, `check_token`, `record_decision`) so manager Approve/Reject links cannot be forged or altered and only the manager's first decision changes a waiting claim.

## Scope
- **In scope (deliverable):** `sign()`, `make_token()`, `check_token()`, and `record_decision()` in `links.py`.
- **Unchanged (given):** `approvals.py`, `approval_pages.py`, `tests/test_module5.py` (locked), and all earlier module files.
- **No extra test files:** The existing and locked `tests/test_module5.py` tests cover all requirements.

## Functional Requirements

### 1. Token Format and Signing (`sign`, `make_token`)
- `sign(payload: str, key: bytes) -> str`: Computes the HMAC-SHA256 digest of `payload` (UTF-8 encoded) using `key`, returning 64 lowercase hexadecimal characters (`hmac` + `hashlib.sha256`).
- `make_token(claim_id: str, decision: str, expires_at: int, key: bytes) -> str`: Returns `f"{claim_id}.{decision}.{expires_at}.{signature}"`, where `signature` is `sign(f"{claim_id}.{decision}.{expires_at}", key)` over the first three parts joined by dots.

### 2. Token Validation (`check_token`)
- `check_token(token: str, key: bytes, now: int) -> tuple[str, str, str]` returns `(outcome, claim_id, decision)`:
  - **Form and signature check first ("invalid" wins over "expired"):**
    - Reject empty, badly formed, altered, or wrong-key tokens before checking expiry.
    - Token must have 4 dot-separated parts: `claim_id` matching `EXP-\d+`, `decision` equal to `"approve"` or `"reject"`, `expires_at` consisting solely of digits, and `signature` matching 64 lowercase hexadecimal characters.
    - Recompute `expected = sign(f"{claim_id}.{decision}.{expiry_str}", key)` and compare with `hmac.compare_digest(signature, expected)` (never `==`, avoiding timing side-channel leaks).
    - If any check above fails, return `("invalid", "", "")`.
  - **Expiry check:**
    - A link is expired when `now >= int(expiry_str)` (at or after expiry).
    - When expired, return `("expired", claim_id, decision)`.
  - **Valid link:**
    - Otherwise return `("ok", claim_id, decision)`.

### 3. Atomic First-Click-Wins Decision (`record_decision`)
- `record_decision(conn: sqlite3.Connection, claim_id: str, new_status: str) -> bool`:
  - Uses one guarded SQL `UPDATE` without a separate preceding `SELECT`:
    ```sql
    UPDATE claims
    SET status = ?, decided_by = 'manager'
    WHERE claim_id = ? AND status = 'manager_review'
    ```
  - Returns `True` if `cursor.rowcount == 1` (this click was first and updated the waiting claim), or `False` otherwise (a second click or a non-waiting claim changes nothing).
  - Never calls `conn.commit()`; `approvals.py` manages the transaction boundary.

## Security & Operational Constraints
- Signing key lives in `data/approval.key` (gitignored), created and read only by `approvals.py`, and is passed into `links.py` functions as `bytes`; `links.py` must never read, print, log, or commit the key.

## Acceptance Checks
1. `uv run pytest tests/test_module5.py` passes all 9 tests.
2. `uv run pytest` passes all tests from Modules 1–5.
3. `uv run approvals.py list` shows waiting claim(s) with Approve and Reject links.
4. `uv run approvals.py decide "<approve link>"` prints `"Decision recorded: approved"` on first call and `"Decision already recorded"` on second call.
5. `uv run check.py` passes every line.
