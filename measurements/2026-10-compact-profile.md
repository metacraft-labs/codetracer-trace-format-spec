# Compact profile measurements, 2026-10

The measurements behind [`ctfs-container.md`](../ctfs-container.md) §1d, the compact profile's body.
Taken 2026-10-01/02 against a **container version 5** baseline, which matters: the direct-block tag
(version 5, §2 "Members of at most one block") already removed the mapping block of every member
that never outgrows one block, so a reduction measured against a version-3 or version-4 container
credits the compact profile with a saving that is already banked. The campaign's earlier
86,016-byte mapping-block figure is a version-3 figure for exactly that reason.

## Containers measured

| # | Container | Producer | Version | Bytes |
|---|---|---|---|---|
| A | a 20,000-step recording | `codetracer-trace-format-nim`'s own writer (`tests/test_compact_container_layout.nim`) | 5 | 110,592 |
| B | [`fixtures/minimal_trace.ct`](../fixtures/minimal_trace.ct) | the committed spec fixture's documented producer | 5 | 24,576 |

**What is NOT here.** The published BlockTracer container the campaign's introduction measures
(`/t/vl/3h/vl3h7u4w62wz3p4c44gpikxtbt/trace.ct`, Aztec, 21 members) is not in this workspace, so
its 188,416 / 18,851 / 17,544 / 14,839 figures could not be re-taken from the same bytes. Nothing
below is a correction *of* those numbers; the figures below are a second, independent sample, and
where they disagree with what the first sample predicted that is recorded as a finding rather than
smoothed over.

Container B is a minimal trace -- five members, 326 bytes of payload -- so it bounds the structural
claim from the small end and is not used for anything else. Container A is a real recording through
the real stream writers (step, value, call and I/O event streams, the interning tables and
`meta.dat`), but it is a SYNTHETIC program: its per-step value data is highly repetitive, which the
one-shot compression finding below turns out to depend on.

## Overhead: the structural reduction

Re-taken after the reference encoder existed, by `tests/test_compact_container_layout.nim`'s
`measure_the_overhead_reduction`.

| quantity | A | B |
|---|---|---|
| members | 17 (0 empty, 2 larger than one block) | 5 (0 empty, 0 larger than one block) |
| sum of stored member sizes | 38,045 | 326 |
| FULL container, version 5, measured | 110,592 | 24,576 |
| FULL container, version 5, **predicted** | **110,592** | **24,576** |
| COMPACT container, **predicted** (`28 + 24*N + sum`) | **38,481** | **474** |
| COMPACT container, measured | 38,481 | 474 |
| structural overhead, FULL | 72,547 (65.5%) | 24,250 (98.6%) |
| structural overhead, COMPACT | 436 (1.1%) | 148 (31.2%) |
| reduction, full to compact | 72,111 bytes, 65.2% (2.8x) | 24,102 bytes, 98.0% (51.8x) |
| zero bytes in the FULL container | 76,823 (69.4%) | 24,244 (98.6%) |

**The predictions and the measurements agree exactly, in both directions and on both containers.**
The compact prediction is §1d's own size identity, `Size = 28 + 24*N + sum(length)`, and the
encoder is asserted against it. The full-profile prediction is an independent structural model of
version 5 -- one root block, then per member nothing if it is empty, one data block if it fits one
block (the direct-block tag), and otherwise `ceil(size/blockSize)` data blocks plus the mapping
blocks needed to address them -- and it reproduces both measured containers to the byte (delta 0).
That is worth stating because the model is what makes the 65.2% attributable. Container A's FULL
form is 27 blocks: block 0, two mapping blocks (fifteen of its seventeen members are direct at
version 5) and 24 data blocks holding 38,045 payload bytes. Its 72,111-byte saving is the data
blocks' unused space (60,259 bytes), block 0 (4,096) and the two mapping blocks (8,192), less the
compact directory (436).

## One-shot compression: the three representations

The campaign's sharper claim is about the serving path rather than the layout: that most of the
compact profile's compressed-size win is RAW members letting a one-shot compressor find redundancy
across members that per-member Zstd structurally cannot. Taken on container A, all three
representations from the same bytes:

| representation | bytes | gzip -9 | zstd -19 | xz -9e |
|---|---|---|---|---|
| the container as served (version 5, 69.4% zero bytes) | 110,592 | 19,132 | 17,660 | 17,224 |
| its members concatenated, every hole removed (as stored) | 38,045 | 18,151 | 17,309 | 16,632 |
| its members concatenated and RAW (per-member Zstd undone) | 353,605 | **48,778** | **18,557** | **9,228** |

Removing every hole, together with the root block, the header and the directory, is worth 981
bytes of gzip -9, 5.1% -- the same order as the 1,307 bytes / 6.9%
measured on the Aztec container, so that half reproduces.

### FINDING: making the members raw is NOT worth 15.4% here. Under gzip it costs 2.7x

The Aztec sample measured raw members as worth a further 2,705 bytes of gzip -9, 15.4%, on top of
hole removal. On container A the same step makes gzip -9 **2.7x worse** (18,151 to 48,778) and
zstd -19 7.2% worse (17,309 to 18,557). Only xz -9e improves, and it improves enormously: 16,632 to
9,228, a 44.5% reduction, and the smallest representation of this recording measured by anything.

The mechanism, and it is arithmetic rather than a mystery. Undoing per-member compression is a
trade: the input grows by the per-member compressor's ratio and the one-shot compressor then gets a
whole-file view of it. With `R` the raw image, `S` the stored image and `C` the one-shot
compressor, raw wins exactly when `C(R) < C(S)`: the two compressed sizes, compared directly.

The per-member ratio does not decide it. Comparing the one-shot ratio on raw, `R / C(R)`, with the
per-member ratio, `R / S`, tests `C(R) < S`, against the stored image *before* the one-shot pass.
Container A's zstd -19 row is the counter-example: `353,605 / 18,557 = 19.1x` is well above the
`9.3x` per-member ratio, yet raw is 18,557 bytes against 17,309 for the stored image. The ratio
comparison can give the wrong sign wherever the stored members still compress, as they do here;
it is reliable only where `C(S)` is close to `S`. The per-member ratio stays a useful description of how much redundancy
per-member Zstd has already taken; the decision is the measured pair of sizes.

| | per-member ratio (raw / stored) | gzip -9 of raw | gzip -9 of stored | verdict |
|---|---|---|---|---|
| Aztec container | 85,118 / 18,148 = 4.7x | 14,839 | 17,544 | raw wins |
| container A | 353,605 / 38,045 = 9.3x | 48,778 | 18,151 | raw loses |
| container A, zstd -19 | 9.3x | 18,557 | 17,309 | raw loses, although `R / C(R)` = 19.1x exceeds 9.3x |

Container A's value stream is the likely reason: 308,890 raw bytes stored in 27,075, an 11.4x
ratio that per-member Zstd already achieves because the data is repetitive by construction. The
explanation the numbers fit is that little redundancy is left for a one-shot pass to find, and
that gzip's 32 KiB window cannot reach what there is across 353 KB while xz -9e's, orders of
magnitude larger, can. The experiment does not isolate it: each row changes the codec, its
settings and the chunk boundaries together, so it cannot tell redundancy between members from
redundancy within one member across its own chunks, and the image size does not give the
distance between useful matches. Separating them takes one codec at one setting over single raw
chunks, single raw members and all raw members concatenated.

**What this does and does not change.** It does not touch §1d or the structural reduction above,
both of which are independent of any compressor. It does mean the claim "about two thirds of the
compact profile's serving win is raw members" is a property of ONE container measured with ONE
compressor, not a property of the format: on this container it is false for gzip and for zstd and
true, by a wider margin than claimed, for xz. The compressor column and the corpus are therefore
both load-bearing, and settling this needs the cross-corpus benchmark rather than a second sample --
which is what the campaign's benchmark milestone exists for, with the browser-transparency column
beside it, since xz is not a `Content-Encoding` any browser performs and gzip is.

One caveat on the raw row's fairness, stated because it is small but real: the raw concatenation
retains each chunked table's `.idx` member (3,168 bytes across the four tables), whose offsets
describe the compressed layout and mean nothing once the frames are inflated. A writer that emitted
genuinely raw members would not write them in that form. It is 0.9% of the raw row's input and
cannot account for the direction of the gzip or the xz result. The zstd -19 result turns on 1,248
bytes, and the raw row was not measured without the `.idx` members, so this sample does not settle
that one sign.

## Reproducing

**Inputs.** Container A and the one-shot table come from `codetracer-trace-format-nim` at
`24f3db0`; the CCP-4 containers from `0960088`. The compressors are gzip 1.14, zstd 1.5.7, xz 5.8.4
and brotli 1.2.0, all from nixpkgs `b25309931cfda5f0b8805f462a29897eeae50168`; run every command
below inside `nix shell github:NixOS/nixpkgs/b25309931cfda5f0b8805f462a29897eeae50168#{gzip,zstd,xz,brotli}`. With these inputs every byte count in this
document's tables is reproduced exactly.

The structural table, and the two verification arms behind it:

```bash
cd codetracer-trace-format-nim && git checkout 24f3db0
nix develop --command bash -c \
  'CCP2_KEEP_FIXTURES=1 nim c -r -d:release -p:src tests/test_compact_container_layout.nim'
# leaves tmp_compact_container_layout/{full.ct,compact.ct}:
#   full.ct     110,592 bytes  sha256 7a4f24e6dd969c0bdc88884f55ab2944407272752446b261af5aef5cf02ae2c1
#   compact.ct   38,481 bytes  sha256 f1f9feaa538d8cbc0184c3f8ef4dde84e747f59f2f37f434948af331fc932c67
```

The one-shot table, from those two files. `compact.ct` IS the hole-free concatenation plus a
28-byte header and a 24-byte-per-member directory, so the middle row is taken from a payload-only
concatenation to keep the three rows comparable:

```python
import struct, subprocess
AL = "\x000123456789abcdefghijklmnopqrstuvwxyz./-"   # ctfs-container.md §3
def dec(v):
    out = []
    for _ in range(12):
        v, r = divmod(v, 40); out.append(AL[r])
    return "".join(out).rstrip("\x00")

d = open("tmp_compact_container_layout/compact.ct", "rb").read()
n = struct.unpack_from("<I", d, 24)[0]
# §1d's reader checks 1-4 and 6, in directory order: the directory fits, each member
# begins where the one before it ends, and the last one ends the file.
assert 28 + 24 * n <= len(d), "directory runs past the file"
mem, order, end = {}, [], 28 + 24 * n
for i in range(n):
    name, off, ln = struct.unpack_from("<QQQ", d, 28 + 24 * i)
    nm = dec(name)
    assert nm and nm not in mem, f"empty or duplicate member name {nm!r}"
    assert off == end, f"{nm}: offset {off}, expected {end}"
    end = off + ln
    mem[nm] = d[off:end]; order.append(nm)
assert end == len(d), f"{len(d) - end} bytes after the last member"

def unzstd(b):
    return subprocess.run(["zstd", "-d", "-c", "-q"], input=b,
                          capture_output=True, check=True).stdout

stored, raw = bytearray(), bytearray()
for nm in order:
    p = mem[nm]; stored += p; out = p
    idxn = nm[:-4] + ".idx"
    # A chunked compressed table (§7) is concatenated Zstd frames in `.dat`
    # with their offsets after a u32 chunk size in `.idx`.
    if nm.endswith(".dat") and idxn in mem and p[:4] == b"\x28\xb5\x2f\xfd" \
            and len(mem[idxn]) >= 12 and (len(mem[idxn]) - 4) % 8 == 0:
        idx = mem[idxn]; k = (len(idx) - 4) // 8
        offs = [struct.unpack_from("<Q", idx, 4 + 8 * j)[0] for j in range(k)]
        offs.append(len(p))
        assert offs[0] == 0 and all(a < b for a, b in zip(offs, offs[1:])), \
            f"{idxn}: chunk offsets not increasing within {nm}"
        out = b"".join(unzstd(p[offs[j]:offs[j + 1]]) for j in range(k))
    raw += out
open("concat_stored.bin", "wb").write(bytes(stored))
open("concat_raw.bin", "wb").write(bytes(raw))
```

```bash
set -euo pipefail   # a codec that fails stops the table instead of printing 0
for f in tmp_compact_container_layout/full.ct concat_stored.bin concat_raw.bin; do
  g=$(gzip -n -9 -c "$f" | wc -c); z=$(zstd -19 -c -q "$f" | wc -c); x=$(xz -9e -c "$f" | wc -c)
  printf '%-22s %-9s %-9s %-9s %s\n' "$f" "$(stat -c%s "$f")" "$g" "$z" "$x"
done
```

---

# CCP-4: the writer's threshold, and a container whose members are genuinely raw

Added 2026-10-02 when the profile-choosing writer landed. Everything above is about a compact
container built by CONVERTING a full one, whose members therefore still carry the full container's
per-member zstd frames -- the finding recorded as "a compact container's members are NOT raw today".
The containers below are the first ones written compact from the start, so they are the first
measurement of the raw-member representation that is not a reconstruction of it.

Produced by `codetracer-trace-format-nim/tests/test_profile_threshold_choice.nim` through
`src/codetracer_profile_writer.nim`. Reproduce with:

```bash
cd codetracer-trace-format-nim && git checkout 0960088
nix develop --command bash -c \
  'CCP4_KEEP_FIXTURES=1 nim c -r -d:release -p:src tests/test_profile_threshold_choice.nim'
# leaves tmp_profile_threshold_choice/ with both containers of every pair, among them:
#   raw_members_compact.ct    204,582  sha256 23558d1356009cb87cc89d63eed45bb10ce1b61844a92a4528bbc018a57733e4
#   raw_members_full.ct        61,440  sha256 a4dce7064478aba1554ef0d2b2f9e76d6989a1709b67127ea42f080e810da141
#   boundary_under.ct       1,048,670  sha256 154fa796cd346535d2cc7bd6c7a7563e546a57080ac0b394a221ec608116d8af
#   boundary_under_oracle.ct   16,384  sha256 1eafe2638e00b08a92aa7c0ea78e0b126a220c763212fa3ec44011bb432929c8
```

## C: a 12,000-event recording, written both ways

Paths, steps and calls; 17 members in neither case -- five, since this writer's member set is
`events.log`, `events.fmt`, `meta.dat`, `paths.dat`, `paths.off`. The two files are the SAME
recording: `raw_members_compact.ct` is the compact profile with raw members, `raw_members_full.ct`
is the full profile with the writer's ordinary chunked zstd.

| quantity | COMPACT (raw members) | FULL (per-member zstd) |
|---|---|---|
| container at rest | 204,582 | 61,440 |
| sum of member payloads | 204,434 | 33,858 |
| zstd frame magics in the whole image | **0** | 3 |
| `gzip -9` | 36,448 | 33,777 |
| `zstd -19` | **22,886** | 33,507 |
| `xz -9e` | **20,624** | 34,004 |
| `brotli -q 11` | **23,463** | 33,462 |

`events.log` in the compact container is 203,741 bytes and is byte-identical to the full container's
own `events.log` with all three of its chunks inflated and concatenated -- asserted, not assumed, so
"raw" means *the bytes the other profile would have compressed* rather than *the bytes this writer
chose to emit*.

### The per-member-ratio comparison agrees here only because the stored members are incompressible

Raw-plus-one-shot pays exactly when `C(raw) < C(stored)` (see "One-shot compression" above). This
container's per-member ratio is 204,434 / 33,858 = **6.04x**. The ratio comparison, per
compressor, against the compact rows above:

| compressor | one-shot ratio on the raw image | vs 6.04x per-member | predicted | measured |
|---|---|---|---|---|
| `gzip -9` | 204,434 / 36,448 = 5.61x | below | raw loses | raw loses, 7.9% worse |
| `zstd -19` | 204,434 / 22,886 = 8.93x | above | raw wins | raw wins, 31.7% better |
| `xz -9e` | 204,434 / 20,624 = 9.91x | above | raw wins | raw wins, 39.3% better |
| `brotli -q 11` | 204,434 / 23,463 = 8.71x | above | raw wins | raw wins, 29.9% better |

The signs agree on all four, and the container cannot test the ratio comparison: its stored
members barely compress again. The four compressors were run on the whole 61,440-byte full
container, not on its 33,858 bytes of member payload alone, and it becomes 33,462--34,004 bytes,
within 1.2% of the payload. The payload-only figure, `C(stored payload)`, was not taken for C;
`C(full container)` stands in for it here, and being within 1.2% of `stored` it makes the ratio
comparison coincide with the size comparison. Container A, whose stored members still compress, separates the two and refutes
the ratio comparison under zstd -19. On this container raw wins under three compressors and loses
under the one whose 32 KiB window cannot see across a 204 KB payload.

### FINDING: brotli is NOT best in every row here. `xz -9e` beats it by 12%

The campaign's RESOLVED section records brotli as "best in EVERY row" of its tables. On this
container it is not: `xz -9e` is 20,624 against brotli's 23,463, 12.1% smaller, and `zstd -19` at
22,886 also beats it. Brotli is still comfortably better than `gzip -9` (23,463 against 36,448,
35.6%) and it is still the right choice, but the reason is the browser-transparency column and not
a size win it does not have on this sample. Recorded because "best in every row" is the kind of
claim a reader will quote, and on a sixth container it is false. This is a SYNTHETIC recording, so
it is a second sample rather than a refutation of the five production traces -- the same caveat
container A carries, and the same reason the benchmark milestone must keep both populations.

## D: the boundary, and the three figures a publisher needs

A recording 6 bytes under the 1 MiB default threshold (61,675 identical steps, chosen so the raw
size is 1,048,570) written both ways. It is the most compressible recording this writer can produce,
which is what makes it the extreme case rather than a typical one.

| quantity | COMPACT (raw members) | FULL (per-member zstd) |
|---|---|---|
| container at rest | 1,048,670 | 16,384 |
| `gzip -9` | 2,745 | 333 |
| `zstd -19` | 268 | 280 |
| `xz -9e` | 432 | 360 |
| `brotli -q 11` | **192** | 285 |

**At rest the compact container is 64x larger. Served under `brotli`, it is 33% smaller.** Both
figures are of the same two files. This is the clearest available statement of why the three sizes
-- at rest, on the wire, and as the loader sees it -- have to be reported separately: the compact
profile's raw members are a bet on the serving path. At rest and uncompressed, the compact archive
is the larger by far; on the wire it is the smaller once it is compressed, whether that happens
before storage or at serve time (192 against 285 bytes under `brotli -q 11`), and compressing at
serve time costs the server that work on every request. `ctfs-container.md` §1e requires the three
figures to be reported separately; this is the measurement behind it.

Note also that `gzip -9` is 14x worse than `brotli -q 11` on the compact row (2,745 against 192)
while being only 1.17x worse on the full row. The 32 KiB window does reach a 17-byte period;
what caps gzip is deflate's 258-byte maximum match, so 1 MB costs at least about 4,064 matches. A
pure 17-byte repeat of 1,048,570 bytes gzips (-9) to 2,615 bytes. This is a different mechanism
from container A's reversal.

## E: the threshold's unit, measured

Two recordings of EQUAL raw size and very different compressibility: 4,700 plain `Step` events each,
79,995 raw bytes each (17 bytes per step plus the 95-byte `meta.dat` + `events.fmt` preamble). One
emits the same step every time; the other takes `pathId` and `line` from a fixed xorshift PRNG. Both
reach a 65,536-byte threshold at the same event and at the same measured size, 65,545 bytes.

| | total raw bytes | compressed by the writer's own chunked zstd | raw-byte rule at 65,536 | compressed-size rule at 65,536 |
|---|---|---|---|---|
| every step identical | 79,995 | 54 | full | compact |
| pseudo-random steps | 79,995 | 78,441 | full | full |

The compressed sizes are **1,452x apart** for the same raw size. A raw-byte threshold classifies the
two identically, which is the property §1e requires; a compressed-size threshold splits them. The
table is the control: without it the arm asserting "same path" would pass on either implementation.

## Reproducing the CCP-4 compression tables

The four compressed columns are taken from the kept fixtures with the CLI tools, so nothing in them
depends on the test binary. `brotli` is not in this repo's dev shell, so the codecs come from the
pinned nixpkgs of §"Reproducing":

```bash
cd codetracer-trace-format-nim/tmp_profile_threshold_choice
nix shell github:NixOS/nixpkgs/b25309931cfda5f0b8805f462a29897eeae50168#{gzip,zstd,xz,brotli} --command bash -c '
set -euo pipefail   # a codec that fails stops the table instead of printing 0
printf "%-30s %10s %10s %10s %10s %10s\n" file at-rest gzip-9 zstd-19 xz-9e brotli-11
for f in raw_members_compact.ct raw_members_full.ct boundary_under.ct boundary_under_oracle.ct; do
  g=$(gzip -n -9 -c $f | wc -c); z=$(zstd -19 -q -c $f | wc -c)
  x=$(xz -9e -c $f | wc -c); b=$(brotli -q 11 -c $f | wc -c)
  printf "%-30s %10d %10d %10d %10d %10d\n" $f $(stat -c %s $f) $g $z $x $b
done'
```

Taken twice, on two separate runs of the test, byte-identical both times -- the recordings are
generated from a written-out xorshift PRNG with a fixed seed precisely so that a compressed size can
be quoted at all.
