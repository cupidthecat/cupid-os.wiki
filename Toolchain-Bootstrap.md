# Toolchain bootstrap

Cupid OS builds its active C and assembly sources with checked Cupid tools.
The normal build uses CupidC, CupidASM, CupidLD, CupidObj, CupidBuild, and
CupidDis. GCC and NASM remain optional development and comparison tools;
Python and Make still coordinate parts of the build. The system is not yet
fully self-hosting.

CupidASM now supports `%ifdef`, `%ifndef`, `%else` and `%endif` in its shared
assembler. Native and Cupid-built CLI and C API tests cover active and skipped
branches, includes, definition scope, nesting limits and rejected input.
Three generations match on each host: 35 Windows and 32 Linux artifacts per
generation, bound to a canonical 66-input source snapshot.

Both hosts pass OS image and user-program builds, sixteen artifact checks, and
four-CPU max/e1000 runtime/disassembly/shell smokes. Independent verification
rehashes 1,501 inputs and 431 link inputs per host. The matching 200 MiB images
have SHA-256
`e5f4ddc67697067acf1d209ccc51d484f7868957d6d125fe4ba01b091906ee82`.
The smoke harness can require a fresh terminal completion marker, preventing
the next command from arriving while disassembly is still running. All 141
harness tests and fourteen size-policy tests pass on both hosts.

[Commit e4f2ed65](https://github.com/cupidthecat/cupid-os/commit/e4f2ed652e756b1abb375ec061923f5259799e01)
and [ADR 0404](https://github.com/cupidthecat/cupid-os/blob/bootstrap/cupid-self-hosting/docs/adr/0404-assemble-definition-conditionals.md)
record the capability and acceptance. The committed-input audit checks all
1,501 Git blobs, the LFS payloads and the exact 105-input tool proof closure.
Seed promotion remains separate. Build ownership remains 440 CupidBuild and
twelve Python participations; native artifact verification is still pending.

The preceding release-identity checkpoint follows.

Artifact verification now captures `bootstrap/seeds/release.json`, a reviewed
record of both installed six-tool cohorts. The Python runner checks its semantic
identities against the retained independent pins before launching the Cupid
contract, then rechecks the captured bytes. Its 26-input closure includes the
record, checker and Python package marker. The authoring command validates the
installed pair and creates a new review candidate without replacing a file or
promoting seeds. JSON order and equivalent escapes remain semantic.

Both hosts pass 104 related tests, final OS image and user builds, all sixteen
artifact checks, and private four-CPU max/e1000 SMP/disassembly/shell smokes.
Independent verification rehashes 1,499 inputs and 431 link inputs per host.
The matching 200 MiB images have SHA-256
`77e96ade365b01a5805332df8bc6f92d7b743f1b13269c0ff250a4411747c312`
and remain unchanged through runtime checks. The updated manual accounts for
the kernel growth; its exact-size policy records 9,558,372 bytes. All three
user executables match the preceding acceptance.

[Commit bd13198b](https://github.com/cupidthecat/cupid-os/commit/bd13198b27454d1fafe1379fa7eab038ee69f4f5)
and [ADR 0402](https://github.com/cupidthecat/cupid-os/blob/bootstrap/cupid-self-hosting/docs/adr/0402-capture-reviewed-seed-release-identities.md)
record the release authority and acceptance. Installed seeds and production
ownership remain unchanged: 440 CupidBuild and twelve Python participations.
Native verifier integration and seed promotion remain open.

The preceding observer checkpoint provides a retained read-only filesystem observer. It keeps
original file and ancestor handles, checks exact directory membership,
supports strict UTF-8 paths and 64-bit metadata sizes, and rechecks captured
payload hashes. Failed operations clear outputs and poison the lifetime.
The observer creates no files or locks; its drift checks are sequential.

Its 36-method suite passes with native and Cupid-built callers on Windows and
Linux. Both staged proofs pass independent rehashing: 35 Windows and 32 Linux
object/tool pairs match. Linux contract publication agrees on all 65 stage
pairs. Both hosts pass final image, ABI, user-program and private four-CPU
SMP/disassembly/shell checks. Independent paired verification covers 1,495
source inputs, sixteen artifacts and 431 link inputs. The 200 MiB images match,
SHA-256 `d5eabad433bf496ea65b310a71d885cd7fc7fd5e56ca3b52c5f122b49e49511a`,
and remain unchanged through the smokes.

[Commit 4d80628a](https://github.com/cupidthecat/cupid-os/commit/4d80628aa50dc9152620e56f8e589bf7073317e4)
and [ADR 0401](https://github.com/cupidthecat/cupid-os/blob/bootstrap/cupid-self-hosting/docs/adr/0401-retain-read-only-filesystem-observations.md)
record the capability, failed approaches and limits. Installed seeds remain
unchanged. Production ownership remains 440 CupidBuild and twelve Python
participations. Release-file authority was added in ADR 0402; native verifier
integration remains.

CupidBuild now uses a shared seed-manifest reader. The byte API validates either
host format and returns owned artifact identities. A separate release reader
checks twelve image identities, and the pair validator binds both manifests to
the release and hashes the supplied Linux manifest to check the Windows plan
binding. Candidate plans now contain 66 bootstrap and 80 publication inputs;
installed seeds retain their verified 59-input release.

Both retained staged proofs pass, with 32 Linux and 35 Windows artifact pairs.
The integrated API suites pass 46 methods per host, publication and manifest
suites pass 107, CLI suites pass 148, and checked byte callers pass 4,694 cases.
Paired OS acceptance passes ABI validation, all sixteen artifact checks, three
user builds and private four-CPU disassembly and shell smokes. Independent
comparison confirms matching artifacts, generated objects, user executables,
ABI reports and 200 MiB images.

The first Linux publication attempt caught a Python oracle using the installed
plan instead of the candidate plan. The corrected publisher passes both
67-method regression suites and the complete Linux acceptance replay, including
agreement on all 65 contract stage pairs.
[Commit 9814c273](https://github.com/cupidthecat/cupid-os/commit/9814c273)
and [ADR 0400](https://github.com/cupidthecat/cupid-os/blob/bootstrap/cupid-self-hosting/docs/adr/0400-share-seed-manifest-and-release-validation.md)
record the change. At that checkpoint, release-file authority and production
integration of retained observations and final drift checks remained necessary
for native verification. No seeds
were promoted, and the twelve Python-coordinated operations remain in place.

The preceding extraction exposed reusable artifact-policy and seed-image validators.
The immutable CUPSIZE2 API returns an explicit result and bounded diagnostics;
its executable adapter and the manifest verifier share parsing helpers with
per-call error state. CupidBuild can inspect either ELF32 or PE32 bytes against
an explicit tool role on both hosts. Execution still selects the host format.
That extraction's inventories contained 61 bootstrap and 78 publication inputs, while
the installed seeds retain their verified 59-input generation.

Paired staged proofs match 29 Linux and 32 Windows artifact pairs. Normal OS
builds, all sixteen size checks, user ABI validation, three user builds, and
private four-CPU SMP, disassembly, and shell smokes pass on both hosts.
Independent checks confirm identical artifacts, generated objects, user
executables, ABI reports, and images. The embedded manual accounts for the
only changed kernel input object; the measured size policy includes its growth.
[Commit 6f2fe0e9](https://github.com/cupidthecat/cupid-os/commit/6f2fe0e9)
and [ADR 0399](https://github.com/cupidthecat/cupid-os/blob/bootstrap/cupid-self-hosting/docs/adr/0399-extract-reusable-artifact-and-seed-validation.md)
record the extraction and acceptance. Native artifact-verification coordination,
filesystem capture, release identities, and final rechecks remain unfinished.
This step leaves twelve Python-coordinated operations and the installed seeds
unchanged.

Checked CupidBuild also validates external user ELF candidates in memory.
The parser preserves the Python user-link validator's rules for i386 ELF32,
up to sixteen program headers, bounded and nonoverlapping load segments,
alignment, permissions, and an entry in executable file-backed bytes.
Both Windows and native Linux pass 1,367 cases with host-built and Cupid-built
validators, including freshly linked `cat`, `hello`, and `ls`. Linux address
and undefined-behavior sanitizer runs pass the boundary and mutation suites.
The three user links still use Python for capture, tool execution, inspection,
and publication. The promoted seeds include this API; user-link ownership is unchanged.

The normal Make build invokes checked `cupidbuild compile-kernel` for all
157 kernel-profile sources. CupidC reads closed `CUPSRC1` source bundles with
the original logical include paths; a missing captured path cannot fall back
to a live file. Each recipe retains its complete source/header closure,
Makefile, six-tool seed, and exact source/output binding. Equal validated
objects retain their timestamps after input and publication checks.
[ADR 0393](https://github.com/cupidthecat/cupid-os/blob/bootstrap/cupid-self-hosting/docs/adr/0393-adopt-closed-kernel-compilation-in-make.md)
records the adoption.

All 157 native transactions match ordinary compilation on Linux and Windows.
The largest capture contains 90 source and header files; missing late headers
preserve the previous object and timestamp.
[ADR 0392](https://github.com/cupidthecat/cupid-os/blob/bootstrap/cupid-self-hosting/docs/adr/0392-capture-every-kernel-profile-closure.md)
records the complete closure policy and six repaired Make dependencies.

Both clean fixed-point proofs exercise closed compilation through each
compared compiler and coordinator generation, including unchanged-output
reuse, missing captured inputs, failure recovery, and cleanup.
[ADR 0391](https://github.com/cupidthecat/cupid-os/blob/bootstrap/cupid-self-hosting/docs/adr/0391-prove-closed-compilation-across-bootstrap-generations.md)
records the generation checks. The
[Doom coordinator audit](https://github.com/cupidthecat/cupid-os/blob/bootstrap/cupid-self-hosting/docs/bootstrap/NEXT-DOOM-COORDINATOR.md)
records the separate directory policy needed for Doom objects published
inside the discovered source tree.

Source commit
[`83d00ce7`](https://github.com/cupidthecat/cupid-os/commit/83d00ce70e5607dc5c011bb97c6478121f24a21c)
adds `compile-doom` for all 83 Doom sources. It derives the existing profile
from the source path and sends the selected source and captured headers to
CupidC in a closed bundle. Discovery checks allow concurrent object writes
while rejecting changed source membership, headers, and directory identities.
All 83 objects match the existing profiles on Windows and Linux. Positive
and negative tests cover races, missing inputs, limits, output preservation,
and recovery. The staged bootstrap checks now exercise this command through
each compared compiler and coordinator generation.

The normal Make build now uses checked `compile-doom` for all 83 sources,
bringing native compilation to all 240 kernel and Doom roots. Both hosts
execute every Doom recipe with the Python wrapper blocked and preserve 448
artifacts and 554 controls, including timestamps. Source capture, profile
headers, six-tool prerequisites, and the shared profile barrier remain required.
[ADR 0396](https://github.com/cupidthecat/cupid-os/blob/bootstrap/cupid-self-hosting/docs/adr/0396-adopt-checked-doom-compilation-in-make.md)
records the promotion and production handoff.

The normal Make build now invokes checked `compile-production` for all three
generated installation tables. Each bundle contains its source and five
installation headers, including `homefs.h`; all five are Make prerequisites.
The fixed kernel profile, complete seed checks, and guarded publication remain
required. Both hosts pass full normal builds, sixteen artifact checks, and a
replay that executes exactly three native compiles with Python and host
code-producing commands poisoned. Independent checks verify 448 artifacts and
478 controls per host. Kernels, generated objects, and all three user programs
match across hosts. Native ABI checks and private four-CPU SMP, disassembly,
and `ls` smokes pass without modifying the source images.
[Commit addc3c37](https://github.com/cupidthecat/cupid-os/commit/addc3c37)
records the promotion and handoff. The source capability is documented in
[ADR 0397](https://github.com/cupidthecat/cupid-os/blob/bootstrap/cupid-self-hosting/docs/adr/0397-capture-generated-installation-sources-in-cupidbuild.md).

The shared decoder initializes candidate storage after early opcode/prefix
rejection and before writing decoded fields. All 64 checked-native contract
executions pass, and 256 rendered/strict cases match on each host. One retained
431-file Windows batch drops from 293.462 to 71.535 seconds under the unchanged
300-second deadline. Catalogue order, aliases, and recovery stay unchanged.
[ADR 0398](https://github.com/cupidthecat/cupid-os/blob/bootstrap/cupid-self-hosting/docs/adr/0398-initialize-only-matching-x86-decoder-candidates.md)
records the measurements and tests. Both promoted tool cohorts include this decoder change.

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
[`142a9737`](https://github.com/cupidthecat/cupid-os/commit/142a9737f618ab8500308576a1c222501d639e5f)
and the same 59-file source snapshot,
`2346284239faf9f5571223587f2e2b2dfdd5197cffd41b97a12e234386810695`.
Clean fixed-point proofs match all 29 Linux and 32 Windows final artifact
pairs. Linux passes 46 failure, seven help, and 54 success groups; Windows
passes 34, seven, and 41. Independent promotion checks verify source bytes,
stage inventories, executable formats, plan identities, and parent lineage;
they reject ten altered Linux reports and thirteen Windows reports.

The Linux manifest has SHA-256
`7eeb40dcb6a66fbd6f3e5cc1798695d5b2895c8e1f693451684a9864f1733b52`;
the Windows manifest has SHA-256
`2d2cb287d90dd942b95629472e72f74013d8fcc4da64187fe87c0bcd0973cccd`.
Both descend from the `83d00ce7` pair.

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

CupidBuild participates in 440 of the 452 audited transforms; Python
participates in 12. Python still coordinates three user compilations, three user links, two image publications, three verification
operations, and one Toolchain publication. Cupid tools produce and inspect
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
member without changing the previous output or timestamp. The fixed-point
definitions at that checkpoint included the full cohort, with
failure/help/success groups of 33/7/38 on Linux and 21/7/25 on Windows. Final-seed acceptance passed
155 tests per host, including both full-cohort cases. Platform-specific
skips were 12 on Windows and 16 on Linux.

## Validation

The ordinary GUI smoke requires Cupid OS to remain running through its
post-command survival interval. An early QEMU exit reports its status and
bounded host output; a live boot timeout remains a separate failure. Panic,
command-completion, and SMP runtime checks remain active.

At the preceding checkpoint, the production regression suite passed 167 tests with two platform skips.
A separate Linux handoff suite passed 48 tests with one Windows-junction
skip, including the two cases omitted on Windows. Another 182 bootstrap,
manifest, and import checks passed without skips. The source-only conditional
inventory check also passed after its metadata was brought up to date.

The combined audit, artifact-size runner, and size-policy suite passed 155
tests with four platform skips. All 138 GUI-helper tests passed. The helper
now types FAT short paths such as `/disk/wads/freedo~1.wad` and rejects
unsupported command characters before sending any keys. A real guest
diagnostic preserved the exact tilde path.

A pinned-IWAD Doom probe panicked during HomeFS rewriting with
`ehci: DMA ownership could not be revoked after transfer`. Later probes did
not reproduce that failure but still missed timedemo completion. A private
bounded music-producer fix passes nine function regressions and lets the guest
advance game ticks, but it still misses the unchanged 1,200-second deadline.
Its newer guest image is not a controlled one-change comparison with the earlier
image. The EHCI failure remains unexplained; gameplay, input, audio, save/load,
and reboot-persistence acceptance remain open.

Final OS build and runtime results are recorded in the bootstrap log,
separately from toolchain fixed-point convergence.

At the preceding kernel handoff, the promoted pair built normal images on Windows and native Linux,
with all 16 exact artifact checks passing. The pass-one ELF, final ELF, and
raw kernel are byte-identical across hosts. The raw kernel is 9,552,000 bytes
with SHA-256 `5bcbc558ffb438227c96b89522a875daffdeaf1c92be93fd67f0eb62205fb418`.
Both images pass private four-CPU SMP and CupidC `ls` smokes. Each published
image retains its original hash after the check. These checks cover boot and
compiler execution; Doom gameplay acceptance remains open.

The Doom coordinator source checkpoint also passes all 16 artifact checks
on both hosts and produces matching kernels. Its raw kernel is 9,552,604 bytes,
including the updated embedded manual. Windows image publication and a private
four-CPU SMP/`ls` smoke pass without changing the published image. Linux image
publication passes; its smoke attempt ended without usable diagnostics and
does not count as a runtime pass. The bootstrap log retains the hashes and
separates these OS checks from the pending committed-source bootstrap proofs.

Production replays execute all 157 native compiler calls on both hosts without
a forbidden command. Each preserves 448 artifacts and 471 controls, including
their timestamps. Linux completes the full validator run. Windows completes
normal preparation and a separately verified corrected replay after repairing
a stale-profile dry-run check. The bootstrap log retains the original failure
and the hashes that bind the successful replay to its preparation.

The Doom production handoff passes both host builds, user ABI/program checks,
and all 16 artifact checks. Both hosts produce the same 9,553,060-byte raw
kernel and pass private four-CPU SMP/`ls` smoke. Linux passes first try;
Windows passes an unchanged retry after one `undefined variable` failure.
The bootstrap log retains both results without assigning an unproven cause.

The generated-source and decoder source steps also pass both OS builds with
matching kernels and preserved smoke images. At the decoder checkpoint, the raw
kernel is
9,554,884 bytes, SHA-256
`a0e10e612421865c00b26c8485f54c862d3d2323266ab31f9d1c1773a9f95a85`.
Both private four-CPU smokes execute `dis /bin/ls.cc`, require actual decoded
instructions, then complete `ls`. These checks are separate from the next
toolchain fixed-point proof and Doom gameplay acceptance.

The native user-ELF validation step passes Windows and Linux OS builds, all
16 artifact checks, user ABI/program checks, and private four-CPU disassembly
and `ls` smokes. Both hosts produce the same 9,555,432-byte raw kernel,
SHA-256 `dc008e7ab6c28574b87e4f11fe5c06daea40af6a12b785bdc9f8acadde3c94d9`.
Their source images match and retain their hashes after the private smokes.
The log records the first Linux ABI preparation timeout and its successful
retry. Checked seeds and production ownership counts remain unchanged.

The [bootstrap log](https://github.com/cupidthecat/cupid-os/blob/bootstrap/cupid-self-hosting/docs/bootstrap/LOG.md)
records test counts, artifact hashes, failed approaches, and remaining
limitations. Active sources already owned by CupidC use `.cc`; historical
fixtures and optional host oracles retain `.c` until their ownership changes.
