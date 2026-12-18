---
date: 2026-12-17
author: Neil Howell
domain: test-automation
jira: QE-7657
research: .context/domains/test-automation/research/2026-12-17-flaky-empty-project-500.md
status: complete
phases: 3
---

# QE-7657: `/<db>/flaky` Returns 500 on an Empty Project — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan phase by phase. Steps use checkbox (`- [ ]`) syntax for tracking.

## Overview
Add an empty-result guard to `flaky()` so that a project with no executions renders `flaky.html` with an empty table and a 200 status instead of a 500. Remove the now-unused strict-xfail scaffolding (`KNOWN_BUGS`, `EMPTY_PROJECT_BUG`, the xfail branch). This turns the existing smoke test into the regression test. Update the README.

---

## Current State Analysis

*(Full details in the research artifact.)*

- `flaky` (`robotframework_historic/app.py:396-418`) calls `fetchall()` on the "oldest of last five" query. On an empty `TB_EXECUTION` the result is `()`. Line 404 then indexes `last_five[0][0]`, which raises `IndexError` and returns a 500.
- The `COUNT` query (`:402-403`) always returns one row, so it does not fail.
- `flaky.html:88-132` loops over `data`, so an empty list renders an empty table body. The header links (`:80-84`) render `{{build1..5}}` and are blank when the values are omitted.
- `tests/test_smoke.py:36-39`: `KNOWN_BUGS = {("empty_project", "flaky"): "QE-7657"}` is applied as strict xfail in `project_page_params` (`:47-61`). It is the last entry, so removing it leaves `KNOWN_BUGS` and `EMPTY_PROJECT_BUG` unused.
- `README.md:126` expects `65 passed, 1 xfailed`. `README.md:140` names QE-7657 as a known bug.
- `version.py` is `0.3.1` (QE-7656 release).
- The route is public (it has no role guard). Access control does not change.

---

## Desired End State

- `GET /empty_project/flaky` returns 200, the body contains no `Traceback`, and the table body is empty.
- `test_project_page_200[empty_project-flaky]` is a normal passing test, and `tests/test_smoke.py` has no xfail scaffolding.
- `flaky` pages for populated projects behave as before.
- The full suite summary changes from `65 passed, 1 xfailed` to `66 passed`.
- `0.3.2` runs in production (`legion-historic`), and the post-release smoke check passes.

---

## What We're NOT Doing

- No template change and no "no data" message. On an empty project the build header links render as `./tmetrics/`, which links to the latest-execution page (decided in research).
- No change to the query shape and no SQL parameterization.
- No change to the `build1..5` derivation from `COUNT` for populated projects.
- No new test file. The existing parametrized smoke test covers the fix.

---

## Implementation Approach

**Approaches considered:**
1. **`if not last_five:` early return after `fetchall()` (chosen, approved 2026-12-17).** This mirrors the QE-7656 `tmetrics` guard and is the smallest change.
2. `COALESCE`/`MIN` in SQL so the `>=` query returns zero rows. It changes the query shape and would render `0`/`-1` build IDs. Rejected.
3. The guard plus DB-API parameters. This adds scope beyond the ticket. Rejected.

---

## Phase 1: Guard `flaky` and Remove the xfail Scaffolding

### Changes Required

**File:** `tests/test_smoke.py`
- [x] Delete `EMPTY_PROJECT_BUG` and `KNOWN_BUGS` (`:36-39`).
- [x] In `project_page_params`, drop the `marks` expression and yield `pytest.param(db, path, id=f"{db}-{path}")`. Keep `DASHBOARD_REDIRECTS` and its skip.

**File:** `robotframework_historic/app.py` — `flaky(db)`
- [x] Immediately after `last_five = cursor.fetchall()`, return `render_template('flaky.html', data=[], db_name=db)` when `not last_five`. Leave the rest of the function unchanged.

### Steps
- [x] Start the DB: `docker compose up -d db`
- [x] Edit `tests/test_smoke.py` first (red), then run:
  `docker compose --profile test run --rm tests pytest "tests/test_smoke.py::test_project_page_200[empty_project-flaky]" -v`
  Expected: **FAILED** with status 500.
- [x] Add the guard in `flaky`, then rerun the same command.
  Expected: **PASSED**.
- [x] Commit: `fix(QE-7657): render empty flaky report when project has no executions`

### Success Criteria

#### Automated Verification
- [x] `docker compose --profile test run --rm tests pytest tests/test_smoke.py -v` reports every param as passed, including all three `*-flaky` params, with 0 xfailed.

#### Manual Verification
- [x] `docker compose build rfhistoric && docker compose up -d rfhistoric`, then without logging in:
  `(Invoke-WebRequest http://localhost:5001/empty_project/flaky).StatusCode` returns `200`.
- [x] In a browser, `http://localhost:5001/empty_project/flaky` shows the page with an empty table and no error.
- [x] `http://localhost:5001/rf_full_data/flaky` still lists tests with five build columns, and the header links point to the `tmetrics/<id>` pages.
- [x] Tear down: `docker compose --profile test down -v`; confirm `docker compose ps -a` is empty.

---

## Phase 2: Docs and Full Regression

### Changes Required

**File:** `README.md`
- [x] Test-run step 2 (`:126`): change the expected summary to `66 passed`.
- [x] `:140`: delete the sentence "One known app bug is tracked as strict `xfail`: QE-7657 …" and keep the rest of the paragraph.

### Steps
- [x] `docker compose up -d db`, then run the full suite: `docker compose --profile test run --rm tests`
  Expected: `66 passed`, exit 0.
- [x] Tear down: `docker compose --profile test down -v`; confirm `docker compose ps -a` is empty.
- [x] Commit: `docs(QE-7657): remove README known-bug note`

### Success Criteria
- [x] The README has no mention of QE-7657 or `xfail`, and the expected count matches the actual run.
- [x] The PR `build-and-smoke` check (`.github/workflows/pr-build.yml` "Run pytest" step) passes.

---

## Phase 3: Production Release (AKS)

Follow `docs/RELEASE.md`. Production is AKS context `Legion-a6d6a7a`, namespace `legion-historic`, deployment `rfhistoric-depl`, container `rfhistoric-app`. It tracks `rfhistoric:latest` with `imagePullPolicy: Always`. There is no DB migration.

### Changes Required

**File:** `version.py`
- [x] `VERSION = "0.3.1"` → `"0.3.2"`. Commit it in the same PR: `chore(QE-7657): bump version to 0.3.2`. Without the bump, the publish overwrites `:0.3.1`, which is the rollback target.

### Steps
- [x] Merge the PR to `master` after `build-and-smoke` passes. Confirm that `Build and Publish Docker Image` pushes `:latest` and `:0.3.2` to ProGet.
- [x] Record the running digest (rollback target):
  `kubectl --context Legion-a6d6a7a -n legion-historic get pod -l app=rfhistoric-app -o jsonpath="{.items[*].status.containerStatuses[*].imageID}"`
- [x] `kubectl --context Legion-a6d6a7a -n legion-historic rollout restart deploy/rfhistoric-depl`
- [x] `kubectl --context Legion-a6d6a7a -n legion-historic rollout status deploy/rfhistoric-depl` → expect `successfully rolled out`.
- [x] Run the standard post-release smoke check in `docs/RELEASE.md`: `/`, dashboard, metrics and compare return 200, unauthenticated `edelete` returns 403, and there is no `Traceback` in the newest pod.
- [x] QE-7657 check: `/<project db>/flaky` returns 200 for a real project with executions. If production has a registered project with no executions, `/<that db>/flaky` also returns 200 with an empty table. Otherwise the Phase 1 local check is the evidence.
- [x] Publish the Release Drafter draft as `v0.3.2` and mark it Latest.

### Success Criteria
- [x] The newest pod runs the new digest, and every smoke probe returns the expected status.
- [x] There is no `Traceback` in the newest pod log after the flaky probes.

### Rollback
- `kubectl --context Legion-a6d6a7a -n legion-historic set image deploy/rfhistoric-depl rfhistoric-app=proget.accruentsystems.com/qe_docker/library/rfhistoric:0.3.1` (or `@sha256:<recorded digest>`), then rerun the smoke check. After a fixed release, set the image back to `:latest`.

---

## Local Cleanup
- Every phase that starts containers ends with `docker compose --profile test down -v`; leave no `qe-7657-*` containers, networks, or volumes behind.

## Testing Strategy
- Regression: `test_project_page_200[empty_project-flaky]` asserts 200 and no `Traceback`.
- Non-regression: `rf_full_data-flaky`, `roomba_sync_data-flaky`, and the rest of the smoke suite.
- Access: the route is public, so the unauthenticated check is the manual 200 check above. Viewer and lead access are unchanged.

## Review Focus
1. **Empty project:** returns 200 with an empty table. Covered by the smoke test.
2. **Populated project with fewer than five executions** (`roomba_sync_data`): `last_five` is non-empty, so the existing path runs. Covered by `roomba_sync_data-flaky`.
3. **Populated project:** build columns and rows are unchanged. Covered by `rf_full_data-flaky` and the manual check.
4. **Scaffolding removal:** `project_page_params` still skips the redirect dashboards, and the param count stays the same (`66` total).
5. **Empty-project header links:** `./tmetrics/` resolves to `tmetrics`, which returns 200 on an empty project since QE-7656. Checked manually.

## Risks
- **Executions without tests:** a project with `TB_EXECUTION` rows but no `TB_TEST` rows renders an empty table, which is the existing behavior.
- **The README count may drift** if other tests land first. Use the actual Phase 2 summary.
- **Low blast radius:** one early-return branch in one public, read-only route.

## External Dependencies
- Docker / docker compose with the `db` seed from `docker/init.sql`. No venv or host Python is used.
- GHA `Build and Publish Docker Image` → ProGet `qe_docker/library/rfhistoric`.
- `kubectl` access to context `Legion-a6d6a7a` / namespace `legion-historic`.

## References
- Research: `.context/domains/test-automation/research/2026-12-17-flaky-empty-project-500.md`
- Sibling fix: QE-7656, `.context/domains/test-automation/plans/archive/2026-12-17-tmetrics-empty-project-500.md`
- Origin suite: QE-7619, `.context/domains/test-automation/plans/archive/2026-11-16-pytest-route-access-delete-coverage.md`
