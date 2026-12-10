---
weight: 365
title: "Defragment a file"
description: "Move a fragmented file into contiguous runs while the filesystem is live, by hand with defrag.cetra or automatically in the background."
toc: true
---

## Check fragmentation

```sh
sudo filefrag /mnt/cetra/images/100/vm-100-disk-0.raw
```

A raw image written sequentially has a handful of extents. Thousands of extents, common with qcow2, slow down lookups and fill the file's extent tree.

## Defragment one file by hand

```sh
sudo defrag.cetra /mnt/cetra/images/100/vm-100-disk-0.raw
echo $?       # 0 done, 1 failed, 2 usage
```

The file can be open and in use while this runs, and it can be sparse or preallocated: holes stay holes, and preallocated ranges stay preallocated. Blocks move in steps of at most 512 KiB, so a running VM never waits long for one.

`defrag.cetra` explains when it won't run:

| Refusal | Why |
|---|---|
| `held open for write by another node` | Another node has the file open. The move needs the file to itself, cluster-wide. |
| `defragmentation not supported here` | The mount has `defrag=off` in `controls`, or is mounted `nofilelock`. |
| `not on a cetrafs mount` | The path isn't on cetrafs. |

A first open of the file on this node, or another node asking for it, stops the pass at its next step, and the file is valid at every step. Run it again later.

## On `nofilelock` clusters

A `nofilelock` mount has no defragmentation: the background pass is off, and `defrag.cetra` is refused with `defragmentation not supported here`. `defrag_available` in `controls` reads `no`. Without the file lock there is nothing to keep qemu and the defragmenter apart, and on Proxmox the defragmenter kept moving images qemu was filling. To defragment an image there, copy it, which lays it out again in long extents.

## Let it run in the background

Background defragmentation is **off by default** since 0.10.7. On SSD and on arrays that place blocks themselves, contiguity buys little, and moving a busy image isn't free: under a guest database's load the mover copied the image the VM was still filling, and the load took more than twice as long. `defrag.cetra` works either way.

To turn it on, set the module parameter, then leave it on or off per volume in `controls`:

```sh
# /etc/modprobe.d/cetrafs.conf, from the next module load
options cetrafs auto_defrag=1
```

```sh
echo 1 | sudo tee /sys/module/cetrafs/parameters/auto_defrag   # at once, every mounted volume
```

```sh
echo auto_defrag=off | sudo tee /proc/fs/cetrafs/<dev>/controls   # not on this volume
echo auto_defrag=on  | sudo tee /proc/fs/cetrafs/<dev>/controls
```

`auto_defrag_active` in `controls` says whether it really runs on that mount, and if not, why.

When it is on, it is meant to be rare. A file is queued only when it is large and badly fragmented, all of these at once:

| Gate | Parameter | Default |
|---|---|---|
| At least this size | `auto_defrag_min_mib` | 1024 MiB |
| At least this many extents | `auto_defrag_min_extents` | 1024 |
| Extents averaging under this size | `auto_defrag_max_avg_kib` | 1024 KiB |
| At least this fragmented, as a percentage of the fewest extents its size allows | `auto_defrag_min_pct` | 200% |

After a background pass on a file, whatever its outcome, that file isn't queued again for `auto_defrag_interval_secs` (default 3600).

## Prevent fragmentation

Defragmenting fixes the layout after the fact. Raw images with preallocation off stay compact from the start, and if you need qcow2, give it 1 MiB clusters. See [Configure VM disks](/docs/how-tos/configure-vm-disks/).
