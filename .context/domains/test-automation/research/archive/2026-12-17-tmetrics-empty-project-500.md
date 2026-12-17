---
date: 2026-12-17
author: Neil Howell
domain: test-automation
jira: QE-7656
scope: "robotframework_historic/app.py, robotframework_historic/templates/tmetrics.html, tests/test_smoke.py, tests/conftest.py, docker/init.sql, README.md"
status: complete
---

# Research: `/<db>/tmetrics` Returns 500 When a Project Has No Executions
## Jira: QE-7656 — RFHistoric: /<db>/tmetrics returns 500 when project has no executions

### Research Question
What do we need to know to fix QE-7656?

### Summary
`tmetrics()` (`app.py:317-333`) reads the latest `Execution_Id` with `fetchone()` and puts the result into SQL with `%` string formatting. In `empty_project`, `TB_EXECUTION` has no rows, so `fetchone()` returns `None`. The query becomes `WHERE Execution_Id=None`, and MySQL raises an OperationalError. The QE-7619 smoke suite tracks this as a strict `xfail` (`tests/test_smoke.py:36-38`, `55-58`). Strict mode makes the test fail once the route returns 200 and the marker is still present. The template loops over `data` with `{% for item in data %}` (`tmetrics.html:89`), so an empty sequence renders an empty table. The AC asks for a 200 with an empty table and for the xfail entry to be removed.

---

### Detailed Findings

#### 1. Ticket Context (from Jira)
- Found by the QE-7619 pytest smoke test `test_project_page_200[empty_project-tmetrics]`, marked strict xfail.
- AC: `GET /empty_project/tmetrics` returns 200 with an empty table. The xfail marker in `tests/test_smoke.py` is removed.
- Sibling bug QE-7657 covers the same empty-project 500 on `/<db>/flaky`.

#### 2. `tmetrics` Route (`robotframework_historic/app.py:317-333`)
- Route `/<db>/tmetrics`, methods GET and POST. It is not role-guarded and is publicly accessible.
- `use_db(cursor, db)` runs `"USE %s;" % db_name` (`app.py:437-438`).
- POST (`app.py:321-325`) updates `TB_TEST.Test_Comment` from `textField` and `rowField`, then commits.
- `app.py:327-328`: `SELECT Execution_Id ... order by Execution_Id desc LIMIT 1;` then `data = cursor.fetchone()`. This returns a 1-tuple, or `None` when the table is empty.
- `app.py:330`: `"SELECT * from TB_TEST WHERE Execution_Id=%s;" % data`. With a 1-tuple, `%` unpacks it to the id. With `None`, it renders the literal `None`.
- `app.py:331-332`: `fetchall()`, then `render_template('tmetrics.html', data=data, db_name=db)`.
- There is no try/except, so the MySQLdb error propagates as a 500.

#### 3. How Other Routes Handle Empty `TB_EXECUTION`
- `dashboard` (`app.py:~165-209`) counts rows first. When executions exist but suite/test rows do not, it redirects to `ehistoric`. When the project is empty, it redirects to `redirect_url` (`app.py:209`). This is by design (`tests/test_smoke.py:40-44`).
- `edelete` (`app.py:281-290`) uses `fetchall()` and a bare `try/except` that sets a default of `0` when there is no row.
- `flaky` (`app.py:395-416`) indexes `last_five[0][0]` with no guard. This is the same failure class (QE-7657).

#### 4. Template (`robotframework_historic/templates/tmetrics.html`)
- `{% for item in data %}` ... `{% endfor %}` at lines 89-138. An empty tuple produces no rows and raises no error.

#### 5. Test Coverage (`tests/test_smoke.py`, `tests/conftest.py`)
- `SEED_DBS = ["rf_full_data", "roomba_sync_data", "empty_project"]` (`conftest.py:14`).
- `PROJECT_PAGES` includes `"tmetrics"` (`test_smoke.py:9`). `test_project_page_200` asserts status 200 and that `Traceback` does not appear in the body (`test_smoke.py:18-20`, `65-67`).
- `KNOWN_BUGS` (`test_smoke.py:37-40`) maps `("empty_project","tmetrics")` to `"QE-7656"`. Entries are applied as `pytest.mark.xfail(strict=True, ...)` (`test_smoke.py:55-58`).
- `EMPTY_PROJECT_BUG` (`test_smoke.py:36`) is shared with the QE-7657 entry.
- `EID_PAGES` includes `tmetrics` (`test_smoke.py:15`), but `/<db>/tmetrics/<eid>` is tested only against `rf_full_data` and `roomba_sync_data`.

#### 6. Seed Data (`docker/init.sql`)
- `empty_project` is described as "no executions at all" (`init.sql:6`). It is registered in `TB_PROJECT` (`init.sql:47`), and its database and tables are created empty (`init.sql:224-227+`).

#### 7. Docs and CI
- `README.md:140` names QE-7656 and QE-7657 as strict-xfail known bugs.
- Tests run through `docker compose --profile test run --rm tests pytest ...` (`README.md:129-131`) and in the `pr-build.yml` "Run pytest" step (`.github/workflows/pr-build.yml:39`).

---

### Code References
- `robotframework_historic/app.py:317-333`: `tmetrics` route. The failure is at lines 327-330.
- `robotframework_historic/app.py:209`: dashboard empty-project redirect.
- `robotframework_historic/app.py:281-290`: `edelete` empty-result default pattern.
- `robotframework_historic/app.py:395-416`: `flaky` route with the same unguarded indexing (QE-7657).
- `robotframework_historic/app.py:437-438`: `use_db`.
- `robotframework_historic/templates/tmetrics.html:89-138`: row loop over `data`.
- `tests/test_smoke.py:36-40`: `EMPTY_PROJECT_BUG` / `KNOWN_BUGS`.
- `tests/test_smoke.py:46-67`: param generation with strict xfail, and the test.
- `tests/conftest.py:14`: `SEED_DBS`.
- `docker/init.sql:6,47,224-227`: `empty_project` seed.
- `README.md:140`: known-bug note.

### Architecture Patterns
- Route handlers build SQL with Python `%` formatting rather than DB-API parameters (`app.py:324,330,341`). `edelete` is the exception: it uses parameterized queries.
- There is no shared helper for "latest execution". Each route queries `TB_EXECUTION` inline.
- Empty-data handling varies by route: redirect (dashboard), try/except default (edelete), or none (tmetrics, flaky).
- Known app bugs are tracked in `KNOWN_BUGS` with strict xfail tied to Jira keys.

### Constraints Discovered
- Strict xfail: fixing the route without removing the `KNOWN_BUGS` entry turns the test into an XPASS failure.
- `EMPTY_PROJECT_BUG` is still used by the QE-7657 entry.
- The `README.md:140` text references QE-7656.
- Tests need the docker compose MySQL seed. No venv is used.
- The AC calls for a 200 with an empty table, not a redirect like the dashboard.

### Potential Approaches
- Guard `data is None` after `fetchone()` and render `tmetrics.html` with an empty `data`.
- Replace the two-step lookup with one query, such as a `WHERE Execution_Id = (SELECT MAX(Execution_Id) FROM TB_EXECUTION)` subquery. This returns zero rows when the table is empty.
- Pass the id as a DB-API parameter (`cursor.execute(sql, (eid,))`) after the None check. This follows the `edelete` style.
- In all cases, remove `("empty_project","tmetrics")` from `KNOWN_BUGS` and update `README.md:140`.

### Open Questions (Resolved 2026-12-17)
- **"No data" message vs empty table:** Empty table, per the AC. A message would be a separate UI change.
- **POST on an empty project:** No dedicated test. There are no `TB_TEST` rows, so the UPDATE matches nothing. The GET smoke test covers the failing path.
- **QE-7657 in the same change:** No, keep it separate. Remove only the `("empty_project","tmetrics")` entry from `KNOWN_BUGS` and keep `EMPTY_PROJECT_BUG`. Update `README.md:140` to list only QE-7657.
- **Fix approach:** Add a `None` guard after `fetchone()` and render with empty `data`. Do not change the query shape.