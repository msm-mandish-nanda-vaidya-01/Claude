# System Overview (where the generated files go and what they drive)

## 1. Admin dashboard — loading the files

DEV dashboard: `https://develop.d2q5lbd2ls0fbe.amplifyapp.com/gdbpipelines`

The dashboard imports the xlsx/csv files into Postgres and generates the default replacements. Order of a test run:

1. Upload each file to its S3 location (destinations: `test_run_conventions.md` §1).
2. On the dashboard, run the load pipelines (each loads its file into Postgres):

   | Pipeline | File |
   |---|---|
   | GDB | Input CSV (input sheet) |
   | TypeGrouping | Type Grouping xlsx |
   | SpecGrouping | Spec Grouping xlsx |
   | Discontinued DB | Discontinued CSV (DDB mode only) |

3. Run the **XDB** pipeline last. It reads GDB + TypeGrouping + SpecGrouping, generates the default replacements, and stores them in OpenSearch and in a second Postgres database.

## 2. FE (website) — how the end user sees the data

| Step | API | What it does | Test Scenarios doc section |
|---|---|---|---|
| a | `part-number` | Searches OpenSearch for the searched candidate | Expected search results (`test_run_conventions.md` §17) |
| b | `default-replacements` | Gets the searched candidate's default replacements from Postgres, filling in basic specs and notes | Default replacement table (§18) |
| c | `custom-replacements` | The user selects/unselects specs of the searched candidate. This changes the basic specs used for matching, so the candidate list changes | Custom replacement (§18) |

## 3. Test environment URLs (DEV)

| | URL |
|---|---|
| FE, MJP | `https://cross-dev.misumi-ec.com/ja` |
| FE, KOR | `https://cross-dev.misumi-ec.com/ko` |
| BE | `https://cross-be.misumi-ec.com/dev/new-search/` |
| Admin dashboard | `https://develop.d2q5lbd2ls0fbe.amplifyapp.com/gdbpipelines` |

The FE locale is only defined for `ja` and `ko`. For a `USA` run, ask the user for the FE URL.

> A copy of §1–3 also lives in `test-case-creation/references/system_overview.md`. Keep both in sync.
