# A `steps.dat` chunk does not say which thread its first step runs on, so a seek to one chunk cannot name a step's thread

| | |
|---|---|
| Status | provisional; decided: every chunk opens with its thread, declared by a `flags_ext` bit (design choice, 2026-12-21). The text says so; the readers, the writers and the seek test are open |
| Recorded | 2026-11-28 |
| Observed in | codetracer-trace-format-spec @ eac36f1 |
| Area | `trace-events.md` §"Chunked Compression", §"Encoding Rules", §"Execution Stream Events" (`ThreadSwitch`) |
| Kind | gap |
| Severity | medium |
| Source | spec-review campaign 2026-11-28, cluster `ctfs-container-and-event-model` (finding 5); independent check made |

## Observed

`trace-events.md` §"Chunked Compression":

> Each chunk is independently Zstd-compressed and independently decodable: its first position record is an `AbsoluteStep` (§"Encoding Rules"), so a reader that seeks to a record inflates and decodes that one chunk and nothing before it.

`trace-events.md` §"Encoding Rules":

> There is one cursor for the whole stream, whatever thread a
> record belongs to, and it does not survive a chunk boundary: each `steps.dat` chunk (§"Chunked
> Compression") starts without one.

The execution stream's thread record (`trace-events.md`, execution stream table):

> | 4 | `ThreadSwitch` | `thread_id: varint` | Execution switched to a different thread |

A step's thread is therefore the thread of the last `ThreadSwitch` before it, and that switch may
lie in any earlier chunk. A chunk carries no starting thread. Neither `steps.idx` nor any other
member is specified to give the thread current at a chunk's start. A reader that "inflates and
decodes that one chunk and nothing before it" knows each step's position, but not its thread
unless the chunk itself contains a `ThreadSwitch` before the step. Recordings with several threads
exist: §"Encoding Rules" notes that "every Ruby recording in the corpus has a first chunk that
opens with a thread record".

## Expected

Not specified. Proposed: either each `steps.dat` chunk's index entry, or the chunk's first record,
carries the thread current at the chunk's start. Or §"Chunked Compression" narrows its guarantee
to positions and states how a reader finds a step's thread, for example the scan back to the
nearest earlier `ThreadSwitch` and its bound.

## Evidence

Inferred from reading the document at the commit above. Nothing was run. A reader who had not
seen the finder's reasoning checked the finding and upheld it in part. The finding also said that
the place and binding state of the value stream cannot be rebuilt from one chunk. The check did
not uphold that half, and it is left out here. `StepValues` (tag 0) carries "All variable values
visible at this step", so a step's values do not depend on earlier chunks, and no text promises
that the place model can be rebuilt from one chunk. The check lowered the severity from high to
medium. `spans.dat` entries carry a `thread_id` (`internal-files.md`), but `spans.dat` is optional
and does not index steps by thread.

## Related

None.

## Confirmation

Not yet confirmed. Owning behaviour: the reference step readers (`codetracer-trace-format`
`StepStreamReader`, the db-backend's split-stream step source in `codetracer`, Nim's
`stepAbsoluteGlobalLineIndex`).

- Record a two-thread program whose thread switch falls in chunk 0, with thread 2 running through
  the whole of chunk 1, which therefore holds no `ThreadSwitch`. Seek directly to a step in chunk
  1 through the reader's random-access entry point, without decoding chunk 0. Assertion: the
  reader reports the step's thread as thread 2. The expected outcome today is that it cannot,
  because nothing in chunk 1 or `steps.idx` names the thread. It either reports a default thread
  or must decode earlier chunks.
- Control: the same seek to a step in a chunk that contains the `ThreadSwitch` reports the right
  thread.

Exact comparison. Platform-independent. The test belongs with each reader's seek tests.

## 2026-12-05 — re-found and re-checked (spec-review batch k009)

A later pass over the same cluster re-found this finding ("Compression restart points do not restore semantic decoder state."). An independent checker, given only the claim and its citations, re-read them at `1b21e57` and returned `holds in part` (gap, medium). The place/binding half of the re-found claim did not hold (each step's value record carries every value visible at that step); the thread half is this record. The recommendation there is a writer rule: every chunk of a multi-thread recording opens with a `ThreadSwitch`.

The decision is put to the operator as Q-k009-3 in the batch's questions, with the options above, a recommendation and drafted wording; this record is closed or continued with the answer.
