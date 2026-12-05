# Readers skip an unknown value-event tag and load the rest of the trace instead of refusing it

| | |
|---|---|
| Status | open |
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
- The product: the CodeTracer open-trace path (db-backend, `ct-print`'s `valuesForStep`) shows a
  trace whose decode reported skipped events, and has no "needs a newer version of CodeTracer"
  message.

## Plan

1. Rust reader: an unknown value-event tag of any value fails the finalized read with a named error
   (member, record index, tag, container and `meta.dat` versions). Replace the reader-level skip test
   by one that asserts the error, with a control trace holding only known tags that reads.
2. Nim reader: the same, with the same fixture.
3. Conformance: a cross-read fixture carrying an unknown tag >= 10, refused by both readers.
4. CodeTracer: map the reader's error to the message of item 3, naming the first release whose
   reader knows the trace's format version when the version is known.

## Confirmation

No test yet. The cheapest strict test: in `codetracer_trace_reader/tests/value_stream_tests.rs`, build
a `values.dat` chunk with a tag-42 event between two known events, read it through the finalized
entry point, and assert a named error; control: the same chunk without the tag-42 event reads. It was
not added in this change because it needs a build of the reader crate.
