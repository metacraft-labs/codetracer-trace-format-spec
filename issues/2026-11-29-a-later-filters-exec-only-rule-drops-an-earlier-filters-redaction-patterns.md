# A later filter's exec-only rule drops an earlier filter's redaction patterns, and `Trace-Filters.md` does not say whether it should

| | |
|---|---|
| Status | open |
| Recorded | 2026-11-29 |
| Observed in | codetracer-trace-format-spec @ fb8285b; codetracer-trace-format @ 8794892 (`codetracer_trace_filter`, unchanged at `origin/agents` 47fdf93 and `origin/dev` 985dc23) |
| Area | `Trace-Filters.md` §4 "File structure", §4 "Evaluation order", §5 "Composition order", §10 "Library API Surface" |
| Kind | gap |
| Severity | medium |
| Source | spec-review campaign 2026-11-28, cluster `trace-filters-and-recorder-conventions` (finding 2); independent check made; measured 2026-11-29 |

## Observed

`Trace-Filters.md` §4 "Evaluation order" lets several scope rules match, the last one deciding
the execution policy:

> 2. Walk `[[scope.rules]]` top to bottom. Each rule whose selector matches
>    the current scope updates the execution policy. Later matching rules
>    override earlier decisions (no rewind, no backtracking).

The value policy is taken from one rule, named in the singular:

> 4. For Tier-2 recorders, when serializing a value inside a recorded scope:
>    start from `scope.default_value_action`, overridden by the matched
>    scope-rule's `value_default` if present. Then walk the scope-rule's
>    `[[value_patterns]]` top to bottom; the first pattern whose selector
>    matches the variable wins and short-circuits further evaluation.

§5 "Composition order (top to bottom; later overrides earlier)" chains the builtin default
("typically skips host stdlib, redacts common secret names"), the project filter, the
environment filters and the command-line filters, and says "Within each loaded filter, rules are
evaluated in source order." §10 says the `Decision` "carries the matched scope rule's
value-default and value patterns".

Nothing says which rule is "the matched scope-rule" when several match, whether a rule that
gives no `value_default` or no `value_patterns` keeps the ones of an earlier matching rule, or how
the `[scope]` defaults of the second and later files combine with the first. §4 "File structure"
allows only `"trace" | "skip"` and `"allow" | "redact" | "drop"` for the two `[scope]` defaults.

The shared implementation made its own choices. `codetracer_trace_filter` `src/loader.rs` accepts
`"inherit"` for both `[scope]` defaults, a value the spec's schema does not list, and appends the
rules of each file (`self.rules.extend(rules)`). `src/engine.rs` `Classifier::classify` replaces
the value patterns with those of each later matching rule (`patterns = rule.value_patterns.clone();`),
including a rule that has none. The Python recorder's design document
(`codetracer-python-recorder/design-docs/US0028 - Configurable Python trace filters.md`) gives
`inherit` as the composition rule, and the canonical spec did not adopt it.

## Expected

Not specified. Proposed: `Trace-Filters.md` states the composition as an algorithm. It covers an
omitted `exec`, `value_default` and `value_patterns` on a matching rule, the `[scope]` defaults of
later files, several matching rules within one file and across files, and whether a redaction
from an earlier filter can be relaxed by a later one only explicitly. Shared expected-result
fixtures go with it. A filter chain whose builtin redacts a secret name must not stop redacting it
because a later filter traces the same scope.

## Evidence

The finding came from reading. An independent reader checked it and upheld it in part. The text
has no composition rule for value policies. The reader's correction: a rule exists outside the
canonical spec, in the Python design document and the shared crate. It lowered the severity from
high to medium.

The disagreement was then measured against the shared crate. Two filters, `builtin.toml`
(`[[scope.rules]] selector = "pkg:app.auth"`, `exec = "trace"`, with a value pattern
`arg:literal:password` → `redact`) and `project.toml` (the same selector, `exec = "trace"`, no
value patterns). Both have `default_value_action = "allow"`. The scope is `app/auth.py`, qualname
`login`, module `app.auth`. The probe is an integration test placed in a scratch copy
(`git archive 8794892`) of `codetracer_trace_filter/tests/`. It is not committed anywhere.

```text
$ CARGO_BUILD_JOBS=8 cargo test -q --test composition_probe -- --nocapture
control (builtin only): password -> Redact
composed (builtin, then project exec-only rule): password -> Allow
assertion `left == right` failed: a later exec-only rule changed the earlier redaction
  left: Redact
 right: Allow
test result: FAILED. 0 passed; 1 failed
```

Toolchain: `cargo` and `rustc` from `nix shell nixpkgs#cargo nixpkgs#rustc`, Linux x86_64. The
document comparison, for the record:

```text
$ grep -n -E "inherit|merge|append|matched scope-rule|scope-rule.s|later overrides" Trace-Filters.md
183:   scope-rule's `value_default` if present. Then walk the scope-rule's
215:### Composition order (top to bottom; later overrides earlier)
$ git -C codetracer-trace-format show 8794892:codetracer_trace_filter/src/loader.rs | grep -n -E '"inherit"|rules.extend'
95:        self.rules.extend(rules);
177:        "inherit" => {
194:        "inherit" => {
```

Whether the crate's choice is wrong is not settled here: the spec does not say. What is measured
is that the one implementation in use answers the question in a way the spec neither states nor
excludes, and that the answer un-redacts a value the builtin default redacts.

## Related

- `2026-11-29-trace-filter-classify-takes-only-a-path-while-rules-select-packages-and-code-objects.md`
  (same section, the classifier's input).

## Confirmation

The probe above is the adversarial test. It passes once the crate follows whatever rule the spec
adopts and that rule keeps the builtin redaction. A regression test belongs in
`codetracer-trace-format/codetracer_trace_filter/src/engine.rs` `mod tests`, next to
`applies_pkg_rule_to_classified_scope`. It needs the expected-result fixtures that the spec
change would add.
