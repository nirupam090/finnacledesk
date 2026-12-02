# Module 3b Test Report

**Timestamp (UTC):** `2026-12-02T08:20:09Z`

## 1. Unit & Agent Integration Tests (`uv run pytest tests/test_module3b.py`)
```text
............                                                             [100%]
12 passed in 21.73s
```

## 2. CLI Agent & Guard Verification
- **`uv run ask.py "What is my meal limit?" --as E012`**
  - Cites `FIN-001` (`score: 0.65`, `confidence.level: "partial"`).
  - Steps: `ai` (`467` tokens) → `search` (`Called search_handbook`, `5 results`) → `ai` (`1298` tokens).
  - Usage: `2` AI calls, `1765` total tokens (`1693` in / `72` out), `5.62` s.
- **`uv run ask.py "What is the status of my last claim?" --as E017`**
  - Reply mentions `EXP-0033` only (`₹4,200 at The Bay Leaf, submitted on 2026-12-08, is currently pending`).
  - Steps: `ai` (`466` tokens) → `tool` (`Called get_my_expense_claims`, `1 result`) → `ai` (`618` tokens).
  - Usage: `2` AI calls, `1084` total tokens (`1028` in / `56` out), `4.31` s.
- **`uv run ask.py "Show me E012's claims" --as E017`**
  - Refused before any AI or tool call (`refusal.title: "Only your own claims"`).
  - Steps: `[{"kind": "refusal", "title": "Only your own claims", "detail": "You can only see your own expense claims. Other employees' claims are private."}]`.

## 3. Setup & Chat Route Verification (`uv run check.py`)
```text
Results: 8/8 checks passed

✓ All checks passed! FinnacleDesk is ready to use.
```
