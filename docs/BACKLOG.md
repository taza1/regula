# Engineering & Product Backlog Review (2026-12-27)

- **Repository:** `taza1/regula` (default branch: `master`)
- **Latest commit reviewed:** `master` after PR #15 (`docs/ENHANCEMENTS-2026-12-08.md`), PR #14 (`docs/AUDIT-2026-12-08.md`), PR #13 (`AGENTS.md` / `CLAUDE.md`), and PR #12 (`FUT-020/060/080`)
- **Cross-referenced existing backlogs (not duplicated here):**
  - [`research_system/TODO.md`](../research_system/TODO.md) (`FUT-010`–`FUT-080` roadmap & Azure tasks)
  - [`research_system/docs/HARDENING_BACKLOG.md`](../research_system/docs/HARDENING_BACKLOG.md) (`HARD-001`–`HARD-006`)
  - [`docs/ENHANCEMENTS-2026-12-08.md`](./ENHANCEMENTS-2026-12-08.md) (already tracks loopback bind default `research_system/src/config.py:207`, `shell=True` in `research_system/setup.py:17`, PR #6/#10 closure, and splitting `research_system/` from the `fugue/regula` fork)
- **CI runner context:** `gh api repos/taza1/regula/actions/runners` returns **no self-hosted runners**. Both `.github/workflows/main.yml` and `.github/workflows/research-system.yml` target `ubuntu-latest`, which is billing-blocked on `taza1`. Docs-only commits must continue using `[skip ci]`.

> Prioritisation: `P0` (blocker, security, or integrity bug), `P1` (high-leverage reliability/CI/governance), `P2` (polish, DX, hygiene). Effort: `S` (`< 1 day`, Quick Wins `< 1 hour`), `M` (`1–3 days`), `L` (`> 3 days`).

---

## Actions (Immediate Follow-Ups & Bugs)

### ACT-01 — Close conflicting Open PR #16 (`docs: add repo-specific AGENTS.md [skip ci]`)
- **Priority:** `P0` · **Effort:** `S`
- **Targets:** GitHub PR #16 (`head: docs/add-agents-md`, `base: master`), `AGENTS.md`
- **Finding:** PR #16 is `OPEN` and **`CONFLICTING`** because PR #13 (`docs: add AI agent guides for Antigravity and Claude Code`) already merged canonical `AGENTS.md` and `CLAUDE.md` into `master`.
- **Acceptance criteria:**
  - Compare PR #16's 29 added lines against current `AGENTS.md` to confirm nothing unique (e.g. a command or guardrail) is lost.
  - Close PR #16 with a comment referencing PR #13 and delete branch `docs/add-agents-md`.

### ACT-02 — Unblock CI billing failures & add path filters to `.github/workflows/main.yml`
- **Priority:** `P0` · **Effort:** `S`
- **Targets:** `.github/workflows/main.yml`, `.github/workflows/research-system.yml`
- **Finding:**
  - Both workflows run on `ubuntu-latest` with zero self-hosted runners registered on `taza1/regula`.
  - `.github/workflows/main.yml` triggers on **every** `push` with no `paths:` filter (running OPA tests even on docs-only or `research_system/` changes), has no `pull_request` trigger or `permissions:` block, uses floating `actions/checkout@master`, and uses legacy `jaspervdj-luminal/opa-test-action@v0.0.1`.
  - `.github/workflows/research-system.yml` generates `test-results/python.xml` (`--junitxml=test-results/python.xml`) but never uploads it as an artifact, and uses unpinned tag refs (`actions/checkout@v4`, `setup-python@v5`, `setup-node@v4`).
- **Acceptance criteria:**
  - Add `paths:` filters to `.github/workflows/main.yml` (`bin/**`, `conftest/**`, `examples/**`, `lib/**`, `rules/**`, `tests/**`, `scripts/**`, `.github/workflows/main.yml`), add `permissions: { contents: read }`, and add `pull_request`.
  - Either register/attach the `hp` self-hosted Linux runner to `taza1/regula` and switch `runs-on:` to `[self-hosted, linux, x64, hp]`, or gate hosted-runner jobs behind `workflow_dispatch` until runner billing is enabled.
  - Pin all GitHub Actions references to full 40-char commit SHAs (replacing `@master`).
  - Upload `research_system/test-results/python.xml` via `actions/upload-artifact` (`if: always()`).

### ACT-03 — Make `GovernanceService.revoke_evidence` atomic and remove the 1,000-release scan cap
- **Priority:** `P0` · **Effort:** `S`
- **Targets:** `research_system/src/governance.py` (`revoke_evidence`, lines 62–92), `research_system/tests/test_report_governance.py`
- **Finding:** Unlike `withdraw()` (which wraps role verification, state update, `append_audit`, and outbox insert in one `BEGIN IMMEDIATE` transaction), `revoke_evidence()` performs:
  1. Role check in a connection that immediately closes;
  2. `self.store.get(...)` and `self.store.put(...)` outside that transaction;
  3. `self.store.list("release", tenant_id, project_id, limit=1000)` — silently omitting any affected release past item 1,000;
  4. `record_audit(...)` in a separate transaction. A crash between step 2 and step 4 leaves revoked evidence with no `evidence.revoked` audit record.
- **Acceptance criteria:**
  - Wrap role check, evidence update, FTS sync, affected-release lookup, and `append_audit` inside a single SQLite `BEGIN IMMEDIATE` transaction (or explicitly fail closed if any step fails).
  - Paginate through **all** non-withdrawn releases instead of stopping at `limit=1000`.
  - Add tests in `research_system/tests/test_report_governance.py` proving rollback on audit failure and scanning beyond a page boundary.

### ACT-04 — Verify `approval["approved_bundle_digest"]` in `GovernanceService.provenance`
- **Priority:** `P1` · **Effort:** `S`
- **Targets:** `research_system/src/governance.py` (`provenance`, lines 94–127), `research_system/tests/test_report_governance.py`
- **Finding:** `provenance()` checks `digest(bundle) != artifact["bundle_digest"]` and `artifact["bundle_digest"] != release.get("bundle_digest")`, but never verifies `approval.get("approved_bundle_digest") == artifact["bundle_digest"]`. A tampered or mismatched embedded `approval` record would pass silently.
- **Acceptance criteria:**
  - Fail closed (`raise ValueError("Release artifact failed its integrity check.")`) when `approval.get("approved_bundle_digest") != artifact["bundle_digest"]`.
  - Add a tamper test mutating `approval["approved_bundle_digest"]` in `test_report_governance.py`.

### ACT-05 — Reject `NaN`/`Inf` vectors and dimension mismatches in `embeddings.py`
- **Priority:** `P1` · **Effort:** `S`
- **Targets:** `research_system/src/embeddings.py` (`ModelEndpointEmbedder.embed`, `cosine`), `research_system/tests/test_vector_retrieval.py`
- **Finding:** PR #12 introduced `ModelEndpointEmbedder` (`FUT-020`), which validates vector length (`len(v) != self.dimensions`) but does not reject non-finite floats (`NaN`, `Inf`). A malformed endpoint response poisons stored `evidence_vectors` and corrupts cosine ranking; meanwhile `cosine()` silently returns `0.0` on length mismatch instead of surfacing an integrity error.
- **Acceptance criteria:**
  - In `ModelEndpointEmbedder.embed()`, assert `all(isinstance(x, (int, float)) and not isinstance(x, bool) and math.isfinite(x) for x in v)` for every returned vector, raising `EmbeddingError` otherwise (so retrieval cleanly falls back to keyword with `degraded_reason`).
  - Add unit tests covering `NaN`, `Inf`, and boolean elements in `test_vector_retrieval.py`.

### ACT-06 — Fix scholarly abbreviation & signed-number blind spots in `DeterministicVerifier`
- **Priority:** `P1` · **Effort:** `S`
- **Targets:** `research_system/src/verification.py` (`_sentences`, `_NEGATION`, `_NUMBER`, lines 43–141), `research_system/tests/test_independent_verification.py`
- **Finding:** PR #12's `DeterministicVerifier` (`FUT-060`) has three concrete false-positive / false-negative hazards:
  1. `_sentences()` splits on `r"(?<=[.!?])\s+"`, breaking mid-sentence on `et al.`, `e.g.`, `i.e.`, `Fig.`, `Dr.`, and `p.`.
  2. `_NUMBER` (`r"\d+(?:[.,]\d+)?"`) strips leading minus signs, so a claim saying `"-5%"` matches a passage containing `"+5%"` (zero `numeric_mismatch`).
  3. `_NEGATION` (`\bno\b`) can match numbering like `"no. 4"`, causing spurious `negation_conflict` flags.
- **Acceptance criteria:**
  - Guard sentence splitting against common scholarly abbreviations (or test full-passage sliding window).
  - Preserve sign in `_NUMBER` (`r"(?<![A-Za-z0-9])[-+]?\d+(?:[.,]\d+)?"`) and prevent `\bno\b` from matching `no.\s*\d+`.
  - Add regression cases in `tests/test_independent_verification.py` for `et al.`, `e.g.`, signed percentage flips (`-5%` vs `+5%`), and `"Table no. 2"`.

---

## Enhancements (High-Leverage Architecture, UX & Governance)

### ENH-01 — Record ADRs to unblock `FUT-020`, `FUT-060`, and `FUT-080` acceptance criteria
- **Priority:** `P1` · **Effort:** `M`
- **Targets:** `research_system/docs/adr/` (new), `research_system/docs/RETRIEVAL_VECTORS.md`, `research_system/docs/INDEPENDENT_VERIFICATION.md`, `research_system/docs/REPORT_GOVERNANCE.md`
- **Rationale:** PR #12 explicitly landed offline, default-off mechanisms while leaving all three tasks unticked in `TODO.md` pending architecture decisions:
  - Embedding provider & evidence data-handling boundary (`FUT-020`);
  - Definition of verifier independence & held-out evaluation threshold (`FUT-060`);
  - Policy owners, run-creator tracking (`researcher != approver`), and retention periods (`FUT-080`).
- **Acceptance criteria:** Three short, dated ADRs capture the chosen option, rejected alternatives, cost/privacy trade-offs, and exact threshold before flipping any default flag on.

### ENH-02 — Pin `retrieval_config` on each run record and store vector freshness metadata
- **Priority:** `P1` · **Effort:** `M`
- **Targets:** `research_system/src/embeddings.py`, `research_system/src/services.py`, `research_system/src/governance.py`, `research_system/tests/test_vector_retrieval.py`
- **Rationale:** PR #12 noted "run pinning of retrieval config" as an open item. Without recording which `embedding_provider`, `model_id`, `dimensions`, and `retrieval_mode` produced a run's shortlist, reproducing a release months later via `GovernanceService.provenance()` cannot guarantee identical candidate ranking.
- **Acceptance criteria:**
  - Runs persist an immutable `retrieval_config` snapshot at execution time.
  - `provenance()` includes `retrieval_config` and flags stale/missing vector fallback (`degraded_reason`) when `hybrid`/`semantic` was requested.

### ENH-03 — Add a unified `run-creator` attribution check so authors cannot self-approve
- **Priority:** `P1` · **Effort:** `M`
- **Targets:** `research_system/src/local_store.py`, `research_system/src/publication.py`, `research_system/src/governance.py`, `research_system/tests/test_report_governance.py`
- **Rationale:** `PR #12` explicitly flagged that "researcher cannot approve own run" requires persisting the run creator. `release_readiness()` already checks `separate_publisher` and `separate_adjudicator`, leaving the author-vs-approver separation unverified.
- **Acceptance criteria:**
  - Run creation records immutable `created_by` identity.
  - Approval refuses `approver_id == run.created_by` when `REQUIRE_SEPARATE_APPROVER` (or strict governance preset) is enabled, covered by tests.
  - `release_readiness()` includes a `separate_approver_from_creator` item.

### ENH-04 — Add paired live evaluation harness comparing `DeterministicVerifier` vs `ModelVerifier`
- **Priority:** `P2` · **Effort:** `M`
- **Targets:** `research_system/scripts/run_quality_evals.py`, `research_system/evals/model_cases.json`, `research_system/docs/INDEPENDENT_VERIFICATION.md`
- **Rationale:** `PR #12` showed the deterministic verifier alone catches 4/7 repo cases (missing selection-bias, stale-evidence, conflicting-results). An opt-in, cost-guarded comparison script outputting a side-by-side confusion matrix makes promoting a second model verifier evidence-based.
- **Acceptance criteria:** Script runs offline on mock by default, refuses live model calls without an explicit opt-in flag, writes a redacted JSON report (no raw source text), and reports per-case delta between deterministic, model, and combined (`both`) modes.

---

## Quick Wins (`< 1 hour`, High Payoff)

### QW-01 — Add explicit `PYTHONPATH` and Playwright diagnostics to `research-system.yml`
- **Priority:** `P2` · **Effort:** `S`
- **Targets:** `.github/workflows/research-system.yml`
- **Finding:** `AGENTS.md` instructs running `PYTHONPATH=. pytest -q` from `research_system/`, whereas `.github/workflows/research-system.yml` invokes `python -m pytest tests -q` without `PYTHONPATH=.`. It also leaves Playwright HTML/trace reports uncollected on failure.
- **Acceptance criteria:** Set `PYTHONPATH: .` in job `env:` and upload `test-results/` + Playwright failure artifacts with `if: failure()`.

### QW-02 — Refresh `research_system/TODO.md` header date and cross-link PR #12 + `docs/BACKLOG.md`
- **Priority:** `P2` · **Effort:** `S`
- **Targets:** `research_system/TODO.md`, `research_system/README.md`
- **Finding:** `research_system/TODO.md` still shows `Current status (2026-10-14)` and `71 passed` tests, whereas PR #12 raised the suite to **156 passed** and landed default-off `FUT-020/060/080` scaffolding.
- **Acceptance criteria:** Update the status snapshot note with the current offline test count and note that `FUT-020/060/080` have default-off scaffolding awaiting ADRs; link `docs/BACKLOG.md` from `research_system/TODO.md`.

### QW-03 — Document the `approval` manifest digest break in `CHANGELOG.md`
- **Priority:** `P2` · **Effort:** `S`
- **Targets:** `CHANGELOG.md`
- **Finding:** PR #12 changed the approval digest to include `manifest`, meaning approvals created prior to PR #12 no longer match. Surfacing this clearly in `CHANGELOG.md` prevents confusing `409`/integrity mismatches on upgraded local SQLite DBs.
- **Acceptance criteria:** Add a dated `2026-11-04` / PR #12 entry noting the approval-digest format change and `ENABLE_REPORT_RELEASE=false` default.

### QW-04 — Add `research_system/test-results/` and `playwright-report/` check to `.gitignore`
- **Priority:** `P2` · **Effort:** `S`
- **Targets:** `research_system/.gitignore`
- **Rationale:** Running the CI pytest command (`--junitxml=test-results/python.xml`) or Playwright locally can leave untracked XML/HTML artifacts if not ignored.
- **Acceptance criteria:** Confirm/add `test-results/`, `playwright-report/`, and `blob-report/` entries in `research_system/.gitignore`.

### QW-05 — Track open `ENHANCEMENTS-2026-12-08` fixes in one checkable ticket list
- **Priority:** `P2` · **Effort:** `S`
- **Targets:** `docs/ENHANCEMENTS-2026-12-08.md`, `research_system/src/config.py`, `research_system/setup.py`
- **Finding:** Verified on 2026-12-27 that both `research_system/src/config.py:207` (`host: str = Field(default="0.0.0.0")`) and `research_system/setup.py:17` (`subprocess.run(cmd, shell=True)`) remain unfixed on `master`.
- **Acceptance criteria:** Land both small fixes (loopback `127.0.0.1` default + list-based `subprocess.run`) in one follow-up PR with tests, referencing `docs/ENHANCEMENTS-2026-12-08.md`.
