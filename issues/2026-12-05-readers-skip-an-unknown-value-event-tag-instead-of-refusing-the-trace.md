# Readers skip an unknown value-event tag and load the rest of the trace instead of refusing it

| | |
|---|---|
| Status | in-progress; the Rust split-stream reader refuses (codetracer-trace-format @ 9249185, `agents`); the C FFI, Nim, conformance and CodeTracer steps are pending |
| Recorded | 2026-12-05 |
| Observed in | codetracer-trace-format @ 96aa11c (`origin/agents`); codetracer-trace-format-nim @ 7dd7c013 (`origin/agents`) |
| Area | `trace-events.md` §"Forward Compatibility and Self-Delimiting Events"; `rust-checked-finalized-reader-seam.md` §"Finalized completeness and fields" |
| Kind | gap (implementation behind the spec) |
| Severity | medium |
| Source | owner decision of 2026-12-03 on the completeness of a decode with unknown event kinds |

## Expected

`trace-events.md` §"Forward Compatibility and Self-Delimiting Events", item 2: a reader that meets an
event tag it does not know refuses the trace, publishes nothing from it, and reports that the
recording requires a newer reader, naming the stream, record, tag and, where the trace names it, the
format version. Item 3: CodeTracer says "This recording needs a newer version of CodeTracer
(version X or later)". The finalized Rust reader returns a named error and no decoded result
(`rust-checked-finalized-reader-seam.md`).

## Observed

- Rust: `codetracer_trace_reader/src/split_stream_reader.rs` handles
  `ValueStreamEvent::Unknown { tag, payload }` by `warn_unknown_value_tag_once` (one stderr line per
  tag, "events of this tag are being SKIPPED") and continues. The codec
  (`codetracer_trace_writer/src/value_stream.rs`, `ValueStreamEvent::Unknown`) may keep decoding a
  length-prefixed unknown event; it is the reader that must turn it into a refusal.
- Nim: `src/codetracer_trace_writer/full_document_json.nim` (around line 145-172) skips an unknown tag
  >= 10 with a one-shot warning.
- Tests that pin the skip at reader level and must change with the fix:
  `codetracer_trace_reader/tests/value_stream_tests.rs`
  `forward_compat_chunk_records_decode_unknown_tags`. The codec-level round trip
  `value_stream.rs` `forward_compat_unknown_tag_roundtrip_and_truncation` can stay: it tests framing,
  not acceptance.
- C FFI: `codetracer_trace_writer_ffi/src/reader.rs` `step_values` (behind `ct_reader_values`,
  `ct_reader_step_value_count`, `ct_reader_step_value`) keeps only `StepValues` events and drops
  every other event, `Unknown` included, so a trace the Rust reader refuses still yields values over
  the C ABI (observed at codetracer-trace-format @ 9249185).
- The product: the CodeTracer open-trace path (db-backend, `ct-print`'s `valuesForStep`) shows a
  trace whose decode reported skipped events, and has no "needs a newer version of CodeTracer"
  message.

## Plan

1. Rust reader: an unknown value-event tag of any value fails the finalized read with a named error
   (member, record index, tag, container and `meta.dat` versions). Replace the reader-level skip test
   by one that asserts the error, with a control trace holding only known tags that reads.
   **Done** in codetracer-trace-format `71c002b` (landed on `agents` at `9249185`): the error type is
   `UnknownValueEventTag` (crate-private since `29e6404`: the read functions return text errors, so a
   public type no caller can obtain was removed from the API), returned as text by `load_trace_events`, `read_trace_from_split_streams`
   and `read_trace_with_details`. A windowed read (`read_window`, `seek_events_in_ctfs`) refuses only
   when its window covers the record with the unknown tag. Not yet done: the C FFI value readers
   must refuse the same trace with the same error (see Observed).
2. Nim reader: the same, with the same fixture.
3. Conformance: a cross-read fixture carrying an unknown tag >= 10, refused by both readers.
4. CodeTracer: map the reader's error to the message of item 3, naming the first release whose
   reader knows the trace's format version when the version is known.

## Confirmation

Plan item 1: codetracer-trace-format `codetracer_trace_reader/tests/value_stream_tests.rs`
`an_unknown_value_event_tag_refuses_the_trace` plants a tag-42 event between two known events of a
Rust-written trace and asserts the refusal, naming each required item, through all three finalized
entry points. It failed with the skip and passes at `9249185`. The control,
`a_trace_with_known_value_event_tags_only_still_reads`, re-encodes the same trace with known tags only
and reads it back unchanged. The C FFI part of item 1 and items 2 to 4 have no test yet.
