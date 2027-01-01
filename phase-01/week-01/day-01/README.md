# Day 01 — Dev Setup, Variables & Data Types

**Phase 01 · Week 01 · Status:** In Progress

## What I Covered
- [x] **Dev Setup:** `uv`, `ruff`, and clean VS Code (no AI autocomplete)
- [x] **Variables & Data Types:** `snake_case`, `#` comments, `int`, `float`, `str`, `bool`, `None`, `type()`
- [ ] **Type Casting:** `int()`, `float()`, `str()`, `bool()`, and `ValueError` (e.g., `int("10.5")`)
- [ ] **Console I/O:** `input()` (always returns `str`) and `print()` (`sep`, `end`)
- [ ] **f-strings:** Variable interpolation and formatting (e.g., `:.2f`)
- [ ] **Floating-Point Gotcha:** Why `0.1 + 0.2 != 0.3` (IEEE 754)
- [ ] **Code Quality & Git:** `ruff check`, `ruff format`, and Conventional Commits (`add`, `commit`, `push`)

## Files
- [`01_types_and_io.py`](./01_types_and_io.py) — Practice script for data types, casting, floating-point precision, `input()`, and f-strings

## Run & Verify
```powershell
# Run from repo root
python phase-01/week-01/day-01/01_types_and_io.py

# Lint & format check
ruff check phase-01/week-01/day-01/01_types_and_io.py
ruff format --check phase-01/week-01/day-01/01_types_and_io.py
```