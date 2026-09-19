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

These source capabilities are committed in
[`962e476b`](https://github.com/cupidthecat/cupid-os/commit/962e476b4f6bfef4e9776f913d4d3a7cb9856246).
Their paired seed reconstruction and production recipe handoff are pending.
The normal ISO fixture recipe still uses Hostbuild. The current production
ownership count is 195 CupidBuild transforms and 257 Python transforms.

## Validation

The ordinary GUI smoke requires Cupid OS to remain running through its
post-command survival interval. An early QEMU exit reports its status and
bounded host output; a live boot timeout remains a separate failure. Panic,
command-completion, and SMP runtime checks remain active.

The source-step OS build passed with the original checked seed pair. It built
the kernel and Doom, passed strict disassembly and exact artifact-size checks,
and produced the disk image. A private-image QEMU smoke passed with four CPUs,
SMP runtime assertions, e1000 networking, and a GUI terminal `ls` command.

The [bootstrap log](https://github.com/cupidthecat/cupid-os/blob/bootstrap/cupid-self-hosting/docs/bootstrap/LOG.md)
records test counts, artifact hashes, failed approaches, and remaining
limitations. Active sources already owned by CupidC use `.cc`; historical
fixtures and optional host oracles retain `.c` until their ownership changes.
