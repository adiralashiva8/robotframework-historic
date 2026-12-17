---
date: 2026-12-17
author: Neil Howell
domain: test-automation
jira: QE-7656
research: .context/domains/test-automation/research/archive/2026-12-17-tmetrics-empty-project-500.md
status: complete
phases: 3
---

# QE-7656: `/<db>/tmetrics` Returns 500 on an Empty Project — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan phase by phase. Steps use checkbox (`- [x]`) syntax for tracking.

## Overview
Add a `None` guard to `tmetrics()` so that a project with no executions renders `tmetrics.html` with an empty table and a 200 status instead of a 500. Remove the strict-xfail `KNOWN_BUGS` entry, which turns the existing smoke test into the regression test, and update the README known-bug note.

---

## Current State Analysis

*(Full details in the research artifact.)*

- `tmetrics` (`robotframework_historic/app.py:316-332`) runs `SELECT Execution_Id ... LIMIT 1` and then `fetchone()`. On an empty `TB_EXECUTION` this returns `None`. The next query then renders as `WHERE Execution_Id=None`, MySQL raises an OperationalError, and the request fails with a 500.
- `tmetrics.html:89-138` loops over `data` with `{% for item in data %}`. Empty `data` renders an empty table body.
- `tests/test_smoke.py:37-40` `KNOWN_BUGS` maps `("empty_project", "tmetrics")` to `"QE-7656"`. The marker is strict xfail (`:55-58`), so fixing the route without removing the entry turns the test into a failing XPASS.
- `EMPTY_PROJECT_BUG` is still needed for the `("empty_project", "flaky")` / QE-7657 entry.
- `README.md:140` names QE-7656 and QE-7657 as known bugs.
- The route is public (it has no role guard). Access control does not change.

---

## Desired End State

- `GET /empty_project/tmetrics` returns 200, the body contains no `Traceback`, and the table body is empty.
- `tests/test_smoke.py::test_project_page_200[empty_project-tmetrics]` is a normal passing test.
- Pages for populated projects behave as before.
- The full suite summary changes from `64 passed, 2 xfailed` to `65 passed, 1 xfailed`.
- `0.3.1` runs in production (`legion-historic`), and the post-release smoke check passes.

---

## What We're NOT Doing

- No fix for `/<db>/flaky` (QE-7657, tracked separately). Its `KNOWN_BUGS` entry and `EMPTY_PROJECT_BUG` stay.
- No "no data" message and no template change.
- No change to the query shape and no SQL parameterization. Moving the `%` formatting to DB-API parameters is out of scope.
- No change to POST handling and no new POST test.
- No new test file. The existing parametrized smoke test covers the fix.

---

## Implementation Approach

**Approaches considered:**
1. **`None` guard after `fetchone()` (chosen in research, 2026-12-17).** This is the smallest change and leaves the query as it is.
2. A single subquery `WHERE Execution_Id = (SELECT MAX(Execution_Id) FROM TB_EXECUTION)`. It also fixes the 500, but it changes the query shape, which the research ruled out.
3. The guard plus DB-API parameters. This is safer SQL but adds scope beyond the ticket.

---

## Phase 1: Guard `tmetrics` and Remove the xfail

### Changes Required

**File:** `tests/test_smoke.py` — `KNOWN_BUGS`
- [x] Delete the `("empty_project", "tmetrics"): "QE-7656",` line. Keep the `EMPTY_PROJECT_BUG` constant and the QE-7657 entry.

**File:** `robotframework_historic/app.py` — `tmetrics(db)`
- [x] After `data = cursor.fetchone()`, return `render_template('tmetrics.html', data=(), db_name=db)` when `data is None`. Otherwise run the existing `TB_TEST` query unchanged.

### Steps
- [x] Start the DB: `docker compose up -d db`
- [x] Remove the `KNOWN_BUGS` entry first (red), then run:
  `docker compose --profile test run --rm tests pytest "tests/test_smoke.py::test_project_page_200[empty_project-tmetrics]" -v`
  Expected: **FAILED** with status 500.
- [x] Add the guard in `tmetrics`, then rerun the same command.
  Expected: **PASSED**.
- [x] Tear down when finished (also after manual checks): `docker compose --profile test down -v`; confirm `docker compose ps -a` is empty.
- [x] Commit: `fix(QE-7656): render empty tmetrics when project has no executions`

### Success Criteria

#### Automated Verification
- [x] `docker compose --profile test run --rm tests pytest tests/test_smoke.py -v` reports all tmetrics params (project and `<eid>`) as passed, and `empty_project-flaky` as xfailed.

#### Manual Verification
- [x] `docker compose build rfhistoric && docker compose up -d rfhistoric`, then without logging in:
  `(Invoke-WebRequest http://localhost:5001/empty_project/tmetrics).StatusCode` returns `200`.
- [x] In a browser, `http://localhost:5001/empty_project/tmetrics` shows the page with an empty table.
- [x] `http://localhost:5001/rf_full_data/tmetrics` still lists the test rows from the latest execution.

---

## Phase 2: Docs and Full Regression

### Changes Required

**File:** `README.md`
- [x] Test-run step 2 (line ~126): change the expected summary to `65 passed, 1 xfailed`.
- [x] Line 140: reword it to say one known app bug is tracked as strict `xfail`: QE-7657 (`/<db>/flaky`) returns 500 on a project with no executions.

### Steps
- [x] Run the full suite: `docker compose --profile test run --rm tests`
  Expected: `65 passed, 1 xfailed`, exit 0.
- [x] Tear down: `docker compose --profile test down -v` (removes db, rfhistoric, phpmyadmin, test containers and volumes); confirm `docker compose ps -a` is empty.
- [x] Commit: `docs(QE-7656): update README known-bug note`

### Success Criteria
- [x] The README no longer mentions QE-7656 as a known bug, and the expected count matches the actual run.
- [x] The PR `build-and-smoke` check (`.github/workflows/pr-build.yml` "Run pytest" step) passes.

---

## Phase 3: Production Release (AKS)

Follow `docs/RELEASE.md`. Production is AKS context `Legion-a6d6a7a`, namespace `legion-historic`, deployment `rfhistoric-depl`, container `rfhistoric-app`. It tracks `rfhistoric:latest` with `imagePullPolicy: Always`. There is no DB migration.

### Changes Required

**File:** `version.py`
- [x] `VERSION = "0.3.0"` → `"0.3.1"` (patch bug fix). Commit it in the same PR: `chore(QE-7656): bump version to 0.3.1`. Without the bump, the publish overwrites `:0.3.0`, which is the rollback target.

### Steps
- [x] Merge the PR to `master` after `build-and-smoke` passes. Confirm that `Build and Publish Docker Image` pushes `:latest` and `:0.3.1` to ProGet.
- [x] Record the running digest (rollback target):
  `kubectl --context Legion-a6d6a7a -n legion-historic get pod -l app=rfhistoric-app -o jsonpath="{.items[*].status.containerStatuses[*].imageID}"`
- [x] `kubectl --context Legion-a6d6a7a -n legion-historic rollout restart deploy/rfhistoric-depl`
- [x] `kubectl --context Legion-a6d6a7a -n legion-historic rollout status deploy/rfhistoric-depl` → expect `successfully rolled out`.
- [x] Run the standard post-release smoke check in `docs/RELEASE.md`: `/`, dashboard, metrics and compare return 200, unauthenticated `edelete` returns 403, and there is no `Traceback` in the newest pod.
- [x] QE-7656 check: `/<project db>/tmetrics` returns 200 for a real project with executions. If production has a registered project with no executions, `/<that db>/tmetrics` also returns 200 with an empty table. Otherwise the Phase 1 local check is the evidence.
- [x] Publish the Release Drafter draft as `v0.3.1` and mark it Latest.

### Success Criteria
- [x] The newest pod runs the new digest, and every smoke probe returns the expected status.
- [x] There is no `Traceback` in the newest pod log after the tmetrics probes.

### Rollback
- `kubectl --context Legion-a6d6a7a -n legion-historic set image deploy/rfhistoric-depl rfhistoric-app=proget.accruentsystems.com/qe_docker/library/rfhistoric:0.3.0` (or `@sha256:<recorded digest>`), then rerun the smoke check. `rollout undo` does not work because the deployment uses `:latest`. After a fixed release, set the image back to `:latest`.

---

## Local Cleanup
- Every phase that starts containers ends with `docker compose --profile test down -v`; leave no `qe-7656-*` containers, networks, or volumes behind (`docker compose ps -a` empty).

## Testing Strategy
- Regression: the existing parametrized `test_project_page_200[empty_project-tmetrics]` asserts 200 and no `Traceback` once the xfail is removed.
- Non-regression: the other `test_project_page_200` params and `test_execution_page_200[*-tmetrics]` on the seeded DBs.
- Access: the route is public, so the unauthenticated check is the manual 200 check above. Viewer and lead access are unchanged.

## Review Focus
1. **Empty project, GET:** returns 200 with an empty table. Covered by the smoke test.
2. **Populated project:** still shows the latest execution's tests. Covered by `rf_full_data-tmetrics` and `roomba_sync_data-tmetrics`.
3. **`empty_project-flaky` xfail still in place:** confirms QE-7657 was not touched by accident. The full suite must still report `1 xfailed`.
4. **Empty project, POST:** the UPDATE matches no rows, and with the guard the page then renders empty. No test is planned (see the research).

## Risks
- **The README count may drift** if other tests have been added since QE-7619. Use the actual summary from the Phase 2 run.
- **Release ordering:** merging QE-7657 around the same time means both fixes may ship together in one `:latest` image. If so, coordinate the version bump so that only one PR bumps `version.py` or each PR gets its own patch version.
- **Low blast radius:** one early-return branch in one public, read-mostly route.

## External Dependencies
- Docker / docker compose with the `db` seed from `docker/init.sql`. No venv or host Python is used.
- GHA `Build and Publish Docker Image` → ProGet `qe_docker/library/rfhistoric`.
- `kubectl` access to context `Legion-a6d6a7a` / namespace `legion-historic` for the release and rollback.

## References
- Research: `.context/domains/test-automation/research/archive/2026-12-17-tmetrics-empty-project-500.md`
- Sibling bug: QE-7657 (`/<db>/flaky`)
- Origin suite: QE-7619 plan, `.context/domains/test-automation/plans/archive/2026-11-16-pytest-route-access-delete-coverage.md`
