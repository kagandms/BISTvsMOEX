# Agent Instructions — BIST vs. MOEX Analyzer

## Environment & Dependencies
- Python 3.13 (`pyproject.toml`, `requirements.txt`, `requirements-dev.txt`), Streamlit + Plotly trilingual dashboard (EN/TR/RU) using Yahoo Finance (BIST) and MOEX ISS API (MOEX).
- Default branch: `главно`.
- Install: `pip install -r requirements-dev.txt`

## Commands
| Task | Command |
|------|---------|
| Run single test file | `pytest tests/<file>.py -q` |
| Run full offline tests (CI default) | `pytest tests --tb=short -q` |
| Run live-provider tests | `pytest tests -m live -q` |
| Lint (Ruff) | `ruff check .` |
| Typecheck (MyPy) | `mypy app.py src` |
| Dependency security audit | `pip-audit -r requirements.txt` |

## External References
| Need | File |
|------|------|
| Overview & data sources | `README.md` |
| Asset & market configuration | `config.yaml` |
| CI quality pipeline | `.github/workflows/ci.yml` |

## Key Conventions & Invariants
- Enforce **fail-closed** financial analytics: hide unsafe or incomplete cross-market comparisons rather than displaying misleading returns, FX conversions, or correlations.
- Keep `ruff check .`, `mypy app.py src` (`disallow_untyped_defs = true`), and `pytest tests --tb=short -q` passing before committing (CI runs all three plus `pip-audit`).
- Offline tests exclude `@pytest.mark.live` by default (`pyproject.toml`); do not add unmocked network calls to default unit tests.
- Never commit `.env` files, Sentry DSNs, or credentials (`.env.example` only); preserve EN/TR/RU UI copy parity.
