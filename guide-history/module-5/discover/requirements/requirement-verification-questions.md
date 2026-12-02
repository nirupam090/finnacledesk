# Module 5 Requirement Verification Questions

Please review the questions below (Option **A** is recommended to match `links.py`, `approvals.py`, and `tests/test_module5.py`) and write your choice after each `[Answer]:`.

## Assumptions Being Made

- Only `links.py` will be modified (`approvals.py`, `approval_pages.py`, and `tests/test_module5.py` stay untouched).
- `sign(payload, key)` encodes `payload` as UTF-8 and returns a 64-character lowercase hex HMAC-SHA256 digest.
- `make_token(claim_id, decision, expires_at, key)` returns `f"{claim_id}.{decision}.{expires_at}.{sig}"` where `sig = sign(f"{claim_id}.{decision}.{expires_at}", key)`.
- `data/approval.key` is created and managed only by `approvals.py` (already in `.gitignore`) and is never printed, logged, or committed.

---

### Question 1: Boundary on link expiry (`check_token`)

When `now == expires_at` (the exact second the link expires), should `check_token()` treat the link as `"expired"` or `"ok"`?

- **A:** Expired — at or after the expiry (`now >= expires_at`), return `"expired"` along with `(claim_id, decision)`.
- **B:** Valid at the exact boundary (`now > expires_at` is expired).

[Answer]: A (confirmed by student over initial B)

---

### Question 2: Validation order and signature comparison (`check_token`)

If a token is badly formed, altered, or empty **and** its expiry timestamp is in the past, which check happens first, and how should signatures be compared?

- **A:** Form and signature first ("invalid" wins over "expired"). Validate `claim_id.decision.expiry.signature`, recompute HMAC-SHA256 over the first three parts joined by dots, and compare signatures with `hmac.compare_digest()` (never `==`, so timing doesn't leak partial matches) before checking `now >= expires_at`.
- **B:** Check expiry before checking the signature.

[Answer]: A

---

### Question 3: Validating token format (`EXP-` digits and fields)

Should `check_token()` strictly check that the token has 4 dot-separated parts where `claim_id` matches `EXP-\d+` (matching `approvals.TOKEN_PATTERN`), `decision` is `"approve"` or `"reject"`, `expiry` is digits, and `signature` is 64 lowercase hex characters?

- **A:** Yes — any token not matching those rules (including empty string or wrong characters) returns `("invalid", "", "")`. For a valid signature that is expired, return `("expired", claim_id, decision)`.
- **B:** Accept any non-empty strings before the dots as long as the signature matches.

[Answer]: A

---

### Question 4: "First click wins" and transaction handling (`record_decision`)

How should `record_decision(conn, claim_id, new_status)` enforce "first click wins" without race conditions, and who commits the transaction?

- **A:** Use one guarded `UPDATE claims SET status = ?, decided_by = 'manager' WHERE claim_id = ? AND status = 'manager_review'` (no separate `SELECT` read first) and return `cursor.rowcount == 1`. `approvals.py` commits inside its own transaction; `record_decision()` never calls `conn.commit()`.
- **B:** Read `SELECT status` first, then run `UPDATE` and commit inside `record_decision()`.

[Answer]: A

---

### Question 5: Extra tests and key secrecy

Should we keep the test suite limited to the locked `tests/test_module5.py` (plus existing module tests), or add a separate test file?

- **A:** Keep the locked `tests/test_module5.py` as-is (no extra test file needed), and keep the secret key strictly in `data/approval.key` passed via arguments (never printed, logged, or committed).
- **B:** Create an extra test file in `tests/`.

[Answer]: A
