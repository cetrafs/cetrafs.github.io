---
weight: 437
title: "How cetrafs is tested"
linkTitle: "How it is tested"
description: "What the cetrafs test effort covers, how each tier works, how long a full run takes, and the results of the last validation run."
toc: true
---

A clustered filesystem rarely fails by crashing. It fails by returning the wrong bytes, on another node, after a crash, months after the write, on somebody's VM disk. That failure is silent, so the test effort is built to make it loud, and it is larger than the filesystem itself: about 169,000 lines of test code, 1.7 times the kernel module and tools combined.

To run the suites yourself, see [Run the test suites](/docs/how-tos/run-tests/). To validate your own installation, see [Validate a storage stack before deployment](/docs/how-tos/validate-storage-stack/).

## In numbers

| What | Count |
|---|---|
| Regression suites in the gate (`make check`) | **1,035**: 937 against a mounted kernel module, 98 against the tools alone |
| Assertions per full run | **8,253**, all of which must pass |
| Suites with a negative control | about **five in six** kernel suites prove they fail without the protection they test |
| Fault switches in the module | **901** test-only switches, each removing one protection, injecting one fault or stalling one step to widen a race. A release build refuses them. |
| Two-node scenarios on real shared storage | **62**, on Fibre Channel multipath and iSCSI LUNs; the release suite runs 53 of them |
| Mechanical checks on the source code | **210** |
| Bug classes on file | **62**, each audited across the whole source tree |
| Faults `fsck.cetra` can name | **116** errors, each injected one at a time by a suite |
| Crash-consistency scenarios | 8, replaying every write up to an arbitrary cut |
| Fuzz campaigns per release | 4: hostile images against `fsck` and the mount, blind and field-aware |
| Performance entries | **43**, each measured on real SAN hardware; the rules among them are guarded by tests that count operations |
| Data corruption reported by users | **none** since the first public release, 0.8 in October 2026 |
| Known open defects | **none** |

## How long it takes

| Run | Time |
|---|---|
| The tools alone (`make check-fsck`) | seconds |
| One suite (`make check-one`) | seconds to a few minutes |
| **The full gate (`make check`), on one machine** | **about 8 hours** |
| A release | the full gate twice, on a normal and a KASAN build, split across three machines; then the two-node release suite, the four fuzz campaigns, the crash rig, the configuration matrix and the soak |

The full gate is long because almost every suite builds its own volume from scratch, mounts it, and runs `fsck` at the end, and because the randomized suites need enough operations to hit rare interleavings.

## What a change has to pass

1. **Its own suite, failing first.** A fix comes with a suite that reproduces the fault. The fix is then removed, or its test switch flipped, and the suite must fail. A check that has never been seen to fail doesn't count as coverage.
2. **The full gate.** All 1,035 suites. Nothing ships on a red gate. A change to the userspace tools gets the whole gate too, because almost every kernel suite runs `mkfs` and `fsck`.
3. **The source checks.** 210 rules read from the code itself, below.
4. **The two-node suite on real hardware.** The only tier with real COMPARE AND WRITE, real cross-node caching and real node death.
5. **The release matrix.** Crash rig, fuzzers, soak, a KASAN build, and the suites again under `nofilelock`, other geometries and a small journal.

## The tiers

Each tier catches a class of fault the others structurally can't.

| Tier | What it does | What only it catches |
|---|---|---|
| Image suites | `mkfs.cetra` writes a volume, a helper damages one structure, `fsck.cetra` must name that fault and exit nonzero. No kernel involved. | The on-disk format contract, and every fault `fsck` claims to find |
| Kernel suites | One concern per suite, on a mounted volume: namespace, extent trees, `O_DIRECT`, `mmap`, `ENOSPC`, grow, discard, journal replay, scrub, defrag, locks, error handling | Every named behaviour, and every bug found so far |
| Content oracle | Many processes, random operations, page-cache pressure, fill-and-empty cycles. Every 4 KiB block it writes says which file, generation and offset it belongs to. | Wrong bytes nobody wrote a suite for, reported by kind |
| Model checkers | `fsx`, `fsstress` and `fio` with verification, each against an in-memory model | A sequence of correct operations that adds up to a wrong file |
| Crash rig | `dm-log-writes` records every write; the log is replayed to arbitrary cuts, including mid-flush and with a volatile cache | A reference that reached the disk before what it points at |
| Fuzzing | Mutated images, blind and field-aware with the checksum fixed so the hostile value passes validation | A disk value that aims an I/O, bounds a loop or sizes a copy before anything judged it |
| Sanitizers | KASAN, a clang build, and an endianness checker | Out-of-bounds access, use-after-free, a host-order value written to disk |
| Two-node suite (`ctest`) | Real machines on one shared LUN, scripted interleavings, device cuts, node kills | Everything cross-node: lock races, stale caches, a peer replaying a dead node's journal, fencing, a node behind a live grow |

## Every check is proven to fail

**A test that can't fail is worse than no test, because it reads as coverage.** So:

- **Negative controls are part of the suite.** About five in six kernel suites name the switch that removes the protection they test, and run it: with the protection the damage doesn't happen, without it the same suite must see the damage. A control that doesn't fail is reported as a failure.
- **The setup is asserted, not assumed.** "No freed block holds the marker" passes trivially when the punch freed nothing. Such suites have a separate failing exit for "the situation wasn't arranged".
- **The concurrency is real.** A control for a race starts as many actors as the fix claims to serialise.
- **The code under test is the only path to what the test observes.** Test switches exist so that nothing else catches the fault first.

A packaged build (DKMS or Debian) refuses every one of these switches, so none can be turned on in production.

## Bugs are filed by class

A fixed bug is one instance. The project keeps a registry of 61 bug classes, each phrased as the question that would have found it:

- *Is every read inside a read-decide-write forced fresh from the device?*
- *Does a cache keyed by a reusable number carry a generation?*
- *What does `nofilelock` remove from this safety argument?*
- *Is a value read off the disk a count, a length or an address, and which paths validate it?*
- *What drains this asynchronous work before what it uses is freed?*

An audit runs one pass per class and reports on every class: findings, or what was examined and found clean. A bug that fits no class becomes a new one, with a sweep of the tree for its siblings and a check that finds the next one mechanically.

## The source is checked, not only the behaviour

Some properties are cheaper to prove from the code than to provoke. The source checks run on every gate, and each one has a planted violation it must catch:

- no sleeping call under a spinlock;
- every work item, timer and callback is listed with what drains it before unmount;
- every loop in the allocator's critical sections reschedules;
- every disk address goes through the one checked lookup;
- every test switch logs and taints the kernel when set.

## Consistent is not the same as correct

A filesystem can be perfectly consistent and still wrong: one owner per block, every count matching the bitmaps, `fsck` clean, and a file returning another file's deleted data. That happened once, in 0.8.x, and `fsck` reported the volume clean throughout, because there was nothing inconsistent to find.

So consistency is only half the bar. The **content oracle** checks every block it wrote: from the cache, after dropping the cache, and after a remount. Because each block says what it should contain, a mismatch reports what went wrong, not just that something did:

| The block holds | Meaning |
|---|---|
| Another file's tag | Two files share a block |
| This file, an older generation | A lost update, or a stale extent |
| Zeros where data belongs | A dropped extent |
| The right tag, the wrong payload | A torn write |
| Data where a hole belongs | A freed or preallocated range serving stale blocks |

The randomized model checkers do the same from other angles: `fsx` runs buffered, mapped and direct I/O, truncate, preallocation and hole punching against a copy of the file kept in memory; `fsstress` runs namespace operations from several processes; `fio` verifies a large sparse file written by buffered and direct jobs at once. Each has a negative control that corrupts the model and requires the run to fail.

## Races at one-in-a-million odds

The bugs that matter most have windows of microseconds and odds per operation in the millions. Code review doesn't find them and a fixed-shape suite doesn't provoke them. The background scrubber once freed an inode number while a create was reusing it, in a window measured at 378 microseconds. The content oracle found it, at about one failure in three seeded runs on a 112-core machine, and the failure named the two files that shared the inode instead of reporting "corruption".

What catches this class is repetition under randomized load, evidence kept on failure (the seed, the recent operations of every writer, the volume image), and tracing compiled into the source that is already recording when the race lands.

## Two nodes, real storage

A cetrafs node is a kernel with its own identity, so cross-node behaviour can't be simulated with two processes on one machine. `ctest` drives real machines against one shared LUN, on Fibre Channel multipath and iSCSI rigs with two and three nodes, arm64 and amd64. It:

- races the file lock, the namespace lock, Zone Group claims and the inode bitmap from every node through real COMPARE AND WRITE;
- pulls a node's device in the middle of writes, then checks that a survivor takes its files over, replays its journal, and reads back only whole writes;
- grows the volume on one node while another node is behind the grow;
- runs namespace storms, hypervisor-shaped mixed I/O and a randomized namespace fuzzer from every node at once;
- refuses to start unless every node runs a module built from the same source.

Several classes of bug in the project's history were unreachable without it. That is why code review is the first filter, never the proof.

## Configurations, soak and performance

- **The configuration matrix** runs a slice of the kernel suites under `nofilelock`, 1 GiB Block Groups, four Zone Groups and an 8 MiB journal. `nofilelock` changes cluster semantics, not just tuning, and has produced two families of bugs.
- **The soak** runs `fsx`, `fsstress` and the content oracle in their long modes, unattended, with `fsck` after every round, and fails on any anomalous round.
- **Performance is a tested property.** A loop device serves "uncached" reads from the host's memory and has no compare-and-write, so a timing test on it measures nothing. Instead, the invariants (a checksum, a lock or a device read kept off a path that runs tens of thousands of times a second) are each guarded by a test that counts operations rather than timing them, and each was measured on real SAN hardware.

## The last validation run

### 0.11.2

22 December 2026, on three amd64 Proxmox VE nodes on kernel 7.3.6. No data path changed since 0.11.1: what is new is node registration (a mount takes over a row recorded dead, and a host takes back its own dead row at once), the `resnap.cetra` tool, and an `fsck` note in place of an error. So this release ran the gate and the tests for what changed.

| Stage | Result |
|---|---|
| Full gate, 1,035 suites, across three nodes | **8,253 assertions, 0 failed** |
| The new suites' negative control: the dead-row re-attach removed from the module | `resnap.sh` fails on that assertion, and only there |
| Two-node scenarios for registration and fencing, on an FC multipath LUN: fence and reclaim, reader reclaim, reader re-attach, the twin watch, the repair claim race | All passed. A fenced node that comes back takes back its row, recorded dead by the peer that reclaimed it, at once, and a live twin is still refused. |
| The same with three nodes: the replay race, a sweep against an open replay | Passed |
| Resignature of a real array snapshot, presented to a host of the original cluster, by a user on their own array | Resignatured and mounted beside the original |

Not repeated, because the code they cover didn't change since 0.11.1: the KASAN gate, the crash rig, the fuzzers, the soak, the sparse-file limit, the full two-node release suite and the device suites.

### 0.11.1

December 2026, on three amd64 Proxmox VE nodes on kernel 7.3.6, with the KASAN run on an arm64 machine on kernel 7.2.11.

| Stage | Result |
|---|---|
| Full gate, 1,026 suites, twice: with data on the device's I/O boundary (the default) and with it forced | **8,158 assertions** per run. One suite failed once in the two: its sampler read a lock as free during a legitimate release and restart, and took it for the fault it watches for. The suite was corrected and its negative control proved again. |
| Full gate on a KASAN kernel | **0 KASAN reports.** Three suites that shorten a node's lease to about 2 s were outrun by a heavy fill under the sanitizer; each passes alone, at that lease and at a wider one. |
| After the last kernel change (a compare-and-write that only loses races retries for up to a second instead of a fixed count): the full gate again, once on three iSCSI nodes and once on a KASAN kernel | **8,145 and 8,131 assertions, 0 failed, 0 KASAN reports**; the two-node release suite again, 53 of 53 |
| COMPARE AND WRITE on an enterprise FC array, through device-mapper | **1,600 of 1,600** contended swaps correct; about 2,000 lost a race and retried |
| Two-node release suite, three nodes on one FC multipath LUN | **53 scenarios, 505 cross-node assertions.** Three scenarios failed on their own expectations, one new in this release and two that this release's changes had outdated, and passed on the rig once corrected. |
| Crash rig, both halves | Passed |
| Fuzzing `fsck`, blind and field-aware | 3,000 + 3,000 images, 0 findings |
| Fuzzing the mount, blind and field-aware | 300 + 300 images, 0 findings |
| Soak, a full `fsck` after every round | 200 rounds clean |
| A sparse file at the 1 EiB limit | Passed |

Every failure in the run was in a test, not in the filesystem, and each corrected test passed when run again. Not repeated for this release: the endianness check, since the on-disk format didn't change, and the multipath suite that needs two disposable LUNs.

The 0.10.5 campaign below is the most detailed write-up of an earlier release.

### 0.10.5

November 2026. The module that shipped is the one tested: the last change to it, a one-line kernel fix this campaign found, was followed by the suites it touches, on both architectures. Since 0.10.4 the module and tools changed by about 8,700 lines and the tests grew by about 7,900.

| Stage | Result |
|---|---|
| Full gate, 988 suites, split across three 112-core amd64 machines on kernel 7.3 | **7,766 assertions passed, 0 failed** |
| The whole gate again under KASAN, on an arm64 VM with kernel 7.2 | **0 KASAN reports**. Three failures, all resolved: the live-grow bug below and two test faults |
| Crash rig: every flush barrier of a recorded workload replayed as a power cut | Mounted and checked clean at **all 1,054** barriers; 30 torn journal blocks restored; 456 more cuts with no block left referenced but free; 89 cuts across offline and live grows. 55 of 55 on amd64, and again under KASAN |
| Fuzzing `fsck`, blind and field-aware | 3,000 + 3,000, again under KASAN, then **30,000 + 30,000** on the final tree: 0 findings |
| Fuzzing the mount, blind and field-aware | 300 + 300, again under KASAN, then **3,000 + 3,000** on the final tree: 0 findings |
| Soak, a full `fsck` after every round | 200 rounds clean on amd64, 200 under KASAN |
| COMPARE AND WRITE on an enterprise FC array, through dm-multipath | 33 of 33, including four "failed command that actually landed" cases, each applied exactly once |
| Two-node release suite, three nodes on one FC multipath LUN | **56 scenarios, 457 assertions, 0 failed**, among them a hypervisor storm of 12,762 operations with the device pulled from nodes, and 7,500 random namespace operations with every block accounted for |
| Further cluster scenarios, a 30-minute hypervisor storm under `nofilelock`, and longer namespace fuzzing | All passed |
| Live grow, after the fix | All 29 grow suites, 363 assertions, and the live-grow crash rig |

**What it found.** One kernel bug: during a live grow, on a slow host, the grow's claim could go about 10 seconds without renewal against a 15-second limit, so another node could take it for dead. A fast machine never hits that window; the KASAN VM did. It is fixed, and the suite now fails with the old code. The rest were six faults in tests and the cluster harness, all fixed. The longest chase was a cluster failure under `nofilelock` that turned out to be the kernel correctly refusing a second writer on one file; the fuzzer now accepts that refusal only when the kernel logged it for that file.

**What it didn't cover.** One array model and one FC fabric; iSCSI was covered by earlier releases' cluster runs. A multipath suite that needs two disposable LUNs wasn't run. No big-endian host ran the suites.

## What the tests can't show

- **Your array's write cache.** cetrafs orders its writes with cache flushes. An array that acknowledges a flush before the data is safe breaks that ordering, and no test on the host can detect it. [Validate the storage stack](/docs/how-tos/validate-storage-stack/) checks it with a power cut.
- **Hardware not in the lab.** The two-node suite has run on the arrays listed in [Project status](/docs/intro/status/#validated-on). Reports from other arrays are welcome, as [issues](https://github.com/cetrafs/cetrafs/issues) or in [Discussions](https://github.com/cetrafs/cetrafs/discussions).
- **Big-endian hosts.** The format is written to be portable and an endianness checker runs on every build, but no big-endian machine has run the suites.

## Related

- [Run the test suites](/docs/how-tos/run-tests/)
- [Validate a storage stack before deployment](/docs/how-tos/validate-storage-stack/)
- [Checksums and integrity](/docs/concepts/integrity/)
- [Project status](/docs/intro/status/)
