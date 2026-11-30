# A column stop is written as a record that is not a step

| | |
|---|---|
| Status | open |
| Recorded | 2026-12-01 |
| Observed in | codetracer-trace-format-nim `agents` @ `3baa6ff3`; codetracer-trace-format `agents` @ `977a7be` |
| Area | `trace-events.md` §"Column stops are steps", §"Encoding Rules", §"Recorder Integration — Column-Aware Steps"; `internal-files.md` §"Version History" (v8) |
| Kind | gap (implementation behind the specification) |
| Severity | high |
| Source | the owner's decision of 2026-11-30 that the recording stores every column-level stop as an ordinary step, and that line or column stepping is a policy of the replay engine |

## Observed

The writers and readers implement a separate column record, `DeltaColumn` (tag 7), which is not a
step:

- Nim writer, `src/codetracer_trace_writer/exec_stream.nim` `writeEvent`: a position given as
  `sekDeltaColumn` is written with `TagDeltaColumn` when the size rule picks a delta, and as an
  `AbsoluteStep` when it picks the absolute form (the first position of a chunk, or any position
  below 128). `multi_stream_writer.nim` `registerColumnStep` and the FFI's
  `trace_writer_register_delta_column` emit it.
- Nim reader, `new_trace_reader.nim` `isStepRecord` / `logicalStepCount`: tag 7 is not a step.
  `codetracer_ct_print.nim` and `full_document_json.nim` exclude it from the step totals.
- `meta_dat.nim`: `MetaDatVersion = 7`.
- Rust: `codetracer_trace_writer/src/column_aware.rs` (`TAG_DELTA_COLUMN`,
  `StepEvent::DeltaColumn`), `codetracer_trace_reader` (`split_stream_reader.rs`,
  `step_stream_reader.rs` `logical_step_count`), and the test
  `codetracer_trace_reader/tests/unanchored_delta_is_refused.rs`
  `a_delta_column_opening_a_chunk_is_refused`.
- `codetracer` db-backend (`src/db-backend/src/db.rs`, `ctfs_trace_reader/meta_dat.rs`) and the
  Python recorder (`runtime/tracer/events.rs`, `runtime_tracer.rs`) use the column record.
- `codetracer-specs` `spec/Trace-Files/Storage-Query-Protocol.md` §"StepResult" lists
  `DeltaColumn` as a position record.

So the same stops count a different number of steps depending on where the size rule falls: below
position 128 or at a chunk's first position the column record is written as an `AbsoluteStep` and
counted; elsewhere it is a `DeltaColumn` and not counted. "Next" and every saved step index move
with it.

`registerStepWithColumn` (and `ct_assignment_with_column`, which drives it) already writes one step
record per call, so a recorder that uses only that entry point writes the specified stream today.

## Expected

`trace-events.md` §"Column stops are steps", as written:

1. A stop at another column of a line is an `AbsoluteStep` or `DeltaStep`, chosen by §"Encoding
   Rules"; no writer emits tag 7, and every step count counts every stop.
2. A reader refuses tag 7, naming the tag and the chunk.
3. `meta.dat` is version 8; readers refuse version 7 at open, by the version.
4. The FFI has no `trace_writer_register_delta_column`; the Rust wrapper has no
   `register_delta_column`.

## Plan

1. `codetracer-trace-format-nim`: `registerColumnStep` writes a step (`sekDeltaStep` resolved to
   the position and re-encoded by the rule), or goes; the FFI symbol goes; `TagDeltaColumn` and
   `sekDeltaColumn` go from the writer and the reader, and the reader refuses tag 7;
   `MetaDatVersion = 8`; ct-print and the full-document JSON count every step. Tests that encode the
   column record (`test_column_aware_steps.nim`, `test_pending_value_after_delta_column.nim`,
   `test_step_encoding*.nim`, `test_exec_stream.nim`, `test_logical_step_count.nim` and the ct-print
   agreement tests) are rewritten to the rule; fixtures are regenerated.
2. `codetracer-trace-format` (Rust): the same in `column_aware.rs`, the readers and the FFI reader;
   `unanchored_delta_is_refused.rs` keeps its `DeltaStep` case and refuses tag 7 instead.
3. `codetracer` db-backend reads version 8; recorders that call `register_delta_column` /
   `write_delta_column` (the Python recorder first) call `register_step_with_column` once per stop.
4. `codetracer-specs` `spec/Trace-Files/Storage-Query-Protocol.md` drops `DeltaColumn` from the
   position records.
5. The replay movement policy needs no change: `codetracer-specs`
   `spec/GUI/Debugging-Features/Debugger-Controls.md` §"Source-line step-over" already collapses
   consecutive steps on one line for line-granularity Step Over, and the statement-granularity
   controls stop at each.

## Confirmation

No test has run yet. The test owed, drafted against `codetracer-trace-format-nim` `agents` @
`3baa6ff3` (it type-checks there; it has not been run), to land on a `provisional/<property>`
branch once it has failed for the stated reason, since Nim tests here have no expected-failure
marker: `tests/test_every_column_stop_is_a_step.nim`: records the same five stops (two lines, three further
column stops) below position 128 and past it, through `registerStep` and `registerColumnStep`, and
asserts that every exec record is a step, that `logicalStepCount` is 5 in both placements, and that
the two counts agree. Control: the same stops through `registerStepWithColumn`, one call per stop,
which passes today. The run is recorded in the commit that adds the test.
