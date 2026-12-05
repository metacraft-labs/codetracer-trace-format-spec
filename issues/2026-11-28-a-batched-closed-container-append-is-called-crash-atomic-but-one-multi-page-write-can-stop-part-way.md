# A batched closed-container append is called all-or-nothing under a crash, but one write call that spans pages can stop part way

| | |
|---|---|
| Status | provisional |
| Recorded | 2026-11-28 |
| Observed in | codetracer-trace-format-spec @ eac36f1 |
| Area | `ctfs-container.md` §5 "Adding Members To A Closed Container (normative)", "Batching" and "Write ordering"; §6 "Durability" rule 5 |
| Kind | mistake |
| Severity | medium |
| Source | spec-review campaign 2026-11-28, cluster `ctfs-container-and-event-model` (finding 1); independent check made |

## Observed

`ctfs-container.md` §5, "Adding Members To A Closed Container (normative)", **Batching**:

> A set of related members is appended in one call, and its entries are written by one
> write call covering the changed entry bytes. Within one process that write either happens or does
> not, so a crash never leaves part of the set attached.

The same section, **A crash inside the tail write**, accepts that one extending write can be cut
short:

> The tail can be megabytes written in one extending write, so a
> crash can land inside it and leave a file whose length is not a block multiple.

`ctfs-container.md` §6 "Durability", rule 5, scopes durability to the death of the process:

> **"Written" means handed to the operating system** (`write`/`pwrite`): it survives the death of
> the process, not the loss of power.

The entry write of a batch covers the changed slots of the root region, and it may span a page
boundary or several root blocks. A single `write`/`pwrite` on a regular file is not guaranteed to
complete as a unit when the process is killed part way through it. A fatal signal can end it after
some pages are copied. The format already relies on exactly that for the tail write. The batch
then has some of its entries attached. For a data member and its companion index (§7, `foo.dat`
with `foo.idx`), the container holds a chunked stream without its index, or an index without its
stream. No commit marker and no recovery rule covers the case. A reader cannot tell this
half-attached batch from a complete one.

## Expected

Not specified. Proposed: §5 states the atomicity it can deliver and how it delivers it. Either
the batch's changed entries are confined to one page, which the appender refuses when it cannot
meet, or there is a stated commit mechanism, for example the companion index entry written last,
with readers ignoring a data member whose index is absent. And the sentence "that write either
happens or does not" is limited to what the operating system guarantees.

## Evidence

Inferred from reading the document at the commit above. Nothing was run. A reader who had not
seen the finder's reasoning checked the finding. It upheld it with two corrections, both applied
here. First, the trigger needs a multi-page entry write and a process kill inside it, not any
crash. Second, the invariant broken is the §7 data/index pairing. The check also lowered the
severity from high to medium. The claim that a fatal signal can end a buffered multi-page
`write` part way is a statement about the operating system that nobody here has measured. The
confirmation below is that measurement.

## Related

- `ctfs-container.md` §6 "Reader Protocol" (a concurrent reader can already observe a prefix of
  the set, as "Batching" states).

## Confirmation

Not yet confirmed. Owning behaviour: the reference appender, `codetracer-trace-format-nim`
`codetracer_ctfs/container_append.nim` (`ct_container_append_files`).

1. **Probe of the operating system (compatibility test).** A child process `pwrite`s a buffer of
   several pages over a file of known contents, and the parent sends `SIGKILL` at random points
   during the call, repeated many times. Assertion: some runs leave a file in which only a prefix
   of the pages was replaced. Linux ext4 and btrfs and macOS APFS need covering. If no run ever
   tears, the finding is refuted for those platforms and the record closes invalid, with the
   sentence clarified.
2. **Container test.** Append a batch of `foo.dat` + `foo.idx` to a closed container whose root
   region is declared as several blocks, with the two empty slots on different pages. Interrupt
   the entry write after the first page, using the append's fault seam or the probe above, and
   open the result. Assertion: the container lists `foo.dat` without `foo.idx`, or the reverse.
   Control: the same batch with both slots on one page never shows a half-attached pair.

The tests belong in the library's append tests next to the existing "abandon between phases"
test that §5 asks for.

## 2026-12-05 — re-found and re-checked (spec-review batch k009)

A later pass over the same cluster re-found this finding ("Crash-atomic publication is assumed without an implementing mechanism."). An independent checker, given only the claim and its citations, re-read them at `1b21e57` and returned `holds` (mistake, medium). The record stays provisional: the expectation depends on the operating-system probe of its Confirmation (whether a process kill can tear one multi-page `pwrite`), so no spec change was made before that measurement.
