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

## Decision and plan

The owner decided on 2026-12-04 that value policies compose by appending, and that a later filter
relaxes an earlier redaction only explicitly. `Trace-Filters.md` §4 "Evaluation order" now states the
algorithm, including the `[scope]` defaults of later files and `"inherit"`. What remains is the
implementation, in `codetracer_trace_filter`:

1. `src/engine.rs` `Classifier::classify`: collect each matching rule's `value_patterns` ahead of the
   earlier ones instead of `patterns = rule.value_patterns.clone();`, and drop the post-pass that
   removes earlier sources' patterns when the composed default is `Drop` (an earlier pattern stays
   until a later pattern matches the same value).
2. `src/loader.rs` `RawScope`: `default_exec` and `default_value_action` become optional in a filter
   after the first; the first filter must state both (an omitted or `"inherit"` default there is
   refused, as `"inherit"` already is).
3. Remove `should_panic` from
   `expected_failure_a_later_exec_only_rule_keeps_an_earlier_redaction` (commit `977a7be`, on
   `agents`), and add fixtures for: a later explicit `allow` pattern that relaxes the redaction; a later
   `value_default` with no patterns; an omitted `[scope]` default in a later file.
4. Check the Python recorder's own trace-filter module against §4, if it does not use this crate.

The pattern list is built once per scope, so the per-value cost grows only by the extra patterns a
scope collects (one selector test each, until the first match).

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

**In the suite since 2026-11-29, as a strict expected failure.**

- Test: codetracer-trace-format `codetracer_trace_filter/src/engine.rs` `mod tests`,
  `expected_failure_a_later_exec_only_rule_keeps_an_earlier_redaction`, with the control
  `control_builtin_redaction_alone_redacts_the_secret` and the helper
  `classify_password_through_chain`. Commit `977a7be` on `agents` (a fast-forward from
  `47fdf93`; branch `spec-review/trace-filter-redaction-survives-composition`).
- Shape: the probe's two filters, written as two files of one project's `.codetracer/` and loaded
  in chain order with `TraceFilterConfig::from_paths`. Fixture assertions: the composed scope is
  traced and the project filter's rule matched last. The property: `password` classifies as
  `Redact`. It is the `Expected` above ("must not stop redacting it"), not a whole composition
  rule: it holds under `inherit`, under keeping earlier patterns that a later rule does not
  replace, and under any rule that relaxes a redaction only explicitly.
- Marker: Rust has no expected-failure attribute. The test is `#[should_panic(expected = "DEFECT
  STILL PRESENT: a later exec-only rule relaxed an earlier filter's redaction")]`, and only the
  property's assertion uses that message. Fixed: nothing panics and libtest fails the test ("did
  not panic as expected"). Fixture broken: the message differs and libtest fails it. When the
  issue is fixed, drop `should_panic` and keep the test.
- Command (codetracer-trace-format root, Linux x86_64, rustc 1.92.0 from the flake's dev shell):
  `nix develop -c cargo test -p codetracer_trace_filter --lib redaction -- --nocapture`

  ```text
  test engine::tests::control_builtin_redaction_alone_redacts_the_secret ... ok
  assertion `left == right` failed: DEFECT STILL PRESENT: a later exec-only rule relaxed an earlier filter's redaction
    left: Allow
   right: Redact
  test engine::tests::expected_failure_a_later_exec_only_rule_keeps_an_earlier_redaction - should panic ... ok
  test result: ok. 2 passed; 0 failed; 0 ignored; 0 measured; 16 filtered out
  ```

- Not vacuous: in a disposable worktree, `classify` was changed to replace `patterns` only when
  the matching rule has value patterns. The test then failed with `note: test did not panic as
  expected`, and the control and the crate's other 16 tests stayed green.
- Not covered: the `[scope]` defaults of later files (`"inherit"` and an explicit
  `default_value_action`), a later rule with a `value_default` and no patterns, and the `Drop`
  filtering of earlier sources' patterns. Each of those waits on the composition rule the spec
  adopts.
