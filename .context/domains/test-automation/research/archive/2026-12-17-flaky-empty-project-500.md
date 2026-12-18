---
date: 2026-12-17
author: Neil Howell
domain: test-automation
jira: QE-7657
scope: "robotframework_historic/app.py, robotframework_historic/templates/flaky.html, tests/test_smoke.py, README.md"
status: complete
---

# Research: `/<db>/flaky` Returns 500 When a Project Has No Executions
## Jira: QE-7657 — RFHistoric: /<db>/flaky returns 500 when project has no executions

### Research Question
What do we need to know to fix QE-7657?

### Summary
`flaky()` (`app.py:396-418`) queries the oldest of the last five `Execution_Id`s with `fetchall()`, then indexes `last_five[0][0]` while building SQL (`app.py:404`). In `empty_project`, `TB_EXECUTION` has no rows, so `last_five` is an empty tuple and indexing it raises `IndexError`, which surfaces as a 500. The `COUNT` query (`app.py:402-403`) always returns one row (`0`), so `lastID[0][0]` does not fail. The QE-7619 smoke suite tracks this as the only remaining strict `xfail` (`tests/test_smoke.py:36-39`). `flaky.html` loops over `data` (`flaky.html:88-132`), so an empty list renders an empty table. The AC asks for a 200 with an empty report and for the xfail to be removed.

---

### Detailed Findings

#### 1. Ticket Context (from Jira)
- Found by the QE-7619 pytest smoke test `test_project_page_200[empty_project-flaky]`, marked strict xfail.
- Cause stated in the ticket: `last_five[0][0]` raises `IndexError` when there are no executions.
- AC: `GET /empty_project/flaky` returns 200 with an empty report. The xfail marker in `tests/test_smoke.py` is removed.
- Sibling QE-7656 (`/<db>/tmetrics`) is already fixed in this branch (see §3).

#### 2. `flaky` Route (`robotframework_historic/app.py:396-418`)
- Route `/<db>/flaky`, GET only. It is not role-guarded and is publicly accessible.
- `app.py:400-401`: the subquery selects the oldest of the five most recent `Execution_Id`s. `fetchall()` returns `()` when the table is empty.
- `app.py:402-403`: `SELECT COUNT(Execution_Id)` returns `((0,),)` when the table is empty.
- `app.py:404`: `"... WHERE Execution_Id >= %s ..." % (str(last_five[0][0]))`. This is the failure point.
- `app.py:405-409`: `build1..build5` are derived from the COUNT (`count`, `count-1`, … `count-4`), not from actual execution IDs. With 0 executions they would be `0, -1, -2, -3, -4`.
- `app.py:410-418`: `fetchall()`, then `sort_tests(data)`, then `render_template('flaky.html', data=sorted_data, db_name=db, build1..build5)`.
- There is no try/except.

#### 3. Sibling Fix Pattern (`tmetrics`, `app.py:317-334`)
- QE-7656 added `if data is None: return render_template('tmetrics.html', data=(), db_name=db)` after `fetchone()` (`app.py:329-330`). The query shape was not changed.
- The `dashboard` route redirects on an empty project (`app.py:209`). The `edelete` route uses a try/except default.

#### 4. `sort_tests` (`app.py:442-448`)
- It groups rows by `Test_Name` (`elem[1]`) and appends statuses. Given an empty input, it returns `[]`.

#### 5. Template (`robotframework_historic/templates/flaky.html`)
- The header links use `{{build1}}`..`{{build5}}` as `./tmetrics/<id>` (`flaky.html:80-84`). These variables are rendered unconditionally.
- Row loop: `{% for item in data %}` (`flaky.html:88-132`), indexing `item[2]`..`item[6]`. An empty `data` renders no rows.

#### 6. Test Coverage (`tests/test_smoke.py`)
- `PROJECT_PAGES` includes `"flaky"` (`test_smoke.py:10`). `assert_ok` checks for status 200 and that `Traceback` does not appear (`test_smoke.py:18-20`).
- `EMPTY_PROJECT_BUG` (`test_smoke.py:36`) and `KNOWN_BUGS = {("empty_project","flaky"): "QE-7657"}` (`test_smoke.py:37-39`) are applied as `xfail(strict=True)` in `project_page_params` (`test_smoke.py:47-61`).
- After removing the entry, `KNOWN_BUGS` would be empty. `EMPTY_PROJECT_BUG` would then have no users.
- `flaky` is not in `EID_PAGES` (`test_smoke.py:15`).

#### 7. Docs
- `README.md:140` says: "One known app bug is tracked as strict `xfail`: QE-7657 (`/<db>/flaky`)…"

---

### Code References
- `robotframework_historic/app.py:396-418`: `flaky` route. The failure is at line 404.
- `robotframework_historic/app.py:317-334`: `tmetrics` with the QE-7656 `None` guard (lines 329-330).
- `robotframework_historic/app.py:442-448`: `sort_tests`.
- `robotframework_historic/templates/flaky.html:80-84`: build header links.
- `robotframework_historic/templates/flaky.html:88-132`: row loop.
- `tests/test_smoke.py:36-39`: `EMPTY_PROJECT_BUG` / `KNOWN_BUGS`.
- `tests/test_smoke.py:47-66`: param generation and `test_project_page_200`.
- `README.md:140`: known-bug note.

### Architecture Patterns
- SQL is built with `%` formatting. Each route queries `TB_EXECUTION` inline.
- Empty-project handling is per route: redirect (dashboard), try/except (edelete), or early-return render with empty data (tmetrics, QE-7656).
- Known app bugs are tracked as strict xfail keyed by Jira ID.

### Constraints Discovered
- Strict xfail: fixing the route without removing the `KNOWN_BUGS` entry causes an XPASS failure.
- After removal, the `KNOWN_BUGS` and `EMPTY_PROJECT_BUG` mechanism becomes unused.
- The template always renders `build1..build5`, so an empty-project render still needs values for them, or Jinja will render them blank.
- Tests run through the docker compose MySQL seed (`README.md:129-131`). No venv is used.

### Potential Approaches
- After `fetchall()`, guard `if not last_five:` and return `render_template('flaky.html', data=[], ...)`, mirroring tmetrics. The build values could be passed from the existing COUNT or omitted.
- Use `MIN`/`COALESCE` in SQL so the `>=` query runs and returns zero rows.
- In every approach, remove the `KNOWN_BUGS` entry. Either delete the now-empty `KNOWN_BUGS`/`EMPTY_PROJECT_BUG` scaffolding or keep it empty, and update `README.md:140`.

### Open Questions (Resolved 2026-12-17)
- **Build header links on an empty project:** Keep them and leave the template unchanged. The route returns early with `data=[]` and passes no build values, so the headers render with self-linking `./tmetrics/` links. This avoids `0`/`-1` IDs, and the AC requires only a 200 with an empty report.
- **Fix approach:** Add an `if not last_five:` guard after `fetchall()` and return `render_template('flaky.html', data=[], db_name=db)`, mirroring tmetrics (QE-7656). Do not change the query shape.
- **`KNOWN_BUGS` scaffolding:** Remove `KNOWN_BUGS`, `EMPTY_PROJECT_BUG`, and the xfail branch in `project_page_params`. Git history preserves the pattern.
- **`README.md:140`:** Remove the "One known app bug is tracked as strict `xfail`…" sentence and keep the rest of the paragraph.
