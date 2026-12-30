# Logical-context switches share the OS-thread id space of `ThreadSwitch`

| | |
|---|---|
| Status | open (design change; no writer or reader implements tag 9 yet) |
| Recorded | 2026-12-25 |
| Observed in | codetracer-trace-format-spec `latest` @ `8c50505` (specification text) |
| Area | `trace-events.md` §"Logical contexts", execution-stream tag 9 `ContextSwitch`; `internal-files.md` §"Extended flags (`flags_ext`)" bit 3; `nested-trace-correlation.md` §1.5 item 2 |
| Kind | gap (implementation behind the spec) |
| Severity | low (the mixed VM path that emits logical contexts is unbuilt) |
| Source | owner decision of 2026-12-17: logical contexts get their own record; `ThreadSwitch` and a crossing's `thread_id` carry OS thread ids only |

## Expected

`trace-events.md` §"Logical contexts": a coroutine or fiber switch is a `ContextSwitch` exec record
(`context_id`, `thread_id`); `ThreadSwitch` and every other `thread_id` name OS threads; a context
id is never reused within a recording. `nested-trace-correlation.md` §1.5: a VM crossing span's
`thread_id` is its OS thread, its owning context is the `context_id` metadata entry, and the
fallback recovers the live context from `ContextSwitch` records.

## Observed

Before this change the text put the logical context id in `ThreadSwitch` and in the crossing span's
`thread_id`, so on a multithreaded host the two id spaces could collide, ids could be reused, and a
context moving to another OS thread was not visible.

## Fix plan

1. Writers (Rust and Nim): a `ContextSwitch` writer call and tag 9 in the execution stream; it
   advances the exec index like every non-step record and owns an empty value record. The recorder
   declares `FLAG_EXT_HAS_LOGICAL_CONTEXTS` (`flags_ext` bit 3) at open, and the writer refuses a
   `ContextSwitch` in a trace that did not. `begin_crossing(span_type, thread_id, context_id)`
   takes the OS thread and an optional context id. While a context is in force, a new chunk opens
   with a `ContextSwitch` naming it, and a switch to a thread inside a context writes both records.
2. Readers (Rust, Nim, the C FFI, `ct-print`): accept `flags_ext` bit 3, decode tag 9, report a
   step's context, and do not count it as a step. Refuse tag 9 in a container that does not declare
   the bit, and a `ContextSwitch` whose `thread_id` differs from the thread in force, naming the
   record. A reader built before the bit refuses a declared container at open.
3. Conformance: a fixture with two contexts interleaved on one thread and one context resumed on a
   second thread, long enough for a chunk to start inside a context; assert each step's thread and
   context, both read from the start and after a seek into that chunk, the step count, a return to
   no context (id `0`), and that no `ThreadSwitch` carries a context id.
4. Recorders that emit logical contexts (the planned mixed Lua path, and the JavaScript recorder's
   async contexts) write `ContextSwitch` and the crossing's `context_id` metadata instead of a
   context id in `thread_id`.

## Evidence

Specification read on 2026-12-25; no implementation emits logical contexts yet, so nothing was run.

## Related

- `issues/2026-11-28-a-steps-chunk-does-not-say-which-thread-its-first-step-runs-on.md`: a chunk's first step's thread, which `ContextSwitch`'s `thread_id` does not change. The same holds for the logical context, so a chunk opens with that too.
