# The terminus rule keeps the last step's value record amendable, while the seal rule publishes a full `values.dat` chunk before the append returns

| | |
|---|---|
| Status | confirmed; decided: answer 1, the tail is withheld (design choice, 2026-12-21). The text says so; the writers and their tests (a recording that ends exactly at a full chunk, and a crash before publication) are open |
| Recorded | 2026-11-28 |
| Observed in | codetracer-trace-format-spec @ eac36f1 |
| Area | `trace-events.md` §"Where the recording ends with values still staged"; `ctfs-container.md` §6 "Durability: a writer publishes every sealed chunk" and §6 "Block placement" |
| Kind | contradiction |
| Severity | medium |
| Source | spec-review campaign 2026-11-28, cluster `ctfs-container-and-event-model` (finding 4); independent check made |

## Observed

`trace-events.md`, §"Where the recording ends with values still staged":

> A streaming writer therefore keeps
> the last step's value record amendable, together with the value records after it,
> until a later step makes it final or the recording ends.

> Concretely: a writer still buffering the last step's value record amends it. A
> writer that has already emitted that record has to be able to amend it anyway —
> keeping the most recent record amendable is a writer-side obligation, not an
> excuse to emit a second step.

`ctfs-container.md` §6, "Durability: a writer publishes every sealed chunk", rule 2:

> **When a chunk of a Chunked Compressed Table seals** (§7: it reaches `chunk_size` records), the
> writer writes, before the append that sealed it returns: the chunk's bytes to their data blocks, [...]
> and then the root entries (`Size`, `MapBlock`) of every member it grew

`ctfs-container.md` §6, "Block placement", rule 5:

> An exec record and its value record are appended when the step is complete, exec record
> first, so a step that seals both streams appends the `steps.dat` chunk and entry, then the
> `values.dat` chunk and entry.

`values.dat` has `chunk_size` 256 (`internal-files.md` §"Chunking and compression of the runtime
streams"). When the last step's value record, or a non-step record after it, is the 256th record
of a chunk, the container rules seal and publish that chunk at once, and a published chunk is an
immutable Zstandard frame. The terminus rule requires the same record to stay amendable until a
later step or the close. No text says that a chunk holding an amendable record does not seal, and
no amendment record exists in the value stream: `grep -n -i amend` over `ctfs-container.md` and
`internal-files.md` finds no such rule (Evidence).

The reviewer's original claim was "no amendment representation exists". The check corrected it:
the specification does define an amendable unpublished tail. What is missing is its
reconciliation with the seal rule.

## Expected

The two documents state one rule for the chunk that holds the last step's value record. Not
specified. Proposed, as the two answers the owner can choose between:

1. **The tail is withheld.** `ctfs-container.md` §6 "Durability" rule 2 and "Block placement"
   rule 5 gain an exception: a `values.dat` chunk whose records include the last step's value
   record, or the records after it, seals only when a later step completes or at close. A crashed
   recording then loses at most that chunk's values. Readers see the same thing they see for any
   unsealed chunk.
2. **An amendment is appended.** The value stream gains a record kind that amends an earlier value
   record. Readers apply it, and the terminus never needs a published frame to change.

Answer 1 changes only writer obligations. Answer 2 changes the wire format and every reader.

## Evidence

This finding concerns the text alone. It is demonstrated by comparing the two documents at the
commit above:

```
$ git rev-parse --short HEAD
eac36f1
$ grep -n 'amendable' trace-events.md
1459:the last step's value record amendable, together with the value records after it,
1472:keeping the most recent record amendable is a writer-side obligation, not an
$ grep -n 'reaches `chunk_size` records' ctfs-container.md
1626:2. **When a chunk of a Chunked Compressed Table seals** (§7: it reaches `chunk_size` records), the
$ grep -n 'before the append that sealed it returns' ctfs-container.md
1627:   writer writes, before the append that sealed it returns: the chunk's bytes to their data blocks,
$ grep -n 'value record are appended when the step is complete' ctfs-container.md
1684:   `.idx`. An exec record and its value record are appended when the step is complete, exec record
$ grep -n -i 'amend' ctfs-container.md internal-files.md
ctfs-container.md:374:§2's "Older versions are refused" already states this rule for the version byte, and states it as a MUST that names the value found. §1c extends the same rule to the two fields version 6 adds, and amends one word of §2's: the refusal is of a version the reader does not implement, which is every version other than the ones it reads.
```

The single `amend` hit in `ctfs-container.md` concerns the version byte. Neither container
document has an amendment or withholding rule for value records. A reader who had not seen the
finder's reasoning checked the finding and upheld it as a contradiction. The check corrected the
claim as described under Observed, and lowered the severity from high to medium.

## Related

- `ctfs-container.md` §7 "Writer Protocol" (data before index).
- `2026-11-28-a-step-that-seals-both-streams-publishes-its-exec-record-before-its-value-record.md`
  concerns the same seal and the joint prefix of `steps.dat` and `values.dat`.

## Confirmation

Demonstrated by the document comparison under Evidence, which a program can repeat: the check
fails while `trace-events.md` requires an amendable last value record and `ctfs-container.md`
seals a full chunk with no exception for it. It passes under either answer above. Behind the text,
a writer test would show the failure: a recording whose last step's value record is record 255 of
a `values.dat` chunk, with a result value staged after it and no later step. The writer either
publishes the chunk without the staged value, losing it, or rewrites a published frame. Both
reference writers (`codetracer-trace-format-nim`, `codetracer-trace-format`) need that case
together with the case of trailing non-step records.

## Decision needed

Which rule yields at a full values chunk that holds the last step's value record: does sealing
wait (answer 1), or does the value stream gain an amendment record (answer 2)? The project's order
of authority does not settle it. Both documents are normative, and neither states a precedence
over the other for this case. Answer 1 changes `ctfs-container.md` §6 rules 2 and 5 and the
writers' seal logic. Answer 2 changes `trace-events.md` §"Value Stream Events", every reader, and
the writers.

## 2026-12-05 — re-found and re-checked (spec-review batch k009)

A later pass over the same cluster re-found this finding ("The mandatory terminus amendment conflicts with immutable compressed chunks."). An independent checker, given only the claim and its citations, re-read them at `1b21e57` and returned `holds` (contradiction, medium). Answer 1 (the tail is withheld) is recommended there; it pairs with the joint-prefix reader rule landed in `ctfs-container.md` (`78063a0`).

The decision is put to the operator as Q-k009-2 in the batch's questions, with the options above, a recommendation and drafted wording; this record is closed or continued with the answer.
