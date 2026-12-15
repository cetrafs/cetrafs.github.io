---
weight: 440
title: "Performance model"
description: "Why data throughput is high and metadata operations are slow, what the measurements show, how cetrafs compares with OCFS2, GFS2 and shared LVM as a VM datastore, and how to benchmark cetrafs honestly."
toc: true
---

## Two very different paths

**File data** goes straight to the disk. A node writes blocks it owns, or blocks of a file it has locked, with no cross-node coordination at all. Contiguous runs are mapped in one call, so a direct read of 2,048 contiguous blocks costs one mapping lookup instead of 2,048. qemu's `cache=none` is direct I/O, so this is the path a guest actually uses. Aligned direct overwrites of blocks already written run in parallel, under a shared lock. With io_uring, qemu's default, such an overwrite runs straight from the submitting thread instead of being handed to a worker, as long as the file's map is in memory.

**Metadata operations** are **synchronous and coherent across nodes**. A create, mkdir or unlink takes ordered compare-and-writes for the namespace lock, reads of directory blocks fresh from the device, and journaled writes. Each of those is a real round trip to the array, and about 40% of an operation is compare-and-writes that have to happen in order and can't be overlapped.

## Measured

Data path, on HPE 3PAR over 32 Gb FC multipath, amd64 Proxmox nodes:

| Workload | cetrafs | GFS2, same LUN |
|---|---|---|
| `dd bs=1M oflag=direct` | **613–710 MB/s** | 283 MB/s |
| `dd bs=1M iflag=direct` (read) | **1.0–1.2 GB/s** | not measured |
| `dd bs=1M oflag=sync` | 340–424 MB/s | 241–242 MB/s |

4 KiB random `O_DIRECT` I/O with fio and `libaio`, on an enterprise FC array, one node, a fully written 16 GiB file:

| Queue depth 16 | IOPS |
|---|---|
| Random write | 29,207 |
| Random read | 47,730 |

Direct reads of one file run side by side: since 0.10.7 they take the file's lock shared, as on ext4 and XFS. Eight jobs reading 4 KiB at random at QD32 from one 8 GiB file made 210,000–224,000 IOPS on an FC array.

With io_uring, 4 KiB random at QD32 on the same kind of array ran at 21,900–24,500 IOPS writing, as libaio does, and 101,000–106,000 IOPS reading, ahead of libaio's 92,700–97,400. Inside a guest on io_uring, against the same disks set to `aio=threads`: a 16-writer mail delivery test 1,811–1,882 messages a second against 1,415–1,477, pgbench read-write 8,066–8,195 tps against 6,828–7,201, and read-only 57,400–81,400 tps against 34,200–45,900. `dio_nowait_writes` in [`info`](/docs/reference/procfs/#performance) counts the requests served that way.

Larger and mixed I/O with fio, `O_DIRECT`, on an enterprise FC array, median of three runs in each of two sessions:

| Workload | Throughput |
|---|---|
| 1 MiB sequential write, new file, QD8 | 867–941 MiB/s |
| 1 MiB overwrite, QD8 | 1186–1217 MiB/s |
| 1 MiB sequential read, QD8 | 2538–2691 MiB/s |
| 4 KiB random 70/30 read/write, QD32 | 61,800–64,400 IOPS |
| 8 KiB random 70/30 read/write, 4 jobs × QD32 | 75,100–76,900 IOPS |
| `fallocate` of 200 GiB | 1.14–1.23 s |
| unlink of that 200 GiB file | 0.72–0.73 s |

Metadata operations, on a 5 GiB iSCSI LUN with atomic CAW:

| Operation | Time |
|---|---|
| create | ~407 ms |
| mkdir | ~416 ms |
| unlink | ~457 ms |
| rmdir | ~513 ms |
| stat | ~21 ms |
| *one device read / synchronous write / compare-and-write* | *~5.5 / ~38 / ~36 ms* |

## As a shared VM datastore, with OCFS2 and GFS2

The same results with charts and in plain terms: [December 2026: cetrafs, OCFS2 and GFS2 as a VM datastore](/docs/benchmarks/2026-12-vm-datastore/).

In December 2026 cetrafs 0.11.1, OCFS2 1.8.8 and GFS2 3.6.1 were measured as what cetrafs is built for: three Proxmox VE nodes on one shared device, several VMs per node, each on its own sparse image, every node working at once. Each filesystem was freshly created with its documented settings for VM images and mounted at the same path on all three nodes; cetrafs with defaults and `nofilelock`. Three passes, the filesystems taking turns; the tables give the median, with the lowest and highest pass in brackets.

The FC rig: three Xeon Gold 5420+ nodes on kernel 7.3.6, 32 Gbit FC with four active paths, one 2 TiB LUN on an enterprise all-flash array cut into three equal slices, one per filesystem. Four VMs per node with 8 GiB images. **install** writes the first 1 GiB of each image sequentially in 1 MiB writes; **fill** writes random 64 KiB blocks into the image, mostly into holes, with a guest flush every 32 writes; **steady** is random 4 KiB, 70% reads, on written data; **randread** is random 4 KiB reads; **boot** reads the installed part back. Rates are summed over the three nodes.

| | cetrafs | OCFS2 | GFS2 |
|---|---|---|---|
| install, MiB/s | **1,410** (1,312–1,542) | 1,256 (613–1,454) | 692 (361–702) |
| install p99, ms | **105** (82.3–135) | 184 (165–608) | 152 (93.8–801) |
| fill, IO/s | **12,360** (11,267–13,136) | 10,219 (3,724–10,576) | 2,464 (1,842–2,729) |
| fill p99, ms | **26.4** (25.0–29.8) | 27.1 (26.9–279) | 44.8 (37.5–102) |
| steady, IO/s | **64,851** (55,851–66,484) | 59,780 (46,942–65,258) | 59,605 (55,365–65,158) |
| steady p99, ms | **10.8** (10.7–10.9) | 12.1 (11.1–13.7) | 11.3 (10.6–17.7) |
| randread, IO/s | **152,980** (111,920–161,253) | 152,442 (145,117–157,302) | 135,677 (133,916–147,675) |
| randread p99, ms | **2.44** (2.15–3.26) | 2.51 (2.24–2.67) | 2.83 (2.74–3.23) |
| boot, MiB/s | **5,889** (5,567–6,074) | 5,822 (5,810–6,105) | 5,729 (5,615–5,828) |
| boot p99, ms | **15.4** (15.3–16.9) | 17.7 (16.4–18.0) | 20.8 (20.6–21.1) |

Density and provisioning on the same rig. Every VM asks for a fixed 300 IO/s of 8 KiB, 70% reads, and the number of VMs per node grows; a filesystem keeps up while it serves all of it with a p99 under 10 ms. In the **clone storm** every node writes two new 4 GiB images at once; **first writes** are random 4 KiB writes into four new thin images per node, as freshly provisioned VMs start using their disks.

| VMs per node (IO/s offered) | cetrafs served / p99 | OCFS2 served / p99 | GFS2 served / p99 |
|---|---|---|---|
| 4 (3,600) | 99.7% / 3.95 ms | 100% / 5.21 ms | 100% / 4.95 ms |
| 8 (7,200) | 100% / 4.18 ms | 99.9% / 6.65 ms | 100% / 5.73 ms |
| 16 (14,400) | 100% / 5.54 ms | 100% / 8.72 ms | 100% / 6.91 ms |
| 32 (28,800) | 100% / **6.72 ms** | 100% / 15.3 ms | 100% / 8.85 ms |

| | cetrafs | OCFS2 | GFS2 |
|---|---|---|---|
| clone storm, seconds | **49.0** (44.5–52.1) | 56.8 (50.4–57.0) | 68.6 (63.5–75.7) |
| first writes, IO/s | **28,295** (26,887–30,752) | 5,262 (4,978–5,806) | 3,053 (2,596–3,495) |
| first writes p99, ms | **67.6** (63.2–68.7) | 213 (181–223) | 167 (148–225) |

The same benchmark on a small NAS with spinning disks, over 1 Gbit iSCSI, kernel 7.3.8, one 50 GiB LUN per filesystem. The NAS's cache was declared write-through for every filesystem, so none of them sent cache flushes. Sequential transfers stop at about 110 MiB/s for all three: that is the network, so they aren't shown.

| | cetrafs | OCFS2 | GFS2 |
|---|---|---|---|
| fill, IO/s | **995** (962–998) | 624 (620–631) | 563 (534–592) |
| steady, IO/s | **1,593** (1,324–1,682) | 1,148 (1,113–1,212) | 1,547 (1,545–1,548) |
| steady p99, ms | **476** (384–505) | 566 (558–566) | 505 (476–535) |
| randread, IO/s | **1,090** (927–1,257) | 793 (791–797) | 1,000 (990–1,010) |
| randread p99, ms | **392** (367–451) | 480 (455–497) | 447 (447–447) |
| first writes, IO/s | **1,908** (1,600–2,050) | 633 (548–702) | 1,367 (1,345–1,389) |
| first writes p99, ms | **709** (684–919) | 10,670 (7,751–11,476) | 1,434 (1,267–1,602) |

How far to trust it: the FC array is shared with other work, and a gauge read of the raw device before every run ranged from about 73,000 to 173,000 IO/s; one low pass doesn't move a median of three, and nothing was dropped. The three FC filesystems shared one LUN in slices, so they saw the same array, paths and cache. The benchmark, `bench/vm` in the source tree, and the commands to repeat every number are described in [Benchmark cluster filesystems](/docs/how-tos/benchmark-cluster/).

## Compared with GFS2, OCFS2 and shared LVM

In December 2026 the same tests ran on cetrafs 0.10.6, GFS2, OCFS2 and Proxmox shared LVM, on the same FC LUN, the same three Proxmox hosts and the same VM. Every storage was mounted or active on all three hosts; one host did the I/O. Each was freshly formatted, cetrafs with defaults and `nofilelock`.

LVM isn't a filesystem: a thick logical volume has no files, no allocation, no thin disks and no qcow2. It is in the tables as a reference for what the device gives with nothing on top.

Inside a VM, on a new 64 GiB test disk, fio 4 KiB random 70/30 at QD1 and 8 KiB random 70/30 at QD32 × 4 jobs:

| | cetrafs | GFS2 | OCFS2 | LVM (reference) |
|---|---|---|---|---|
| raw disk, QD1, read / write IOPS | **960 / 410** | 705 / 301 | 802 / 343 | 797 / 340 |
| qcow2 disk, QD1, read / write IOPS | **947 / 405** | 716 / 305 | 514 / 219 | n/a |
| raw disk, QD32, read / write MiB/s | 388 / 166 | 343 / 147 | **441 / 189** | 351 / 151 |
| qcow2 disk, QD32, read / write MiB/s | **380 / 164** | 321 / 138 | 352 / 151 | n/a |
| First fill of 4 × 10 GB on a raw disk | 100 s | 233 s | 127 s | 92 s, preallocated |
| qcow2 image extents afterwards | about 900 | 26,371 | 810 | n/a |

On the host, fio on an 8 GiB file, median of three:

| | cetrafs | GFS2 | OCFS2 | LVM (reference) |
|---|---|---|---|---|
| 4 KiB write + `fsync`, IOPS (mean `fsync`) | 1,840 (0.52 ms) | 1,843 (0.51 ms) | 1,608 (0.59 ms) | 1,663 (0.57 ms) |
| Sequential write into new space | **370 MiB/s** | 227 MiB/s | 330 MiB/s | 671 MiB/s, nothing to allocate |
| Sequential read, and share of the raw device | 5,684 MiB/s, 99% | 5,387 MiB/s, 96% | 5,145 MiB/s, 99% | 5,655 MiB/s, 98% |
| 4 KiB random read, QD32, IOPS | **112,810** | 80,275 | 71,407 | 96,914 |
| 4 KiB random write, QD32, IOPS | **22,753** | 22,572 | 18,809 | 21,937 |
| 4 KiB random 70/30, read / write IOPS | **41,250 / 17,659** | 34,511 / 14,782 | 23,332 / 9,988 | 38,356 / 16,421 |
| 4 KiB at QD1, read / write IOPS | **2,098 / 1,813** | 1,692 / 1,718 | 1,514 / 1,662 | 1,916 / 1,789 |

On space already allocated, cetrafs runs at the speed of the device: within the spread of raw LVM on random and sequential I/O and on QD1 latency. Among the filesystems it writes new data fastest, and fills a new thin VM disk in about the time LVM writes a preallocated one, in a few hundred extents where GFS2 leaves tens of thousands.

How far to trust it: the four ran one after another over about 11 hours, not interleaved, and the raw device's own speed moved by up to 19% between runs. The VM tests are single runs (cetrafs's, the mean of two), and identical runs on this array have differed by more than 15%, so treat smaller differences there as noise. GFS2 ran without fencing, which doesn't touch the I/O path measured. Several hosts writing at once, failover and metadata-heavy work weren't measured.

## What the safety checks cost

Every extent's physical address is range-checked before I/O is aimed at it, so an extent that names the inode table or a bitmap is refused instead of written through. A kernel microbenchmark on an FC LUN put the check at about 4 ns per call, and one call covers a whole extent run: over 3 GiB of direct I/O it averaged about 0.1 ns per 4 KiB block.

The self-fencing check adds 0.03 ms to an append (2.4%), 0.6 ms to a create (4.9%) and nothing to a steady-state overwrite.

The test-only switches stay compiled into the release module, so the module the suites prove is the one that ships. The two on the hottest per-block path cost 0.13 and 0.3 ns per block, measured over 32 GiB of buffered writes.

## Direct writes into holes

qemu with `cache=none` writes a thin VM image with `O_DIRECT`, and the first write to each block of a sparse or preallocated image lands in a hole or in preallocated space. cetrafs keeps those writes direct, and never lets anything (a reader, a peer, a crash) see what the blocks held before.

A first write into a hole takes a whole [sparse unit](/docs/reference/mount-options/#the-sparse-unit) around it: 512 KiB on flash, 64 KiB on a spinning disk, where every zero has to be written. Each mount keeps a stock of units zeroed in the background, so the write takes one that is already zeroed, and the unit goes into the file as written space: the write itself is then a plain overwrite. If the group the allocator is filling has no room for a whole unit, the unit goes to another group instead of being cut into single blocks. A first write into preallocated space marks a whole unit written at a time, so a guest writing in small scattered pieces doesn't split the extent once per block, and the writes completing on one file at the same moment are converted together, one zeroing round trip for the batch. fio writing 4 KiB at random, QD16, into a new 16 GiB preallocated file on an FC array ran at 11,900–14,700 IOPS with a p99 of 5.8–6.7 ms; OCFS2 made 7,395 in the same session.

Measured on an FC array, fio writing 4 KiB at random, QD32, into a new 8 GiB sparse file:

| | IOPS | p99 latency |
|---|---|---|
| One node, the array otherwise idle | 27,100–27,600 | 3.9–4.1 ms |
| With OCFS2 and GFS2 running the same job on the same array at the same time | 13,400–14,900 (OCFS2: 12,500–14,000) | 6.1–7.2 ms (OCFS2: 8.7–13.8 ms) |

The price is thin space: a scattered 4 KiB first write takes the whole unit, as OCFS2's 1 MiB clusters take a whole cluster. The zeroed stock holds 128 units per mount by default (`prezero_units`), 64 MiB with 512 KiB units; it is given back before any write is refused for lack of space, after five idle minutes, and at unmount. `prezero_taken` and `prezero_misses` in [`info`](/docs/reference/procfs/#performance) show how often a first write found a unit ready.

Writes smaller than a block (a 512-byte guest sector) wait for each other, as on ext4. `dio_fallbacks` in [`info`](/docs/reference/procfs/#performance) counts direct writes that went through the page cache and should stay at 0.

## Zeroing and space reclaim

`fallocate(ZERO_RANGE)`, which qemu uses for write-zeroes requests, zeroes written blocks in place with the SCSI WRITE ZEROES command, without freeing or moving anything. On an FC array, a stream of 1 MiB zeroings from one process ran at 733 per second, 17 times the old punch-and-reallocate path, and left the file's layout untouched where the old path turned 9 extents into 6,376. A 1 MiB zeroing costs what the raw command does, about 1.2 ms.

UNMAP of an emptied Block Group runs in the background, as the group is handed back. Measured on an FC array with fio running on two nodes, handing back about 35 GiB of Block Groups while files were deleted didn't move the guests' IOPS beyond the noise. `fstrim` of 1 GiB of freed space inside Block Groups took 1.5 s with fio running on both nodes; a first `fstrim` over 1.5 TiB of unowned Block Groups took 155 s, with the guests on the other node still running. See [Return free space to a thin LUN](/docs/how-tos/reclaim-thin-space/).

## Aged images

A buffered write asks for the location of its data one 4 KiB block at a time. On a file rewritten in place for months, the extent-tree leaves cover wide, overlapping ranges, so walking the tree from the top for every block would read several leaves each time: a VM image would slow down as it aged.

So each file remembers several recently found extents, and the blocks that follow are answered from them without walking the tree. A change to the file's extent map invalidates them. Rewriting 1 GiB at 64 KiB into an already allocated file, on an FC array:

| | Compact file | Fragmented file |
|---|---|---|
| Throughput | 1173 MB/s | 1091 MB/s |

`ext_cache_hits` and `ext_cache_misses` in [`info`](/docs/reference/procfs/#performance) show whether the cache is working. Several invariants of this kind are guarded by tests that count device reads per operation, so a change that put a tree walk back on every block fails the gate.

## Holes in fragmented images

Finding out that a block is a hole is the expensive lookup: it has to read every leaf whose range could cover the block, so its cost grows with the file's extent count. A thin VM image is exactly that, a large, sparse file that fragments as it is written in place, and both a direct write into a hole and a read of one used to ask block by block.

Since 0.10.3, a direct write into a hole maps the whole request at once, as far as the hole and the file's reservation reach, and a lookup that finds a hole also works out where it ends, so the following reads are answered without walking the tree. On an FC array, 1 GiB in a file of about 49,000 extents:

| | Before | After | Empty file, for reference |
|---|---|---|---|
| `O_DIRECT` 1 MiB write into a hole | 241 MB/s | 709–748 MB/s | 616–696 MB/s |
| `O_DIRECT` 1 MiB read of a hole | 829 MB/s | 13.0 GB/s | 14.1–15.8 GB/s |
| Buffered read of a hole | 587 MB/s | 2.0 GB/s | 2.0–2.1 GB/s |

Tree lookups per GiB fell from about 264,000 to 3,200 for the write, and from 262,144 to 1 for the read: a fragmented image now behaves like an empty one. A buffered write into a hole still looks it up per block, and in the same fragmented file runs at about 270–310 MB/s against 1.2–1.5 GB/s in an empty one; with `cache=none` qemu doesn't take that path. `dio_hole_runs` and `hole_cache_hits` in [`info`](/docs/reference/procfs/#performance) show both mechanisms at work.

Reads of written blocks in such an image don't walk the tree either. Its extent tree's leaves are kept in the order the file was written, so in an image filled at random every leaf covers nearly the whole file. Since 0.10.7 a reader builds a sorted map of every extent, at most 65,536 of them at 32 bytes each, and looks blocks up in it. On an FC array, 8 KiB random reads in a 16 GiB image of 33,000 extents written in random order ran at 60,000–76,000 IOPS from one job and 175,000–209,000 from four. `xmap_hits` and `xmap_builds` in [`info`](/docs/reference/procfs/#performance) show the map at work.

## Read-only opens

A file opened only for reading holds no lock, but nothing it is reading through can be freed while it has the file open (see [What a reader sees](/docs/concepts/locking/#what-a-reader-sees)). So a reader trusts its cached layout between changes to the file, checking once a second whether one has happened, and buffered reads use readahead. That is how a qcow2 backing file, or a base image shared by linked clones, is read. Reading in 1 MiB `read()` calls on an FC array:

| Read-only open | Throughput |
|---|---|
| Default mount, sparse 8 GiB file | 2051 MB/s |
| Default mount, 2 GiB of data | 2361 MB/s |
| `nofilelock`, file also open on a second node | 2393 MB/s |

## What that means for workloads

The design trades metadata speed for coherence without a lock manager. That fits **VM images**: a datastore holds a few hundred large files, each opened once and written for months. It fits **many small files badly**: a build tree, a mail spool or a home directory server would spend its time in metadata round trips. That isn't what cetrafs is for.

## Inside the guest

Most of the gap between a host's throughput and a guest's is qemu configuration, not the filesystem. On cetrafs the setting to get right is `aio`: keep qemu's default, `io_uring`, or use `native`. `aio=threads` writes a disk from several threads at once, slightly out of order, and leaves the image in about one extent per MiB written. qcow2's own fragmentation adds to that. See [Configure VM disks for cetrafs](/docs/how-tos/configure-vm-disks/).

## Benchmarking honestly

To compare cluster filesystems on your own hosts and array, with load on every host at once, use [`bench/cluster`](/docs/how-tos/benchmark-cluster/).

Shared arrays are noisy, and these points have led to wrong conclusions before:

- **Count device I/Os, not only seconds.** The deltas in `/sys/block/<dev>/stat` before and after a run give I/Os per operation, which the array's load can't move.
- **Measure the raw device in the same session.** The array is shared, and its own throughput moves. In one session the same LUN gave 564 MB/s with `dd bs=1M oflag=direct` and no filesystem at all, while cetrafs on it gave 470–543 MB/s: 83–96% of a ceiling that was itself below the range in the table above. Without the raw figure, that reads as a 30% regression in cetrafs.
- **Use a new filename for every write run.** Rewriting an existing file reuses blocks that are already allocated and never exercises the allocator, so it measures something else.
- **Measure durable writes.** A plain buffered `dd` measures the page cache. Use `oflag=direct` or `oflag=sync`.
- **Quote ranges, not single numbers.** Two back-to-back runs of the same command on one node have differed by 18% on writes and 28% on reads. A single-run A/B difference smaller than about 30% tells you nothing.
- **Interleave A, B, A, B**, and use a ratio (for example write/read throughput in the same session) as the control. Absolute numbers drift with whatever else is using the array; ratios hold steady.
- **Turn off qemu's `detect_zeroes`** when writing zeroes inside a guest, or qemu drops the writes.
- **A loop device proves nothing about speed.** It has no compare-and-write and serves "uncached" reads from the host page cache.

The counters in `/proc/fs/cetrafs/<dev>/info` show regressions without a profiler: `bg_pick_cursor` against `bg_pick_scan` (is allocation scanning?), `bg_desc_kept` against `bg_desc_refreshed` (is something dropping the allocator's cache?), and `map_calls` against `map_blocks` (are block mappings coming back in contiguous runs?).
