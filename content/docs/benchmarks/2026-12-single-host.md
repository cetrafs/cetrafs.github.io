---
weight: -20261203
title: "3 December 2026: cetrafs, GFS2, OCFS2 and shared LVM on one host"
linkTitle: "3 Dec 2026: one host, with shared LVM"
description: "An older version, kept to show how performance has evolved: cetrafs 0.10.6, GFS2, OCFS2 and Proxmox shared LVM measured on 2 and 3 December 2026 on the same FC LUN, inside a VM and on the host."
toc: true
---

{{< callout type="warning" title="An old version: kept to show how performance has evolved" >}}
These numbers are from **cetrafs 0.10.6**. The releases since then have made it much faster: writes into new and empty VM disks, reads of large fragmented disks and random writes in 0.10.7; rewrites of VM disks on io_uring, Proxmox's default, and writes into preallocated disks in 0.11.1. See [what changed](/docs/intro/status/#what-changed-in-0111).

This page stays as a record of where cetrafs was. For how the current release performs, see [14 December 2026: cetrafs, OCFS2 and GFS2 as a VM datastore](/docs/benchmarks/2026-12-vm-datastore/).
{{< /callout >}}

**Measured on 2 and 3 December 2026** with cetrafs 0.10.6.

The question: on the same shared LUN, how does a VM's disk perform on each filesystem, and how close does each get to the bare device? Shared LVM is included because it's what most Proxmox clusters use on a SAN today. It isn't a filesystem: a thick logical volume has no files, no thin disks and no qcow2, so it shows what the device gives with nothing on top.

<div class="bench-legend">
  <span class="fs-cetrafs"><i></i>cetrafs 0.10.6</span>
  <span class="fs-gfs2"><i></i>GFS2</span>
  <span class="fs-ocfs2"><i></i>OCFS2</span>
  <span class="fs-lvm"><i></i>shared LVM (reference)</span>
</div>

## What was tested

The same FC LUN, the same three Proxmox hosts and the same VM for all four. Every storage was mounted or active on all three hosts, and one host did the I/O. Each was freshly formatted, cetrafs with defaults and `nofilelock`.

- **Inside a VM**, on a new 64 GiB test disk, first as qcow2, then raw: fio with 4 KiB random reads and writes (70/30) one request at a time, and 8 KiB random 70/30 with 4 jobs of 32 requests each.
- **On the host**, fio on an 8 GiB file, three times, median.

The bars show one number each: these runs were too few for a range.

## Inside a VM

{{< bench-bars run="2026-12-03" chart="vm-qcow2-qd1" >}}

{{< bench-bars run="2026-12-03" chart="vm-qcow2-qd32" >}}

{{< bench-bars run="2026-12-03" chart="vm-fill" >}}

cetrafs filled a new thin disk in about the time shared LVM writes a disk that is already allocated.

{{< bench-bars run="2026-12-03" chart="vm-extents" >}}

Fewer pieces means the image stays fast to read in order later. GFS2 left the image in tens of thousands of pieces.

| | cetrafs | GFS2 | OCFS2 | shared LVM |
|---|---|---|---|---|
| raw disk, one at a time, read / write IOPS | **960 / 410** | 705 / 301 | 802 / 343 | 797 / 340 |
| qcow2 disk, one at a time, read / write IOPS | **947 / 405** | 716 / 305 | 514 / 219 | n/a |
| raw disk, many at once, read / write MiB/s | 388 / 166 | 343 / 147 | **441 / 189** | 351 / 151 |
| qcow2 disk, many at once, read / write MiB/s | **380 / 164** | 321 / 138 | 352 / 151 | n/a |
| first fill of 4 × 10 GB on a raw disk | 100 s | 233 s | 127 s | 92 s, preallocated |
| qcow2 image extents afterwards | about 900 | 26,371 | 810 | n/a |

## On the host

{{< bench-bars run="2026-12-03" chart="host-randread" >}}

{{< bench-bars run="2026-12-03" chart="host-mixed" >}}

| | cetrafs | GFS2 | OCFS2 | shared LVM |
|---|---|---|---|---|
| 4 KiB write + `fsync`, IOPS (mean `fsync`) | 1,840 (0.52 ms) | 1,843 (0.51 ms) | 1,608 (0.59 ms) | 1,663 (0.57 ms) |
| sequential write into new space | **370 MiB/s** | 227 MiB/s | 330 MiB/s | 671 MiB/s, nothing to allocate |
| sequential read, and share of the raw device | 5,684 MiB/s, 99% | 5,387 MiB/s, 96% | 5,145 MiB/s, 99% | 5,655 MiB/s, 98% |
| 4 KiB random read, 32 at once, IOPS | **112,810** | 80,275 | 71,407 | 96,914 |
| 4 KiB random write, 32 at once, IOPS | **22,753** | 22,572 | 18,809 | 21,937 |
| 4 KiB random 70/30, read / write IOPS | **41,250 / 17,659** | 34,511 / 14,782 | 23,332 / 9,988 | 38,356 / 16,421 |
| 4 KiB one at a time, read / write IOPS | **2,098 / 1,813** | 1,692 / 1,718 | 1,514 / 1,662 | 1,916 / 1,789 |

On space already written, cetrafs runs at the speed of the device: level with bare LVM on random and sequential I/O and on single-request latency. Among the filesystems it writes new data fastest.

## How far to trust it

- **One after another, not taking turns.** The four ran in sequence over about 11 hours, and the raw device's own speed moved by up to 19% between runs.
- **Single runs inside the VM.** cetrafs's are the mean of two. Identical runs on this array have differed by more than 15%, so treat smaller differences there as noise.
- **GFS2 ran without fencing.** That doesn't touch the I/O path measured, but it isn't how you'd run it in production.
- **Not measured here:** several hosts writing at once, failover, and metadata-heavy work. The [14 December comparison](/docs/benchmarks/2026-12-vm-datastore/) covers several hosts at once.
