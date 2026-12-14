# The trace-filter classifier takes only a path, and the suggested caches are per file, while rules select packages and individual code objects

| | |
|---|---|
| Status | open |
| Recorded | 2026-11-29 |
| Observed in | codetracer-trace-format-spec @ fb8285b; codetracer-trace-format @ 8794892 (`codetracer_trace_filter`, unchanged at `origin/agents` 47fdf93) |
| Area | `Trace-Filters.md` §4 "Selector kinds", §6 "What MUST happen", §10 "Library API Surface" |
| Kind | contradiction |
| Severity | medium |
| Source | spec-review campaign 2026-11-28, cluster `trace-filters-and-recorder-conventions` (finding 3); independent check made |

## Observed

`Trace-Filters.md` §4 "Selector kinds" offers three Tier-1 scope selectors and a return-value
selector tied to one of them:

> | `pkg`    | 1    | Recorder-defined "package" (Python module dotted name; Nim module; Ruby gem; etc.) |
> | `file`   | 1    | Absolute or repo-relative file path                                                |
> | `obj`    | 1    | Fully-qualified code object (function / class / method)                            |
> | `ret`    | 2    | Return value emitted by a scope (only meaningful with `obj` scope)                 |

§10 "Library API Surface" gives the classifier one string:

> ```nim
> # Classify a single scope's path. Pure; no IO.
> proc classify*(c: Classifier; path: string): Decision
> ```

and says that ports keep that shape: "`Classifier::classify(&self, path: &str) -> Decision`,
etc., preserving the same semantics". §6 "What MUST happen" has `classify(scope_path) ->
Tracked(PathId) | Skipped`. It requires the decision to be stored in the runtime's per-scope slot,
and its examples include per-file and per-script slots:

> | Nim VM                | Parallel `seq[PathId]` indexed by the existing `FileIndex.int32` (dense int) |
> | V8 / JS               | `script.id` is already a dense int — direct array index                      |

A single path does not carry a package or a code object's qualified name. Nothing says how a
recorder would encode them into it. A decision cached per file or per script cannot hold two
policies for two functions of the same file. An example: `obj` rules that redact `login`'s
`ret` and allow `healthcheck`'s, with both functions in one module.

The shared implementation already departs from §10. `codetracer_trace_filter` `src/engine.rs`
classifies a `ScopeQuery` carrying `filename`, `qualname` and `module_hint`
(`pub fn classify(&self, query: &ScopeQuery<'_>) -> ScopeResolution`). The Python recorder fills
it from each `PyCode` and caches the result per code object in `co_extra`
(`codetracer-python-recorder/src/trace_filter/mod.rs`). §10 does not describe that API.
An implementation that follows §10, such as the Nim library §10 names as "the first
implementation", is held to the path-only signature.

## Expected

Not specified. Proposed: §10 defines the classifier's input as a scope descriptor: normalized
file identity, package identity, and qualified code-object identity, the last optional for
recorders that have none. §6 says that the decision is cached at the finest scope a selector can
name, with the per-file slot holding only file- and package-level defaults. Recorders that cannot
identify code objects declare that `obj` and `ret` selectors are unsupported, and treat such a
rule the way §4 and §9 already treat a Tier-2 selector in a Tier-1-only recorder ("SHOULD emit a
warning and skip the rule").

## Decision and plan

The owner decided on 2026-12-04 that the classifier takes a scope descriptor (file, package, qualified
code object), as the Rust crate's `ScopeQuery` does, and that a decision is cached per code object
where the chain has an `obj` rule. `Trace-Filters.md` §6 and §10 now say so; §10 no longer makes the
Nim signatures canonical. What remains:

1. codetracer-trace-format-nim `src/codetracer_trace_writer/path_filter.nim` (`origin/agents`
   7dd7c013, line 871): `classify*(c: Classifier; path: string)` takes a `ScopeDescriptor` instead,
   with `obj` rules matching only a descriptor that names the code object.
2. The Nim VM tracer (codetracer-nim, TF-M4) caches in its per-`FileIndex` slot only while the chain
   holds no `obj` rule, and keeps a per-proc slot otherwise.
3. The Rust crate and the Python recorder already classify a `ScopeQuery` per code object; nothing to
   change there.
4. The conformance fixture in "Confirmation" below, run against both libraries.

## Evidence

The contradiction is between three sections of one document and is shown by the comparison
below. Nothing was run beyond it. An independent reader checked the finding and upheld it in
part. The text is as quoted. Its correction: "cannot implement the advertised selectors" holds
for an implementation of §6 and §10 as written, not for the shipped Python port, which already
departed from them. It lowered the severity from high to medium.

```text
$ grep -n -E "^\| .(pkg|file|obj|ret). |classify\(scope_path|classify\*|Classifier::classify|FileIndex.int32|script.id" Trace-Filters.md
136:| `pkg`    | 1    | Recorder-defined "package" (Python module dotted name; Nim module; Ruby gem; etc.) |
137:| `file`   | 1    | Absolute or repo-relative file path                                                |
138:| `obj`    | 1    | Fully-qualified code object (function / class / method)                            |
142:| `ret`    | 2    | Return value emitted by a scope (only meaningful with `obj` scope)                 |
237:classify(scope_path) -> Tracked(PathId) | Skipped
260:| Nim VM                | Parallel `seq[PathId]` indexed by the existing `FileIndex.int32` (dense int) |
262:| V8 / JS               | `script.id` is already a dense int — direct array index                      |
368:proc classify*(c: Classifier; path: string): Decision
389:`Classifier::classify(&self, path: &str) -> Decision`, etc., preserving
$ git -C codetracer-trace-format show 8794892:codetracer_trace_filter/src/engine.rs | grep -n -E "pub struct ScopeQuery|pub qualname|pub module_hint|pub fn classify"
127:pub struct ScopeQuery<'a> {
129:    pub qualname: Option<&'a str>,
130:    pub module_hint: Option<&'a str>,
256:    pub fn classify(&self, query: &ScopeQuery<'_>) -> ScopeResolution {
```

## Related

- `2026-11-29-a-later-filters-exec-only-rule-drops-an-earlier-filters-redaction-patterns.md`
  (the value policy the classifier returns). Closed 2026-12-14, fixed in
  codetracer-trace-format 2fd7247d.

## Confirmation

The defect is in the text and the comparison above demonstrates it. A test owed by the fix: a
conformance fixture with two functions in one file, `obj` rules giving them different `ret`
actions. Every classifier implementation must return the two decisions for the two code objects.
It belongs with the shared fixtures the spec change adds, and runs against `codetracer_trace_filter`
and the Nim library.
