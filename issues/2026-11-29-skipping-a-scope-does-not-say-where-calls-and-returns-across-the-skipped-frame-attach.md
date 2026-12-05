# Skipping a scope does not say where calls, returns and unwinds that cross the skipped frame attach in the trace

| | |
|---|---|
| Status | open |
| Recorded | 2026-11-29 |
| Observed in | codetracer-trace-format-spec @ fb8285b |
| Area | `Trace-Filters.md` §4 "Execution actions", §4 "Evaluation order", §6 "What MUST happen" |
| Kind | gap |
| Severity | medium |
| Source | spec-review campaign 2026-11-28, cluster `trace-filters-and-recorder-conventions` (finding 4); independent check made |

## Observed

`Trace-Filters.md` §4 "Evaluation order":

> 3. If the final execution policy is `skip`, suppress all events from this
>    scope. Stop.

§4 "Execution actions": "`skip` | 1 | Do not record any events from this scope". §6 "What MUST
happen":

> If the scope is `Tracked`, the recorder assigns it a real `PathId` and
> proceeds normally. If `Skipped`, the recorder assigns an invalid sentinel
> (`InvalidPathId`, or whatever the local convention is) and the per-event
> emission path early-returns when it sees it.

The document cares about call/return pairing in one case only, a dropped return value
(§4 "Execution actions"):

> | `drop`   | 2    | Omit the variable entirely (for `ret` values, still emit the structural return event with a `<dropped>` placeholder so call/return pairing is preserved) |

Nothing says what the emitted call tree is when traced code calls into a skipped scope and that
scope calls back into traced code, or when an exception unwinds through a skipped frame. Take A
(traced) calling B (skipped) calling C (traced), then C throwing through B into A. The text
does not say whether C's call is A's child or a child of an opaque frame for B. It does not say
what return or unwind event closes C, or whether the paths, functions and types that C's events
reference must still be defined when B's file is skipped. Recorders that follow §6 literally
(each event early-returns on its own scope's sentinel) and recorders that track the full runtime
stack can produce different trees for the same program, and both comply.

## Expected

Not specified. Proposed: `Trace-Filters.md` states the projection of the runtime stack onto the
emitted stack. Either a traced callee's parent is its nearest traced ancestor, or a skipped run of
frames is represented by one opaque frame. It also states how returns and unwinds that leave
through skipped frames are paired with the emitted calls, and that definitions referenced by
emitted events are emitted even when their file is skipped. Fixtures for callback, recursion
through a skipped frame, and exceptional unwind go with it.

## Decision and plan

The owner decided on 2026-12-04: a call across a skipped scope attaches to its nearest traced
ancestor, with a pairing rule for unwinds. `Trace-Filters.md` §4 "Skipped scopes in the call tree"
now states the projection, the exactly-once closing of every emitted call (a return or
`register_return_exception`), the unwind rule and the definitions rule. The text gap is closed.
What stays open is that no recorder has been shown to follow it:

1. The Python recorder disables a skipped code object's events, so a callback attaches to the last
   emitted frame, as decided. Its unwind pairing through a skipped frame is not measured.
2. The Nim VM tracer (codetracer-nim, TF-M4) and every later Tier-1 recorder implement the section
   as written.
3. The cross-recorder test in "Confirmation" below, with the decided parent as its expected value,
   added to the cross-recorder filter conformance tests. The record closes when it passes for the
   Python recorder and one more Tier-1 recorder.

## Evidence

Inferred from reading. The absence was checked by the search below. An independent reader checked
the finding and upheld it as written, with severity medium. It noted that the Python recorder
answers the question one way (a skipped code object's events are disabled, so a callback attaches
to the last emitted frame) and that this is an implementation choice, not a specified contract.

```text
$ grep -n -i -E "parent|callback|unwind|exception|throw|stack|pairing|nest" Trace-Filters.md
143:| `attr`   | 2    | Attribute on a captured value (future-friendly for nested fields)                  |
171:| `drop`   | 2    | Omit the variable entirely (for `ret` values, still emit the structural return event with a `<dropped>` placeholder so call/return pairing is preserved) |
```

That the gap makes two recorders disagree has not been measured. It needs two recorders with
Tier-1 filtering running the same callback program.

## Related

- `2026-11-29-trace-filter-classify-takes-only-a-path-while-rules-select-packages-and-code-objects.md`.

## Confirmation

The text gap is shown by the search above. The behavioural consequence is not yet confirmed. To
confirm it: a program in which traced `a` calls `b` from a skipped file, `b` calls traced `c`,
and in a second run `c` raises through `b` and `a` catches it. Record it with a filter that skips
`b`'s file, under the Python recorder and under one more recorder that implements Tier 1.
Assertions: in both traces `c`'s call has `a`'s call as its parent, every emitted call has exactly one
closing return or unwind, and every path and function id that `c`'s events use is defined.
Control: the same program with no filter, in which both recorders agree. This belongs with the
cross-recorder filter conformance tests.
