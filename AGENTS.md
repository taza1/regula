# AGENTS.md — Regula & Research System (`taza1/regula`)

Fork of `fugue/regula` (OPA/Rego IaC compliance engine) with a custom Python/Playwright `research_system/` app added on top.

> **Git remote note:** Default branch is `master`. Because this is a fork of `fugue/regula`, always target `taza1/regula` (`gh pr create -R taza1/regula` / `origin`) and never open PRs against `fugue/regula` unless explicitly requested.

## Commands

### `research_system/` (Primary Active App)
Run from `research_system/` with `MODEL_PROVIDER=mock SOURCE_CONNECTOR=local LOCAL_DB_PATH=data/ci.db`:
- **Python tests:** `python3 -m pytest tests -q`
- **Local server:** `python3 -m uvicorn src.main:app --host 127.0.0.1 --port 8012` (health: `GET /health`)
- **Playwright E2E:** `RESEARCH_BASE_URL=http://127.0.0.1:8012 npm run test:e2e`

### Core Regula (Upstream IaC Rules)
- `.github/workflows/main.yml` covers upstream Rego/OPA rule tests (`rules/`, `lib/`, `tests/`).

## Architecture Map

- `research_system/` — FastAPI + Playwright research application, `tests/`, `requirements.txt`, `package.json`.
- `.github/workflows/research-system.yml` — Automated pytest + uvicorn + Playwright E2E CI for `research_system/**`.
- `rules/`, `lib/`, `conftest/`, `examples/`, `tests/` — Upstream Regula OPA/Rego rules and fixtures.
- `docs/` — Audits and enhancement notes.

## Guardrails

- **Bind localhost by default:** Keep local dev/test servers bound to `127.0.0.1` (not `0.0.0.0`).
- **Isolate fork changes:** Keep custom app work inside `research_system/` and `docs/` to avoid merge conflicts with upstream Regula directories.
- **Run tests in mock/local mode:** Use `MODEL_PROVIDER=mock` and `SOURCE_CONNECTOR=local` for deterministic CI and local tests without live API calls.
