# Day 01 — Dev Setup, Variables & Data Types

**Phase:** 01 — Python Foundations · **Week:** 01 — Basics · **Status:** In Progress

---

## Daily Checklist

- [x] **Dev Setup & Ecosystem:** Installed `uv` and `ruff`, cleaned VS Code extensions (no AI autocomplete), and understood packages, dependencies, `.venv`, Python version management, and project managers.
- [ ] **Variables & Data Types:** `snake_case` naming, `#` comments, core types (`int`, `float`, `str`, `bool`, `None`), and checking types with `type()`.
- [ ] **Type Casting:** Explicit conversion (`int()`, `float()`, `str()`) and spotting `ValueError` cases (e.g., `int("10.5")`).
- [ ] **Console I/O:** Reading user input with `input()` (always returns `str`) and displaying output with `print()`.
- [ ] **f-strings:** Clean variable interpolation and numeric formatting (e.g., `:.2f`).
- [ ] **Floating-Point Gotcha:** Understanding why `0.1 + 0.2 != 0.3` in binary floating-point arithmetic.
- [ ] **Code Quality:** Running `ruff check` and `ruff format` on today's code.
- [ ] **Git Workflow:** Committing and pushing today's work (`git status`, `git add`, `git commit`, `git push`).

---

## Key Concepts & Notes

### Tooling (`uv` & `ruff`)
- **`uv`:** Rust-based Python project and package manager that replaces `pip`, `venv`, `pyenv`, `pipx`, and lockfile tools with fast, reproducible environments (`pyproject.toml` + `uv.lock`).
- **`ruff`:** Rust-based linter (`ruff check`) and formatter (`ruff format`) that replaces `flake8`, `black`, and `isort` to enforce PEP-8 and catch bugs early.
- **Setup Commands (Windows PowerShell):**
  ```powershell
  powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
  uv tool install ruff
  ```

### Python Gotchas (Observed Today)
- `input()` always returns a `str`—numeric inputs must be cast explicitly before math operations.
- `0.1 + 0.2` evaluates to `0.30000000000000004` due to IEEE 754 binary floating-point representation.

---

## Files

- `01_types_and_io.py` — Practice script covering core data types, type casting, floating-point precision, `input()`, and f-strings.

---

## How to Run & Verify

```powershell
# Run script
python phase-01-python-foundations\week-01-basics\day-01-setup-and-types\01_types_and_io.py

# Lint & format check
ruff check phase-01-python-foundations\week-01-basics\day-01-setup-and-types\01_types_and_io.py
ruff format --check phase-01-python-foundations\week-01-basics\day-01-setup-and-types\01_types_and_io.py
```