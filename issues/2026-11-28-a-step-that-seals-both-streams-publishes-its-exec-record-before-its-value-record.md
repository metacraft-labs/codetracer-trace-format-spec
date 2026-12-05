# A step that seals both `steps.dat` and `values.dat` publishes its exec record before its value record, and no rule gives readers a joint prefix

| | |
|---|---|
| Status | provisional |
| Recorded | 2026-11-28 |
| Observed in | codetracer-trace-format-spec @ eac36f1 |
| Area | `ctfs-container.md` §6 "Block placement" rule 5, §6 "Durability" rule 2, §6 "Reader Protocol"; `internal-files.md` §"Chunking and compression of the runtime streams" |
| Kind | gap |
| Severity | medium |
| Source | spec-review campaign 2026-11-28, cluster `ctfs-container-and-event-model` (finding 3); independent check made |

## Observed

`internal-files.md` (the runtime streams):

> The values stream is parallel-indexed with the execution stream -- record N in `values.dat` corresponds to step N in `steps.dat`.

`internal-files.md` §"Chunking and compression of the runtime streams" sets `chunk_size` to
4096 for `steps.dat` and 256 for `values.dat`.

`ctfs-container.md` §6 "Block placement", rule 5:

> An exec record and its value record are appended when the step is complete, exec record
> first, so a step that seals both streams appends the `steps.dat` chunk and entry, then the
> `values.dat` chunk and entry.

`ctfs-container.md` §6 "Durability", rule 2, publishes each sealed chunk and its root entry
"before the append that sealed it returns". In the steps stream, the chunk is sealed by the step
whose exec record index is 4096·k − 1. That step also seals a values chunk, because 4096·k is a
multiple of 256. Rule 5 publishes the steps chunk and its entry first. Between that publication
and the values publication, a follower that refreshes, or a container whose writer dies, holds
steps up to 4096·k − 1 and values only up to 4096·k − 257.

`ctfs-container.md` §6 "Reader Protocol", step 4, defines the readable records per stream ("The
readable records are those of the chunks the index publishes"). No sentence defines a prefix that
is readable in both streams together. None tells a reader how to distinguish a value record that
is not yet published from an empty record ("For steps with no variables (possible), the record is
empty (just a zero count)", `trace-events.md` §"Value Stream") or from damage.

At every other seal, values run ahead of steps (`floor(n/256)·256 >= floor(n/4096)·4096`). So the
window is one publication wide, but a live follower or a kill can reach it.

## Expected

Not specified. Proposed: `ctfs-container.md` §6 states the jointly readable prefix of parallel
streams. Either the readable steps are those whose value record is also published, which a reader
computes as the minimum of the two published record counts. Or rule 5 publishes the `values.dat`
chunk and entry before the `steps.dat` chunk and entry, which keeps the placement deterministic.
In either case a reader that finds a step without its value record treats it as not yet readable,
not as an empty record.

## Evidence

Inferred from reading the documents at the commit above. Nothing was run. A reader who had not
seen the finder's reasoning checked the finding and upheld it without corrections. It noted that
"Durability" rule 2 already publishes interning records before the chunks that refer to them,
which shows the intent to publish referenced data first. That rule does not cover `values.dat`
relative to `steps.dat`.

## Related

- `2026-11-28-the-terminus-amendment-of-the-last-steps-value-record-contradicts-sealing-a-full-values-chunk.md`
  (same seal, the last record of `values.dat`).

## Confirmation

Not yet confirmed. The behaviour lives in the reference writers and readers
(`codetracer-trace-format-nim` multi-stream writer, the Rust `StepStreamReader` and value reader in
`codetracer-trace-format`) and in any follower of a growing container.

- **Live window.** Record 4096 steps with a writer that uses a publication hook, or the per-seal
  observer if the writer has one, to pause after the `steps.dat` entry write and before the
  `values.dat` chunk. While it is paused, open the container with a reference reader. Assertion:
  the reader reports 4096 readable steps and only 3840 value records. It would then answer a value
  lookup at step 3840..4095 as missing or empty, and the spec defines neither answer.
- **Crash window.** Kill the writer at the same point, then open the file. Same assertion, on a
  static file.
- **Control.** The same recording paused after a 256-record values seal that does not seal steps
  (step 255) shows values ahead of steps, and every readable step has its value record.

The comparison is exact (record counts). The tests belong with each library's streaming or
kill tests. They are platform-independent.

## 2026-12-05 — re-found, re-checked, and the reader rule is now specified

A later pass over the same cluster re-found this finding ("Execution records become visible
before their parallel value records"), and an independent checker upheld it at `1b21e57`
(gap, medium).

`ctfs-container.md` now decides the expectation (commit `78063a0`, §6 "Reader Protocol" step 4,
"Parallel streams publish their joint prefix"): the readable steps are the first `min(S, V)`
records the two indexes publish, and a step at or past `V` is not yet readable, neither an
empty value record nor damage. Block placement is unchanged. This record now tracks the
readers: the Nim and Rust readers and their live followers have to apply the joint prefix. The
Confirmation stands, judged against that rule.
