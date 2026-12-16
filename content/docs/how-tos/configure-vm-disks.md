---
weight: 345
title: "Configure VM disks for cetrafs"
description: "Use qcow2 images, cache=none, the default aio mode, no preallocation and discard=on for VM disks on cetrafs, and why aio=threads should be avoided."
toc: true
---

## The short version

```sh
qm set <vmid> --scsi0 <storage>:32,format=qcow2,iothread=1,discard=on    # a new 32 GiB disk
```

- **Format:** qcow2
- **Cache:** none (`cache=none`, which is `O_DIRECT`)
- **Async IO:** leave the default, `io_uring`, or use `native`. Not `threads`.
- **Discard:** on, so a guest's TRIM frees space
- **Preallocation:** off
- **IO thread:** on, with the VirtIO SCSI single controller

## Keep the default `aio` mode, avoid `threads`

cetrafs gives an `O_DIRECT` write the next blocks of the file's reserved run in the order the writes arrive, which keeps an image in long extents as long as a disk's writes come in file order. qemu's `io_uring` engine, Proxmox's default, and its `native` engine send them that way. The `threads` engine doesn't: several worker threads write one disk at once, slightly out of order, and the image is laid down in pieces.

Measured on an FC array, `qemu-img bench` writing 1 MiB at a time into a new raw image, extents per GiB written:

| `aio` | Queue depth 4 | Queue depth 16 |
|---|---|---|
| `io_uring` (default) | 11 | 17 |
| `native` | 16 | 17 |
| `threads` | **1,098** | **1,472** |

Reading such an image is no slower. But a file has a limit of about 258,000 extents, and at that rate a disk reaches it at roughly 170–240 GiB, after which writes that need new space fail. On a `nofilelock` mount the [defragmenter](/docs/how-tos/defragment/), which could merge it, doesn't run.

`io_uring` is also the fastest mode on cetrafs. An overwrite of a disk's existing data, the steady state of a VM, runs straight from qemu's submitting thread instead of waiting for a helper thread. Inside a guest on an FC array, against the same disks on `threads`, a 16-writer mail delivery test ran at 1,811–1,882 messages a second against 1,415–1,477, and pgbench read-write at 8,066–8,195 tps against 6,828–7,201. See [Performance](/docs/concepts/performance/#measured).

In the web UI: **VM → Hardware → Hard Disk → Edit → Advanced → Async IO: Default (io_uring)**. If a disk was set to `threads` on the advice of an earlier version of this page, set it back. The image keeps the layout it has: to lay it out again, move the disk, or run [`defrag.cetra`](/docs/how-tos/defragment/) on a default mount.

## Use qcow2 images

qcow2 is qemu's own disk format, and on cetrafs it's the one to use. It gives each VM disk its own snapshots, any of which you can roll back to, linked clones from templates, and a file that grows as the guest writes. Proxmox uses it for disks on cetrafs when you pick the **QEMU image format (qcow2)** in the disk dialog, or `format=qcow2` on the command line.

cetrafs gives a qcow2 file long runs of space as it grows, so the image stays in a few large pieces. Measured on an FC array, a qcow2 disk filled by a guest ended up in about 900 extents on cetrafs, against 26,371 on GFS2 ([Benchmarks](/docs/benchmarks/2026-12-single-host/)).

Raw images work too. They give up qcow2's snapshots and clones, so use them only for a disk you'll never snapshot.

## Use `cache=none`

`cache=none` is Proxmox's default for shared storage, the path cetrafs is built for, and the one the live-migration handoff is tested with. `cache=writeback` and `cache=writethrough` work on one node, but they put the host page cache between the guest and the shared LUN; use `cache=none` on any VM that migrates.

## Turn preallocation off

Preallocation works, but it is slower for no benefit here. Preallocated space is made of *uninitialized* extents: the blocks are reserved and read back as zeroes, and the first write into each region has to mark it written, which changes the extent tree. With preallocation off, the allocator lays down long contiguous runs on first write instead: 16 extents for an 8 GiB image.

In the Proxmox storage config (`/etc/pve/storage.cfg`), set it for the whole cetrafs storage. With the [storage plugin](/docs/how-tos/proxmox-plugin/), run `pvesm set <storage> --preallocation off`, or edit its entry:

```ini
cetrafs: san1
    path /mnt/pve/san1
    base san-iscsi:0.0.1.scsi-36001405abc...
    content images,rootdir
    preallocation off
```

For a volume you mount yourself and register as directory storage:

```ini
dir: cetrafs
    path /mnt/cetra
    content images,rootdir
    shared 1
    is_mountpoint yes
    preallocation off
```

## Turn discard on

With `discard=on`, a guest's TRIM reaches the image as hole punches, and its write-zeroes requests as `ZERO_RANGE`, which cetrafs performs in place. The freed space goes back to the volume, and from there to a thin LUN. Proxmox defaults to `discard=ignore`. The guest has to send TRIM too: `fstrim` or its own `discard` mount option. See [Return free space to a thin LUN](/docs/how-tos/reclaim-thin-space/#let-guest-trim-through).

## Benchmark with `detect_zeroes` off

With `detect_zeroes` on, qemu drops all-zero writes entirely. A `dd if=/dev/zero` inside the guest then measures qemu's zero detection rather than the storage: it returns at once, then stalls. That looks exactly like a filesystem fault and isn't one. Benchmark with real data (`/dev/urandom` written to a file first) or with `detect_zeroes` off.

## Related

- [Performance model](/docs/concepts/performance/)
- [Defragment a file](/docs/how-tos/defragment/)
