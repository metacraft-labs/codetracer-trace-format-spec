# Trace Events

CodeTracer records program execution as a stream of `TraceLowLevelEvent` values. Each event captures one atomic action: a step to a source line, a function call, a variable binding, etc.

## Event Stream Redesign

Interning events (Path, Function, Type, VariableName) are not part of the event stream. They are stored as CTFS interning tables — append-only variable-size record tables with offset indices:

| Old Event | CTFS Table | Record Content |
|-----------|------------|----------------|
| Path (tag 1) | `paths.dat` + `paths.off` | File path (bytes) |
| VariableName (tag 2) | `varnames.dat` + `varnames.off` | Variable name (bytes) |
| Variable (tag 3) | Removed (legacy) | — |
| Type (tag 4) | `types.dat` + `types.off` | TypeKind (u8) + lang_type (bytes) + specific_info (binary) |
| Function (tag 6) | `funcs.dat` + `funcs.off` | global_line_index (varint) + name (bytes) |

The `ensure_*_id()` API in the trace writer appends a record to the corresponding table and returns its index (0-based). The index is used in subsequent events (Step references path via global line index, Call references function by index, Value references variable name and type by index).

### Benefits

1. **Smaller event stream**: Interning events were ~15-20% of stream volume. Removing them reduces stream size and improves compression ratio.
2. **Random-access interning**: The seek-based reader loads interning tables at startup (they're small: typically 1-5MB total). No need to scan the event stream to discover paths/functions/types.
3. **No ordering dependency**: Events no longer require "Path must appear before Step referencing it." The interning tables are self-contained.
4. **Simpler encoder**: The `ensure_*_id()` call either finds an existing entry or appends a new one. No event emission needed.

### Multi-Stream Architecture

Different UI panels need different data, so the event stream is split into separate streams. Each stream is stored in its own CTFS internal file and can be loaded, compressed, and cached independently.

#### 1. Execution Stream (`steps.dat`) — the main timeline, one record per step

This is what the debugger steps through. Each record is compact and fixed-size where possible.

| Tag | Event | Fields | Size |
|-----|-------|--------|------|
| 0 | AbsoluteStep | global_position_index: varint | ~3 bytes |
| 1 | DeltaStep | delta: signed varint | 2 bytes |
| 2 | Raise | exception_type_id: varint, message_len: varint, message: bytes | varies |
| 3 | Catch | exception_type_id: varint | ~2 bytes |
| 4 | ThreadSwitch | thread_id: varint | 2 bytes |
| 5 | ThreadStart | thread_id: varint | 2 bytes (legacy — present in the current canonical Nim writer; the spec intent is to infer this from the first ThreadSwitch to a new thread_id) |
| 6 | ThreadExit | thread_id: varint | 2 bytes (legacy — present in the current canonical Nim writer; the spec intent is to infer this from the last step in a thread) |
| 7 | — | not allocated; a reader refuses it (§"Column stops are steps") | — |
| 8 | SourceReload | reload_ordinal, changed_count, changed[], in_flight_frames (varints) | varies (only in containers declaring `FLAG_EXT_HAS_SOURCE_RELOAD`; see §"Source Reload Marker (Tag 0x08)") |
| 9 | ContextSwitch | context_id: varint, thread_id: varint | ~3 bytes (only in containers declaring `FLAG_EXT_HAS_LOGICAL_CONTEXTS`; see §"Logical contexts") |

**Every record in `steps.dat` is one exec record, and exec records are what
the other streams index.** Record N of `steps.dat` — whatever its tag — owns
record N of `values.dat` (empty when the record carries no values), and the
`first_step_id` / `last_step_id` of `calls.dat` and the `step_id` of
`events.dat` are exec-record indices in the same numbering. A writer MUST
advance that index for every record it writes to `steps.dat`, including the
records that carry no position (tags 2–6, 8 and 9); a writer
that counted only position-bearing records would attribute every call
boundary, value and I/O event after the first such record to the wrong exec
record, with nothing in the container to reveal the drift. A *logical* step
count, where a tool needs one, is a derived quantity: the number of step
records (`AbsoluteStep`, `DeltaStep`), and no other exec record. A stop at another
column of the line the previous step is on is a step like any other (§"Column
stops are steps"). `Raise`, `Catch`, the thread records, `SourceReload` and `ContextSwitch` are
not steps (§"Which exec records are steps"), and a reader that reports a step count --
`ct-print`'s totals, a C ABI accessor, a debugger's step counter -- MUST NOT
count them. The exec-record count stays available beside it, under its own
name, for the readers that index the other streams by it.

Step records do not carry `call_key`. To find a step's enclosing call, use proportional (interpolation) search on `calls.dat` — each call record stores `[first_step_id, last_step_id]` ranges. This is O(log log C), typically 2-3 iterations, and avoids doubling the step record size.

Raise is emitted when an exception is raised (before unwinding). Catch is emitted when a `try/except` handler catches the exception.

#### 2. Value Stream (`values.dat`) — variable values, parallel-indexed by step

One record per step, containing all variable values visible at that step. This is the largest stream (values are variable-length and numerous).

| Tag | Event | Fields |
|-----|-------|--------|
| 0 | StepValues | count: varint, then count × (name_id: varint, value_len: varint, value: CBOR) |
| 1 | BindVariable | variable_id: varint, place: signed varint |
| 2 | DropVariable | variable_id: varint |
| 3 | DropVariables | count: varint, ids: [varint] |
| 4 | CellValue | place: signed varint, value_len: varint, value: CBOR |
| 5 | CompoundValue | place: signed varint, value_len: varint, value: CBOR |
| 6 | AssignCell | place: signed varint, value_len: varint, new_value: CBOR |
| 7 | AssignCompoundItem | place: signed varint, index: varint, item_place: signed varint |
| 8 | VariableCell | variable_id: varint, place: signed varint |
| 9 | Assignment | to: varint, pass_by: u8, from_len: varint, from: CBOR (the `RValue`) |

A *signed varint* is zigzag then LEB128 (a `Place` is an `i64`). Every value is its CBOR prefixed
by its byte length; "streaming" describes how a writer produces the CBOR, not the framing. This
table is the value stream's only byte grammar.

**Every tag in the table is part of the format.** Tags 1-8 carry the place model (bindings, cells,
compound values and their updates) and tag 9 the assignment model; recorders reach them through
the writer API (`bind_variable`, `register_cell_value`, `register_compound_value`,
`assign_compound_item`, `assign_cell`, `register_variable` (`VariableCell`), `drop_variable`, `drop_variables`, `assign`), and the db-backend consumes
them. A writer MUST be able to write every tag its API exposes, and a reader MUST decode tags 0-9.
A writer that cannot represent an event its caller hands it MUST fail the call, not drop the event
(§"Recorder Integration — A Failed Call Fails the Recording"). Until 2026-10 the Nim writer and
reader handled only tags 0, 2, 3 and 9, so a container the Rust writer produced from a recorder
that binds variables -- the Python recorder emits `BindVariable` -- did not open in the Nim reader,
and the same recorder writing through Nim lost its bindings with a warning.

The value stream is indexed in parallel with the execution stream — record N in `values.dat` corresponds to step N in `steps.dat`. For steps with no variables (possible), the record is empty (just a zero count).

The materialized container stores the value stream as its own seekable CTFS file pair, `values.dat` + `values.idx`, because execution records and value records have fundamentally different sizes and chunking needs. It is gated additively behind the `meta.dat` capability flag `has_value_stream` (bit 10); readers that do not know the bit ignore `values.dat`/`values.idx`.

##### Forward Compatibility and Self-Delimiting Events

1. **Wire layout of tags ≥ 10.** Every value-stream event with tag ≥ 10 is self-delimiting: a varint length prefix follows the tag byte.
   ```
   [tag: u8 (≥ 10)][payload_len: varint][payload: payload_len bytes]
   ```
   A reader that knows the tag reads `payload_len` and decodes the payload; if `pos + payload_len > record_end` it reports a truncation error. Tags 0–9 carry no prefix; each fixes its own layout. The prefix costs one varint per event (one byte for payloads under 128 bytes).
2. **An unknown tag refuses the trace.** A reader that meets an event tag it does not know, of any value, refuses the trace: it publishes nothing from it and reports that the recording requires a newer reader, naming the stream, the record and the tag. When the trace names the format version that produced it (the container header version, the `meta.dat` version), the report names it, so that a product built on the reader can name the CodeTracer version that reads the recording. A reader never skips an unknown event, because the events after it may depend on it, and a trace shown without them would be shown as if it were whole.
3. **What CodeTracer shows.** Opening such a trace fails with "This recording needs a newer version of CodeTracer (version X or later)", X being the first release whose reader knows the format version the trace names, and without the parenthesis when the version is unknown.

##### A value record that does not decode

An empty value record (a zero count) and one that does not decode (a truncated record, malformed
CBOR) are different answers. In `ct-print --json`, the step's entry in `steps` carries
`valuesError`, a string naming the decode failure, when its values could not be decoded, and omits
it otherwise; `values` then holds no entry for that step. A step with no `valuesError` and no entry
in `values` is decoded-empty. The warning on standard error stays. An unknown tag is not this case:
it refuses the whole trace (§"Forward Compatibility and Self-Delimiting Events").
The other JSON modes carry the same field. _Design choice, 2026-12-27._ ☐ Not yet built.

#### 3. Call Stream (`calls.dat`) — call tree records, one per function call

Each record represents a complete function call with entry/exit information.

| Field | Type |
|-------|------|
| function_id | varint |
| parent_key | signed varint (-1 for root) |
| first_step_id | varint |
| last_step_id | varint |
| depth | varint |
| args_count | varint |
| args | args_count × (`varname_id: varint`, `value_len: varint`, `value: streaming CBOR`) |
| return_value_len | varint |
| return_value | streaming CBOR (or the VoidReturn or NotObserved marker) |
| raised_exception_len | varint |
| raised_exception | streaming CBOR, zero-length when the call returned normally |
| children_count | varint |
| children_keys | [varint] × children_count |

**A call that returns no value carries the VoidReturn marker** — the single
byte `0xFF` — as its `return_value`, with `return_value_len` 1; a returned
value is its streaming CBOR. A writer whose API spells "no value" as a none
value (the Rust `TraceWriter`'s `ValueRecord::None`) writes the marker for it,
so the same call reads back the same way from either writer.

**☐ A call whose return value was not observed carries the NotObserved marker** — the single
byte `0xFE` — as its `return_value`, with `return_value_len` 1. A recorder writes it when it
knows that it can't know the value: a shell, for example, gives no way to read the status of
`return $(cmd)` except to run `cmd` again, and a recorder MUST NOT evaluate an expression that
has side effects a second time to obtain a value. The marker says something other than
VoidReturn, which says that the call returned nothing. No value begins with this byte: CBOR
reserves it ([RFC 8949 §3](https://www.rfc-editor.org/rfc/rfc8949#section-3), major type 7 with
additional information 30). A reader MUST show such a return as not observed, never as void,
zero or a missing record. `ct-print --json` and the other JSON modes print `returnNotObserved:
true` on the call and no return value, and omit the field otherwise. A call that exits by an
exception carries VoidReturn, never NotObserved: a reader MUST refuse a record that has the
NotObserved marker and a non-empty `raised_exception`, naming the stream and the record. The
marker is allowed only in a container that declares `FLAG_EXT_HAS_UNOBSERVED_RETURNS`
(`internal-files.md` §"Extended flags (`flags_ext`)"), so a reader built before it refuses the
container by name. A reader MUST refuse the marker in a container that doesn't declare the bit,
naming the bit. Tests: a container with one not-observed, one void and one numeric return reads
back as three different answers from every reader; the marker without the bit is refused; a
reader that doesn't implement the bit refuses the container, naming it. _Design choice,
2026-12-30._

**A call that exits by an exception** carries the exception value, as streaming CBOR, in
`raised_exception`, and the VoidReturn marker as its `return_value`: it returned nothing. A writer
records it with an operation of its own (`register_return_exception`), which closes the innermost
open call exactly as a return does and is refused when no call is open. Every other call has a
zero-length `raised_exception`.

**`call_key` is not stored in the record.** It is the record's position in
`calls.dat`, which is what makes the stream addressable by it.

**Each record is framed by its length.** Inside a decompressed chunk of `calls.dat`, `values.dat`
or `events.dat`, every record is preceded by `record_len: varint`, its byte length, so a chunk is
`(record_len, record)*`. (`steps.dat` records are not framed; each tag fixes its own length.) The
frame is what lets a reader reach record `k` of a chunk without decoding the fields of the `k`
records before it. A reader MUST refuse a record whose fields do not consume exactly `record_len`
bytes, naming the stream and record index. Both writers have always written the frame; the record
tables in this document did not show it until 2026-10.

**Each argument is its own entry, and carries its own `varname_id`.** The
framing is the one `values.dat` tag 0 `StepValues` uses for the same job — a
count, then that many `(name, value)` pairs — and for the same reason: an
argument's NAME is part of what the record is for, and a reader assembling a
`(variable, value)` pair has nowhere else to get it.

A writer MUST NOT collapse the arguments into one entry holding a serialized
vector. That form fits the framing and loses the names, so a reader cannot
tell it from a single-argument call and cannot report the names of the
arguments it did receive. It is spelled out because one reference writer did
exactly that, under a synthetic `varname_id` of 0, and the resulting container
was unreadable to the other implementation's reader — which had never been
pointed at one, so nothing said so.

Each call record's *contents* are finalized when the function returns (not at call entry), so they contain complete information. The `call_key` is a sequential index assigned at call entry, and records are stored in `call_key` order — i.e. **call-entry order**, not completion order. A caller therefore precedes its callees in `calls.dat` (a parent's `call_key` is smaller than every child's), even though the parent finalizes last.

##### Assembling an event stream: storage order is not event order

`calls.dat` is stored in call-entry order because that is what makes it
addressable by `call_key`. A tool that **assembles an event stream** from a
container — `ct-print --events` / `--full`, a DAP trace processor, any UI that
interleaves calls with steps — does not present it in that order. It walks the
steps and emits a `call_entry` at each record's `first_step_id` and a
`call_exit` at its `last_step_id`. Those are two different orders, and the
storage sentence above decides neither of them.

Records routinely share a `last_step_id`. Every frame still open when a
recording ends is finalized with `last_step_id = step_count - 1`, so all of them
report the same one; so does a callee whose caller emits no step between the
callee's return and its own. At that point the completion order is simply not in
the data, and the assembler is choosing it.

**An assembler MUST NOT emit a call's `call_exit` before the `call_exit` of any
call in that call's subtree.** A child's `[first_step_id, last_step_id]` range
lies inside its parent's, so a parent's exit is the last event of its subtree.
An ordering that breaks this renders a frame as outliving its own callee — not a
state the program was ever in, and not one a call tree can represent.

**Where the container does not otherwise distinguish them, an assembler MUST
order `call_exit` events by `last_step_id` ascending, then `call_key`
descending.** A parent's `call_key` is always smaller than every descendant's,
so descending `call_key` places the innermost frame first among any set of
records sharing an exit step, which satisfies the requirement above and is
total. It is pinned as a single ordering, rather than left to each assembler,
so that two implementations reading one container produce one event stream.

Two frames that share an exit step and are *not* related by nesting are
indistinguishable in the records; the rule orders them by descending `call_key`
because it must order them somehow, and that order carries no claim about which
finished first.

`call_entry` is the mirror and needs no tie-break beyond the natural one: emit
at `first_step_id`, ascending `call_key`, which is outermost first.

This is spelled out because it is invisible to the checks a conformance suite
reaches for first. Under either order the count of `call_exit` events is right,
every record decodes, and the return value attached to each one is right. Only a
question about *which* call closed first can see it — and a per-fixture list of
expected function names asks that question only of the fixtures someone wrote it
out for. Derive it from `children_keys` instead and it holds for every fixture:
walk the assembled events and refuse any `call_exit` whose call still has an
unclosed child. See `conformance-testing.md` §"Assert names, not counts".

**An assembler that writes the stream out MUST stream it.** Its peak memory MUST
be bounded by the container's own contents (the decompressed streams and
interning tables, plus per-record indexes over them), not by the size of the
output: it MUST NOT hold the assembled document, or a rendering of it, whole
before writing it. Placing the call and IO records among the steps MUST NOT cost
a scan of every record per step: it needs a lookup by step, built once. The
rendered output of a real program is many times the container's size, because
each step repeats its variables in full. A whole-document assembler therefore
fails on ordinary input, not on unusual input. `ct-print --full` once used about
32 GB and 20 minutes on an 11 MB Python trace of `import black` (309,587 steps,
37,485 calls), with the document held as a tree and every call record scanned at
every step. This rule is about how the stream is produced and does not change
its content: a streamed `--full` or `--events` is byte-identical to the
whole-document rendering of the same container.

#### 4. IO Event Stream (`events.dat`) — I/O events for the event log pane

| Field | Type |
|-------|------|
| kind | u8 (EventLogKind) |
| step_id | varint (cross-reference to execution stream) |
| metadata | length-prefixed bytes |
| content | length-prefixed bytes |

`step_id` serves as the time coordinate — it references the step in `steps.dat` when this I/O event occurred. The event log pane loads pages from `events.dat` directly without touching the execution or value streams.

#### Stream Summary

| Stream | CTFS File | Purpose | Access Pattern | Typical Record Size |
|--------|-----------|---------|----------------|-------------------|
| Execution | `steps.dat` | Step-by-step timeline | Sequential scan, point lookup | 2-4 bytes |
| Values | `values.dat` | Variable values per step | Point lookup (parallel to exec) | 50-500 bytes |
| Calls | `calls.dat` | Call tree | Random access by call_key | 20-200 bytes |
| IO Events | `events.dat` | I/O event log | Paginated scan | 20-1000 bytes |
| Interning | `*.dat` + `*.off` | Paths, functions, types, names | Loaded at startup | Total 1-5MB |

#### Benefits

1. **Event log loads instantly**: `events.dat` is independent, small, directly paginated
2. **Call tree loads independently**: `calls.dat` is indexed by call_key, no step scanning needed
3. **Step navigation is fast**: `steps.dat` records are tiny (2-4 bytes), so chunks hold thousands of steps
4. **Value loading is on-demand**: `values.dat` is loaded only for the current step's variables
5. **Streams compress independently**: DeltaStep-heavy `steps.dat` compresses extremely well; value-heavy `values.dat` gets different Zstd settings

### Varint IDs

Note that ALL IDs in the redesigned events use **varints** instead of fixed u64 LE:
- variable_id, function_id, type_id, name_id: typically 1-2 bytes (values < 16384)
- global_line_index: typically 2-3 bytes
- place: varint (signed zigzag for negative places)

This dramatically reduces per-event size. Combined with DeltaStep, the average event size drops from ~15 bytes to ~4 bytes.

## Event Variants by Stream

Events are no longer in a single stream. Each event type belongs to exactly one of the four streams described above.

### Execution Stream Events (`steps.dat`)

| Tag | Variant | Fields | Description |
|-----|---------|--------|-------------|
| 0 | `AbsoluteStep` | `global_position_index: varint` | Execution stepped to a source position (the first position of every chunk, and wherever it is no longer than the delta) |
| 1 | `DeltaStep` | `delta: signed varint` | Compact step encoding — signed delta from previous step's `global_position_index` |
| 2 | `Raise` | `exception_type_id: varint`, `message_len: varint`, `message: bytes` | Exception raised (before unwinding) |
| 3 | `Catch` | `exception_type_id: varint` | Exception caught by a try/except handler |
| 4 | `ThreadSwitch` | `thread_id: varint` | Execution switched to a different thread |
| 5 | `ThreadStart` | `thread_id: varint` | Legacy — current canonical Nim writer emits this; spec intent is to infer from first ThreadSwitch |
| 6 | `ThreadExit` | `thread_id: varint` | Legacy — current canonical Nim writer emits this; spec intent is to infer from last step |
| 7 | — | — | Not allocated. No writer emits it, and a reader refuses it, naming the tag: a stop at another column of a line is an ordinary step (§"Column stops are steps") |
| 8 | `SourceReload` | `reload_ordinal: varint`, `changed_count: varint`, `changed_count` × (`old_path_id`, `new_path_id`, `generation`: varint), `in_flight_frames: varint` | Source files were reloaded under new path ids; allowed only when `meta.dat` declares `FLAG_EXT_HAS_SOURCE_RELOAD` (see §"Source Reload Marker (Tag 0x08)") |
| 9 | `ContextSwitch` | `context_id: varint`, `thread_id: varint` | Execution switched to a different logical context on an OS thread; allowed only when `meta.dat` declares `FLAG_EXT_HAS_LOGICAL_CONTEXTS` (§"Logical contexts") |

#### Source Reload Marker (Tag 0x08)

A `SourceReload` record marks the point in the execution stream at which one
or more source files the program was executing changed and were re-registered
as new versions (see `internal-files.md` §"`paths.dat` path versions"). It is a
timeline annotation, not a position:

```
[Tag: 0x08]
  reload_ordinal:   varint   1 for the trace's first marker, then +1 per marker
  changed_count:    varint   >= 1
  changed[]:        changed_count × {
                      old_path_id: varint   the version steps resolved to before
                      new_path_id: varint   the version they resolve to after
                      generation:  varint   the observer's generation, >= 2
                    }
  in_flight_frames: varint   frames still running the old version
```

Requirements:

* **Declared, or refused.** A writer emits `SourceReload` records only in a
  trace whose recorder declared `FLAG_EXT_HAS_SOURCE_RELOAD` at open
  (`internal-files.md` §"Extended flags (`flags_ext`)"), and refuses one
  otherwise; a declared trace may contain none. A reader MUST refuse tag 0x08, by name, in a container that does
  not declare the flag. Skipping is not an option: the record's length is not
  recoverable without decoding it, so a skip re-reads its payload as further
  records and yields a shorter, plausible stream instead of an error.
* **`reload_ordinal`** is 1 for the first marker of a trace and increases by
  exactly one per marker, so two markers are never indistinguishable.
* **`changed_count` MUST be at least 1**; a marker that records a reload
  without recording what changed cannot be told apart from one whose files
  were lost.
* **Each change names two distinct path ids that were both registered before
  the marker** (they index `paths.dat`). Equal ids would mean the reload minted
  no new version, so the steps after it would be attributed to the version
  before it.
* **`generation` MUST be at least 2.** Generation 1 is the content the process
  started with, so a reload is generation 2 or later. It is the observer's
  number, one higher than the 0-based version ordinal of the path in the
  container; the marker records it rather than leaving the mapping implied.
* **`in_flight_frames`** is how many frames were still executing the old
  version when the marker was written. Steps of those frames legitimately
  follow the marker and resolve to `old_path_id`; the marker is not a clean
  cut, and a consumer MUST NOT treat every later step of that file as the new
  version.
* **It occupies an exec record and nothing else.** Like the thread records it
  owns an (empty) value record and advances the exec-record index. It carries
  no `global_position_index`, does not change the running position a following
  `DeltaStep` is relative to, and is not a step: a reader
  MUST NOT resolve it to a source location or count it as a logical step.

#### Logical contexts

OS threads and logical contexts (coroutines, fibers, interleaved scripting altitudes that yield
to each other on one OS thread) have separate id spaces, so the two cannot collide.
_Design choice, 2026-12-27; the rules on id 0, on a `ThreadSwitch` and on a chunk's start,
2026-12-30._ ☐ Not yet built.

* **`ThreadSwitch`, `ThreadStart` and `ThreadExit` name OS threads only**, and so does every other
  `thread_id` in the container (a crossing span's included, `nested-trace-correlation.md` §1.5).
* **`ContextSwitch` (tag 9) records a switch of logical context.** It carries the context's id and
  the OS thread it now runs on, which is the thread of the last `ThreadSwitch` before it. When no
  `ThreadSwitch` precedes it, as on a single-threaded host, its `thread_id` names the OS thread the
  recording runs on, and that thread is then in force as if a `ThreadSwitch` to it had preceded the
  record. This does not count as a `ThreadSwitch` for "A chunk names its thread" (§"Encoding Rules"). A reader refuses a `ContextSwitch` whose `thread_id` differs from the thread in force,
  naming the record.
* **A context id names one logical context for the whole recording** and is never reused, whatever
  the VM does with its own handles. Id `0` names no context: `ContextSwitch` with id `0` says that
  the thread went back to code that runs in none.
* **The context in force** is the one the last `ContextSwitch` named. A `ThreadSwitch` to another
  thread ends it: the steps after it run in no context until the next `ContextSwitch`. A writer that
  switches to a thread whose code runs inside a context therefore writes the `ThreadSwitch` and then
  the `ContextSwitch`, also when that thread was in the same context before. A context that moves
  between OS threads is visible as a `ContextSwitch` naming a different `thread_id`. A recording
  without cooperative scheduling writes no `ContextSwitch`.
* **A chunk names its context.** While a context is in force, a new `steps.dat` chunk opens with a
  `ContextSwitch` naming it, after the `ThreadSwitch` that §"Encoding Rules" ("A chunk names its
  thread") puts there. None is added when the chunk's first other record is a `ContextSwitch` or a
  `ThreadSwitch` to another thread; if it is a `ThreadSwitch` to the thread in force, the
  `ContextSwitch` follows it. An opening `ContextSwitch` is the added one if it names the context
  already in force; after a seek, only the previous chunk tells. The added record is treated like the added `ThreadSwitch`: it
  owns an empty value record, it does not close the open step, and it is not shown as a switch of
  the program. A chunk that opens without a `ContextSwitch` starts in no context.
* It occupies an exec record and is not a step (§"Which exec records are steps").
* **Declared, or refused.** A writer emits `ContextSwitch` records only in a trace whose recorder
  declared `FLAG_EXT_HAS_LOGICAL_CONTEXTS` (`flags_ext` bit 3) at open, together with
  `FLAG_EXT_STEPS_CHUNK_THREAD` (`internal-files.md` §"Extended flags (`flags_ext`)"), and refuses
  one otherwise; a declared trace may contain none. A reader MUST refuse tag 9, by name, in a
  container that does not declare the flag, and a container that declares it without
  `FLAG_EXT_STEPS_CHUNK_THREAD`. A reader built before the flag refuses a declared container at
  open, because it refuses every extended bit it does not implement, rather than failing at its
  first `ContextSwitch`. Containers written before the change carry no tag 9 and read unchanged.

### Value Stream Events (`values.dat`)

Each tag's byte layout is the table of §"2. Value Stream (`values.dat`)"; this table names what
each tag means.

| Tag | Variant | Description |
|-----|---------|-------------|
| 0 | `StepValues` | All variable values visible at this step |
| 1 | `BindVariable` | Bind a variable to a memory place |
| 2 | `DropVariable` | Drop a single variable |
| 3 | `DropVariables` | Drop multiple variables (end of scope) |
| 4 | `CellValue` | Cell value at a place |
| 5 | `CompoundValue` | Compound value at a place |
| 6 | `AssignCell` | Assign to cell |
| 7 | `AssignCompoundItem` | Assign to compound item |
| 8 | `VariableCell` | Associate variable with cell |
| 9 | `Assignment` | Variable assignment or parameter passing |

### Call Stream Records (`calls.dat`)

Call records are not tagged events — each record is a complete function call written when the function returns.

| Field | Type | Description |
|-------|------|-------------|
| `function_id` | varint | Reference to the `funcs.dat` interning table |
| `parent_key` | signed varint (-1 for root) | Parent call's `call_key` |
| `first_step_id` | varint | First step in this call |
| `last_step_id` | varint | Last step in this call |
| `depth` | varint | Call stack depth |
| `args_count` | varint | Number of arguments |
| `args` | args_count × (`varname_id: varint`, `value_len: varint`, `value: streaming CBOR`) | One entry per argument — see §"Call Stream (`calls.dat`)" |
| `return_value_len` | varint | Byte length of `return_value` |
| `return_value` | streaming CBOR (or the VoidReturn or NotObserved marker) | Return value |
| `raised_exception_len` | varint | Byte length of `raised_exception`; 0 when none |
| `raised_exception` | streaming CBOR | Present if call ended with unhandled raise |
| `children_count` | varint | Number of child calls |
| `children_keys` | [varint] × children_count | Child call keys |

`call_key` is the record's position in `calls.dat`, not a stored field. Within a chunk each record is preceded by `record_len: varint` (§"Call Stream (`calls.dat`)", "Each record is framed by its length").

### IO Event Stream Records (`events.dat`)

IO event records are not tagged — each record has a fixed structure.

| Field | Type | Description |
|-------|------|-------------|
| `kind` | u8 (EventLogKind) | Event category |
| `step_id` | varint | Cross-reference to execution stream step |
| `metadata` | length-prefixed bytes | Event metadata |
| `content` | length-prefixed bytes | Event content |

### Interning Tables (unchanged)

| Old Event | CTFS Table | Record Content |
|-----------|------------|----------------|
| Path (tag 1) | `paths.dat` + `paths.off` | File path (bytes) |
| VariableName (tag 2) | `varnames.dat` + `varnames.off` | Variable name (bytes) |
| Variable (tag 3) | Removed (legacy) | — |
| Type (tag 4) | `types.dat` + `types.off` | TypeKind (u8) + lang_type (bytes) + specific_info (binary) |
| Function (tag 6) | `funcs.dat` + `funcs.off` | global_line_index (varint) + name (bytes) |

### Removed Events

The following events from the legacy single-stream format have been removed or subsumed:

| Old Tag | Old Variant | Disposition |
|---------|-------------|-------------|
| 7 | `Call` | Subsumed by call records in `calls.dat` |
| 8 | `Return` | Subsumed by call records in `calls.dat` (return_value field) |
| 25 | `VoidReturn` | Subsumed by VoidReturn marker in call records |
| 9 | `Event` | Moved to `events.dat` as IO event records |
| 10 | `Asm` | Removed (unused by current recorders) |
| 20 | `ThreadStart` | Removed (can be inferred from first ThreadSwitch to a new thread_id) |
| 21 | `ThreadExit` | Removed (can be inferred from last step in a thread) |
| 23 | `DropLastStep` | Removed (no longer needed — multi-stream writer can correct in place) |

## Key Sub-types

### ValueRecord (tagged enum, serialized as CBOR)

| Variant | Fields |
|---------|--------|
| `Int` | `i: i64`, `type_id: usize` |
| `Float` | `f: f64`, `type_id: usize` |
| `Bool` | `b: bool`, `type_id: usize` |
| `String` | `text: String`, `type_id: usize` |
| `Sequence` | `elements: Vec<ValueRecord>`, `is_slice: bool`, `type_id: usize` |
| `Tuple` | `elements: Vec<ValueRecord>`, `type_id: usize` |
| `Struct` | `field_values: Vec<ValueRecord>`, `type_id: usize` |
| `Variant` | `discriminator: String`, `contents: ValueRecord`, `type_id: usize` |
| `Reference` | `dereferenced: ValueRecord`, `address: u64`, `mutable: bool`, `type_id: usize` |
| `Raw` | `r: String`, `type_id: usize` |
| `Error` | `msg: String`, `type_id: usize` |
| `None` | `type_id: usize` |
| `Cell` | `place: i64` |
| `BigInt` | `b: Vec<u8>` (base64 in JSON), `negative: bool`, `type_id: usize` |
| `Char` | `c: char`, `type_id: usize` |
| `ValueRef` | `ref_id: u32` |

All compound variants (`Sequence`, `Tuple`, `Struct`, `Variant`, `Reference`) carry an optional `ref_id: Option<u32>` field used for cyclic value encoding (see below). The field is omitted for leaf values.

## Cyclic Value Encoding

Languages like Python, Ruby, and JavaScript allow cyclic object references:

```python
a = []
a.append(a)  # a[0] is a itself
```

The `ValueRecord` type supports cycles through two mechanisms:

### Value Reference (ValueRecord variant)

A new `ValueRecord` variant:

```
ValueRef { ref_id: u32 }
```

Tag in CBOR: map with `{"kind": "ValueRef", "ref_id": N}`

### Encoding Protocol

During value encoding, the encoder maintains a mapping from object identity (memory address or language-level `id()`) to a monotonically increasing reference ID. Only compound values take an ID: a leaf is always encoded inline and never enters the mapping. IDs start at 1; `ref_id` 0 means "no ID", so a compound encoded with 0 can never be referred to. An ID is scoped to one encoded value (one CBOR payload); a `ValueRef` names an ID defined earlier in the same payload, and a decoder refuses one that names no such ID.

```
seen: HashMap<ObjectId, u32>
next_ref_id: u32 = 1

function encode(obj):
    if obj is a leaf:
        return encode_leaf(obj)
    if obj.id in seen:
        return ValueRef { ref_id: seen[obj.id] }
    
    ref_id = next_ref_id
    next_ref_id += 1
    seen[obj.id] = ref_id
    
    // Encode normally (recurse into children)
    record = encode_fields(obj)
    record.ref_id = ref_id  // Tag this node with its ref_id for the decoder
    return record
```

### Decoding Protocol

The decoder builds the inverse mapping:

```
refs: HashMap<u32, ValueRecord>

function decode(record):
    if record is ValueRef:
        return refs[record.ref_id]  // Return previously decoded node
    
    refs[record.ref_id] = record  // Register before recursing (handles cycles)
    decode children...
    return record
```

### Wire Format

In the CBOR payload of value events, each `ValueRecord` that might be part of a cycle carries an optional `ref_id` field:

```json
{
  "kind": "Struct",
  "ref_id": 1,
  "field_values": [
    {"kind": "ValueRef", "ref_id": 1}
  ],
  "type_id": 5
}
```

The `ref_id` field is omitted for leaf values (Int, Float, Bool, String, None) that cannot be part of cycles.

### Impact on Existing Traces

- Old traces without `ref_id` fields remain readable (the field is optional)
- Old decoders encountering `ValueRef` treat it as an unknown variant (graceful degradation)
- The `ref_id` adds 0 bytes for leaf values and ~5-10 bytes for compound values (CBOR map entry)

## Streaming Value Encoder API

### The Problem

Current flow: `Python object -> ValueRecord tree (heap allocated) -> CBOR bytes -> output buffer`

Each value encoding allocates `Vec<ValueRecord>` for sequences, `Box<ValueRecord>` for variants/references, `String` for text values -- all thrown away after CBOR serialization. For a moderately complex object (e.g. a 50-field struct containing nested lists), a single value event may allocate dozens of heap objects that exist only to be serialized and immediately freed.

### The Solution

Direct flow: `Python object -> CBOR bytes in output buffer` (single pass, zero intermediate allocation)

The recorder walks the object graph in the target language (Python, Ruby, JS, etc.) and calls streaming encoder methods that append CBOR bytes directly to the output buffer. A hash table (keyed by object identity) tracks visited objects for cycle detection. No intermediate `ValueRecord` tree is constructed.

### C FFI API

```c
// Start encoding a value event (tag 5: variable_id + CBOR payload)
void trace_writer_begin_value(trace_writer_t w, uint64_t variable_id);

// Compound value openers -- append CBOR map/array header, register ref_id
void trace_value_begin_struct(trace_writer_t w, uint32_t type_id, 
                               uint32_t field_count, uint32_t ref_id);
void trace_value_begin_sequence(trace_writer_t w, uint32_t type_id,
                                 uint32_t element_count, int is_slice,
                                 uint32_t ref_id);
void trace_value_begin_tuple(trace_writer_t w, uint32_t type_id,
                              uint32_t element_count, uint32_t ref_id);
void trace_value_begin_variant(trace_writer_t w, uint32_t type_id,
                                const char* discriminator, uint32_t ref_id);
void trace_value_begin_reference(trace_writer_t w, uint32_t type_id,
                                  uint64_t address, int is_mutable,
                                  uint32_t ref_id);

// Leaf value writers -- append complete CBOR value
void trace_value_write_int(trace_writer_t w, int64_t value, uint32_t type_id);
void trace_value_write_float(trace_writer_t w, double value, uint32_t type_id);
void trace_value_write_bool(trace_writer_t w, int value, uint32_t type_id);
void trace_value_write_string(trace_writer_t w, const char* text, uint32_t type_id);
void trace_value_write_none(trace_writer_t w, uint32_t type_id);
void trace_value_write_raw(trace_writer_t w, const char* text, uint32_t type_id);
void trace_value_write_error(trace_writer_t w, const char* msg, uint32_t type_id);

// Cycle reference -- append ValueRef record
void trace_value_write_ref(trace_writer_t w, uint32_t ref_id);

// Close compound value
void trace_value_end(trace_writer_t w);

// Finish the value event (closes the CBOR payload, writes to output stream)
void trace_writer_end_value(trace_writer_t w);
```

### Scalars are written in CBOR's own types

A leaf value goes into `values.dat` as the CBOR type that denotes it:
`trace_value_write_int` writes a CBOR integer, `trace_value_write_bool` a CBOR
boolean, and **`trace_value_write_float` a CBOR float** — half, single or
double, whichever round-trips the value, since a reader decodes all three to
the same number.

**A float is NOT written as text.** It is stated because it was: the JSON
projection of a `Float` carries its value as a decimal string — JSON cannot
express an infinity or a NaN, and `"inf"`, `"+inf"`, `"-inf"` and `"nan"` are
the spellings it uses — and one reference implementation shared a single
serializer definition between the two formats, so the text form reached
`values.dat` as well. CBOR encodes the non-finites natively and needs no such
workaround, and a binary format should not inherit a text format's limits.

The symptom was that the other implementation's reader refused every container
carrying a float, with *"invalid type: floating point `2.5`, expected a
string"* — but only because the two forms are different CBOR types. Had both
been text, the divergence would have been invisible.

A reader SHOULD accept any CBOR numeric type where a float is specified.
Writers choose the narrowest float that round-trips, and an implementation may
encode a whole-numbered float as an integer; refusing those would make a value
unreadable on the strength of how its producer chose to pack it.

### Usage Example (Python recorder pseudocode)

```python
def encode_value(writer, obj, seen):
    obj_id = id(obj)
    if isinstance(obj, int):
        # A leaf: encoded inline, never given a ref_id.
        trace_value_write_int(writer, obj, ensure_type_id(writer, "Int"))
        return
    if obj_id in seen:
        trace_value_write_ref(writer, seen[obj_id])
        return
    
    ref_id = len(seen) + 1   # ids start at 1; 0 means "no ref_id"
    seen[obj_id] = ref_id
    
    if isinstance(obj, list):
        type_id = ensure_type_id(writer, "List")
        trace_value_begin_sequence(writer, type_id, len(obj), False, ref_id)
        for elem in obj:
            encode_value(writer, elem, seen)
        trace_value_end(writer)
    elif isinstance(obj, dict):
        # ... similar
```

### Internal Implementation

The streaming encoder maintains a stack of compound values being built:

```nim
type
  CompoundFrame = object
    kind: CompoundKind  # struct, sequence, tuple, variant, reference
    expectedChildren: int
    writtenChildren: int

  StreamingValueEncoder = object
    buffer: ptr SafeBuffer     # Points to the TraceWriter's event buffer
    stack: array[32, CompoundFrame]  # Fixed-size stack (max nesting depth 32)
    stackDepth: int
    payloadStart: int          # Position where CBOR payload began (for length patching)
```

When `begin_struct` is called:
1. Write CBOR map header (field_count + 2 for "kind" and "type_id" and optionally "ref_id")
2. Write "kind" key + variant name
3. Write "type_id" key + value
4. If ref_id != 0 (0 means the value takes no ID): write "ref_id" key + value
5. Push frame onto stack

When leaf value writers are called within a compound:
- Write the CBOR field name (for structs) or just the value (for sequences)
- Increment writtenChildren

When `end` is called:
- Pop frame, verify writtenChildren == expectedChildren

When `end_value` is called:
- Verify stack is empty
- The CBOR payload is complete in the buffer

### Key Properties

1. **Zero intermediate allocation**: No ValueRecord tree, no Vec, no Box, no String copying
2. **Single pass**: Bytes are appended during the object walk, not after
3. **Bounded stack**: Fixed 32-entry stack (max nesting depth) -- no heap allocation
4. **Cycle safe**: The `seen` hash table is maintained by the caller (the recorder), not by the encoder
5. **Compatible**: The CBOR output is byte-identical to what the current two-pass approach produces

### TypeRecord

- `kind: TypeKind` (u8 enum -- Seq, Set, HashSet, OrderedSet, Array, Varargs, Struct, Int, Float, String, CString, Char, Bool, Literal, Ref, Recursion, Raw, Enum, Enum16, Enum32, C, TableKind, Union, Pointer, Error, FunctionKind, TypeValue, Tuple, Variant, Html, None, NonExpanded, Any, Slice)
- `lang_type: String` -- the language-level type name
- `specific_info: TypeSpecificInfo` -- one of:
  - `None`
  - `Struct { fields: Vec<FieldTypeRecord> }` where each field has `name: String`, `type_id: usize`
  - `Pointer { dereference_type_id: usize }`

### EventLogKind (u8 enum)

The `kind` byte of an `events.dat` record (and of the legacy `Event` event) is the recorder's
`EventLogKind`, by ordinal. The table is the enum recorders build against,
`codetracer_trace_types::EventLogKind`, in its declaration order:

| Value | Kind | Recorded for |
|-------|------|--------------|
| 0 | `Write` | Output to stdout, or an unspecified write |
| 1 | `WriteFile` | A write to a named file's contents, copying a file onto its destination included |
| 2 | `WriteOther` | A write no other kind describes -- a pipe, a device, a host channel |
| 3 | `Read` | Input from stdin, or an unspecified read |
| 4 | `ReadFile` | A read from a named file |
| 5 | `ReadOther` | A read no other kind describes |
| 6 | `ReadDir` | Reading a directory's entries -- listing it |
| 7 | `OpenDir` | Opening a directory |
| 8 | `CloseDir` | Closing a directory |
| 9 | `Socket` | A socket operation |
| 10 | `Open` | Opening a file |
| 11 | `Error` | An uncaught exception or error |
| 12 | `TraceLogEvent` | A message the program or recorder logged into the trace |
| 13 | `EvmEvent` | An EVM host event (Stylus, EVM recorders) |
| 14 | `WriteStderr` | Output to stderr |
| 15 | `Exec` | Running a program: a command, a spawned child process, an `exec` of the process image |
| 16 | `ReadEnv` | Reading an environment variable, or testing whether one is set |
| 17 | `WriteEnv` | Setting or removing an environment variable |
| 18 | `Stat` | Asking about a filesystem entry without reading it -- whether it exists, its type, size, times or permissions; searching a path list for one |
| 19 | `CreateDir` | Creating a directory, copying a directory tree onto its destination included |
| 20 | `RemoveDir` | Removing a directory |
| 21 | `RemoveFile` | Removing a file |
| 22 | `Rename` | Renaming or moving a file or directory |
| 23 | `ChangeDir` | Changing the process's current directory |

Values 24-255 are unassigned. Values 14-23 are allocated by `meta.dat` version 7; see
§"The kinds of meta.dat version 7".

Requirements (meta.dat version 6 onward):

- **A kind round-trips exactly.** A writer MUST store the ordinal its recorder gave, and a reader
  MUST report that ordinal, as that kind, to its caller -- `ct-print`, the db-backend, an FFI
  accessor. Neither side may map it onto a coarser set. Every value in the table stays allocated,
  whether or not a current recorder emits it, so that every ordinal keeps its meaning.
- **An unassigned value is refused.** A writer MUST NOT write one, and a reader MUST refuse a record
  that carries one, naming the value, rather than substitute a kind for it.

Requirements (meta.dat version 7 onward):

- **The exact kind, and `*Other` only when none fits.** A recorder MUST give an operation the kind
  in the table that describes it, and MUST NOT use `WriteOther` or `ReadOther` for an operation
  that another kind describes. Stderr is `WriteStderr`, not `WriteOther`; running a command is
  `Exec`; an environment change is `WriteEnv`. `WriteOther` and `ReadOther` remain for a channel
  the table has no name for, so that such an event is still recorded rather than dropped.
- **One event, the kind of its effect on its target.** An operation that both reads and writes is
  recorded as one event, whose kind is what it does to the entry it names last: copying a file
  writes its destination (`WriteFile`), copying a directory tree creates its destination
  (`CreateDir`), moving either renames it (`Rename`). Deleting is not writing: removing a file is
  `RemoveFile`, removing a directory `RemoveDir`, removing an environment variable `WriteEnv`.
- **Reads are events too.** An operation whose outcome the program observes -- an environment
  lookup (`ReadEnv`), an existence test (`Stat`), a directory listing (`ReadDir`), a line from
  stdin (`Read`) -- is recorded like the writes, so that a replay can show what the program saw.
- **The content says what happened, the kind says what kind of thing it was.** The kind does not
  carry the operation's arguments or result; a recorder puts those in the record's `content` (and,
  where it has one, the stream or target in `metadata`). A reader MUST NOT infer a kind from the
  content.

#### The kinds of meta.dat version 7

The ten kinds were allocated from a survey of what every recorder emitted under version 6, looking
for an operation that the fourteen kinds could not express and that a recorder therefore stored as
a nearer one:

| Kind | What recorders stored instead (version 6) |
|------|-------------------------------------------|
| `WriteStderr` | `WriteOther`, by the Python, JavaScript and BEAM recorders and the PHP recorder's design for its stderr hook: stderr is the one standard stream without a kind of its own, and apart from the NimScript tracer's rows below it was the only thing any recorder stored as `WriteOther` |
| `Exec` | `WriteOther`, by the NimScript tracer (`exec`) |
| `WriteEnv` | `WriteOther`, by the NimScript tracer (`putEnv`, `delEnv`) |
| `ReadEnv` | nothing: the NimScript tracer recorded no event for `getEnv` or `existsEnv` |
| `Stat` | nothing: the NimScript tracer recorded no event for `fileExists`, `dirExists`, `getLastModificationTime` or `findExe` |
| `CreateDir` | `WriteFile`, by the NimScript tracer (`mkDir`, `cpDir`) |
| `RemoveDir` | `WriteFile`, by the NimScript tracer (`rmDir`) |
| `RemoveFile` | `WriteFile`, by the NimScript tracer (`rmFile`) |
| `Rename` | `WriteFile`, by the NimScript tracer (`mvFile`, `mvDir`) |
| `ChangeDir` | `OpenDir`, by the NimScript tracer (`cd`), which opens nothing |

What the survey left alone, and why:

- **`Write` and `Read` for a contract's or VM's state.** The Cairo, Leo, TON, Miden and other
  blockchain recorders store a storage or mapping access as `Write`/`Read` with the store named in
  `metadata`. That is the table's "unspecified write"/"unspecified read", which those kinds have
  always admitted; it is not a squeeze into `*Other`, and a storage kind would be a separate
  decision about chain state, not about I/O.
- **The native recorder's syscall log.** `codetracer-native-recorder` writes its own
  `eventlog.dat` member with its own kind enum; it does not write `events.dat`, so this table does
  not govern it.
- **Remove versus delete-file-and-directory.** `RemoveFile` and `RemoveDir` are two kinds, as
  `ReadFile` and `ReadDir` are, because they are two operations (`unlink`, `rmdir`) a debugger
  user tells apart. `Rename` is one, because `rename` is one operation for either.
- **The current directory, read.** Reading the process's current directory, its arguments or its
  executable path observes the process's own state, not the outside world, and is not an I/O
  event.

**Why a version, and not just the values.** A version 6 reader already refuses a record carrying
14-23, naming it, so it cannot mislabel one. But it refuses it only when it reaches the record:
it opens the trace, shows its steps, and fails when the event log is paged in. Moving `meta.dat` to
version 7 makes the same reader refuse the trace at open, by the version, with nothing shown that
it will later have to take back. A version 7 reader reads version 7 only, as version 6 readers read
version 6 only: pre-1.0 there is no compatibility shim, and fixtures are regenerated.

**Why this is spelled out.** Until this revision the table here listed a different nine-value enum
(`Stdout`, `Stderr`, `Stdin`, ..., `Log`) that no implementation used, and the implementations
filled the gap three different ways. The Rust writer stored the recorder's ordinal. The Nim writer's
API had a four-value `IOEventKind` (stdout, stderr, file op, error), so it collapsed every kind into
one of four on write -- `EvmEvent` was stored as `TraceLogEvent` (12) -- and collapsed again on read.
The db-backend decoded on-disk bytes 1, 2 and 3 as that API's ordinals (`WriteOther`, `WriteFile`,
`Error`), not as `EventLogKind`'s (`WriteFile`, `WriteOther`, `Read`), so it mislabelled even the
Rust writer's records. A Stylus recording, whose host events are all `EvmEvent`, therefore read back
as other kinds, and its test had to stop asserting the kind. Every recording in the measurement
corpus carries only kinds 0, 4, 11 and 12 -- the four the Nim API could express.

**Size.** The kind is one byte in either case, so preserving it adds nothing to the record. It can
affect compression only through the variety of kinds a recording actually uses.
`measurements/2026-10-format-efficiency.md` §"`events.dat` kinds" measures a stress case for its
corpus by re-expanding every collapsed kind pseudo-randomly within its class; the cost it reports
is one measured figure for that corpus, not a proven maximum or a ceiling for every recorder, and almost all of it is one corpus
of 962,000 log events. A recorder that uses one kind for each kind of event pays nothing.

## Raw Byte Fidelity

Trace recorders must preserve the exact bytes present in memory for all captured values. The trace format must not transform, validate, or sanitize value data during recording.

### Requirements

1. **No UTF-8 validation**: String values may contain invalid UTF-8, surrogate pairs, or arbitrary byte sequences. The recorder captures the raw bytes without validation or replacement.

2. **No null termination**: Byte buffers may contain embedded null bytes (`\0`). The recorder uses length-prefixed encoding, not null-terminated C strings.

3. **No encoding conversion**: The recorder does not convert between encodings (e.g., Latin-1 to UTF-8). The original bytes are stored as-is.

4. **Byte string encoding**: All captured values use CBOR **byte strings** (major type 2) in the wire format, not text strings (major type 3). Text strings (major type 3) are reserved for trace metadata (field names, type names, function names) where UTF-8 validity is guaranteed by the recorder itself.

### Wire Format

In the CBOR payload of value events:

| Field | CBOR type | Reason |
|-------|-----------|--------|
| ValueRecord string values (`text` in String, `r` in Raw) | Byte string (type 2) | May contain invalid UTF-8 |
| Variable names | Text string (type 3) | Controlled by recorder, always valid UTF-8 |
| Function names | Text string (type 3) | Controlled by language runtime |
| Type names | Text string (type 3) | Controlled by language runtime |
| CBOR map keys ("kind", "type_id", etc.) | Text string (type 3) | Fixed vocabulary |

### C FFI Implications

The streaming value encoder C API uses `const uint8_t* data, size_t len` pairs instead of `const char*` for value data:

```c
// Old (wrong — truncates at null, assumes UTF-8):
void trace_value_write_string(trace_writer_t w, const char* text, uint32_t type_id);

// New (correct — preserves arbitrary bytes):
void trace_value_write_string(trace_writer_t w, const uint8_t* data, size_t len, uint32_t type_id);
void trace_value_write_raw(trace_writer_t w, const uint8_t* data, size_t len, uint32_t type_id);
```

### Display Layer

The debugger UI (not the recorder) is responsible for:
- Attempting UTF-8 decoding for display
- Showing hex escape sequences for non-UTF-8 bytes
- Indicating encoding issues (e.g., "contains invalid UTF-8")

This separation ensures the trace is a faithful record of program state, regardless of how the UI chooses to present it.

### Known Issues in Current Recorders

These must be fixed as part of the byte fidelity audit:

| Recorder | Issue | Fix |
|----------|-------|-----|
| Python (PyO3) | `value.extract::<String>()` does UTF-8 validation, may reject or transform surrogates | Use `value.extract::<Vec<u8>>()` or `value.as_bytes()` |
| Python (PyO3) | `value.str()` calls Python `str()` which may transform repr | Capture `bytes` representation where possible |
| C FFI | `const char*` parameters truncate at `\0` | Use `(const uint8_t*, size_t)` pairs |
| Nim FFI | `cstring` parameters truncate at `\0` | Use `(ptr byte, cint)` pairs |
| Ruby | `to_s` may transcode strings | Use `bytes` method to get raw encoding |
| All | CBOR text string (type 3) for values | Switch to byte string (type 2) |

## Removed members: `events.log` and `events.fmt`

Before the split streams, a container carried the whole recording as one stream of
`TraceLowLevelEvent`s in `events.log` -- CBOR, or later a "split-binary" envelope encoding -- with
`events.fmt` naming which. The split streams above replace it entirely, and it is not part of the
format:

- A writer MUST NOT write `events.log` or `events.fmt`.
- A reader MUST refuse a container whose root directory has an entry for either member, whatever its
  size, naming it, before it reads any stream; it MUST NOT read the rest of such a container as if
  the member were absent. A container written that way is a legacy
  recording, and a reader that half-read it would show a trace with its steps missing.

The refusal is the whole of a reader's obligation: no reader decodes the old stream, and there is no
conversion path in the format. The `TraceLowLevelEvent` tags in §"Removed Events" survive only as
the names the split streams' records were derived from.

## Source Location Addressing

Step events address source locations through a single varint, `global_position_index`. The index is a linear address into a *per-trace global position space* that subsumes the older line-only `global_line_index` scheme.

### The address is a prefix sum, and nothing else

There is exactly one scheme. An address is a position in a per-trace space
built by concatenating files in file-id order; it is **not** a packing of
`(file_id, line)` into disjoint bit-fields.

A bit-field packing — `(path_id << 32) | line`, or any other fixed stride —
is not this format. It is excluded on three grounds, and readers must not
accept it:

* It bounds the trace. A shift of 32 caps both the file count and the lines
  per file, and neither limit belongs in a container whose whole point is to
  hold whatever a program did.
* It defeats the varint. §"Varint IDs" budgets `global_line_index` at 2-3
  bytes and the average event at ~4. A shifted address costs 5 bytes for
  every file after the first, because the file id sits above bit 32 — a
  ~50% inflation of the step stream on any multi-file trace. A prefix-sum
  address stays proportional to the program's total line count, which is
  small enough to varint well and to delta-encode between neighbouring
  steps.
* It cannot be told apart from a real address. Both schemes produce
  well-formed integers from the same field, a container records no
  discriminator, and both inverses always return a plausible `(file, line)`.
  A reader handed the wrong one does not fail — it answers a location that
  was never in the trace.

### Per-File Contiguous Integer Ranges

Each source file registered in the trace's path interning table (`paths.dat`) is assigned a contiguous half-open integer range `[file_base, file_base + file_size)` in the global position space. The ranges are laid out in file-id order with no gaps:

```
file 0:  [0,                              file_size_0)
file 1:  [file_size_0,                    file_size_0 + file_size_1)
file 2:  [file_size_0 + file_size_1,      ...)
...
```

`file_size` depends on the addressing mode:

| Addressing mode | `file_size` | Address semantics |
|-----------------|-------------|-------------------|
| Line-only (legacy / column extension off) | `line_count` | Each integer addresses one line. The decoder maps `global_position_index → (file, line)`. |
| Line + column (column extension on) | `sum(line_lengths)` | Each integer addresses one (line, column) pair with 1-based columns. The decoder maps `global_position_index → (file, line, column)`. |

`line_lengths[i]` is the number of addressable column positions on line `i`. Implementations are free to clamp `line_lengths[i]` to `actual_column_count_of_line_i + 1` so the trailing "one past EOL" position (used for end-of-line breakpoints, statement end markers, and the implicit newline) gets its own address.

There is one sizing rule, not two: **`file_size` is the number of
positions the file has.** The rows above differ only in what a position
*is* — an addressable column in one mode, a line in the other — so the
counts are in different units (bytes on one axis, lines on the other)
while the rule that consumes them is the same. Implementations MUST
compute both through the same function. A file sized by one rule in the
writer and another in a reader shifts the base of every file after it,
and a position then resolves into the wrong file at a line number that is
in range and therefore unrefusable.

`file_size` MUST NOT be zero: a file with no positions shares its base
with the next file, and the two are indistinguishable at decode.

**Where the sizes come from.** In line + column mode the per-line table
in each `paths.dat` record carries them. In line-only mode the file's
`line_count` is carried by the same record when `meta.dat` bit 14
(`FLAG_HAS_LINE_COUNT_TABLE`) is set — see
[internal-files.md](internal-files.md) §"`paths.dat` line-count table".
A line-only trace *without* that bit records no sizes at all, and a
reader can only apply a convention its writer also applied; the
conventional value is `100000` addresses per file. Writers SHOULD set bit
14. The convention is not merely unrecorded but unsound above its own
ceiling: a file with more than `100000` lines addresses positions inside
the *next* file's range, which is a well-formed address of a location
that was never recorded.

Because such an address is in-space, **no reader can detect it.** A
writer that records `line_count` therefore MUST refuse a step whose line
exceeds it, at the point of registration, where the file's size is known.

### Decoding `global_position_index`

Given a varint `p` and the per-file cumulative-size table, the decoder resolves `(file, line, column)` as follows:

1. **Binary-search the file table** on cumulative `file_base` to find the file `f` such that `file_base[f] ≤ p < file_base[f] + file_size[f]`. Cost: `O(log F)` where `F` is the number of registered files.
2. **Compute the in-file offset** `q = p - file_base[f]`.
3. **Line-only mode:** `line = q + 1` (lines are 1-based). Done. The inverse is `global_index(file_id, line) = prefix_sums[file_id] + (line - 1)` — see [internal-files.md](internal-files.md) §"Global Line Index", which carries the encode side and a note on the off-by-one this pair had until 2026-09.
4. **Line + column mode:** Binary-search the file's per-line cumulative-length table to find the line `l` such that `line_base[l] ≤ q < line_base[l] + line_lengths[l]`. Then `column = q - line_base[l] + 1`. Cost per resolution: `O(log L)` where `L` is the number of lines in file `f`.

Total decode cost is `O(log F + log L)` per step. Cumulative-sum tables are computed once at trace open (typically a few hundred kilobytes for a large multi-file trace) and cached in memory; per-step lookups are then two binary searches and add no I/O.

### Encoding Rules for Step Records

Step records reference source locations through `global_position_index` (absolute) or signed deltas of `global_position_index` (delta). The compact variants are documented in §"Compact Step Encoding".

A delta within the same line moves through column positions only (small magnitude, typically ±1 to ±N where N is the line length). A delta that crosses a line boundary jumps by at least `current_column + 1`. A delta that crosses a file boundary jumps by potentially millions. Which moves are written as deltas is fixed by §"Encoding Rules": those whose delta is strictly shorter than the position.

### Back-Compatibility

The position-index scheme is a strict superset of the legacy line-index scheme:

* Pre-extension traces have no per-line offset table. Their step records' `global_position_index` values are interpreted as `global_line_index` (each integer addresses one line). Readers surface the column slot as `None` (Rust `Option<u32>`, Nim `Option[uint32]`).
* The presence of the per-line offset table — and therefore the column-aware decoding — is signalled by a `meta.dat` flag bit. See §"Reader Behaviour and Back-Compat".
* A line-only trace's per-file `line_count` table is signalled by its own bit (14, `FLAG_HAS_LINE_COUNT_TABLE`) and is independent of the column extension. It changes no step record and no address arithmetic — only where the `file_size` values in §"Per-File Contiguous Integer Ranges" come from. A trace without it is sized by the `100000`-per-file convention, as every line-only trace was before the bit existed.

The on-wire encoding of `global_position_index` (varint) is identical to the legacy `global_line_index` (varint). The interpretation changes; the bytes do not.

## Compact Step Encoding

Step events use two variants for efficient encoding. Both variants address source locations through `global_position_index` (see §"Source Location Addressing"). When the column extension is disabled, `global_position_index ≡ global_line_index` and the legacy line-only decoding applies.

### AbsoluteStep (Tag 0)

Used for the first position of every `steps.dat` chunk, and wherever the position's varint is no longer than the delta's (§"Encoding Rules").

```
[Tag: 0x00] [global_position_index: varint]
Total: 3-4 bytes typical (1 tag + 2-3 varint bytes)
```

### DeltaStep (Tag 1)

Used when the delta's varint is strictly shorter than the position's (§"Encoding Rules"). Stores the signed delta from the previous position record's `global_position_index`.

```
[Tag: 0x01] [delta: signed varint]
Total: 2 bytes typical (1 tag + 1 varint for delta ±63)
```

The signed varint uses zigzag encoding: `(delta << 1) ^ (delta >> 63)`, then unsigned LEB128.

| Delta range | Varint size | Total event size |
|-------------|------------|-----------------|
| ±63 | 1 byte | 2 bytes |
| ±8191 | 2 bytes | 3 bytes |
| ±1048575 | 3 bytes | 4 bytes |

A delta is written only where it is strictly shorter than the position itself; otherwise the record is an AbsoluteStep (§"Encoding Rules").

### Encoding Rules

These rules are normative for writers: two writers given the same recording write the same
`steps.dat`, byte for byte. They bind readers only where §"Reading" says so.

**The cursor.** Position records -- `AbsoluteStep` (0) and `DeltaStep` (1) -- each leave a running
position, the *cursor*, at the position they denote. Every other record (tags 2-6, 8 and 9) leaves it
where it was. There is one cursor for the whole stream, whatever thread a
record belongs to, and it does not survive a chunk boundary: each `steps.dat` chunk (§"Chunked
Compression") starts without one.

**The rule.** For each position record, with `p` its `global_position_index`:

1. If it is the first position record of its chunk, it is an `AbsoluteStep`. That holds whatever
   records precede it in the chunk: a chunk that opens with a `ThreadSwitch` or a `Raise` still has
   its first position written absolute.
2. Otherwise, with `d = p - cursor`: if the varint of `zigzag(d)` is strictly shorter than the
   varint of `p`, it is a `DeltaStep`.
3. Otherwise -- the position's varint is no longer than the delta's -- it is an `AbsoluteStep`.

So each record takes the shorter encoding, and a tie goes to the `AbsoluteStep`. The encoding
never decides whether a record is a step: both forms are steps, and a stop at another column of the
line the previous step is on is encoded by the same rule as any other (§"Column stops are steps").

There is no other case. In particular, calls, returns, thread and context switches and source reloads force
nothing: a position after a call is written by rule 2 or 3 like any other.

**A chunk names its thread.** In a recording that declares `FLAG_EXT_STEPS_CHUNK_THREAD`
(`internal-files.md` §"Extended flags (`flags_ext`)"), once it holds a `ThreadSwitch`, every later
`steps.dat` chunk opens with one that names the current thread, also when the thread did not change. The
first position after it is an `AbsoluteStep`, as rule 1 says.

- The writer adds this record just before the chunk's first other record. If that record is a
  `ThreadSwitch` itself, none is added. A recording that ends at a chunk boundary gets no new
  chunk for it.
- It is an exec record like any other and owns an empty value record. It isn't an event of the
  program: it does not close the open step, and values staged after it still belong to that step.
- A `first_step_id` taken there names the record after the last added one. A `start_step` is the
  count of exec records so far and may name an added record.
- An opening `ThreadSwitch` is the added one if it names the thread already current. After a seek,
  only the previous chunk tells.

The rule starts at the first `ThreadSwitch`, because a writer can't know earlier that a second
thread will come. *Design choice, 2026-12-21.* ☐ Not yet built.

**Reading.** A reader decodes a chunk by itself, starting without a cursor:

- With `FLAG_EXT_STEPS_CHUNK_THREAD`, a chunk's first step runs on the thread that the chunk's
  opening `ThreadSwitch` names. A chunk that opens without one lies before the recording's first
  `ThreadSwitch`, so its steps up to that record run on the recording's first thread, whose
  id may be unknown. Without the
  flag, a reader that seeks into a chunk doesn't know the thread until it has found the nearest
  earlier `ThreadSwitch`. It never guesses: it searches, or reports the thread as unknown.

- A `DeltaStep` that comes before the chunk's first `AbsoluteStep` has nothing to be relative
  to. A reader MUST refuse it, naming the chunk; it MUST NOT resolve it against `0`, and
  MUST NOT carry a cursor over from the previous chunk. Either would turn a damaged or non-conforming
  chunk into well-formed positions that were never recorded.
- After the anchor a reader accepts both forms wherever they occur. Which form a writer chose is the
  writer's obligation, checked by the cross-writer tests, not something a reader re-derives.

**Why this rule (measured).** `measurements/2026-10-format-efficiency.md` §"`steps.dat`" compares
nine candidate rules on 1,042 recordings in 25 corpora -- each recorder's own test programs and
examples plus larger programs in each language: 5.6 million exec records.

- *Size as stored.* Once zstd has run, every rule but "always absolute" lands within a few percent
  of the others, because the stream is tiny either way -- about 0.1 byte per record. "Shorter
  encoding, ties to absolute" is the smallest overall, 2.6% below this section's previous rule
  (absolute after every call and return, delta whenever it fits three bytes), and within 1% of the
  smallest rule on 16 of the 25 corpora, more than any other. It is not uniformly best: on programs
  whose whole position space is below 128, every position is a one-byte absolute, which costs up to
  10.5% (Circom) and saves up to 51% (PolkaVM) on recordings of a few hundred records. Absolutes win
  after compression because a jump to a given target -- a loop head, a function's first line -- is
  the same `AbsoluteStep` from every source, and therefore a repeated string for zstd, while its
  delta differs with every source. A tie therefore goes to the `AbsoluteStep`.
- *Decode speed* does not separate the rules that delta-code small moves: inflating and decoding a
  chunk costs 6.2-6.3 ns per record in WASM (ruzstd) and 2.6-2.8 natively (C zstd) under every one
  of them, within run-to-run noise. "Always absolute" is 30-37% slower.
- *Anchors.* No reader uses an `AbsoluteStep` at a call or a return. Every reader decodes a chunk on
  its own: the Rust `StepStreamReader`, the db-backend's live-follow source, and Nim's single-step
  `stepAbsoluteGlobalLineIndex`. So the anchor a reader needs is the first position of each chunk,
  and the old rule's call and return anchors cost bytes for nothing. The Nim writer anchored a chunk
  only when its first *record* was a step; every Ruby recording in the corpus has a first chunk that
  opens with a thread record followed by an unanchored delta.

### Column stops are steps

Every recorded stop is a step, whether the recorder stops once per line or at several columns of
one line. A step is written as `AbsoluteStep` or `DeltaStep` by §"Encoding Rules"; there is no
separate column record, and tag 7 is not allocated. In a column-aware trace a step's
`global_position_index` addresses a `(line, column)` pair (§"Source Location Addressing"), so a stop
at another column of the same line is a step whose delta is small. For `x = f(a) + g(b)`, recorded
with stops at `f(a)` and at `g(b)`:

```
step n      AbsoluteStep or DeltaStep   ->  (line, column of f(a))
step n + 1  DeltaStep(+k)               ->  (line, column of g(b))
```

* **Step numbering counts every stop.** `logicalStepCount`, a step index saved in a link, a
  bookmark or a test expectation, and a comparison of two traces all count each stop. No encoding
  choice -- where a chunk boundary falls, a tie in §"Encoding Rules" -- changes how many steps a
  recording holds or which one a step index names. A trace with column stops holds more steps than
  a line-only trace of the same program, because it recorded more stops.
* **The recording does not decide what "Next" means.** The replay engine's movement policy
  chooses whether a step command moves to the next line or to the next stop within the line:
  `codetracer-specs` `spec/GUI/Debugging-Features/Debugger-Controls.md` §"Source-line step-over"
  and its statement-granularity controls. `FLAG_SUPPORTS_COLUMN_MOTIONS` (`internal-files.md`
  §"Column-Aware Capability Flags") says whether a trace's stops are sharp enough for the
  within-line policy.
* **A reader refuses tag 7**, naming the tag and the chunk, as it refuses any tag this table does
  not allocate. `meta.dat` version 8 is the version in which a column stop is a step; a reader
  refuses every other version by name before it reads the step stream (`internal-files.md`
  §"Version History").
* **Cost.** A stop at another column of the same line is a `DeltaStep` with a one-byte delta for a
  move of up to 63 columns: two bytes before compression, like a line step. A stop at a column of
  another line is one step to that position. §"Column Extension Cost" has the measurements. A step
  record with a separate column field (a flag byte, a line delta and a column delta) measured
  +84% to +102% raw bytes per step over the line-only baseline on every corpus
  (`tracing-formats-benchmarks` `results/ctfs_column_extension/REPORT.md`), which is why the
  column lives in the one-dimensional position and not in a field of its own.

### paths.dat per-line offset table

The column extension adds a per-line length table so the decoder can resolve `(line, column)` from an in-file offset. Two layouts are under consideration.

#### Layout A — inline per-file table in `paths.dat`

Each path record in `paths.dat` is extended to carry its per-line length table after the existing path bytes:

```
paths.dat record (column-extension on):
  path_len: varint
  path_bytes: [u8] × path_len
  line_count: varint
  line_lengths: [varint] × line_count       (zigzag-encoded delta from previous line length)
```

Notes:

* `line_lengths[0]` is encoded as an absolute zigzag varint; subsequent entries are deltas from `line_lengths[i-1]`. The empirical distribution of line lengths in source code is heavily centred around 20-80 chars with low variance line-to-line, so delta-encoding is expected to halve the bytes per line vs raw absolute lengths.
* Pre-extension `paths.dat` records have no `line_count` field. Readers detect the extension via the `meta.dat` flag (see §"Reader Behaviour and Back-Compat") and parse the extra fields only when the flag is set.
* `paths.off` (offset companion) keeps pointing to record starts; no schema change.

#### Layout B — companion stream `paths.lineoffsets.dat`

The line-length tables are pulled out of `paths.dat` into a parallel CTFS internal file:

```
paths.lineoffsets.dat:
  For file_id 0..F-1, in file-id order:
    line_count: varint
    line_lengths: [varint] × line_count    (zigzag-delta encoded)

paths.lineoffsets.off (optional):
  offset of file_id i's record in paths.lineoffsets.dat
```

Notes:

* `paths.dat` itself is unchanged; readers that ignore the column extension don't see any extra bytes in their I/O path.
* Reading source-file paths (a frequent operation in the UI, e.g. populating a file picker) doesn't pull line-length data into cache.
* Costs one extra CTFS internal file per trace.

#### Choice — Layout A

**Layout A is the chosen layout.** Reasons:

1. `paths.dat` is already loaded at trace open as part of the interning-table warm-up; appending per-line data adds I/O exactly when the reader is already paying it.
2. The total per-line data is small (a few hundred KB for a 10K-line trace), estimated <1% of total trace size — cache pressure is negligible.
3. Fewer CTFS internal files = simpler container layout, simpler sharded-trace logic (see `ctfs-container.md`).

Layout B remains documented as a fallback. If a real column-aware recorder (P6.4-P6.6 in the campaign that landed this extension) surfaces measurable cache-thrash on path-only lookups (e.g. UI file picker), revisit.

### Reader Behaviour and Back-Compat

The column extension is signalled by a flag bit in `meta.dat`. See `internal-files.md` §"Metadata (meta.dat)" for the flag layout: every bit of the u16 `flags` word is allocated, and a reader refuses every `meta.dat` version but the one it reads.

**Allocation:** bit 4 — `FLAG_HAS_COLUMN_AWARE_STEPS`. When set:

* Per-line offset tables are present in `paths.dat` (Layout A — see §"paths.dat per-line offset table" and `internal-files.md` §"paths.dat Layout A").
* Step records' `global_position_index` addresses `(line, column)` pairs, not lines.
* A stop at another column of a line is an ordinary step (§"Column stops are steps").

When `FLAG_HAS_COLUMN_AWARE_STEPS` is clear (legacy default):

* `global_position_index ≡ global_line_index` — single-axis line addressing.
* No per-line offset tables.
* Step records address lines only.

Reader rules:

1. A reader MUST honour both modes (load per-line tables when the flag is set; surface `column` as `None` when clear). Every reader of a `meta.dat` version that allocates bit 4 understands it, so no reader meets the bit as unknown: a reader of an older version refuses the newer version by name instead of misdecoding the step stream.
2. Writers MUST NOT mix column-aware and line-only step records within a single trace. The flag is trace-global.

`FLAG_HAS_COLUMN_AWARE_STEPS` is a *wire-format* flag — it says columns
are present, not that they are sharp enough for breakpoint placement or
per-column motion. Two separate **capability** flags tell the GUI
whether per-column affordances should be enabled:

* bit 6 — `FLAG_SUPPORTS_COLUMN_BREAKPOINTS`: recorder's columns are
  sharp enough to place a breakpoint at a specific `(line, column)`.
* bit 7 — `FLAG_SUPPORTS_COLUMN_MOTIONS`: recorder supports per-column
  step over / in / out (step predicate fires per statement-start, not
  per line).

When either capability bit is clear, the GUI MUST disable the
corresponding affordance. See `internal-files.md` §"Column-Aware
Capability Flags" for the full contract.

### Compression Impact

In a typical trace, ~80-90% of steps are sequential lines within a function (delta +1 or small positive). With DeltaStep:

- Most steps: 2 bytes (down from 17 bytes) — 8.5x reduction
- Function entry/return: 3-4 bytes (AbsoluteStep with varint)
- Weighted average: ~2-3 bytes per step

Combined with Zstd compression on the already-compact delta stream, effective per-step storage drops below 1 byte.

#### Column Extension Cost (empirical, P6.2)

Measured on five synthetic 100k-step per-language step corpora (`python_co_positions`, `js_sourcemap_minified`, `cpp_dwarf`, `rust_dwarf`, `cairo`), with each within-line move written as a two-byte record (a tag and a zigzag varint, the form a within-line `DeltaStep` has) and each move to a column of another line as a line step followed by such a record. A single `DeltaStep` to the position is never longer before compression than those two records, so the raw figures bound the cost from above:

* **Step stream raw growth:** +1.9% to +20.3% over the line-only baseline (depending on within-line column-motion density). Best case JS-minified (almost all within-line, +1.9%); worst case Rust DWARF (mostly line transitions, +20.3%).
* **Step stream after Zstd:** absolute cost stays under **1.0 byte/step** on every corpus (worst case 0.897 B/step on `js_sourcemap_minified`).
* **`paths.dat` growth (Layout A):** per-line offset table adds roughly `line_count × 1-2 bytes` per file. For a 10K-line trace, ~10-20 KB total — typically <1% of total trace size.

**Budget framing.** The earlier "≤10% total trace size increase" target was relative to a line-only baseline that compresses extraordinarily well (0.095-0.40 B/step after Zstd, dominated by `+1` line deltas that Zstd run-length-collapses). No column-aware encoding can stay within +10% of that figure, by construction. The correct budget formulation is in **absolute bytes-per-step**: column-aware traces cost **< 1.0 B/step after Zstd** on every measured corpus, which on a 10M-step trace is on the order of ~10 MB of column data on top of the ~4 MB line-only baseline.

The synthetic-corpus numbers are subject to revision once column-aware recorders ship (Python `co_positions`, DWARF column extraction, Cairo). Re-run the bench against real traces before treating the absolute figures as final.

### Chunked Compression

Events are grouped into **chunks** of `chunk_size` records (default: 4096). Each chunk is independently Zstd-compressed and independently decodable: its first position record is an `AbsoluteStep`, and in a recording that declares `FLAG_EXT_STEPS_CHUNK_THREAD` and holds a thread switch it opens with the current thread and, while a context is in force, the current context (§"Encoding Rules"), so a reader that seeks to a record inflates and decodes that one chunk and nothing before it. Chunks contain **only compressed data** -- no inline headers. All metadata lives in companion index streams.

```
steps.dat:  [compressed_chunk_0][compressed_chunk_1][compressed_chunk_2]...
steps.idx:  [chunk_size: u32][offset_0: u64][offset_1: u64]...
```

The companion index `steps.idx` starts with the records-per-chunk count (u32 LE), followed by one u64 byte offset per chunk. To seek to a specific record, compute `chunk = record_id / chunk_size`, read the byte offset from the index, and decompress only that chunk. The full companion index format is [ctfs-container.md](ctfs-container.md) §7.

Default Zstd compression level: 3.

## Recorder Integration — A Failed Call Fails the Recording

A writer API has calls that return nothing — a step, a variable, a thread
switch — and calls whose failure value callers routinely ignore, such as an
interned id. When such a call fails, whether by refusing its input (a step past
its file's recorded line count, a path with no recorded size under the
line-count table) or by an internal error, the event it carried is not in the
container.

* **Writers MUST NOT let that pass as success.** The failure is remembered, and
  finishing the recording — `trace_writer_close` in the C ABI,
  `finish_writing_trace_events` in the Rust `TraceWriter` — finalizes the
  container, so what was recorded can be inspected, and then FAILS, naming the
  first such failure.
* **No internal error may cross an API boundary as success.** An exception
  inside an entry point is caught there and reported as that entry point's
  ordinary failure.
* **One refusal is a notice, not a failure:** a return with no matching call.
  A recorder that attaches mid-execution sees returns from frames it never saw
  enter; there is no call record for them to close and nothing in the
  container depends on them. It is reported and the recording is not failed.

## Recorder Integration — Starting a Recording

`start(path, line)` is the first writer call a recorder makes after its paths are
registered, and it is **not** merely a cursor move. It emits three things, in this
order, and **every** implementation of it does so — the C ABI's
`trace_writer_start` as much as a safe wrapper, because a recorder should not
have to know which writer it was handed in order to produce a well-formed call
tree. A recorder therefore MUST NOT register `<toplevel>` itself: doing so opens
the frame twice.

1. the **`<toplevel>` function record**, at `(path, line)`;
2. the **opening `Call`** of that function, with no arguments;
3. the **entry step** at `(path, line)`.

```
Function { path_id, line, name: "<toplevel>" }   -> function_id 0
Call     { function_id: 0, args: [] }            -> call_key 0, depth 0
Step     { path_id, line }                       -> the entry step
```

### `<toplevel>` is the call tree's root and its id is fixed

`<toplevel>` MUST be the **first** function a recording interns, so that it receives
**`function_id` 0**, and its call MUST be the first call, so that it receives
**`call_key` 0** at **`depth` 0**. Readers rely on this: the call tree is rooted at
`call_key` 0, and a recording whose first call is a user function has no root to hang
the tree from. Writers SHOULD assert the identity rather than assume it — the
reference implementation does exactly that, with
`assert!(function_id == TOP_LEVEL_FUNCTION_ID)` where `TOP_LEVEL_FUNCTION_ID` is
`FunctionId(0)`.

The name is literally `<toplevel>`, in angle brackets. It is not a placeholder for the
entry function's own name: a recording of a program whose entry point is `main` has
BOTH a `<toplevel>` frame at depth 0 and a `main` frame at depth 1, and a reader
showing a call tree shows the former as the root.

### The entry step is part of `start`, not the recorder's first `register_step`

A recording contains **one more step than the recorder emitted** — the entry step,
which `start` emits. A recorder that calls `start(p, 1)` and then `register_step` N
times produces **N + 1** steps.

This is stated normatively because the two reference writers disagreed about it, in
opposite directions, and neither was wrong by its own documentation:

- the pure-Rust `AbstractTraceWriter::start` registered `<toplevel>` and its call but
  emitted **no step**;
- the Nim C ABI's `trace_writer_start` emitted **the step** — its docstring says
  *"Record the initial step (entry point)"* — but registered **no `<toplevel>`**.

A container written by one and read by a consumer written against the other is off by
one step, or has no call-tree root, with nothing in the container to say so. Both
behaviours are defensible readings of *"start recording at the entry point"*, which is
why the contract is pinned here rather than left to each writer's own documentation.

### Consequences a recorder author should expect

- **Step counts.** Any assertion of the form *"the container has as many steps as the
  host emitted"* is off by one. Compare against `emitted + 1`, or against the
  positions the recorder asked for, which does not depend on the count at all.
- **Function and call counts.** A recording with no user function calls still has
  **one** function and **one** call.
- **The first step's position** is the entry point's, not the first event the
  recorder produced.

---

## Recorder Integration — Staging Values

A writer that buffers one step at a time — `register_step` opens a step, and the
next step, call, or return flushes it together with everything staged in between
— will be handed variables at moments when no step is open. This is not a
recorder behaving badly. It is the normal shape for two very common cases:

* **A binding whose value is only known after a call returns.** `let x = f()`
  reaches the writer as `call` / `step` / `return` / `variable x`, because the
  value does not exist until `f` has returned, and the return has already
  flushed the step.
* **A call's arguments.** Recorders stage each argument as a call argument
  before `register_call` and as a step variable right after it, once the
  `register_call` has flushed the caller's step. The step variable is meant for
  the callee's first step, where the argument is in scope. (Staging the step
  variable *before* `register_call` puts it on the caller's step when one is
  open.)

Those values are said to be staged **in the gap**, and what a writer does with
them is a correctness question, not a housekeeping one.

### The rule

**Values staged while no step is open MUST attach to the next step the writer
emits, and the writer MUST NOT emit a step of its own to carry them.**
The one exception is a call that returns without a step (§"A call that returns
without a step").

Carrying them forward is correct on the format's own terms: `StepValues` is "all
variable values visible at this step", and the next step is the first step at
which they are visible. It also needs no new policy — it is what a line-only
writer has always done.

Two tempting alternatives are both wrong, and both have shipped:

**Do not park them on a record that is not a step.** A thread record, a raise,
a catch, a context switch or a source reload is not a step (§"Which exec records are steps"). A
value record written parallel to one sits at an exec index that no step
occupies: it is unreachable from `variables_at` for
every step in the trace, so the values are written and then never readable. The
container finalizes, decodes cleanly, holds one value record per exec index, and
is *short* — see `conformance-testing.md` §"A record that is empty for two
different reasons". **This is worse than discarding them**, because a discard at
least leaves the value count matching the step count, whereas this leaves a
container in which nothing at all indicates something is missing.

**Do not synthesize a step somewhere else to hold them.** Emitting one at the
callee's declaration site, or at the previous step's position, or at line 1, puts
a step in the exec stream that the recorder never asked for and the program never
executed. A reader that seeks to it lands where the program never was; the step
count stops matching what the recorder emitted, and no recorder author can
predict it, because whether the extra step appears depends on whether a value
happened to be staged at that moment. It is the same class of defect as folding a
column into a line-only address: a plausible position that is not a real one.

### A call that returns without a step

The rule has one exception. When no step is emitted between a `register_call`
and its matching return, the values staged after that `register_call` — the callee's argument variables, and anything else staged
while the callee had no step — MUST be discarded at the return. They belong to
the callee's frame. The step they were waiting for is the callee's first step,
which never came, and the next step the writer emits is the caller's. Carrying
them to it shows a callee's arguments as variables of the caller, one frame too
shallow. The arguments are not lost: they stay on the call record's `args`.
Values staged *before* that `register_call` are in the caller's gap (a binding
such as `y` in `y = f()` followed by `g(x)`) and keep the rule above. So do
values staged after the return.

### Which exec records are steps

Only a step record (`AbsoluteStep`, `DeltaStep`) opens a step, and every step record does, a stop
at another column of the line the previous step is on included. The other exec records -- a thread
switch, start or exit, a context switch, a raise or a catch, a source reload -- close the open step like a call or a
return does, and each owns a value record that stays **empty**: values staged after one of them
attach to the next step, like values staged after a call. (The `ThreadSwitch` and the
`ContextSwitch` that only open a chunk are the exception: §"Encoding Rules", §"Logical contexts".) A value written into such a record sits
at an exec index `variables_at` never answers for, which is the first failure above.

### One `StepValues` event per record, first

A step's value record holds at most one `StepValues` event (tag 0), carrying every value of the
step in the order the values were registered, and it is the record's first event; the step's other
value-stream events follow it in the order they were registered. Values carried forward to a step,
or amended into it at the terminus below, join that one event rather than opening a second.

### Where the recording ends with values still staged

Carry-forward needs a terminus. When a recording ends with values staged and no
further step coming, **those values MUST NOT be lost** — a writer that discards
them finalizes a container that is short in exactly the way described above, with
the same absence of any signal.

**They attach to the last step the writer emitted, and the writer MUST NOT add a
step to carry them.** The last *step*, not the last exec record: when thread or
other non-step records follow the last step, the values still go to the step's
record, and the non-step records stay empty. A streaming writer therefore keeps
the last step's value record amendable, together with the value records after it,
until a later step makes it final or the recording ends. The last step is the step
that was current when they were staged, so it is where they are visible; and
adding one would break the count guarantee this specification states elsewhere
without qualification — a recording
has **exactly N + 1 steps** for a recorder that emitted N (§"The entry step is
part of `start`, not the recorder's first `register_step`"). A terminus that adds
a step makes the total depend on whether a value happened to be staged when the
recording ended, which is not something a recorder author can predict, and turns
a stated guarantee into an approximation.

Concretely: the writer amends the last step's value record. It can always do so,
because it never publishes that record before a later step makes it final: a full
`values.dat` chunk that holds it is held back (`ctfs-container.md` §6,
"Durability" rule 2). Keeping the most recent record amendable is a writer-side
obligation, not an excuse to emit a second step.

Where there is no last step either — values staged by a recorder that never
recorded one — there is nothing to attach them to, and the writer MUST fail the
close by name rather than finalize a container that silently omits them. Note
that `start` emits the entry step, so this is only reachable by a writer whose
recording never started.

### What this asks of a recorder

A recorder does not have to rely on the writer getting this right, and the
recorders that read best do not. Holding a value until the next step is known and
registering it there makes the recorder's own intent explicit, keeps it correct
against writers that have not been fixed, and is the only form in which the
recorder — rather than the writer — decides which step a value belongs to.

---

## Recorder Integration — Column-Aware Steps

This section is the integration contract for recorders that want to emit
column-aware traces. The wire-format pieces (§"Column stops are steps",
`paths.dat` Layout A, `meta.dat` bit 4) are documented above; this
section pins down the *recorder-side* API surface and the per-language
coverage matrix.

### Canonical Recorder Integration Pattern

The canonical sequence — driven by the Rust safe wrapper in
`codetracer-trace-format` (`NimTraceWriter`) — is:

```rust
// Once, before start(): opt in to column-aware encoding. Sets
// meta.dat bit 4, so every step addresses a (line, column) pair.
writer.enable_column_aware_steps();

// Once per source path, before start(): register the path together
// with the per-line byte-length table that the reader needs to
// decode (line, column) from global_position_index. `lengths[i]`
// is the byte length of line i (1-based source index) plus 1 for
// the "one past EOL" position.
writer.register_path_with_line_lengths(path, &lengths);

// Start recording at the entry point.
writer.start(path, line);

// Per stop: emit a column-aware step. When `column` is Some(c),
// the writer emits one step at (line, c). When `column` is None,
// the writer falls back to a line-only step and the reader
// surfaces column=None for that step.
for (path, line, column) in steps {
    writer.register_step_with_column(path, line, column);
}
```

**One call, one step.** `register_step_with_column` emits exactly one
step record, at the position of `(line, column)`, encoded by §"Encoding
Rules". A recorder that stops at several columns of one line calls it
once per stop, and each call is a step. There is no call that moves the
column without making a step.

### A column needs a file with a column axis

`register_path_with_line_lengths` is what gives a file a column axis. A file
registered without one — an empty table, because the source was not readable at
the path the recorder named — is sized in the position space by the line-only
fallback, where **one address is one line**. A column delta added to such an
address does not name a column. It names a later line, and the result decodes as
`line + column - 1` with nothing in the container to say the position was ever
about a column.

This is neither hypothetical nor rare. A recorder that resolves source paths out
of debug information gets unreadable paths whenever it records somewhere other
than the build machine, and a recorder fed generated or fetched sources may have
no local file at all. Measured in the Solana recorder: every file went untabled,
and every step after the first reported a line that was wrong by its own column
— decoding cleanly, with plausible line numbers.

**A writer MUST NOT fold a column into the address of a file that has no
per-line table.** Readers already decline to decode a column for such a file and
fall back to line-only, so a writer that accepts one is producing positions its
own reader refuses to read.

A column always arrives with a step, and the writer **keeps the step**: it
emits it at its line, line-only, and reports the dropped column on the
writer's diagnostic channel. The line is a position the recorder actually
observed; refusing the whole step to punish the column throws that away,
and a missing step is far harder to notice than a missing column.

**A recorder SHOULD NOT offer the column at all** for a file it knows has no
table — and it does know, being the party that supplied, or failed to supply,
the lengths. Tracking which paths came back with a non-empty table and passing
`None` for the rest keeps the diagnostic channel quiet, and is the only form
that is also correct against a writer that has not been fixed yet.

### FFI Symbols (column-aware extensions)

The column-aware extension adds three C FFI symbols to the writer ABI.
All are no-ops on column-unaware traces (they fail-closed without
corrupting the trace if called on a writer that has not had
`trace_writer_enable_column_aware_steps` invoked).

```c
// Opt in to column-aware encoding. Must be called before start().
// Sets meta.dat bit 4 (FLAG_HAS_COLUMN_AWARE_STEPS) and switches
// the writer's step encoder. Idempotent.
void trace_writer_enable_column_aware_steps(trace_writer_t handle);

// Register a source path together with its per-line byte-length
// table. Must be called before start() for every path the trace
// will reference. `lengths` is an array of `line_count` u32 values;
// `lengths[i]` is the byte length of line i+1 (1-based) plus 1.
// The writer copies the table into paths.dat Layout A.
void trace_writer_register_path_with_line_lengths(
    trace_writer_t handle,
    const char* path,
    const uint32_t* lengths,
    uint32_t line_count);

// Emit one step at (path, line, column) when `has_column != 0`.
// When `has_column == 0`, behaves like the line-only ct_assignment.
void ct_assignment_with_column(
    trace_writer_t handle,
    const char* path,
    uint32_t line,
    uint32_t column,
    int has_column);
```

The Rust safe wrapper (`NimTraceWriter` in the `codetracer-trace-writer`
crate) re-exports these as `enable_column_aware_steps`,
`register_path_with_line_lengths` and `register_step_with_column`. The
Nim canonical writer (`codetracer-trace-format-nim`) exposes the same
surface under the `writeColumnAware*` family.

### WASM DWARF Subtlety

The WASM recorder consumes DWARF emitted by the target language's
compiler. For Rust → WASM, `rustc` emits column-refinement DWARF rows
**without `is_stmt`** for positions inside a sub-expression — i.e. the
column changes between rows but the row is not flagged as a statement
boundary. A naive PC → `(file, line, column)` indexer that filters on
`is_stmt == true` (the usual heuristic for "this row is a steppable
statement") will silently drop these refinements and end up emitting
only line-granularity columns.

The column-aware WASM recorder MUST index *all* DWARF line-program rows
(including `is_stmt == false`) so that column data is available to the
step predicate. The step predicate itself can still gate on `is_stmt`
when deciding whether to *emit* a step, but the underlying PC → source
map must carry every row's column.

This subtlety affects only the WASM recorder today; native DWARF
recorders that consume the same compiler output (when those land) will
inherit the same requirement.

### Per-Recorder Integration Matrix

Column-aware status of each in-tree recorder as of this spec revision.
"PASS" recorders set `FLAG_HAS_COLUMN_AWARE_STEPS` (bit 4) and SHOULD
also set the two capability bits (`FLAG_SUPPORTS_COLUMN_BREAKPOINTS`,
`FLAG_SUPPORTS_COLUMN_MOTIONS` — bits 6 and 7) whenever their step
predicate is genuinely per-statement. "Not supported" recorders leave
bit 4 clear and the capability bits clear. See `internal-files.md`
§"Column-Aware Capability Flags" for the contract.

| Recorder | Status | Notes |
|----------|--------|-------|
| JavaScript (V8) | PASS | Multi-statement-per-line distinguishable via V8 source positions; in production |
| EVM / Solidity (M-evm) | PASS | Solidity sourcemap entries carry column; in production |
| Solana SBF (M-sol) | PASS | SBF DWARF; in production |
| Cairo (M-cairo) | PASS | Cairo compiler emits column for each instruction; in production |
| Flow / Cadence (M-flow) | PASS | Cadence parser exposes column on each statement node; in production |
| PolkaVM (M-polkavm) | PASS | PolkaVM DWARF; in production |
| Move (M-move) | PASS | Move compiler emits column for each bytecode; in production |
| WASM (M-wasm) | PASS | DWARF column rows; see §"WASM DWARF Subtlety" above |
| Noir (M-noir-v2) | PASS | Unblocked via the codetracer Noir compiler fork; in production |
| Nim compile-time (M-nim) | PASS | Nim macro AST has column on every node; in production |
| Cardano / Aiken | NOT SUPPORTED | Aiken parser is line-oriented; column data is not produced upstream |
| Leo (Aleo) | NOT SUPPORTED | Aleo parser drops the second statement on a multi-stmt line, so per-column distinction is unrecoverable |
| TON Tolk | NOT SUPPORTED | Same root cause as Leo — parser drops the second statement on a multi-stmt line |
| Ruby | NOT SUPPORTED | `TracePoint` fires once per line; no sub-line callback hook exists |
| Circom | NOT SUPPORTED | Compiler emits no column information anywhere in its source-position pipeline |
| Fuel / Sway | NOT SUPPORTED | Sway compiler does not currently emit columns; revisit when upstream lands columns |
| Miden MASM | NOT SUPPORTED | Step predicate is line-only by construction (one MASM instruction per line) |
| Shell recorders | WONTFIX | Shell traces have no statement positions to attach columns to |
| Native MCR | OUT OF SCOPE | MCR uses a different replay model; columns flow through `debug.dat` DWARF at replay time, not through CTFS step records |

**Upstream-blocked recorders.** None currently. The Noir recorder was
previously blocked on upstream column support; it was unblocked via the
codetracer Noir compiler fork during this campaign and is now in the
PASS column.

A "NOT SUPPORTED by language constraint" recorder MUST leave bit 4
clear in `meta.dat` rather than emit synthetic column=1 values — the
contract is that a column-aware trace's columns mean something, and a
recorder that cannot produce meaningful columns must opt out of the
extension entirely.

## Known Issues — Column-Aware

Open issues in the writer and recorder pipeline as of this spec revision, most
of them surfaced by the column-aware navigation campaign. These are
recorder/writer bugs, not wire-format bugs — the on-wire format is stable; fixes
land in the writer crates without requiring trace re-recording. Entries that have
been closed are kept when the way they were wrong is itself worth knowing.

### `ct_print` drops `call_entry` past `stepCount`

The writer-side close-time flush is asymmetric between the step stream
and the call stream. When `ct_print` is invoked at trace shutdown, any
`call_entry` event whose step index is greater than the writer's
recorded `stepCount` is dropped instead of being flushed to `calls.dat`.
Symptom: the very last function call in a short trace is missing from
the call tree even though its steps appear in `steps.dat`.

Workaround: emit a final no-op step before tearing down the writer so
the last `call_entry` lands within `stepCount`. Fix tracked in the
writer crate's close-path.

### Trailing values at close: the terminus used to add a step

**Closed.** §"Recorder Integration — Staging Values" now pins where values still
staged at the end of a recording go: onto the last step, with no step added. One
reference writer already did that; the other emitted an extra step at the last
recorded position, so a container written by one was a step longer than one
written by the other from identical recorder calls.

The cost of the extra step was not the duplicate position. It was that the step
count stopped being **N + 1** — it became N + 1 or N + 2 depending on whether a
value happened to be staged at the moment the recording ended, which is invisible
to the recorder. Four recorder repositories carried failing step-count
assertions traceable to this and to its mid-recording counterpart; the
assertions were right, and computing N + 1 from the recorder's own call count is
the check that found it.

### A writer freed without being closed loses staged values silently

Open. The terminus that saves trailing values runs on the close path only. A
caller that releases the writer handle without closing it first — which is what a
wrapper's destructor does when `close()` was never called — finalizes the
container through the release path, where the terminus is not reached. The staged
values are dropped, and the release path has no return channel to report it, so
the only evidence is a value stream that is short.
