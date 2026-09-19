# Toolchain bootstrap

Cupid OS builds its active C and assembly sources with checked Cupid tools.
The normal build uses CupidC, CupidASM, CupidLD, CupidObj, CupidBuild, and
CupidDis. GCC and NASM remain optional development and comparison tools;
Python and Make still coordinate parts of the build. The system is not yet
fully self-hosting.

The active implementation branch is
[`bootstrap/cupid-self-hosting`](https://github.com/cupidthecat/cupid-os/tree/bootstrap/cupid-self-hosting).
Its [bootstrap guide](https://github.com/cupidthecat/cupid-os/blob/bootstrap/cupid-self-hosting/docs/bootstrap/README.md)
records reproduction commands, checked seed provenance, remaining host
dependencies, and the migration plan. `TempleOS/` is read-only reference
material and is not part of the OS build or ownership counts.

## Publication and recovery

CupidBuild guards generated artifacts with frozen inputs, a verified six-tool
seed, private candidates, and publication checks. Source-head
`assemble-iso-pattern` adds the ISO spanning fixture to that transaction. It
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

These source capabilities are committed in
[`962e476b`](https://github.com/cupidthecat/cupid-os/commit/962e476b4f6bfef4e9776f913d4d3a7cb9856246).
Clean Linux and native Windows candidates from that 59-file source snapshot
matched all stage-three and stage-four objects and tools. Linux passed 32
failure, seven help, and 38 success groups; native Windows passed 20, seven,
and 25. The full Windows OS replay then exposed a kernel-inspection launch
limit, so the candidate promotion and production recipe handoff remain pending.
The committed normal ISO fixture recipe still uses Hostbuild. Production
ownership remains 195 CupidBuild transforms and 257 Python transforms.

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
groups of 33/7/38 on Linux and 21/7/25 on Windows. Hosted tests passed on both
platforms; 140 bootstrap verifier and integration tests passed without skips.
Fresh candidate proofs and a complete OS/runtime replay are still required.

## Validation

The ordinary GUI smoke requires Cupid OS to remain running through its
post-command survival interval. An early QEMU exit reports its status and
bounded host output; a live boot timeout remains a separate failure. Panic,
command-completion, and SMP runtime checks remain active.

The earlier source-step OS build passed with the original checked seed pair. It built
the kernel and Doom, passed strict disassembly and exact artifact-size checks,
and produced the disk image. A private-image QEMU smoke passed with four CPUs,
SMP runtime assertions, e1000 networking, and a GUI terminal `ls` command.

The [bootstrap log](https://github.com/cupidthecat/cupid-os/blob/bootstrap/cupid-self-hosting/docs/bootstrap/LOG.md)
records test counts, artifact hashes, failed approaches, and remaining
limitations. Active sources already owned by CupidC use `.cc`; historical
fixtures and optional host oracles retain `.c` until their ownership changes.
