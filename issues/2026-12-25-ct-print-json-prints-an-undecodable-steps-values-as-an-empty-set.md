# `ct-print --json` prints an undecodable step's values as an empty set

| | |
|---|---|
| Status | provisional (code read, not run; needs the test in the fix plan) |
| Recorded | 2026-12-25 |
| Observed in | codetracer-trace-format-nim @ f3e47b37 (`origin/dev`), code read |
| Area | `trace-events.md` §"A value record that does not decode"; codetracer-trace-format-nim `src/codetracer_ct_print.nim` `printJsonV4` (the `steps` and `values` arrays) |
| Kind | gap (implementation behind the spec) |
| Severity | low |
| Source | owner decision of 2026-12-17: the JSON step carries `valuesError`; the standard-error warning stays |

## Expected

`trace-events.md` §"A value record that does not decode": in `ct-print --json`, a step whose
values could not be decoded carries `valuesError` (a string naming the failure) in its `steps`
entry, absent when its values decoded, so a machine reader can tell decoded-empty from undecodable.

## Observed

`printJsonV4` builds the `values` array with `let vals = reader.valuesForStep(i)` followed by
`if vals.isOk:` and no `else`; `valuesForStep` writes the decode failure to standard error once.
The step's `steps` entry is built without looking at the values, so an undecodable step and a step
with no variables produce the same JSON.

## Fix plan

1. In `printJsonV4`, decode each step's values once; when `valuesForStep` fails, set
   `valuesError` on that step's `steps` object to the error's message.
2. Keep the standard-error warning.
3. Test (`tests/`, beside `test_ct_print_full.nim`): a container with one step whose value
   record is truncated and one step with an empty record; assert the first step's entry has
   `valuesError` and the second has none, and both have no `values` entry. Control: the same
   container with the record intact prints values and no `valuesError`. Not written yet: it needs
   a corrupt-record fixture built and run.

The other JSON modes (`--json-events`, `--full`, `--events`, `--follow`) render values through
the same `valuesForStep` path and carry the same field (`trace-events.md`, design choice of
2026-12-27), so steps 1 to 3 apply to them too.

## Evidence

Code read on 2026-12-25 at the commit named under "Observed in"; nothing was run.

## Related

- `issues/2026-12-05-readers-skip-an-unknown-value-event-tag-instead-of-refusing-the-trace.md`: the unknown-tag case, which refuses the whole trace instead.
