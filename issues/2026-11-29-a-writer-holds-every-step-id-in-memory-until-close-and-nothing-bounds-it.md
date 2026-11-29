# A writer holds every step id in memory until close, and nothing bounds it

| | |
|---|---|
| Status | provisional (awaiting decision) |
| Recorded | 2026-11-29 |
| Observed in | codetracer-trace-format-spec @ fc7fc3a |
| Area | `ctfs-container.md` §6 "Durability: a writer publishes every sealed chunk" (rule 4); `internal-files.md` §"`step-map.ns`" |
| Kind | gap |
| Severity | medium |
| Source | spec-review campaign 2026-11-29: report r5ct, finding ctfs-3 (codetracer-pm `072fc210`), whose leftover writer-memory question had no record; gap audit 4 |

## Observed

`ctfs-container.md` §6 "Durability: a writer publishes every sealed chunk", rule 4:

> **Close-time members** -- `step-map.ns` and any other index built from the whole recording --
> are written at close.

`internal-files.md` §"`step-map.ns`": "A line-only trace (no `meta.dat` bit 4) MUST carry it". The
member lists every step id under its `(path_id, line)` key, so a writer must keep enough state to
produce every list at close.

codetracer-pm `spec/Trace-Files/Seek-Based-CTFS-Reader.md` §9.12 "Building Indices During
Recording" (corrected in `072fc210`) states the resulting cost:

> - Memory: O(steps). Every step id is held until close, in one Vec per
>   source line: O(unique_source_lines) Vecs, typically 10K-100K.

Neither document states a bound on a writer's memory, or says that O(steps) is an accepted cost.
The same §6 lists "out of memory" among the ways a recording's process dies, and G6 ("Bounded
per-operation work") bounds a writer's time per operation, not its memory.

Both writers follow the unbounded reading, holding each step id as an 8-byte integer until close:

- `codetracer-trace-format-nim` (`agents` @ `2eb2094`, `dev` @ `cf86366`, the same file),
  `src/codetracer_trace_writer/step_map_builder.nim`: `StepMapBuilder.byPath:
  Table[uint64, Table[uint32, seq[int64]]]`; `recordStep` does `ids[].add(int64(stepId))`, called
  for every step from `multi_stream_writer.nim`. `serialize` encodes at close.
- `codetracer-trace-format` (`agents` @ `47fdf93`, `dev` @ `985dc23`, the same file),
  `codetracer_trace_writer/src/step_map.rs`: `StepMapBuilder.by_path:
  BTreeMap<u64, BTreeMap<u32, Vec<u64>>>`; `record_step` pushes every step id, called for every
  `Step` event from `ctfs_writer.rs`. `serialize` encodes at close.

So a line-only recording of N steps holds at least 8N bytes of step ids until close, plus the
growth slack of each list: 8 GB for 10^9 steps. The member those ids become is about 0.1 byte per
step (`internal-files.md` §"`step-map.ns`", "Why this layout": "run-length gaps, zstd (version 2)
| **0.100**").

## Expected

Not specified. Proposed: the container document states a writer's memory obligation for
close-time members. Either it bounds it (a writer's memory for `step-map.ns` does not grow with the
number of steps beyond a stated figure), or it records O(steps) as a deliberate trade-off, with
its per-step cost and the recording size past which a writer is expected to run out, so that the
cost is a decision rather than an accident of both builders.

## Evidence

Inferred from reading. Nothing was run, and the memory figure is computed from the element types,
not measured.

- Read: codetracer-trace-format-spec `latest` @ `fc7fc3a` (`ctfs-container.md`,
  `internal-files.md`); codetracer-pm `latest` @ `0400ff506`
  (`spec/Trace-Files/Seek-Based-CTFS-Reader.md` §9.12, §6.2); the two writer files at the commits
  above.
- Search before filing (2026-11-29): `issues/` here (24 open records) for `step-map`,
  `StepMapBuilder`, writer memory; `git log -i -S'step-map' -- issues` and
  `git log -i -S'writer memory' -- issues` (no hits); codetracer-pm `issues/` and `milestones/`
  for `step-map` with memory, resident or bound (no record of the writer's memory; the hits are
  about readers and the v2 consumer). The two writer repositories have no `issues/` entry for it.

## Suggested direction

Three options, each with a cost:

1. Accept O(steps) and say so in §6 rule 4 and `internal-files.md`, with the figure. No code
   change; a long recording can still run out of memory and lose `step-map.ns` with it.
2. Encode each line's list incrementally: keep the open run `(previous id, gap, repeat)` per line
   and the varint bytes already produced. Memory falls to the size of the run-length encoding
   (O(runs), well under a byte per step for loops), the bytes written are unchanged, and the
   worst case (no repeated gaps) is still O(steps), at about 2 bytes per step instead of 8.
3. Bound it: spill sorted per-line runs to the file (a temporary keyed member or a chunked stream)
   and merge them at close. Memory is bounded; close costs a merge pass, and the spilled bytes are
   dead space that `ctfs-container.md` §6 "Dead space" must account for.

## Related

- codetracer-pm `spec/Trace-Files/Seek-Based-CTFS-Reader.md` §9.12 states the O(steps) figure; it
  changes with any answer here.
- codetracer-pm `072fc210` (the complexity correction that left this question open).

## Confirmation

Not yet confirmed. The text gap is shown by the quotes above: no sentence in either document bounds
a writer's memory. The cost can be measured, in `codetracer-trace-format`'s
`codetracer_trace_writer` tests and in `codetracer-trace-format-nim`'s writer tests: write
line-only recordings of 10^6, 10^7 and 10^8 steps over a loop of 10 lines, and record the writer's
peak resident memory just before close. Assertion: peak memory grows by at least 8 bytes per step
between sizes. Control: the same recordings with `step-map.ns` disabled (column-aware mode), whose
peak does not grow with the step count. Linux, both writers.

## Decision needed

Is a writer's memory for close-time members bounded, and if so by what? Answers: (a) no, O(steps)
is accepted (supported by §9.12's stated figure and by §6 rule 4 writing the member only at close);
(b) it is bounded by the size of the encoded member (option 2), which keeps the format unchanged;
(c) it is bounded by a fixed figure (option 3), supported by §6's aim that a recording survives
its process running out of memory. The container document is the authority, and it is silent. (a)
changes only text in both repositories; (b) changes both `StepMapBuilder`s; (c) also changes the
container's dead-space accounting and may need a member.
