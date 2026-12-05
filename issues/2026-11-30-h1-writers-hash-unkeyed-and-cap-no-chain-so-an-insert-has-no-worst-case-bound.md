# H1 writers hash unkeyed and cap no chain, so an insert has no worst-case bound

| | |
|---|---|
| Status | open |
| Recorded | 2026-11-30 |
| Observed in | codetracer-trace-format-nim `agents` @ `3baa6ff3`, `dev` @ `cf863664` |
| Area | `ctfs-keyed-families.md` §5.3 (H1 row), §5.8.0 "The hash", §5.8.4, §5.8.9, §8.3 O-13 |
| Kind | gap (implementation behind the specification) |
| Severity | medium |
| Source | the owner's decision of 2026-11-30 that the live correlation index keeps G6's worst-case insert bound |

## Observed

`ctfs-keyed-families.md` §1 G6 requires a stated worst-case bound for every live operation. §5.8.4
now gives H1 one: the member's header carries a random `hash_key` (`w4`), the address is
`h(key ^ hash_key)`, and an insert that would lengthen a chain past `max_chain` blocks splits that
bucket first, so no insert moves more than `max_chain` blocks.

The Nim writer and reader, `src/codetracer_ctfs/h1.nim`, implement the unkeyed, uncapped form:

- `address` hashes `splitmix64(key)`, and `splitOne` tests `splitmix64(e.key)`: no key is mixed in.
- `H1HeaderMirrorWords* = 4`, and the header writes `w0` to `w3` only.
- `put` appends to the first block with room or allocates another overflow block, without limit;
  `insert` splits only bucket `p`, when the load factor is passed.

So a program whose correlation keys share their hash's low bits lengthens one chain without bound,
and the insert that splits that bucket moves the whole chain. splitmix64 is invertible, so such keys
are easy to make.

The Rust crates in `codetracer-trace-format` neither read nor write H1 today.

## Expected

`ctfs-keyed-families.md` §5.8.4, as written:

1. The writer draws `hash_key` from the operating system's random source when it creates an H1
   member, stores it in `w4`, mirrors the header's five words in the page, and addresses every key as
   `h(key ^ hash_key)`, in inserts, splits and lookups. A reader does the same with the `w4` it reads.
2. The canonical repack builds H1 with `hash_key` 0 (§5.8.9).
3. An insert that would lengthen a chain past `max_chain` blocks splits that bucket out of turn
   before appending, and then defers the load split, so no insert moves more than `max_chain`
   blocks. The split records the bucket's `depth` in byte 2 of its block, the address follows the
   depths up from the linear-hashing address, an in-turn split of a bucket already split at bit `L`
   moves nothing, and the depth is stored before the hole fill in seal phase C.
4. `max_chain` takes the value §8.3 O-13's benchmark rerun records.

## Design of the out-of-turn split

Decided by the owner on 2026-12-03 and specified in §5.8.4: a per-bucket split depth in the bucket
block's reserved bytes (the `depth` byte at offset 2), which the address follows up from the
linear-hashing address, one block read per out-of-turn level. The bucket member becomes sparse.
Every item above can now land.

## Plan

1. Done: the out-of-turn split's addressing is specified in §5.8.4 (owner, 2026-12-03).
2. §8.3 O-13: the benchmark rerun with the keyed hash and the cap, which fixes `max_chain` and
   re-checks DR-6.
3. `codetracer-trace-format-nim` `h1.nim`: the hash key (items 1 and 2), then the cap (item 3), with
   the tests below.
4. Every other H1 writer and reader follows the same layout when it is written.

## Confirmation

The gap is shown by the code quoted above; no test captures it yet. The tests owed, in
`codetracer-trace-format-nim` beside `tests/test_keyed_corrmark.nim`:

- Two H1 members created by the writer carry different `w4` words, and a lookup of every inserted
  key succeeds through `h(key ^ w4)`. Control: a member built by the repack carries `w4 = 0`.
- Keys chosen so that `splitmix64(key ^ 0)` shares its low 20 bits, inserted into a member whose
  `hash_key` the test fixes at 0: no insert moves more than `max_chain` blocks, measured by the
  writer's moved-entry count per insert, and a lookup of every inserted key succeeds, through
  buckets beyond `nb`, both on the writer's in-memory table and after reopening the sealed member.
  Control: the same number of well-distributed keys, where no bucket's `depth` exceeds its address
  bits.

The repository has no in-suite expected-failure marker for Nim tests, so these land with the
implementation, or on a `provisional/h1-insert-bound` branch before it.
