# project-template

A boring-but-correct starter for any Python 3.11+ project. The point is to
inherit a green gate (lint + type + test) and a sane Makefile on day 1, so
the first commit you write to *your* project is already covered by CI.

## What's in the box

| Piece | Purpose |
|---|---|
| `pyproject.toml` | hatchling backend, ruff + mypy + pytest config (strict), placeholders for project name/slug/description/author |
| `Makefile` | `make dev`, `make check` (lint + type + test), `make fmt`, `make cov`, `make clean`, … |
| `.github/workflows/ci.yml` | matrix on Python 3.11 / 3.12 / 3.13, ruff + mypy --strict + pytest |
| `.gitignore`, `.gitattributes`, `.editorconfig` | normalized line endings, sane indent rules, common Python artifacts ignored |
| `src/sample/` | one-function demo package — renamed to your slug by `scripts/init.py` |
| `tests/` | `conftest.py` + a parameterized test that already passes |
| `CHARTER.md` | five-rule discipline this template assumes you keep |
| `scripts/init.py` | one-shot placeholder substitution + package rename + git history reset |

No FastAPI, pydantic, Docker, or other domain-specific stuff. That's
T2 (`project-template-aine`, AI runtime) and T3 (`whatsapp-sales-saas-template`,
WhatsApp sales SaaS) territory.

## Usage

```bash
# 1. Snapshot the template into a new directory (no git history, no upstream)
npx degit fmonfasani/project-template my-project
cd my-project

# 2. Fill placeholders, rename src/sample/, reset git history
python scripts/init.py
# (or: make init)

# 3. Install dev deps + run the full gate
make dev
make check
```

After `make check` is green, commit and push:

```bash
git add -A
git commit -m "chore: bootstrap from project-template"
git remote add origin git@github.com:you/my-project.git
git push -u origin main
```

## Day-to-day

```bash
make fmt      # ruff format + ruff --fix
make lint     # ruff check + ruff format --check (no autofix)
make type     # mypy src tests
make test     # pytest
make cov      # pytest + coverage report
make check    # lint + type + test (this is what CI runs)
make clean    # nuke caches and build artifacts
```

## Why these specific choices

- **Hatchling** as the build backend: PEP 517, zero config, recommended by PyPA.
- **Ruff** for linting + formatting (one tool, fast, replaces flake8/black/isort).
- **mypy --strict from day 1**: tightening later is harder than starting strict.
- **`src/` layout**: forces you to install the package to import it, so tests
  catch packaging mistakes immediately.
- **Three-Python matrix in CI**: a stdlib change in a future point release
  shouldn't quietly break your project — you find out the same day.

## What this template intentionally does *not* include

- No Docker / docker-compose. T1 is library-friendly; deploy concerns go in T2/T3.
- No web framework (FastAPI/Starlette/Django). Add as an optional extra in
  `[project.optional-dependencies]` if you need one.
- No DB / migrations. Same reason.
- No async runtime. Add `pytest-asyncio` + `asyncio_mode = "auto"` to
  `pyproject.toml` only when your code actually uses async.

## License

MIT (the template itself). The license of any project you generate from
the template is whatever you put in `scripts/init.py` — defaults to MIT.
