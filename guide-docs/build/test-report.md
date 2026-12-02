# Module 3a Test Report

**Timestamp (UTC):** `2026-12-02T07:44:52Z`

## 1. Unit & MCP Integration Tests (`uv run pytest tests/test_module3a.py`)
```text
.......                                                                  [100%]
7 passed in 20.94s
```

## 2. MCP CLI Tool Checks (`tools_check.py`)
- **`uv run tools_check.py --as E017`**
  ```text
  Claims for E017: 1
  ```
  Returned `EXP-0033` (`The Bay Leaf`, `2026-12-07`, `4200`, `pending`, `decided_by: ""`, `submitted_on: "2026-12-08"`).
- **`uv run tools_check.py --as E012`**
  ```text
  Claims for E012: 2
  ```
  Returned `EXP-0031` (`2026-12-02`) first, then `EXP-0027` (`2026-11-20`).
- **`uv run tools_check.py --as E999`**
  ```text
  Claims for E999: 0
  []
  ```

## 3. Setup & Chat Route Verification (`uv run check.py`)
```text
Results: 8/8 checks passed

✓ All checks passed! FinnacleDesk is ready to use.
```
