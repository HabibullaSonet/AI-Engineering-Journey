# Phase 01 — Python Foundations, Clean Code & Git

Building first-principles fluency in Python, debugging, clean code standards, and disciplined Git workflows without relying on AI autocomplete.

**Duration:** Weeks 01–03 · **Status:** In Progress

---

## Engineering Rules for Phase 01

- **No AI Autocomplete:** All core syntax, logic, OOP structures, and CLI tools are written manually to build strong debugging intuition.
- **Tooling First:** Using `uv` for environment/dependency management and `ruff` for linting and formatting from Day 1.
- **Debugging Discipline:** Reading Python tracebacks carefully and stepping through code with the VS Code Debugger instead of guessing.
- **Git Workflow:** Topic-based daily commits with conventional messages, inspected via `git status`, `git diff`, and `git log --oneline`.

---

## Phase Structure

```text
phase-01-python-foundations/
├── README.md
├── week-01-basics/
│   ├── README.md
│   ├── day-01-setup-and-types/
│   ├── day-02-logic-and-operators/
│   ├── day-03-loops-and-debugging/
│   ├── day-04-text-parsing/
│   └── project/
├── week-02-data-files/
│   ├── README.md
│   ├── day-01-sequences-and-sets/
│   ├── day-02-dicts-and-comprehensions/
│   ├── day-03-functions-and-scope/
│   ├── day-04-exceptions/
│   ├── day-05-files-and-json/
│   └── project/
└── week-03-oop-modularity/
    ├── README.md
    ├── day-01-classes-and-objects/
    ├── day-02-properties-and-dunders/
    ├── day-03-composition-and-polymorphism/
    ├── day-04-modularity-and-imports/
    ├── day-05-pep8-and-testing/
    └── project/
```

---

## Deliverables Overview

| Week | Focus Area | Deliverable | Status |
| :--- | :--- | :--- | :--- |
| **Week 01** | Dev Setup (`uv`, `ruff`), Git/GitHub, Core Logic & Loops | CLI Expense & Text Analyzer | In Progress |
| **Week 02** | Data Structures, Functions, Exceptions, Files & JSON | JSON CLI Task Manager | Pending |
| **Week 03** | OOP, Modularity, PEP-8 & Basic Testing | Multi-file OOP Inventory System | Pending |

---

## Detailed Day-by-Day Breakdown

### Week 01 — Dev Setup, Git/GitHub, Core Logic & Loops
**Deliverable:** `CLI Expense & Text Analyzer`

- [ ] **Day 01 (`day-01-setup-and-types`):** `uv` & `ruff` setup, Variables, Data Types (`int`, `float`, `str`, `bool`, `None`), Type Casting, `input()`/`print()`, f-strings, floating-point precision (`0.1 + 0.2`), and core Git workflow (`status`, `add`, `commit`, `push`).
- [ ] **Day 02 (`day-02-logic-and-operators`):** Arithmetic, comparison, and logical operators (`and`/`or` short-circuiting and return values, `==` vs `is`), Truthy/Falsy evaluation, `if`/`elif`/`else`, and guard clauses.
- [ ] **Day 03 (`day-03-loops-and-debugging`):** `for` and `while` loops, `range()`, `enumerate()`, `break`, `continue`, loop `else`, VS Code Debugger (breakpoints, step-over/step-into, variable inspection), reading Tracebacks, `git diff`, and `git log --oneline`.
- [ ] **Day 04 (`day-04-text-parsing`):** String immutability, indexing & slicing, string methods (`strip`, `split`, `join`, `lower`, `replace`), text normalization, and word/character/sentence counting logic.
- [ ] **Day 05 (`project` — Part 1):** Build the CLI Expense Tracker module (menu loop, expense entry, input validation, running total, average, min/max, category breakdown).
- [ ] **Day 06 (`project` — Part 2):** Integrate the Text Analyzer module, handle edge cases (empty inputs, invalid menu choices, zero expenses), format/lint with `ruff`, and write project documentation.
- [ ] **Day 07 (Review & Sync):** Buffer/revision, clean up code, and mark Week 01 complete in the root `README.md`.

---

### Week 02 — Data Structures, Functions, Exceptions, Files & JSON
**Deliverable:** `JSON CLI Task Manager`

- [ ] **Day 01 (`day-01-sequences-and-sets`):** Lists (`append` vs `extend`, slicing, `sort()` vs `sorted()`), Tuples (immutability, unpacking), Sets (uniqueness, set math, $O(1)$ lookup), and **Mutable vs Immutable** reference behavior (`copy()`).
- [ ] **Day 02 (`day-02-dicts-and-comprehensions`):** Dictionaries (`.get()`, `.items()`, `.setdefault()`, nested dicts), `zip()`, and List/Dict/Set Comprehensions (knowing when to keep loops readable).
- [ ] **Day 03 (`day-03-functions-and-scope`):** Reusable functions, LEGB scope, Type Hints (`list[str]`, `dict[str, Any]`, `| None`), Default Arguments & the **Mutable Default Argument trap** (`def f(x=[]):`), `*args`, and `**kwargs`.
- [ ] **Day 04 (`day-04-exceptions`):** `try`/`except`/`else`/`finally`, catching specific exceptions (avoiding bare `except:`), raising meaningful errors (`ValueError`, `KeyError`), and defensive CLI input handling.
- [ ] **Day 05 (`day-05-files-and-json`):** File I/O with `pathlib.Path`, context managers (`with open`), UTF-8 encoding, `json.load`/`json.dump`, and recovering cleanly from missing or corrupted JSON files.
- [ ] **Day 06 (`project`):** Build the **JSON CLI Task Manager** (`add`, `list`, `complete`, `delete`, `filter`), automatic JSON persistence, exception safety, `ruff` cleanup, and project `README.md`.
- [ ] **Day 07 (Review & Sync):** Buffer/revision, code review, and mark Week 02 complete in the root `README.md`.

---

### Week 03 — Object-Oriented Programming (OOP), Modularity & PEP-8
**Deliverable:** `Multi-file OOP Inventory System`

- [ ] **Day 01 (`day-01-classes-and-objects`):** Classes, instances, `__init__`, `self`, Class vs Instance attributes, and instance/class/static methods.
- [ ] **Day 02 (`day-02-properties-and-dunders`):** Encapsulation conventions, `@property` & setters for domain validation (blocking negative price/stock), Dunder methods (`__str__`, `__repr__`, `__eq__`), and **`@dataclass`**.
- [ ] **Day 03 (`day-03-composition-and-polymorphism`):** Composition over Inheritance, basic Inheritance & `super()`, Duck Typing, and Polymorphism.
- [ ] **Day 04 (`day-04-modularity-and-imports`):** Splitting code across clean modules (`models.py`, `storage.py`, `service.py`, `main.py`), package imports, and `if __name__ == "__main__":`.
- [ ] **Day 05 (`day-05-pep8-and-testing`):** PEP-8 style rules, Docstrings, strict Type Hints, `ruff` linting, and writing basic **`assert`-based verification scripts** to test core business logic.
- [ ] **Day 06 (`project`):** Complete the **Multi-file OOP Inventory System** (CLI + Service + Models + JSON Storage, add/sell/restock/low-stock alerts), edge-case checks, `ruff` polish, and documentation.
- [ ] **Day 07 (Phase 01 Closeout):** Final Phase 01 review, update Phase 01 status to `Completed` and `3 / 22 Weeks` in the root `README.md`.