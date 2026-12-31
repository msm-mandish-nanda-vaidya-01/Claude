# System Overview (what is being tested)

## 1. Admin dashboard — loading the data

DEV dashboard: `https://develop.d2q5lbd2ls0fbe.amplifyapp.com/gdbpipelines`

The dashboard imports the xlsx/csv files into Postgres and generates the default replacements:

1. The user uploads the files to their S3 locations (Input CSV → `gdb_registration`, Spec Grouping → `normalisation_master`, Type Grouping → `requirement_master`, Discontinued CSV → `discontinued_db_registration`).
2. On the dashboard, the user runs the load pipelines: **GDB** (input sheet), **TypeGrouping**, **SpecGrouping**, **Discontinued DB**. Each one loads its file into Postgres.
3. Then the **XDB** pipeline runs. It reads GDB + TypeGrouping + SpecGrouping, generates the default replacements, and stores them in OpenSearch and in a second Postgres database.

## 2. FE (website) — the end-user flow

| Step | API | What it does | What to verify |
|---|---|---|---|
| a | `part-number` | Searches OpenSearch for the searched candidate | The part number is found (or correctly rejected); the resolved version is correct |
| b | `default-replacements` | Gets the searched candidate's default replacements from Postgres, filling in basic specs and notes | The candidate list is correct; basic specs and notes are filled correctly; the API is or isn't called as expected |
| c | `custom-replacements` | The user selects/unselects each spec of the searched candidate. This changes the basic specs used for matching | Selecting or unselecting a spec changes the candidate list as expected |

## 3. Test environment URLs (DEV)

| | URL |
|---|---|
| FE, MJP | `https://cross-dev.misumi-ec.com/ja` |
| FE, KOR | `https://cross-dev.misumi-ec.com/ko` |
| BE | `https://cross-be.misumi-ec.com/dev/new-search/` |
| Admin dashboard | `https://develop.d2q5lbd2ls0fbe.amplifyapp.com/gdbpipelines` |

The FE locale is only defined for `ja` and `ko`. For a `USA` run, ask the user for the FE URL.

## 4. Using this when writing test cases

- **Precondition** for every FE/BE row: the ticket's files have been uploaded, the GDB / TypeGrouping / SpecGrouping (+ Discontinued DB) pipelines have run successfully, and then XDB has run.
- **Sheet mapping:** FE search and display → `FE` (or `Website`). API checks a–c → `BE` (or `API`). Pipeline runs on the dashboard → `Dashboard` / `GDB Pipeline` / `XDB Pipeline` (`TEST_CASE_STANDARDS.md` §2).
- **Input from the ndf-3-test-files-creation skill:** its Input CSV is a valid *input sheet*, and its Test Scenarios doc is a valid *test scenarios* input. Take Expected Results from that doc's tables (expected search results → API a, default replacement table → API b, custom replacement table → API c) rather than working them out again.

> §1–3 are also kept in `ndf-3-test-files-creation/references/system_overview.md`. Keep both in sync.
