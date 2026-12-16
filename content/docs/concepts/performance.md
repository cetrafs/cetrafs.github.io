---
weight: 440
title: "Performance model"
description: "Why data throughput is high and metadata operations are slow, what the measurements show, and how to benchmark cetrafs honestly. Comparisons with other filesystems are under Benchmarks."
toc: true
---

## Two very different paths

**File data** goes straight to the disk. A node writes blocks it owns, or blocks of a file it has locked, with no cross-node coordination at all. Contiguous runs are mapped in one call, so a direct read of 2,048 contiguous blocks costs one mapping lookup instead of 2,048. qemu's `cache=none` is direct I/O, so this is the path a guest actually uses. Aligned direct overwrites of blocks already written run in parallel, under a shared lock. With io_uring, qemu's default, such an overwrite runs straight from the submitting thread instead of being handed to a worker, as long as the file's map is in memory.

**Metadata operations** are **synchronous and coherent across nodes**. A create, mkdir or unlink takes ordered compare-and-writes for the namespace lock, reads of directory blocks fresh from the device, and journaled writes. Each of those is a real round trip to the array, and about 40% of an operation is compare-and-writes that have to happen in order and can't be overlapped.

## Measured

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

## Compared with other filesystems

Measurements against GFS2, OCFS2 and Proxmox shared LVM are on their own dated pages, under [Benchmarks](/docs/benchmarks/):

- [14 December 2026: cetrafs, OCFS2 and GFS2 as a VM datastore](/docs/benchmarks/2026-12-vm-datastore/), three hosts working at once, on an all-flash FC array and a spinning-disk NAS.
- [3 December 2026: cetrafs, GFS2, OCFS2 and shared LVM on one host](/docs/benchmarks/2026-12-single-host/), inside a VM and on the host, on one FC LUN.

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
