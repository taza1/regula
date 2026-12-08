# Enhancement Review: regula (`research_system`)

Date: 2026-12-08 · Default branch: `master` · Companion to [AUDIT-2026-12-08.md](./AUDIT-2026-12-08.md)

This document captures repo-specific findings, open-PR verdicts, and structural improvements for `taza1/regula` (specifically the bundled `research_system/`).

## Audit clarifications

- **CI already tests `research_system/`.** `.github/workflows/research-system.yml` already runs `pytest` and Playwright on `pull_request` with an explicit `permissions:` block. The audit's note about missing `pull_request` triggers and Python tests applies only to the upstream OPA workflow (`.github/workflows/main.yml`).

## Fix first

1. **Default the API bind host to loopback.** `research_system/src/config.py:207` defaults the API host to `0.0.0.0`, exposing the local server on the LAN when started on a laptop. Change the default to `127.0.0.1` and allow overriding via environment variable for containerised runs.
2. **Avoid `shell=True` in `research_system/setup.py:17`.** Switch the helper to list-based `subprocess.run([...])` calls.

## Open pull requests

- **PR #6 (`Document remaining research delivery tasks`, opened 2026-09-27):** Superseded by merged PR #8 and PR #9 (`docs: define future research system delivery tasks`, merged 2026-10-14). Safe to close.
- **PR #10 (`Add FTS5/BM25 retrieval, local review gates, approval/release and background worker`, opened 2026-11-04):** Conflicting and largely superseded by merged PR #11 (blocker adjudication, injection pre-gate, hash-chained audit) and PR #12 (vector retrieval, independent verification, report governance) merged later the same day; `master` already has FTS5 in `local_store.py`/`services.py`, `ReleaseService`, and `audit.py`. Diff for any unique background-worker or test details worth cherry-picking, then close.
- **PR #13 (`docs: add AI agent guides for Antigravity and Claude Code`):** Review and merge (or move alongside `research_system/` if splitting the repo).

## Structural enhancement

- **Separate `research_system/` from the public `fugue/regula` fork.** Roughly 13,000 lines of custom multi-agent research code currently live inside a public fork of `fugue/regula`, which makes upstream syncs awkward and exposes private-style development publicly. If you intend to keep it private (e.g. in `taza1/multi-agent-research...`), extract `research_system/` using `git filter-repo --path research_system` to preserve commit history, and keep this fork focused strictly on Regula/OPA rules.
