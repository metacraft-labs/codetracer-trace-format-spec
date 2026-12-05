# No writer-by-reader matrix gates a release of the reference implementations

| | |
|---|---|
| Status | open |
| Recorded | 2026-12-05 |
| Observed in | codetracer-trace-format-conformance @ d951831 (`origin/agents`); codetracer-trace-format-spec `conformance-testing.md` §"Qualification" |
| Area | `conformance-testing.md` §"Qualification", §"Assert names, not counts", §"Prove the test bites" |
| Kind | gap (implementation behind the spec) |
| Severity | medium |
| Source | owner decision of 2026-12-03 making conformance qualification a release gate |

## Expected

`conformance-testing.md` §"Qualification": every reference reader reads, from every reference
writer, a non-empty fixture of every record family, asserting resolved entries; each such test is
shown to fail against a deliberately broken input; a missing writer–reader pair or a vacuous fixture
fails qualification; a reference writer or reader is released only from a change whose matrix runs
complete and passes. A conformance test MUST assert resolved entries, and a regression test MUST be
shown to fail against its defect in the change that adds it.

## Observed

- `codetracer-trace-format-conformance` holds 55 entries under `tests/`, written one defect at a time
  (`*_cross_writer`, `*_cross_reader`, `*_crossread`, `writer_differential.rs`). Nothing enumerates
  the (writer, reader, record family) cells, so a missing cell is not detected, and nothing asserts
  per cell that the fixture is non-empty.
- `.github/workflows/conformance.yml` runs on pushes to `dev` and `stable` of the conformance
  repository and, per codetracer-trace-format `AGENTS.md`, against changes to the Rust repository.
  Whether a release of codetracer-trace-format or codetracer-trace-format-nim requires it to pass is
  not recorded anywhere in those repositories.
- No record shows each existing cross-read test failing against a broken input.

## Plan

1. In the conformance repository, a matrix test that enumerates reference writers (Rust, Nim) ×
   reference readers (Rust, Nim) × the record families of `internal-files.md` §"Member Catalogue" and
   `trace-events.md`, and fails for any cell no test covers. Each cell asserts a non-empty fixture
   and resolved names and values.
2. Per cell, a broken-input control (a corrupted or deliberately mis-written fixture) that the cell's
   assertion rejects, run in the same suite.
3. Audit the 55 existing tests into the matrix; list every missing pair and empty fixture found.
4. Make the matrix job a required check for releases of codetracer-trace-format and
   codetracer-trace-format-nim.

## Confirmation

Not a single observable defect, so no expected-failure test: the plan's first step is itself the
test that fails while a cell is missing.
