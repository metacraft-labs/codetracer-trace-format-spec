# S3 writers hash unseeded and bound no probe run, so a lookup has no stated cost

| | |
|---|---|
| Status | open |
| Recorded | 2026-12-25 |
| Observed in | codetracer-trace-format-nim `dev` @ `f3e47b37` (code read) |
| Area | `ctfs-keyed-families.md` §5.3 (S3 row), §5.8.0 "The hash", §5.8.5, §8.3 O-13 |
| Kind | gap (implementation behind the specification) |
| Severity | low |
| Source | the owner's decision of 2026-12-18 that S3 bounds its probe run by a seeded rebuild |

## Observed

§1 G7 promises a point lookup "a small, stated number of block reads". §5.8.5 now gives S3 one: the
member opens with a header block holding a magic and version word, `seed` and `max_probe`; every
hash is `h(key ^ seed)`; the writer tries the fixed seeds `h(0) … h(k - 1)` until the longest probe
run is at most `max_probe`, publishes no S3 when none is, and a reader refuses a member without the
magic, by name, and an overflow run past the header's `max_probe`.

The Nim writer and reader, `src/codetracer_ctfs/s3.nim`, implement the headerless, unseeded form:
its header comment says "the production form: no header, `nb` is its `Size div 4096`";
`buildS3Image` and the lookup use `h(key)`, and a lookup follows overflow for up to `nb` buckets. The
Rust realization the specification cites (`src/families/statics.rs`) has the same shape.

## Expected

`ctfs-keyed-families.md` §5.8.5: the header block with its magic, version, `seed` and `max_probe`, `h(key ^ seed)`, the probe bound, the reader's header check and its refusal, as summarised above. A container whose S3 members have the header declares `FLAG_EXT_SEEDED_STATIC_HASH` (`internal-files.md` §"Extended flags (`flags_ext`)", bit 4).

## Fix plan

1. Nim `s3.nim` and the Rust statics family: the header block with `magic`, `version`, `seed` and
   `max_probe`, `h(key ^ seed)` for bucket and fingerprint, the seed loop, the fallback to the
   family's other index with a close-report entry, the reader's header check, and its refusal past
   the header's `max_probe`.
2. `max_probe` and `k` come from §8.3 O-13's rerun, together with H1's `max_chain` (the H1 record,
   `2026-11-30-h1-writers-hash-unkeyed-and-cap-no-chain-so-an-insert-has-no-worst-case-bound.md`).
3. Tests: an image is byte-identical across two builds of one entry set (G12); a key set chosen to
   collide under seed `h(0)` makes the writer take a later seed and the longest probe run stays within
   `max_probe`; a key set that defeats all `k` seeds publishes no S3; a hand-made member whose overflow
   run passes `max_probe` is refused, naming it; a member in the headerless layout is refused,
   naming it. Not written: no seed field exists yet to assert on.
4. Recordings that already hold a headerless member (the Nim live writer writes one as
   `corrmark.s3` for the correlation index): a reader of the new layout refuses that member by name,
   so S3 lookups in such a recording fail, and say why, until a canonical repack (§5.8.9) rebuilds
   S3 from the records in the new layout. The records are unchanged. No reader reads both layouts.
   A reader built before the header block would read the new layout as headerless and miss keys
   without an error, so the writer declares `flags_ext` bit 4 at open, which such a reader refuses.
   Every parser's known mask carries the bit before any writer sets it. Tests: a reader without the
   bit in its mask refuses the container, naming the bit; a writer that did not declare it publishes
   no S3; an S3 member in a container without the bit is refused, naming the member.
5. A container written offline that keeps S3 and no H1 members has no other index to fall back to:
   when the writer publishes no S3 for it, it writes the H1 members instead. The specification of
   those containers says so.

## Evidence

Code read on 2026-12-25 (`src/codetracer_ctfs/s3.nim` header comment, `buildS3Image`, the lookup); nothing was run.

## Related

- `issues/2026-11-30-h1-writers-hash-unkeyed-and-cap-no-chain-so-an-insert-has-no-worst-case-bound.md`: the same weakness in H1, answered by `hash_key` and `max_chain`.
