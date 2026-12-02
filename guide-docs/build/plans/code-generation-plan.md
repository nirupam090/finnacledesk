# Module 5 Code Generation Plan: `links.py`

## Steps

- [x] **Step 1: Add stdlib crypto/pattern imports in `links.py`**
  - Import `hashlib`, `hmac`, and `re` alongside `sqlite3` (no web, file I/O, or logging calls; key is never read, printed, or logged).
  - Compile `_TOKEN_RE = re.compile(r"^(EXP-\d+)\.(approve|reject)\.(\d+)\.([0-9a-f]{64})$")`.

- [x] **Step 2: Implement `sign(payload, key)` and `make_token(claim_id, decision, expires_at, key)`**
  - `sign`: return `hmac.new(key, payload.encode("utf-8"), hashlib.sha256).hexdigest()` (64 lowercase hex characters).
  - `make_token`: build `body = f"{claim_id}.{decision}.{expires_at}"` and return `f"{body}.{sign(body, key)}"`.

- [x] **Step 3: Implement `check_token(token, key, now)`**
  - Match `token` with `_TOKEN_RE.fullmatch(token)` (returns `("invalid", "", "")` on empty string or malformed parts).
  - Extract `(claim_id, decision, expiry_text, sig)`, recompute `expected = sign(f"{claim_id}.{decision}.{expiry_text}", key)`, and compare with `hmac.compare_digest(sig, expected)` (never `==`, preventing timing side-channel leaks). If mismatched, return `("invalid", "", "")`.
  - Parse `expires_at = int(expiry_text)`. If `now >= expires_at`, return `("expired", claim_id, decision)`; otherwise return `("ok", claim_id, decision)`.

- [x] **Step 4: Implement `record_decision(conn, claim_id, new_status)`**
  - Execute one guarded atomic update without reading status first and without committing (since `approvals.py` owns the transaction):
    ```python
    cur = conn.execute(
        "UPDATE claims SET status = ?, decided_by = 'manager' WHERE claim_id = ? AND status = 'manager_review'",
        (new_status, claim_id),
    )
    return cur.rowcount == 1
    ```

- [x] **Step 5: Run verification commands**
  - `uv run pytest tests/test_module5.py`
  - `uv run pytest`
  - `uv run approvals.py list`
  - `uv run approvals.py decide "<Approve link>"` (twice: first `"Decision recorded: approved"`, second `"Decision already recorded"`)
  - `uv run check.py`
