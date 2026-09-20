# Toolchain bootstrap

Cupid OS builds its active C and assembly sources with checked Cupid tools.
The normal build uses CupidC, CupidASM, CupidLD, CupidObj, CupidBuild, and
CupidDis. GCC and NASM remain optional development and comparison tools;
Python and Make still coordinate parts of the build. The system is not yet
fully self-hosting.

Source-head CupidC accepts closed `CUPSRC1` source bundles. It retains logical
include paths and reads only captured source and header bytes. Source-head
CupidBuild uses this interface in `compile-kernel` for all 157 kernel-profile
closures, with the fixed kernel profile, ELF32 validation,
publication locks, and rollback. Final publication checks also recheck captured
file contents after installation. The promoted seeds predate the bundle reader,
so the normal build still has 240 Python-coordinated kernel and Doom
compilations. Paired seed proof and recipe adoption remain required. See
[ADR 0390](https://github.com/cupidthecat/cupid-os/blob/bootstrap/cupid-self-hosting/docs/adr/0390-compile-closed-kernel-inputs-with-cupidbuild.md).

This checkpoint's Windows normal build passes all 16 artifact checks with
the expanded manual and a 9,551,688-byte raw kernel. The manual adds exactly
300 bytes to `.data`; every other section size remains unchanged. A private
four-CPU SMP and `ls` smoke passes without changing the published image.
All 157 native transactions match ordinary compilation on Linux and Windows.
The largest capture contains 90 source and header files; missing late headers
preserve the previous object and timestamp.
[ADR 0392](https://github.com/cupidthecat/cupid-os/blob/bootstrap/cupid-self-hosting/docs/adr/0392-capture-every-kernel-profile-closure.md)
records the complete closure policy and six repaired Make dependencies.

The next paired proof exercises closed compilation through each compared
compiler and coordinator generation, including unchanged-output reuse,
missing captured inputs, failure recovery, and cleanup.
[ADR 0391](https://github.com/cupidthecat/cupid-os/blob/bootstrap/cupid-self-hosting/docs/adr/0391-prove-closed-compilation-across-bootstrap-generations.md)
records the source-level prerequisite. The remaining 83 Doom compilations
need a separate directory policy because their objects are published inside
the discovered source tree. The
[Doom coordinator audit](https://github.com/cupidthecat/cupid-os/blob/bootstrap/cupid-self-hosting/docs/bootstrap/NEXT-DOOM-COORDINATOR.md)
records the required capture and concurrent-publication checks.

The active implementation branch is
[`bootstrap/cupid-self-hosting`](https://github.com/cupidthecat/cupid-os/tree/bootstrap/cupid-self-hosting).
Its [bootstrap guide](https://github.com/cupidthecat/cupid-os/blob/bootstrap/cupid-self-hosting/docs/bootstrap/README.md)
records reproduction commands, checked seed provenance, remaining host
dependencies, and the migration plan. `TempleOS/` is read-only reference
material and is not part of the OS build or ownership counts.

## Publication and recovery

CupidBuild guards generated artifacts with frozen inputs, a verified six-tool
seed, private candidates, and publication checks. The checked
`assemble-iso-pattern` command publishes the ISO spanning fixture. It
requires exactly 4,096 bytes repeating `00` through `ff`, with a base-zero
raw map containing one data range and no control edges. CupidDis inspects the
pinned candidate before publication. Equal bytes retain the existing file's
timestamp.

Windows failed-publication recovery restores the candidate through a verified
read/traverse directory handle before reacquiring cleanup authority. This
avoids a rename-back sharing violation while retaining frozen-input
protection. Tests cover existing and absent outputs, denied directory
replacement, exact rollback, and cleanup.

Anonymous POSIX author and inspection calls now use the retained `/proc`
working directory. Their frozen descriptor arguments are unchanged, and the
generic checked runner keeps its caller's requested directory. This source
repair is committed in
[`16a86f5b`](https://github.com/cupidthecat/cupid-os/commit/16a86f5b1693e017c36c6d902df9946c5d674b17).
The launch tests also verify child termination, reaping, and descriptor
cleanup when a launch checkpoint fails.

WSL builds on `/mnt/c` remain supported. DrvFS can lose safe relative lookup
through an open directory after a concurrent parent replacement. CupidBuild
then rejects publication, leaves foreign files untouched, and retains the
verified previous output as recovery evidence. Native Linux filesystems with
stable retained lookup still require exact restoration. A backup is
recoverable state, not restoration of the old public name. See
[ADR 0388](https://github.com/cupidthecat/cupid-os/blob/bootstrap/cupid-self-hosting/docs/adr/0388-keep-drvfs-publication-with-explicit-recovery-limits.md).

Keep the displaced directory, `.cupidbuild-old-*` backup, and retained lock
and transaction files until recovery has been inspected. Stop other
publishers and verify the regular, non-symlink backup against the known old
output before restoring it. A matching filename alone is not enough. Do not
clean up these files or write through a replacement directory without
establishing ownership.

The checked Linux and Windows seed pair comes from
[`16a86f5b`](https://github.com/cupidthecat/cupid-os/commit/16a86f5b1693e017c36c6d902df9946c5d674b17)
and the same 59-file source snapshot. Clean fixed-point proofs matched all
29 Linux and 32 Windows final artifact pairs. Linux passed 33 failure, seven
help, and 38 success groups; Windows passed 21, seven, and 25. A separate
Windows reproof using the promoted seeds matched all six initial tools with
each reconstructed generation.

Make invokes checked CupidBuild directly for the Doom profile manifest and
the ISO spanning pattern. All 254 source-directory writers wait for the
profile manifest. The two recipes retain the complete six-tool prerequisite
closure and reject attempts to override their source or output paths. The
standalone ISO target does not depend on the Doom profile.

The artifact verifier separately waits for `test_iso/hello.iso` through an
order-only Make prerequisite. The pattern transaction's temporary root
entries change directory mtime even when it reuses equal output. ISO work
must finish before the verifier pins that directory. The audit enforces this
exact scheduling edge without changing size-policy inputs or weakening drift
checks. The earlier five-manual replays passed on Windows and native Linux,
including all 16 artifact checks and image publication. Both produced the
same 9,550,844-byte raw kernel. The private four-CPU runtime frontiers on
the Linux image with E1000 and RTL8139 pass compiler, ISO, swap, graphics,
audio, USB replug, and SMP checks. The Windows image with preserved FAT
contents separately passes an SMP and `ls` smoke.

CupidBuild participates in 197 of the 452 audited transforms; Python
participates in 255. Python still coordinates compilation, complete ISO and
disk publication, and bootstrap verification. Cupid tools produce and inspect
the code and binary formats in those paths.

The Toolchain publication schema binds 76 publication inputs, 59 bootstrap
inputs, and 22 artifacts. The earlier 16a bundle passed native `CUPMAN2`
verification in a stable copy; its manifest has SHA-256
`ba5e531172f4861237238d403f8119f229c3e6d1267a483277efc3f19e615c92`.
That result predates the preprocessor-count and ABI-consumer repairs in
`b25a3374`. Fresh publication with those repairs and refreshed object
expectations agrees on all 62 stage pairs. The six published tool images
match the checked Linux seed exactly, and all 22 artifacts pass native
`CUPMAN2` verification on Linux and Windows. Its 29,619-byte manifest has
SHA-256 `419d1e6f3b4a90b1cbfae04f5aa397c900449efe7d4197b7116f0cadb5070afd`.
The full executable suite and user build pass.
Older 75-input, 58-file publications are historical checkpoints.

## Windows kernel inspection

[`572f8c6c`](https://github.com/cupidthecat/cupid-os/commit/572f8c6cbc19ebd5e487935934addb193e79f8b5)
restores short input filenames relative to CupidBuild's retained private
working directory on Windows. The full replay's 431 absolute paths occupied
45,255 characters before the executable and options, beyond the Windows
command limit. Linux keeps its sealed descriptor paths. Every input still
reaches the same broad CupidDis check.

The new tests exercise all 500 supported inputs and reject a malformed final
member without changing the previous output or timestamp. Both fixed-point
definitions include that full cohort, with expected failure/help/success
groups of 33/7/38 on Linux and 21/7/25 on Windows. Final-seed acceptance passed
155 tests per host, including both full-cohort cases. Platform-specific
skips were 12 on Windows and 16 on Linux.

## Validation

The ordinary GUI smoke requires Cupid OS to remain running through its
post-command survival interval. An early QEMU exit reports its status and
bounded host output; a live boot timeout remains a separate failure. Panic,
command-completion, and SMP runtime checks remain active.

The production regression suite passed 167 tests with two platform skips.
A separate Linux handoff suite passed 48 tests with one Windows-junction
skip, including the two cases omitted on Windows. Another 182 bootstrap,
manifest, and import checks passed without skips. The source-only conditional
inventory check also passed after its metadata was brought up to date.

The combined audit, artifact-size runner, and size-policy suite passed 155
tests with four platform skips. All 138 GUI-helper tests passed. The helper
now types FAT short paths such as `/disk/wads/freedo~1.wad` and rejects
unsupported command characters before sending any keys. A real guest
diagnostic preserved the exact tilde path.

A separate pinned-IWAD Doom timedemo probe panics during HomeFS rewriting
with `ehci: DMA ownership could not be revoked after transfer`, before
proven gameplay. The passing asset-free runtime frontier does not satisfy
Doom gameplay, input, audio, save/load, or reboot-persistence acceptance.

Final OS build and runtime results are recorded in the bootstrap log,
separately from toolchain fixed-point convergence.

The [bootstrap log](https://github.com/cupidthecat/cupid-os/blob/bootstrap/cupid-self-hosting/docs/bootstrap/LOG.md)
records test counts, artifact hashes, failed approaches, and remaining
limitations. Active sources already owned by CupidC use `.cc`; historical
fixtures and optional host oracles retain `.c` until their ownership changes.
