# Materialized-Trace Filters — Cross-Language Recording Scope Control

> **Spec status:** Draft 2026-05-14. This document is the canonical
> wire-format-adjacent spec for trace filters. The design discussion
> lives in `codetracer-specs/Recording-Backends/Trace-Filters.md`;
> recorder CLI conventions live in `codetracer-specs/Recorder-CLI-Conventions.md`
> § 3a. This document is the source of truth for the schema and the
> hot-path contract.

**Trace filters apply only to materialized traces.** A materialized trace is
written by a recorder that emits execution events and values from a target
language runtime into the CTFS trace streams. It works even when the
recorder did not record the whole program: a reader shows what the trace
holds, and a scope or a value left out of it is simply absent. So a filter
can omit detail anywhere, and the trace stays usable.

A memory recording (MCR, rr, TTD) is not filtered. It is replayed from the
whole address space of the recorded process, so it is only usable when
nothing is left out of it, and every value the process held, a password
included, is in the recording. Such a recording is as sensitive as the
memory it captured.

A materialized trace made from a memory recording, or an export of its
materialized data, is an output of its own, and filters apply to it. The tool
that makes the output loads the filter chain that the user configured and
records the filters it used, as a recorder does (§7). A portable copy of a
memory recording is still a memory recording and is not filtered.
The memory recording itself stays unchanged and as sensitive
as before; the filtered output says nothing about whether the recording may be
shared. *Design choice, 2026-12-23.* ☐ Planned.

## 1. Purpose

The recorders that write materialized traces capture execution events from a
target language runtime and serialize them into the CTFS trace format. Two
operational realities make "capture everything" the wrong default:

1. **Stdlib + framework noise dominates the trace.** A trivial program
   (`let x = 1 + 2; echo x` under the Nim VM tracer; `print("hi")` under
   Python; `puts "hi"` under Ruby) emits thousands of events that originate
   inside the host runtime's stdlib formatting / IO / type machinery and are
   irrelevant to the user. For test-suite snapshot comparison (`evalTrace:`),
   this stdlib noise makes goldens fragile and unreviewable. For interactive
   tracing, it inflates disk usage and slows the recorder's hot path.

2. **Production tracing has compliance constraints.** Variables named
   `password`, `api_key`, `token`, secrets returned by auth flows — these
   must not appear verbatim in a serialized trace. Recorders deployed in
   production environments need a built-in way to redact sensitive values
   while preserving the trace's structural shape.

   A value pattern goes by a name. It doesn't see a secret under another
   name or inside another value, so a filtered trace can still hold secrets;
   share it with the same care as the program's own data.

This document specifies a **cross-language filter mechanism** that addresses
both concerns. The Python recorder already ships an implementation that
satisfies most of this design (see
`codetracer-python-recorder/design-docs/US0028 - Configurable Python trace filters.md`);
this spec lifts that design to a cross-language contract and adds the
performance guidance every recorder must follow.

## 2. Scope and Non-Goals

### In scope

- Scope-level filtering: deciding whether to record events from a given
  package / module / file / code object at all.
- Value-level filtering (optional second tier): deciding whether to redact /
  drop the value of an individual variable, argument, or return payload
  inside a recorded scope.
- Configuration format (TOML), filter chain composition, evaluation order,
  precedence rules.
- Cross-language guidance on the hot-path cost: how each recorder MUST
  integrate the filter classifier with its host runtime's per-code-object
  identity to avoid hash-table lookups during emission.
- Filter provenance recording in trace metadata, and the bytes of each
  active filter file stored in the trace, so post-trace tooling can audit
  which filters were applied from the trace alone (§7).

### Out of scope (explicit non-goals)

- Native memory recorders (MCR, rr, TTD) and their recordings. Filters apply
  to materialized traces only, including those made from a memory recording
  (the opening of this document).
- Encoding filter rules in the event streams. Filters are a recorder-side
  configuration concern; the trace records the _result_ of filtering (events
  that survived), the _provenance_ of each active filter file and its bytes;
  the event streams do not encode rules.
- Live policy reconfiguration. Filters are bound at recorder startup and
  remain fixed for the duration of the recording session.
- Cross-recorder selector portability. A `pkg:` selector means "Python
  package" in the Python recorder, "Nim module" in the Nim VM recorder, etc.
  Recorders MAY interpret `pkg:` differently based on the host language;
  the schema is universal but the semantics are bound to the recorder.

## 3. Two-Tier Architecture

### Tier 1 — Scope filtering (universal, MUST implement)

Every recorder MUST implement scope-level filtering. A scope is a
recorder-identifiable unit of code: a Python code object, a Nim file index,
a Ruby `iseq`, a V8 script, an EVM contract, etc.

Scope filtering decides: "for events originating from this scope, should we
emit them at all?"

### Tier 2 — Value filtering (optional, MAY implement)

Recorders that capture variable values MAY additionally implement
value-level filtering. This decides, _within an emitted event_, whether to
include each variable's serialized value verbatim, replace it with a
`<redacted>` marker (preserving the variable name and type), or drop the
variable entirely.

Recorders that operate at instruction granularity without per-variable
visibility (most blockchain VMs) MAY omit Tier 2 entirely.

## 4. Configuration Format (TOML)

### File structure

```toml
[meta]
name = "example-filter"
version = 1
description = "Skip stdlib, redact password-shaped variables"
labels = ["builtin", "example"]

[scope]
default_exec = "trace"          # one of: "trace" | "skip" | "inherit"
default_value_action = "allow"  # one of: "allow" | "redact" | "drop" | "inherit"

[[scope.rules]]
selector = "file:glob:**/lib/std/**"
exec = "skip"
reason = "Suppress stdlib noise"

[[scope.rules]]
selector = "pkg:literal:my_app.payments"
exec = "trace"
value_default = "redact"
reason = "Payments code is sensitive; trace structure but redact values"

[[scope.rules.value_patterns]]
selector = "local:regex:(?i).*(password|token|api_key|secret).*"
action = "redact"
reason = "Redact common secret names"

[[scope.rules.value_patterns]]
selector = "arg:literal:user_id"
action = "allow"
reason = "Explicitly allow user_id for audit trails"
```

### Selector grammar

```
<selector> ::= <kind> ":" [<match_type> ":"] <pattern>
```

#### Selector kinds

| Kind     | Tier | Domain                                                                             |
| -------- | ---- | ---------------------------------------------------------------------------------- |
| `pkg`    | 1    | Recorder-defined "package" (Python module dotted name; Nim module; Ruby gem; etc.) |
| `file`   | 1    | Absolute or repo-relative file path                                                |
| `obj`    | 1    | Fully-qualified code object (function / class / method)                            |
| `local`  | 2    | Local variable inside a recorded frame                                             |
| `global` | 2    | Module-global referenced by a recorded frame                                       |
| `arg`    | 2    | Function argument by name                                                          |
| `ret`    | 2    | Return value emitted by a scope (only meaningful with `obj` scope); its pattern is matched against the returning function's name, as the `obj` selector names it |
| `attr`   | 2    | Attribute on a captured value (future-friendly for nested fields)                  |

Tier 1 selectors are valid in `[[scope.rules]]` entries. Tier 2 selectors
are valid in `[[scope.rules.value_patterns]]` entries. A recorder that has
not implemented Tier 2 treats a tier-2 rule by what it records:

- A recorder that captures no variable values emits a warning and skips the
  rule: it records nothing the rule could redact or drop, so the same filter
  file stays portable across recorders.
- A recorder that captures variable values MUST refuse to start, naming the
  rule, when the active chain holds a tier-2 rule it cannot apply. Skipping
  it would record in clear a value the filter asked to redact or drop.

#### Match types

| Match type | Semantics                                                                                                                                                  |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `glob`     | Shell-style wildcards (`*`, `?`, `**` with path-segment semantics for file selectors). **Default** when `<match_type>` is omitted.                         |
| `regex`    | Language-native regular expression evaluated with full-match semantics. Recorders SHOULD document which regex flavour they use (PCRE, RE2, std-lib, etc.). |
| `literal`  | Exact, case-sensitive string comparison                                                                                                                    |

#### Pattern

Everything after the second colon is the pattern. Colons inside the pattern
are not escaped; parsing stops after two separators.

### Execution actions

| Action   | Tier | Effect                                                                                                                                                   |
| -------- | ---- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `trace`  | 1    | Record events from this scope                                                                                                                            |
| `skip`   | 1    | Do not record any events from this scope                                                                                                                 |
| `allow`  | 2    | Include the variable's value verbatim in serialized events                                                                                               |
| `redact` | 2    | Emit the variable's name and type but replace the value with `<redacted>`                                                                                |
| `drop`   | 2    | Omit the variable entirely (for `ret` values, still emit the structural return event with a `<dropped>` placeholder so call/return pairing is preserved) |

### Evaluation order

The filters of a chain (§5) compose into one scope policy. An omitted key
keeps what earlier filters and rules set; nothing an earlier rule set is
removed except by a key or pattern that states its replacement.

1. **Defaults.** The first filter of the chain states `default_exec` and
   `default_value_action`; a chain whose first filter omits either, or
   writes `"inherit"`, is refused at startup. A later filter that states a
   default replaces it; one that omits it or writes `"inherit"` keeps the
   value composed so far.
2. **One rule list.** The chain's `[[scope.rules]]` form one list: the
   filters in composition order, each filter's rules in source order.
3. **Rules.** Initialize the execution policy and the value default from
   the composed defaults, and the scope's value patterns to empty. Walk
   the list top to bottom. For each rule whose selector matches the
   scope, with no rewind and no backtracking:
   - an `exec` it states replaces the execution policy; an omitted `exec`,
     or `"inherit"`, keeps it;
   - a `value_default` it states replaces the value default, except that
     a `[scope]` default stated by a later filter still applies ("A
     default only tightens", below); an omitted one, or `"inherit"`, keeps
     it;
   - its `[[value_patterns]]` are placed ahead of the patterns already
     collected, in their source order. A rule without value patterns
     adds none and removes none.
4. If the final execution policy is `skip`, suppress all events from this
   scope. Stop.
5. For Tier-2 recorders, when serializing a value inside a traced scope:
   walk the scope's value patterns in order (the last matching rule's
   first); the first pattern whose selector matches the value decides its
   action, which the value default makes stricter when a later filter
   than the pattern's stated it ("A default only tightens", below). When
   none matches, the value default decides.
6. **A scope whose package is unknown fails closed.** When the recorder
   names no package for a scope and none is derived from its file (§10),
   a `pkg` rule cannot be tested against it. Nor can an `obj` rule that
   does not match the scope's code object as named without a package (the
   bare qualified name in its file), since it may be written for the name
   with the package. Whether a `glob` or `regex` pattern needs the package
   cannot be decided in general, so every such non-matching `obj` rule
   counts: deliberately conservative, a scope with no package is redacted
   at least as strictly as any of these rules would redact it. Such a rule
   does not take part in step 3: it changes neither the execution policy nor the value
   default nor the collected patterns. For Tier-2 recorders, its value
   settings still apply to the scope's values, and only ever make them
   stricter. A value's action is the strictest (`allow` < `redact` <
   `drop`) of the action step 5 gives and, for each such rule, the action
   of its first value pattern that matches the value, or else its
   `value_default` when it states one. The scope's default action, for a
   value no pattern matches, is likewise the strictest of the composed
   value default and those rules' `value_default`s. A return value is
   named after its code object, which without a package is its bare
   qualified name, so a `ret` pattern that does not match that name may be
   written for the name with the package: for a return value, the action
   of every such `ret` pattern, the scope's own and those of the rules
   above, also takes part in the strictest choice. The decision reports
   that the package was unknown.

**Relaxing a redaction is explicit.** A pattern collected from an earlier
rule stays in force until a pattern of a later rule matches the same value
first. A later filter therefore relaxes an earlier `redact` or `drop` only
with a pattern that names the value and states the weaker action; a later
`exec`, `value_default` or `[scope]` default never relaxes a value an
earlier pattern matches.

**A default only tightens.** *(Proposed 2026-12-14, SEC-824.)* The filters
of a chain are not equally trusted: a project filter ships with the code
being recorded, while an environment or command-line filter is the user's
own (§5). A later filter's value default therefore never relaxes an
earlier filter's pattern, and an earlier rule's `value_default` never
relaxes a later filter's `[scope]` default:

- The value default is the one step 3 leaves in force. When that is a
  rule's `value_default` and the `[scope]` default composed in step 1 was
  stated by a later filter than that rule's, the value default is the
  stricter (`allow` < `redact` < `drop`) of the two. A rule of the filter
  that stated the `[scope]` default, or of a later filter, replaces it as
  step 3 says, so within one filter a rule may relax that filter's own
  `[scope]` default for the scopes it matches.
- A value that a pattern decides is made stricter by each setting of that
  value default stated by a later filter than the pattern's: the
  `value_default` or `[scope]` default step 3 leaves in force, and the
  `[scope]` default the first bullet adds to it. The value's action is the
  strictest of the pattern's action and those settings. A setting stated
  by the pattern's own filter, or by an earlier one, does not change it.

So a later filter's default tightens an earlier filter's pattern or rule
default and never relaxes it; only a later pattern that names a value
relaxes an earlier one.

Example: the builtin default holds a rule for `pkg:app.auth` with the
pattern `arg:literal:password` → `redact`; the project filter holds a rule
for the same scope with `exec = "trace"` and no patterns. `password` in
`app.auth` is redacted. Only a project pattern such as
`arg:literal:password` → `allow` makes it verbatim.

Example: the project filter holds a rule for `pkg:app.auth` with the
pattern `arg:literal:user_id` → `allow`; a command-line filter states
`default_value_action = "drop"` in its `[scope]`. `user_id` in `app.auth`
is dropped, and so is every other value of that scope: with the builtin
default's pattern `arg:literal:password` → `redact`, `password` is dropped
too. Had the command-line filter stated `allow` instead, `user_id` would be
recorded and `password` would stay redacted. Only a pattern of the
command-line filter itself, such as `arg:literal:user_id` → `allow`,
records `user_id` under its `drop` default.

Example: the project filter holds a rule for `pkg:glob:*` with
`value_default = "allow"`; a command-line filter states
`default_value_action = "drop"` in its `[scope]`. A value no pattern names
is dropped. A rule of the command-line filter with `value_default =
"allow"` would allow it.

Example: the builtin default holds the pattern `arg:literal:password` →
`redact` for every package; a command-line filter states
`default_value_action = "drop"` in its `[scope]` and a rule for
`pkg:app.auth` with `value_default = "allow"`. In `app.auth`, `password`
stays redacted and a value no pattern names is recorded: the filter's own
rule replaces its `[scope]` default there, and the builtin's pattern
stands. In any other package, both are dropped.

The composition runs once per scope, in the classifier (§6): the pattern
list is built once and cached with the decision, so a value costs at most
one selector test per collected pattern until the first match. A scope whose
package is unknown (step 6) also tests the patterns of each rule step 6
applies, until an action is `drop`.

### Skipped scopes in the call tree

Skipping a scope removes its frames from the emitted call tree without
cutting the tree: the emitted tree is the runtime stack with the skipped
frames left out ([trace-events.md](trace-events.md) §"Call Stream (`calls.dat`)").

- A call into a traced scope is emitted with its nearest traced ancestor
  frame as its parent (`parent_key`), and its `depth` counts traced
  ancestors only. A call with no traced ancestor is a root call.
- A skipped frame emits nothing: no call record, step, value, `Raise` or
  `Catch` event, and no return.
- Every emitted call is closed exactly once, when its own frame leaves:
  by a return, or by its exceptional exit (`register_return_exception`)
  when an exception leaves it, wherever the exception was raised. Since
  skipped frames open no call, the call a writer closes is always the
  innermost emitted one.
- An exception that unwinds from a traced frame through skipped frames
  into a traced ancestor closes each traced frame it leaves with its
  exceptional exit; the ancestor records the `Catch` if it handles the
  exception, or exits by it if it does not. An exception raised in a
  skipped frame reaches a traced frame the same way, as if raised by a
  call that frame made.
- A path, function or type that an emitted event references is defined
  in the trace even when it belongs to a skipped scope.

Example: traced `a` calls `b` in a skipped file, and `b` calls traced `c`.
`c`'s call has `a`'s as its parent, one level below it. When `c` raises
and `a` catches through `b`, `c`'s call closes by its exceptional exit and
`a` records the `Catch`.

## 5. Filter Chain Composition

### CLI

```
<recorder> [other flags...] --trace-filter:<path1> --trace-filter:<path2> [...]
```

`--trace-filter:` is repeatable. Filters are loaded in left-to-right order.

### Environment variable

```
CODETRACER_TRACE_FILTER=<path1>::<path2>[::...]
```

Paths separated by `::` (double colon — chosen to avoid collision with
Windows drive letters and POSIX `$PATH`-style `:`). Whitespace around
separators is not stripped.

### Auto-discovery

Recorders SHOULD walk upward from the script / project directory looking
for `.codetracer/trace-filter.toml`. If found, it loads after the builtin
default and before any explicit `--trace-filter:` arguments. Recorders MAY
disable auto-discovery via a `--no-auto-filter` flag for reproducible
runs.

### Composition order (top to bottom; later overrides earlier)

1. Builtin default (recorder-shipped — typically skips host stdlib,
   redacts common secret names).
2. Project filter from auto-discovery, if found.
3. Environment-variable filters, in `::`-separated order.
4. Command-line `--trace-filter:` arguments, in left-to-right order.

Within each loaded filter, rules are evaluated in source order. How the
filters' defaults, rules and value patterns combine is §4 "Evaluation
order".

## 6. Hot-Path Performance Requirement

This is the critical guidance every recorder implementation MUST follow.

### What MUST happen (the only acceptable design)

Filter resolution runs **once per unique scope** (the "classifier"). The
host runtime already assigns every scope an identity — a code-object
pointer, a file index, a script id, a contract address. The classifier
runs at scope registration, on the scope's descriptor (§10): its file, its
package and its qualified code object, as far as the recorder can name
them:

```
classify(scope) -> Tracked(PathId) | Skipped
```

If the scope is `Tracked`, the recorder assigns it a real `PathId` and
proceeds normally. If `Skipped`, the recorder assigns an invalid sentinel
(`InvalidPathId`, or whatever the local convention is) and the per-event
emission path early-returns when it sees it.

The hot path (per event) is therefore:

```
if scope.cached_path_id == InvalidPathId: return     # one read, no hash
```

**Every recorder MUST stash the decision in its host runtime's per-scope
metadata slot.** Hash-table lookups on the hot path are a defect and
SHOULD be reported as such in code review.

Per-language slot examples (non-exhaustive):

| Recorder              | Native slot                                                                  |
| --------------------- | ---------------------------------------------------------------------------- |
| Python                | `_PyEval_RequestCodeExtraIndex` + `co_extra` (per code object pointer slot)  |
| Nim VM                | Parallel `seq[PathId]` indexed by the existing `FileIndex.int32` (dense int) |
| Ruby                  | `rb_iseq_t` extra-data slot, or a hash on `iseq_imemo`                       |
| V8 / JS               | `script.id` is already a dense int — direct array index                      |
| EVM / PolkaVM / Wasmi | Per-contract / per-module record gets a `path_id` field at load time         |

Where no native slot exists, the recorder SHOULD allocate one as part of
its initialization rather than fall back to per-event hashing.

**A decision is cached per code object where the chain has an `obj`
rule.** An `obj` rule can give two functions of one file different
decisions, so a recorder whose slot is per file or per script (the Nim VM
and V8 rows above) caches per file only while the active chain holds no
`obj` rule; otherwise it keeps a per-code-object slot, allocated as the
previous paragraph says. A recorder that cannot name code objects treats
an `obj` rule as §4 "Selector kinds" treats a tier-2 rule it cannot apply.

A cached decision and its `PathId` belong to the recording session that
produced them: its filter chain and its writer. A slot that can outlive
the session (a code object kept by the interpreter, a compiler process
that serves several recordings) MUST carry the session's generation, and
a recorder treats a slot whose generation is not the current session's
as empty: it classifies the scope again and registers its path with the
current writer. Two sessions that run at once in one runtime have
distinct generations and never read each other's slots.

### What MUST NOT happen

- Per-event hashing of paths or scope identifiers.
- Re-evaluating selectors per event (the classifier output is bound to the
  scope identity at registration; selectors are not consulted again).
- Allocating during emission for filter-related bookkeeping.

### Classifier-time algorithm choice

The classifier itself runs once per unique scope, so the algorithm choice
is bounded by path cardinality, not event cardinality. For 10 unique
paths, linear scan over compiled selectors is fine. For 10000 unique
paths matched against 100+ rules, more sophisticated structures (prefix
trie, compiled regex alternation, Aho-Corasick) start to pay off.

Algorithms and rulesets MUST be benchmarked. The
`codetracer-trace-format-benchmarks` repository is the home for these
measurements; recorders that implement a classifier MUST include
benchmark cases for their representative rulesets.

## 7. Provenance in Trace Metadata

The trace's metadata block MUST record which filter files were active for
the recording session, in their composition order, so post-trace tooling
can audit what was filtered.

The recorder also stores each active filter file's bytes, unchanged, in the
trace, in the same order: record `i` of the `filters.dat` / `filters.off`
table holds the bytes of provenance entry `i` ([internal-files.md](internal-files.md)
§ "`filters.dat` / `filters.off` — the filter files"). Tooling audits a trace
from those records, and checks each against its entry's `sha256`.

Recommended metadata shape (under the existing metadata stream):

```json
{
  "trace_filter": {
    "filters": [
      { "path": "<inline:builtin-default>", "sha256": "..." },
      {
        "path": "/path/to/project/.codetracer/trace-filter.toml",
        "sha256": "..."
      },
      { "path": "/path/to/user/override.toml", "sha256": "..." }
    ]
  }
}
```

The `path` field MAY use sentinel values like `<inline:builtin-default>`
for filters that aren't loaded from a real file path. The `sha256` is the
content hash of the filter file; computed once at load time. This closes
the regression flagged in
`codetracer-python-recorder/AUDIT-CTFS-2026-05.md` § "Known coverage
regression — trace-filter chain assertions (follow-up)".

The on-disk encoding inside `meta.dat` is documented in
[internal-files.md](internal-files.md) § "Metadata (meta.dat)" — see the
`trace_filter.filters[]` extended-field block. Consumers that read the
metadata block via the standard reader MUST surface this array
unmodified.

## 8. Default Filter Policy

Each recorder SHOULD ship a built-in default filter that loads first in
the composition chain. The default SHOULD:

- Skip the host language's stdlib (or a curated noisy subset of it).
- For Tier-2 recorders, redact every value whose name contains a common
  secret word, with `(?i).*(password|passwd|token|api[_-]?key|secret|auth).*`
  across `local`, `global`, `arg`, `ret` and `attr` value selectors (a
  `ret` rule matches the returning function's name). A `regex`
  pattern is a full match, so the `.*` on each side is what catches
  `access_token`, `db_password` and `client_secret`. Word boundaries are
  not checked, so `author` is redacted too: the default errs towards
  redaction. A name-based rule cannot see a secret held under a neutral
  name; a recorder's users add rules for those.
- Be loadable via the same composition mechanism (treated as the
  ordered-first entry).

Users can override the default by passing their own filter; their rules
appear later in the composition order and so take precedence.

## 9. Validation and Error Handling

- Invalid TOML SHOULD fail recorder startup with a clear diagnostic
  (file path + line if available).
- Unknown selector kinds, match types, or actions SHOULD fail startup
  (preserving forward compatibility via spec versioning is the answer to
  "I want to use a future selector kind").
- A Tier-2 selector in a recorder that hasn't implemented Tier 2 is
  skipped or refused as §4 "Selector kinds" says: skipped with a warning by
  a recorder that captures no values, refused at startup by one that does.
- Circular includes — N/A; the schema has no include mechanism, only
  composition via the CLI/env chain.

## 10. Library API Surface

The cross-language libraries (the Rust crate `codetracer_trace_filter` in
`codetracer-trace-format`, and `codetracer-trace-format-nim`) SHOULD expose
the operations below. The signatures are written in Nim for illustration;
the semantics are what is specified.

```nim
# Compile a list of TOML filter file paths (in composition order) into a
# Classifier. Returns Err for invalid files.
proc compileFilters*(paths: seq[string]): Result[Classifier, string]

# Compile from inline TOML content. Useful for builtin defaults embedded
# as string constants.
proc compileFiltersInline*(toml: string; sourceName: string): Result[Classifier, string]

# The scope a decision is asked for. `file` is the host runtime's path
# for the scope; `package` (the recorder's `pkg` identity) and `obj` (the
# fully-qualified code object) are given when the recorder can name them.
# Without `package` the classifier may derive it from `file`; when it
# cannot, the scope's package is unknown and its `pkg` rules apply as §4
# "Evaluation order" step 6 says. An `obj` selector does not match a
# descriptor without `obj`.
type ScopeDescriptor = object
  file*: string
  package*: Option[string]
  obj*: Option[string]

# Classify a single scope. Pure; no IO.
proc classify*(c: Classifier; scope: ScopeDescriptor): Decision

# The Decision discriminator. For Tier-2 recorders this carries the
# composed value default and value patterns (§4 "Evaluation order");
# for Tier-1-only recorders, only the exec field is consulted.
#
# `valueDefaults` holds the value defaults that composed `valueDefault`
# (the one step 3 left in force and, when a later filter stated it, the
# `[scope]` default of step 1), each with the position in the chain (§5)
# of the filter that stated it; each value pattern carries the position of
# its own filter. `classifyValue` needs both for §4 "A default only
# tightens" (Proposed, SEC-824).
#
# `packageUnknown` is §4 "Evaluation order" step 6: the scope's package is
# unknown, and `unresolvedRules` holds the value settings (`valueDefault`,
# when stated, and `valuePatterns`) of every rule that could not be tested
# against it: its `pkg` rules, and its `obj` rules that do not match its
# object as named without a package. `valueDefault` and `valuePatterns` are the scope's own
# composition (steps 3 and 5) and do not include them.
type UnresolvedRuleValues = object
  valueDefault*: Option[ValueAction]
  valuePatterns*: seq[CompiledValuePattern]

type Decision = object
  exec*: ExecAction          # tEmit, tSkip
  valueDefault*: ValueAction # tAllow, tRedact, tDrop
  valueDefaults*: seq[(int, ValueAction)] # (filter position, action)
  valuePatterns*: seq[CompiledValuePattern]
  packageUnknown*: bool
  unresolvedRules*: seq[UnresolvedRuleValues]
  matchedRuleSource*: string # for debugging

# Tier-2 only: classify a variable value given its name, kind, and the
# Decision from the enclosing scope. The recorder calls this per-variable
# during event serialization. The result applies §4 "A default only
# tightens" to the deciding pattern, and includes step 6: the strictest of
# the scope's own decision and each of `unresolvedRules`. A recorder decides
# every value through it (or through the library's equivalent), never from
# `valueDefault` and `valuePatterns` alone.
proc classifyValue*(d: Decision; kind: ValueKind; name: string): ValueAction

# Tier-2 only: the action for a value no pattern matches, including step 6:
# the strictest of `valueDefault` and each of `unresolvedRules`'
# `valueDefault`.
proc defaultValueAction*(d: Decision): ValueAction
```

Each library follows this shape with idiomatic types. The Rust crate
names the descriptor `ScopeQuery` (`filename`, `module_hint`,
`qualname`) and classifies with
`Classifier::classify(&self, query: &ScopeQuery) -> ScopeResolution`.

The library does NOT dictate caching strategy — that's per-recorder
integration code, per § 6.

The library DOES provide the TOML parser, selector compilation, glob /
regex matcher selection, and the classifier algorithms (with benchmark
coverage from `codetracer-trace-format-benchmarks`).

## 11. Versioning

The TOML schema carries a `[meta] version = N` field. Initial spec
version is `1`. Breaking changes to selector grammar, action semantics, or
evaluation order increment the version. Recorders SHOULD refuse to load a
filter file whose `version` is higher than the version they support.

## 12. References

- `codetracer-specs/Recording-Backends/Trace-Filters.md` — design
  discussion + cross-recorder impact analysis. The current document is
  the canonical-spec mirror of sections 1–11 of that design doc.
- `codetracer-specs/Recording-Backends/Trace-Filters.milestones.md` —
  implementation milestone sequence across the trace-format repos, the
  Nim library, the Nim VM tracer, and the Python recorder.
- `codetracer-specs/Recorder-CLI-Conventions.md` § 3a — recorder CLI
  convention for `--trace-filter:`, the `CODETRACER_TRACE_FILTER` env
  var, and `--no-auto-filter`.
- [internal-files.md](internal-files.md) § "Metadata (meta.dat)" —
  on-disk encoding of `trace_filter.filters[]` provenance fields.
- `codetracer-python-recorder/design-docs/US0028 - Configurable Python trace filters.md`
  — proto-spec; the design doc above is a refinement and cross-language
  lift of this document.
- `codetracer-python-recorder/AUDIT-CTFS-2026-05.md` § "Known coverage
  regression — trace-filter chain assertions (follow-up)" — motivates
  the trace-metadata provenance requirement in § 7.
