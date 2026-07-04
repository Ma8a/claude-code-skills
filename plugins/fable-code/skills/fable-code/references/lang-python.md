# Python playbook

## Golden rules

- Write EAFP (try/except), not LBYL (check-then-do) — it's the idiom and it's race-free.
- Type-hint public functions; run a type checker. Hints without a checker are decoration.
- A context manager (`with`) for every resource. Never hand-manage open/close.
- Catch the specific exception. `except Exception: pass` is how bugs go silent.
- Verify APIs and the project's Python version before using a shiny feature.

## 1. Idioms and style

PEP 8: `snake_case` for functions/variables, `PascalCase` for classes, `UPPER_SNAKE` for constants. Iterate directly (`for x in items`), never `for i in range(len(items))`; use `enumerate` when you need the index, `zip` for parallel sequences. Prefer comprehensions over `map`/`filter`+`lambda`, but a loop beats an unreadable nested comprehension. Use `pathlib.Path`, not `os.path` string surgery. Unpack (`a, b = pair`). Reach for the stdlib: `dataclasses`, `enum`, `collections` (`defaultdict`, `Counter`, `deque`), `itertools`, `functools`. Works but don't: `l == []` to test emptiness (use `if not l`), `type(x) == T` (use `isinstance`), wildcard `from m import *`.

## 2. Toolchain

The 2026 default stack is Astral's: **uv** (packaging, venv, lockfile — `uv sync`, `uv add`, `uv run`), **ruff** (lint + format, `ruff check --fix .` and `ruff format .`), plus a type checker (**mypy** established; **ty** emerging). **pytest** for tests. Config lives in `pyproject.toml`. Verify in one line: `uv run ruff check . && uv run mypy . && uv run pytest`. Older projects use pip + venv + `requirements.txt`, or Poetry — match what the repo uses; don't impose uv on a Poetry repo.

## 3. Error handling

Exceptions, not error codes. Catch the narrowest type that makes sense. Preserve the chain: `raise NewError("context") from err`. Clean up with `with` or `finally`, never a bare `except`. Never `except: pass` or `except Exception: pass` silently — log or re-raise. Don't use exceptions for normal control flow across large distances. Custom exceptions subclass a project base class.

## 4. Footguns

- **Mutable default arg**: `def f(x, acc=[])` — the list is created once and shared across calls. Use `acc=None` then `acc = acc if acc is not None else []`. Not `acc = acc or []` — that quietly discards a caller's legitimately-empty list (the same truthiness trap as below).
- **Late binding in closures**: `[lambda: i for i in range(3)]` all return 2. Bind with `lambda i=i: i`.
- **`is` vs `==`**: `is` compares identity. `x is None` yes; `x is 1000` is a bug (works for small cached ints, fails above 256).
- **Shared reference**: `a = b = []` — one list, two names. Same for copying: `b = a` doesn't copy; use `list(a)` / `copy.deepcopy` for nested.
- **Mutating while iterating** a list/dict raises or skips elements. Iterate a copy or build a new one.
- **`==` with floats**: `0.1 + 0.2 != 0.3`. Use `math.isclose`.
- **The GIL**: threads don't parallelize CPU-bound work; use `multiprocessing` or subinterpreters for CPU, threads/async for I/O.
- **Generators are one-shot**: iterating twice yields nothing the second time.
- **`assert` for validation**: stripped under `python -O`. Never guard security or input with `assert`.
- **Circular imports**: restructure or import inside the function.
- **Truthiness surprises**: `0`, `""`, `[]`, `None` are all falsy — `if not count` fires on a legit `0`.

## 5. Testing

pytest: plain `assert` (it rewrites for rich failure output), no `unittest` boilerplate. `@pytest.fixture` for setup, `@pytest.mark.parametrize` for table-driven cases, `tmp_path` for filesystem, `monkeypatch` for env/attrs, `pytest.raises(ValueError)` for failure paths. Keep tests in `tests/`, name `test_*.py`. Run a subset with `-k`. Mock at your own seam with `unittest.mock` — don't mock deep into libraries.

## 6. Security

`pickle`/`marshal`/`shelve` on untrusted data = arbitrary code execution — use JSON. `yaml.safe_load`, never `yaml.load`. No `eval`/`exec` on external input. `subprocess` with an args list, never `shell=True` with interpolated input. Parameterize SQL (`cur.execute("... WHERE id=%s", (id,))`) — never f-string it. Run `pip-audit`. Don't put secrets in code; read from env.

## 7. Versions

Check the project's target (`pyproject.toml` `requires-python`, the venv's `python --version`) before using new syntax. Milestones that break or gate: **2 vs 3** (print function, true division, str/bytes) — never write 2; **3.6** f-strings; **3.7** dataclasses, ordered dicts guaranteed; **3.8** walrus `:=`; **3.10** structural `match`, `X | Y` unions; **3.11** `tomllib`, exception groups; **3.12** type-param syntax; **3.14** t-strings, deferred annotation evaluation. Using a 3.12 feature on a 3.9 target fails at import — confirm first.

## 8. Pre-handoff checklist

- [ ] `ruff check` and `ruff format` clean
- [ ] Type checker passes on changed code
- [ ] `pytest` subset run; new behavior and one failure path covered
- [ ] No mutable default args, no bare `except`, no `assert` doing validation
- [ ] Resources under `with`; specific exceptions caught with `from`
- [ ] No `pickle`/`eval`/`shell=True`/string-built SQL on untrusted input
- [ ] Syntax matches the project's Python version
