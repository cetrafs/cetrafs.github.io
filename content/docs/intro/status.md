---
weight: 10
title: "Project status"
description: "Where cetrafs stands: ready for production on its target workload, what that rests on, the supported platforms, and what is out of scope."
toc: true
---

cetrafs is **stable, and ready for production use on its target workload**: VM disk images on a shared LUN with atomic COMPARE AND WRITE. The on-disk format, the cluster protocol and the recovery paths are complete, and the list of known open defects is empty.

Since the first public release, 0.8 in October 2026, cetrafs has run on users' clusters over Fibre Channel, iSCSI and SAS arrays, and **no one has reported data corruption**. What users did report was setup, packaging, performance, multipath handling and one crash at unmount, and every one of those is fixed. With array snapshots, clones and replicas now resignatured and mounted beside the original, the feature gap with VMFS is closed, and the on-disk format is unlikely to change soon: no feature request so far has needed it.

That claim rests on testing, not on years in the field. Every change goes through more than 1,000 regression suites, a two-node suite on real SAN storage, crash replay, fuzzing and a KASAN build. A release that changes the core paths also gets the full campaign, last run for 0.11.1, whose data paths 0.11.2 left unchanged: 8,158 assertions in each run of the gate, the gate again on a KASAN kernel with no report, the crash rig, the fuzzers, the soak, compare-and-write on a real FC array, and the two-node release suite on a three-node cluster. [How cetrafs is tested](/docs/concepts/testing/) describes what is tested, how, and how long it takes.

The author would still love to see cetrafs on more hardware, and to hear more reports, good and bad. Tell us how it went in [GitHub Discussions](https://github.com/cetrafs/cetrafs/discussions), try to break it, and if you like it, give the [project](https://github.com/cetrafs/cetrafs) a star.

As with any storage system, keep backups on other storage, and run a multi-node cluster with a cluster manager that can fence hosts.

## Current release

The current release is **{{< version >}}**. It writes on-disk format **`0x000A`**, and mounts nothing else.

`0x000A` is the format change that release was built around: 48-bit file offsets, deeper extent trees, an inode table that grows with the volume, a checksum on every bitmap sector, a backup superblock, and the fields behind the cluster fixes. Volumes from 0.9.x (format `0x0009`) aren't mounted. Moving from 0.9.x to 0.10 means evacuating the data, reformatting and restoring: see [Upgrade to a new format version](/docs/how-tos/upgrade-reformat/).

Within one format version, nodes running different builds or different kernels can share a volume. A node whose module speaks another format version is refused at mount, so two formats never share a volume.

## What changed in 0.11.2

A feature release for array snapshots and disaster recovery. Recommended if you mount snapshots, clones or replicas of a cetrafs LUN; nothing changes for anyone else. No format change: 0.11.1 volumes mount as they are, and nodes can be upgraded one at a time.

- **Array snapshots, clones and replicas can be mounted beside the original.** The new [`resnap.cetra`](/docs/reference/resnap/) finds copies of a volume and gives one its own identity, to restore VM disks from it or bring it up at a disaster-recovery site. See [Resignature an array snapshot](/docs/how-tos/resignature-snapshot/).
- **A host that replaces one that died for good can always mount.** With no free row left in the Node Registry, a mount takes over the row of a host recorded dead. See [Replace a node that is gone for good](/docs/how-tos/recover-node-failure/#replace-a-node-that-is-gone-for-good).
- **A host whose row was recorded dead mounts again at once**, without watching its row for the stale window: a host the others declared gone, or one mounting a resignatured copy of a volume it had mounted.
- **`fsck.cetra` no longer reports a full Node Registry as an error**, since a new host takes over a departed one's row.
- **The kernel log names the right path** after a multipath failover moves COMPARE AND WRITE to another port.

0.11.2 ran the full gate across three nodes, 8,253 assertions with none failed, and two- and three-node scenarios for registration and fencing on an FC multipath LUN. A user resignatured a real array snapshot on their own array and mounted it beside the original. See [How cetrafs is tested](/docs/concepts/testing/#0112).

## What changed in 0.11.1

A feature and speed release for VM datastores, recommended for everyone. It keeps format `0x000A`, so a 0.10 volume mounts as it is and nodes can be upgraded one at a time. One control was renamed; nothing else to configure.

- **VM disks on io_uring, the Proxmox default, run faster.** Rewrites of a disk's existing data no longer wait for a helper thread. See [Configure VM disks](/docs/how-tos/configure-vm-disks/#keep-the-default-aio-mode-avoid-threads).
- **Faster writes into preallocated VM disks**, and faster opens, closes and creates under load.
- **Space is allocated in steps that suit the storage:** 64 KiB on spinning disks, 512 KiB on flash. `mkfs.cetra -U` or the `sparse_unit=` mount option sets it for the whole volume. See [The sparse unit](/docs/reference/mount-options/#the-sparse-unit).
- **Space a VM trims during a live migration is given back** once the migration is over, and trimming or zeroing part of a disk works while another host has it open. See [Space trimmed during a live migration](/docs/how-tos/reclaim-thin-space/#space-trimmed-during-a-live-migration).
- **Background defragmentation, when turned on, keeps its disk activity between a floor and a ceiling**, so it can't crowd out the VMs. See [How hard it uses the disk](/docs/how-tos/defragment/#how-hard-it-uses-the-disk).
- **Less fragmentation on busy volumes**, and fewer "no space left" errors on volumes that still had room.
- **Volume labels and stable names.** `mkfs.cetra -L` sets a label and the new [`label.cetra`](/docs/reference/label/) changes it. Volumes appear in `/dev/disk/by-uuid` and `/dev/disk/by-label` on every host and in `lsblk -f`, from the moment the package is installed, so they can be mounted by UUID or label.
- **`mkfs.cetra --discard`** gives a thin LUN or an SSD its space back before formatting, and `mkfs.cetra` erases the signatures an older filesystem or RAID left on the device.
- **New tool [`caw-probe.cetra`](/docs/reference/caw-probe/)** checks whether a device supports the atomic COMPARE AND WRITE a shared volume needs, without unloading the module. Every tool now has a man page.
- **Fix: on a host with more than four multipath volumes**, a VM started by libvirt could fail to open its disk with an I/O error on the fifth and later volumes. When no path can be used, the log now says why.
- **Quieter logs.** Routine space management is logged only with `log_events=1`, and a mount says whether the device's write cache is volatile. See [Debug logging](/docs/how-tos/debug-logging/).

**Scripts that write `controls`:** the defragmentation switches are now `defrag_enabled` and `defrag_auto_enabled`, and `auto_defrag_active` is now `defrag_auto_active`. The old names are refused. See [`controls`](/docs/reference/procfs/#controls).

0.11.1 ran the full validation: the gate twice, under both data placements, then on a KASAN kernel; the crash rig; the fuzzers; the soak; compare-and-write on a real FC array; and the two-node release suite. Every failure was in a test, not in the filesystem. See [How cetrafs is tested](/docs/concepts/testing/#the-last-validation-run).

## What changed in 0.10.7

A speed release: VM disks and databases run faster. It keeps format `0x000A`, so a 0.10.6 volume mounts as it is and nodes can be upgraded one at a time. Nothing to configure.

- **Much faster writes to new or empty VM disks**, also when several hosts create or fill disks at the same time. A first write into a thin image takes a unit that was zeroed ahead in the background. See [Direct writes into holes](/docs/concepts/performance/#direct-writes-into-holes).
- **Faster reads of large, fragmented VM disks.** A reader looks blocks up in a sorted map of the whole file, and direct reads of one file no longer wait for each other.
- **Faster random writes on arrays that state their preferred block size.** New data starts on the device's minimum I/O boundary.
- **Background defragmentation is off by default.** It could slow a busy VM down. Turn it on only if you need it; when on, it touches only large, badly fragmented files, and rarely. See [Defragment a file](/docs/how-tos/defragment/#let-it-run-in-the-background).
- **Fix: a nearly full volume could say "no space left" too early.**
- **`fsck.cetra` and `growfs.cetra` claim the volume as safely as the kernel** when it sits on a slice of a LUN.
- **New: a cluster benchmark** that runs on every host at once, to compare cluster filesystems on your own hardware. See [Benchmark cluster filesystems](/docs/how-tos/benchmark-cluster/).

**VM disks: keep qemu's default `aio`.** Earlier versions of this documentation recommended `aio=threads`. It lays an image down in pieces, about one extent per MiB, and a disk filled that way can reach the per-file extent limit at around 200 GiB. Use the default, `io_uring`, or `native`. See [Configure VM disks](/docs/how-tos/configure-vm-disks/#keep-the-default-aio-mode-avoid-threads).

0.10.7 ran the full validation again: the gate under both data placements, KASAN, the crash rig, the fuzzers, the soak, COMPARE AND WRITE on the FC array and the two-node release suite.

## What changed in 0.10.6

0.10.6 keeps format `0x000A`, so a 0.10.5 volume mounts as it is and nodes can be upgraded one at a time. It has one change, to `fsync`, and is recommended if programs on the host call `fsync` often. VM disks behave the same either way.

- **`fsync` is nearly four times faster after an overwrite**: one round trip to the array instead of four, 0.52 ms instead of 2.0 ms on an FC array. It still makes the data, the file size and the file's layout crash-safe. What it no longer does by default is make the file's modification time crash-safe: a crash right after an `fsync` can bring back the previous mtime. Closing the file, or normal writeback, still saves it. See [`fsync` and file times](/docs/concepts/journaling/#fsync-and-file-times).
- **New mount option [`fsynctimes`](/docs/reference/mount-options/#options)**: `fsync` also makes the times crash-safe, as before, for software that depends on an mtime surviving a crash.

0.10.6 passed the full gate and the two-node release suite.

## What changed in 0.10.5

0.10.5 is a maintenance release: fixes and hardening, no new features. It keeps format `0x000A`, so a 0.10.4 volume mounts as it is and nodes can be upgraded one at a time. It is recommended for every cluster, especially one that grows volumes while they are mounted.

- **Hostile or damaged volumes are refused cleanly.** The kernel, `fsck.cetra` and `growfs.cetra` check more on-disk values before using them, and refuse the same ones.
- **Fix: live grow on a slow host.** Another node could take a running grow for dead.
- **Partial failures leave nothing behind.** An operation that fails part way, on a full volume or a device error, no longer leaves the node believing something the disk doesn't say.
- **Unmount.** It no longer hangs on a multipath LUN, and no background work can start once it has begun. On a busy host the background cleanup gives leaked space back again; before, it could reclaim nothing.
- **`fsck.cetra` finds more and keeps going** past the first fault in the cluster metadata. It now checks each file's block count against its extents.
- **Writing to `controls` needs `CAP_SYS_ADMIN`.**

Every module change since 0.10.4 came with a suite that reproduces the fault and fails without the fix: about 7,900 new lines of tests for 8,700 changed lines of code. The validation found one kernel bug, the live-grow one above, and it was fixed and the affected suites run again before the release. To us 0.10.5 is good to go. If you find a problem, please [report it](https://github.com/cetrafs/cetrafs/issues). See [The last validation run](/docs/concepts/testing/#the-last-validation-run).

## What changed in 0.10.4

0.10.4 keeps format `0x000A`, so a 0.10.3 volume mounts as it is and nodes can be upgraded one at a time.

- **Kernel 7.3.** The module builds on 7.3, and DKMS builds it for kernels 7.0 to 7.3. Tested on Debian's `7.3.4` and Proxmox VE's `7.3.6-1-pve`.
- **Fix: no build on Proxmox's 7.3 kernels.** The module used a kernel function those kernels don't export to modules. It now uses one every kernel exports.
- **Fix: multipath LUNs mounted single-node on 7.3.** On 7.3, cetrafs couldn't read `/sys` to find the SCSI path under a multipath device, took the LUN for one without COMPARE AND WRITE, and mounted it single-node. It now finds the path, and if `/sys` can't be read the mount is refused instead.

## What changed in 0.10.3

0.10.3 keeps format `0x000A`, so a 0.10.2 volume mounts as it is and nodes can be upgraded one at a time.

- **Fast I/O into holes in fragmented images.** In a file with many extents, such as a VM image written in place, each 4 KiB of a hole used to cost a walk of most of the extent tree. Now a direct write into a hole maps the whole request at once, and a hole once found is remembered for reads. With about 49,000 extents, 1 MiB direct writes into a hole went from 241 to about 720 MB/s, and direct reads of a hole from 829 MB/s to 13 GB/s. See [Holes in fragmented images](/docs/concepts/performance/#holes-in-fragmented-images).

## What changed in 0.10.2

0.10.2 keeps format `0x000A`: a 0.10.1 volume mounts as it is, and nodes can be upgraded one at a time.

- **Smooth large writes on thin LUNs.** A node no longer hands back, every heartbeat, the empty space it has just claimed to write into. A Zone Group it is using keeps its empty Block Groups for a grace period (`handback_grace`, default 150 s) before they are unmapped and returned. A disk move into a sparse image no longer stalls every 15 seconds.
- **`nofilelock` disables defragmentation again.** On Proxmox the background defragmenter kept moving VM images while qemu was filling them, and a disk move fell to a few MB/s.
- **A bounded wait for a full thin pool.** A write waits up to `space_wait_secs` (default 300) for the array to find space, then the mount stops instead of hanging.
- **More `fsck` checks**: duplicate and impossible directory names, gaps in a directory's blocks, and file sizes past the format's limit. `fsck.cetra --live` runs on a node that has the volume mounted.
- **The DKMS module reports its release** in `modinfo` and `/sys/module/cetrafs/version`.
- **Fixes from a code review** of the journal, allocator, scrub, trim and directory paths, and from 65 new test suites.

## What changed in 0.10 (since 0.9.5)

- **Bigger files.** A file can address 2<sup>48</sup> blocks (1 EiB, up from 16 TiB), and its extent tree goes one level deeper, to about 65 million extents. A directory grows the same way, to about 3.9 million entries.
- **A volume that grows in every dimension.** A grow now adds inodes as well as space, so the inode count is no longer fixed at `mkfs` time.
- **Space returned to thin LUNs.** An emptied Block Group is unmapped as it goes back to the pool, `fstrim` works, and `-o discard` returns space as it is freed. `fallocate(ZERO_RANGE)` zeroes in place with WRITE ZEROES. See [Return free space to a thin LUN](/docs/how-tos/reclaim-thin-space/).
- **Stronger integrity.** Every 512-byte sector of the allocation bitmaps has its own checksum; every address read off the disk is range-checked before it is used; a copy of the superblock sits at 8 MiB; and damage found at runtime leaves a lasting "needs fsck" mark.
- **No `fsck` after a crash.** Mounting again repairs what an unclean shutdown left. `fsck.cetra --live` checks a volume while other nodes use it, and `fsck.cetra -r` rebuilds a damaged Zone Group, Block Group or Node Registry record.
- **Faster failover.** An HA agent that has powered a host off can declare it dead at once, instead of waiting out the stale window.
- **Honest byte-range locks.** `fcntl` locks are refused on a default mount instead of silently binding one node. See [`fcntl` locks](/docs/reference/mount-options/#fcntl-byte-range-locks).
- **A thin pool that runs out of space pauses writes** instead of stopping the mount at once, as VMFS does.
- **Defragmentation of sparse and preallocated images.**
- **Nanosecond timestamps** and a birth time, reported by `statx`.
- **Hundreds of fixes**, most of them found by the new test tiers: two-node interleavings, crash cuts, `ENOSPC` sweeps and fuzzing.

## Supported platforms

| | Supported | Notes |
|---|---|---|
| Kernels | `7.0.14`, `7.1.8+deb13` (Debian), `7.2.11`, `7.3.4` (Debian); Proxmox VE `7.0.14-*-pve`, `7.3.6-1-pve` and `7.3.8-1-pve` | DKMS builds the module for kernels 7.0 to 7.3 and skips any other. |
| Architectures | amd64, arm64 | The kernel must use 4 KiB pages. The on-disk format is little-endian and portable; only little-endian hosts are tested. |
| Storage | Any block device for one node. For a cluster, a SCSI LUN with COMPARE AND WRITE, with 512-byte or 4 KiB logical blocks, single-path or dm-multipath | NVMe and NVMe over Fabrics devices work on one node only: NVMe compare-and-write isn't wired up. |
| Array cache | Non-volatile or write-through | cetrafs orders its writes with cache flushes. An array that acknowledges a flush before the data is safe breaks that ordering, and nothing on the host can detect it. |

## Validated on

- **Enterprise Fibre Channel**: HPE 3PAR over 32 Gb FC multipath, two- and three-node Proxmox VE clusters, arm64 and amd64.
- **iSCSI**: a commodity iSCSI LUN under a three-node amd64 Proxmox VE cluster.
- **Loop devices**, for the single-node gate.

0.11.2 ran the gate, 8,253 assertions, and the registration scenarios on FC; the code the rest covers didn't change. The full validation was last run on 0.11.1: 8,158 assertions in each run of the gate, on three amd64 nodes under both data placements, the whole gate again on a KASAN kernel with no report, the crash rig, the fuzzers with no finding, 1,600 contended compare-and-writes on an FC array, all correct, and 53 scenarios with 505 assertions in the two-node release suite on a three-node FC multipath rig. [How cetrafs is tested](/docs/concepts/testing/#the-last-validation-run) has the details.

## Out of scope

These are design decisions, not missing features: POSIX ACLs, special files (`mknod`), `O_TMPFILE`, `chattr` flags, `RENAME_EXCHANGE` and `RENAME_WHITEOUT`, cluster-wide byte-range locks, volumes spanning several LUNs, filesystem snapshots (array snapshots are [resignatured](/docs/how-tos/resignature-snapshot/) with `resnap.cetra`), big-endian hosts, and powering off hosts (the cluster manager's job). See [Limits and unsupported operations](/docs/reference/limits/).

Planned, not built yet: rolling upgrades across a format change, and NVMe compare-and-write.

## Before a first deployment

Check the two properties of your SAN that cetrafs depends on, atomic compare-and-write and coherent reads across hosts, then prove each layer before the next. [Validate a storage stack before deployment](/docs/how-tos/validate-storage-stack/) walks through it, from the raw LUN to live-migrating VMs under load.

## License

cetrafs is free software. Its two halves are licensed differently:

| Part | License |
|---|---|
| Kernel module (`kmod/`) | [GPL, version 2 or later](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html) (`GPL-2.0-or-later`). It links against the Linux kernel, so there is no other option for it. |
| Userspace tools (`mkfs.cetra`, `fsck.cetra`, `defrag.cetra`, `growfs.cetra`) | [AGPL, version 3 or later](https://www.gnu.org/licenses/agpl-3.0.html) (`AGPL-3.0-or-later`), or a **commercial license** for those whom the AGPL's source-availability terms don't suit. Contact Massimo Cetra through [GitHub](https://github.com/ctrix). |
| On-disk format header (`include/cetrafs.h`) | Any of the three, so each half can use it. The format itself is documented and anyone may implement it. |

Each source file's `SPDX-License-Identifier` line is authoritative for that file. See [`LICENSE`](https://github.com/cetrafs/cetrafs/blob/main/LICENSE) in the repository.

This documentation is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0): you may copy and adapt it, including commercially, as long as you credit the source. The software and the documentation come without warranty; see [Warranty and liability](/docs/intro/disclaimer/).

Neither license covers the cetrafs name or logo, which are trademarks of Massimo Cetra. See [The cetrafs name and logo](/docs/intro/trademark/).
