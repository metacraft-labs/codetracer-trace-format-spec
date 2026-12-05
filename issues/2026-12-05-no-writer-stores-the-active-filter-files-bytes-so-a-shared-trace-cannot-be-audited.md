# No writer stores the active filter files' bytes, so a shared trace cannot be audited

| | |
|---|---|
| Status | open |
| Recorded | 2026-12-05 |
| Observed in | codetracer-trace-format-nim `origin/dev` @ `cf863664`; codetracer-trace-format `origin/agents` @ `96aa11c`; codetracer-python-recorder `origin/agents` @ `0905215` (read, not run) |
| Area | `Materialized-Trace-Filters.md` §2, §7; `internal-files.md` §"`filters.dat` / `filters.off` — the filter files", § "Extended Fields (flags bitmask)" flag bit 3; `ctfs-container.md` §6 "Block placement" rules 4 and 6 |
| Kind | gap (implementation behind the specification) |
| Severity | medium |
| Source | owner decision of 2026-12-03: a trace carries the bytes of each active filter file, checked against its hash |

## Observed

Both libraries write `meta.dat`'s flag-bit-3 block, a `path` and a
`sha256` per active filter file: `codetracer-trace-format-nim`
`src/codetracer_trace_writer/meta_dat.nim` (`FlagHasTraceFilterProvenance`),
`codetracer-trace-format` `codetracer_trace_writer/src/meta_dat.rs`
(`FLAG_HAS_TRACE_FILTER_PROVENANCE`, `filter_provenance`). The Python
recorder publishes the chain through it
(`src/runtime/tracer/lifecycle.rs`, `publish_filter_provenance`). No
writer or reader names `filters.dat` or `filters.off`. So someone who
receives a trace sees which filter files were claimed, and cannot read
what they redacted without obtaining the files elsewhere.

## Expected

- A writer that sets flag bit 3 writes `filters.dat` / `filters.off`
  right after `meta.dat`: record `i` is the unchanged bytes of entry
  `i`'s filter file (an inline filter's embedded TOML string), in the
  block-placement order of `ctfs-container.md` §6, rules 4 and 6.
- A reader exposes the records, and an audit checks each against its
  entry's `sha256`, reporting a mismatch or a count that differs from
  `trace_filter_count` by entry; a trace without the pair is reported as
  not auditable from itself, not refused.

## What a fix needs

1. Both libraries: the writer API takes each filter file's bytes along
   with its provenance entry and writes the pair; the readers read it and
   offer the hash check; `ct print --metadata` (Nim) shows whether the
   records match.
2. Each recorder that records provenance passes the bytes it loaded:
   the Python recorder first, then the Nim VM tracer and every later
   Tier-1 recorder.
3. Fixtures with flag bit 3 are regenerated.

## Confirmation

No test captures this yet. The test owed, in each library beside its
`meta.dat` tests: write a trace with two filter entries (an inline
default and one file), then assert that `filters.off` holds three
offsets, that record `i`'s SHA-256 equals entry `i`'s `sha256`, and that
the block order matches `ctfs-container.md` §6. Control: the same
writer with no provenance writes neither member. Neither library has a
strict expected-failure marker for this (Rust `#[should_panic]` inverts
the assertion; Nim has none), so the test lands with the
implementation, or on a `provisional/filter-bytes-in-trace` branch
before it.
