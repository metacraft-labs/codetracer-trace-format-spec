# A hosted writer is judged dead by heartbeat age while its process lives

| | |
|---|---|
| Status | open |
| Recorded | 2026-12-01 |
| Observed in | codetracer-trace-format-nim `agents` @ `3baa6ff3` |
| Area | `ctfs-container.md` §6, "A writer that dies" and "How a writer's liveness is judged" |
| Kind | gap (implementation behind the specification), with one part not yet designed |
| Severity | high |
| Source | the owner's decision of 2026-11-30 that an observer never declares a writer dead while its process exists |

## Observed

`src/codetracer_ctfs/live_page.nim` `writerAlive` returns false for a hosted slot (liveness `2`,
or legacy `0` in the reader's time namespace) whose heartbeat is older than `HeartbeatDeadNs`
(10 s), even when the slot's pid and start time are comparable and still name the writer.
`settleDeadWriters` then marks the slot `3` (dead) and settles its odd `seq` words;
`attachLivePage` marks the page `abandoned` and removes its name when no writer is left alive. A
recorder stopped in a debugger or by `SIGSTOP` for more than 10 seconds is therefore taken over,
and when it resumes nothing stops it from publishing over the settled words: no writer reads its
own slot state before a seal.

`tests/test_live_page_timens.nim` case d encodes the old rule: a hosted writer in another time
namespace, killed with SIGKILL, is expected to be judged dead by its heartbeat after 10 s. Under the
specified rule that writer's process cannot be judged from the reader's time namespace, so it is
kept until the part below is designed.

## Expected

`ctfs-container.md` §6, as written:

1. A writer is dead only when its process is gone: a comparable pid and start time no longer name
   it, or an operating-system handle the observer holds on it (`pidfd`, kqueue `EVFILT_PROC`, a
   Windows process handle) reports its exit.
2. A stale heartbeat marks the writer as making no progress, which a tool may report; it never
   makes the writer dead. `HeartbeatDeadNs` stops being a liveness bound.
3. A writer whose process the observer cannot judge (another pid namespace, or another time
   namespace) is kept alive.
4. At the start of each seal a writer reads its own slot's state, and when it is `3` it publishes
   nothing more and fails, naming the slot.

## Not yet designed

How an observer that cannot judge a writer's process learns of its exit. The heartbeat did that
before (§6 Hosted) and no longer may. Candidates for the owner: a handle passed to the observer by
a process that can judge the writer; a coordinator in the writer's pid namespace that marks its
slot; a lease the writer renews and the observer can revoke only after the writer acknowledges.
Until one is chosen such a page is kept, as the sweeper keeps it.

## Plan

1. Owner's design for the case above; §6 states it in place of the planned marker.
2. `codetracer-trace-format-nim` `live_page.nim`: `writerAlive` decides by process identity only
   (items 1 to 3); the self-fence in the seal path (item 4); `test_live_page_timens.nim` case d
   rewritten to the rule (kept alive), with the dead-writer case moved into the reader's own
   namespaces.
3. Every other implementation of the page follows the same rule when it is written.

## Confirmation

No test has run yet. The test owed, drafted against `codetracer-trace-format-nim` `agents` @
`3baa6ff3` (it type-checks there; it has not been run), to land on a `provisional/<property>`
branch once it has failed for the stated reason, since Nim tests here have no expected-failure
marker: `tests/test_a_paused_writer_is_not_taken_over.nim`: a real hosted writer in a child process is
stopped with SIGSTOP for 11 s, then judged from the test process in the same pid and time
namespaces; `writerAlive` must say alive, an attaching reader must leave the page `live` and named,
and a co-writer must not settle it. Control: a hosted writer killed with SIGKILL is dead at once.

Not covered by that test: the self-fence (item 4), whose observable form depends on how the seal
reports the failure; it is owed with the fix, as a writer whose slot is marked `3` publishing more
data and the page's root mirror words staying unchanged.
