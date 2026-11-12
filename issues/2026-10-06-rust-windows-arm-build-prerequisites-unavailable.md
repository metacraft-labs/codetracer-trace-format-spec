# Rust Windows ARM build prerequisites unavailable

Status: Open. The runner image now has MSVC (2026-11-12, below). The
native-ARM64 qualification and the CMake half are still open.

At Rust format PR65 head `f39e71016715b4ba67b626f4c971acfd6a766977`,
the native Windows ARM job `111211182915` tested merge
`6a41d9c39d67f1666d90b5e1603fc0b6e303ea38`. Its actual setup action
`58da84d5af27408ca598ce69caa83b133e054592` resolved Codetracer
`34b96d03b9436a0538e0d526a9caaf458226c63f` from the committed lock.
The original pinned Cap'n Proto source bootstrap then refused because CMake
was absent from PATH. This fails before the native cargo corpus executes.

The distinct typed Windows ARM job `111211183222` at the same PR head
reports MSVC activation skipped because `vswhere.exe` was absent, then fails
the Rust MSVC target with `link.exe` not found. CMake provisioning alone is
not qualification of this separate compiler/linker/SDK requirement.

The expectations are the existing owning workflow's pinned Cap'n Proto
component requirement and `repro.nim`'s original whole-workspace cargo graph,
alongside the checked-reader seam's separate advertised native-platform
qualification requirement. Neither job is evidence of a reader test-body
defect, and neither failure permits removing a required action or test.

Actual raw logs are retained as
`/tmp/promotion-campaign/rust-f39-windows-arm64-111211182915.log` and
`rust-f39-windows-arm64-111211183222.log`. The exact committed helper source
and hashes are recorded in
`/tmp/promotion-campaign/rust-native-arm-prerequisite-source-inspection/source-binding.json`.

Proper repair requires genuine native ARM CMake plus a supported native ARM
MSVC compiler/linker and full Windows/UCRT/VC header/library closure, with
actual selected target/image/version/source evidence and unchanged original
native and typed cargo/FFI gates. The locked Codetracer helper declares MSVC
toolset14.51.36231 but permits other host-tool fallbacks and version warnings;
merely invoking it does not prove native ARM tool selection. No GNU ABI
substitution, emulation qualification, unpinned latest installer, fake linker
alias, test omission or monitor/quota bypass is justified.

The immutable766 catalog's official CMake4.3.3 ARM archive was independently
hash/member/PE inspected on Linux. That bounded observation is not native
extraction, runtime/version, Cap'n Proto compatibility, MSVC provisioning or
complete Windows qualification. The owning prerequisite design remains
pending substantive review; no workflow, compiler/source pin or consumer
dependency transition has been applied.

## 2026-11-12: VS Build Tools added to the eph-win-arm64 image

What was done. The missing `vswhere.exe` / `link.exe` were a runner-image
defect, and the fix was made there:

- gosti `bc66c30` (on `agents`): the `windows-arm-base` golden recipe now
  installs Visual Studio 2022 Build Tools 17.14.37710.0. The pin lives in
  `guest-recipes/lib/vs-buildtools.pins`: a fixed-version bootstrapper with a
  sha256 pin and an Authenticode check, the same pin infra's x64
  `win-ci-vm-001` uses. The install includes `Workload.VCTools`,
  `VC.Tools.x86.x64`, `VC.Tools.ARM64` and `Windows11SDK.26100`, with
  `--includeRecommended`. The headless golden build now refuses to sysprep
  an image unless `assert-vs-buildtools.ps1` passes. The gate requires that
  vswhere finds every component and that `link.exe`, `cl.exe` and the CRT
  are present for both x64 and arm64.
- The golden `win-arm-runner-20261112T163549Z` was baked on m3 from that
  commit and promoted through infra PR #2303 (`darwin.nix`
  `qemuWindowsArmGoldenBuild`).
- Measured on a clone of that golden: `vswhere` reports
  `C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools` with
  version 17.14.37710.0. The default MSVC toolset is 14.44.35207, with Hostarm64,
  Hostx64 and Hostx86 host directories. `cl` and `link` built and ran x64
  (machine 0x8664) and arm64 (0xAA64) executables.

What remains open:

- **Native ARM64 qualification.** Jobs still run an x64 Rust toolchain
  under emulation (rustc host `x86_64-pc-windows-msvc`), and it now finds
  MSVC through `VC.Tools.x86.x64`. That is not the native ARM MSVC
  qualification this issue requires. reprobuild must still select a native
  `aarch64-pc-windows-msvc` toolchain and native host tools. The ARM64
  toolset is now on the image for that, but nothing selects it yet.
- **The toolset version.** The locked Codetracer helper declares MSVC
  toolset 14.51.36231. The image carries 14.44.35207, from VS 2022 17.14,
  the version infra's x64 runners pin. Whether the helper accepts it or only
  warns has to be confirmed on the next `eph-win-arm64` run of job
  `111211183222`'s workflow.
- **CMake for the Cap'n Proto bootstrap** (job `111211182915`) is unchanged.
- Neither required job has been re-run against the new image yet.

