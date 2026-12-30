# A return value that was not observed has no reader or writer support yet

| | |
|---|---|
| Status | open (design change; no writer or reader implements the marker yet) |
| Recorded | 2026-12-30 |
| Observed in | codetracer-trace-format-spec `latest` @ `ac1bf20` (specification text) |
| Area | `trace-events.md` §"Call Stream (`calls.dat`)"; `internal-files.md` §"Extended flags (`flags_ext`)" bit 5 |
| Kind | gap (implementation behind the spec) |
| Severity | low (it concerns recorders that can't read some return values, such as shells) |

## Expected

A call record may carry the NotObserved marker, `0xFE`, as its `return_value` in a container that
declares `FLAG_EXT_HAS_UNOBSERVED_RETURNS`. Readers come before writers.

## Suggested direction

1. Every reader knows bit 5, decodes the marker, and shows the return as not observed.
   `ct-print --json` prints `returnNotObserved: true`.
2. The writers accept the marker only when the recorder declared the bit at open.
3. The shell recorders then use it where they can't know a status.

## Confirmation

The record closes when the tests named in `trace-events.md` pass in every reader: one not-observed,
one void and one numeric return read back as three different answers; the marker without the bit is
refused; and a reader without the bit refuses the container, naming it.
