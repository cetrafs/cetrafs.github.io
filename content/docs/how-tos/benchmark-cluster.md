---
weight: 388
title: "Benchmark cluster filesystems"
linkTitle: "Benchmark a cluster"
description: "Compare cetrafs, OCFS2, GFS2 or any shared-disk filesystem on your own hosts and SAN with bench/cluster and bench/vm: VM density, provisioning and a VM disk's life, run on every host at once."
toc: true
---

On one host with one array, filesystems mostly tie: once the array is saturated, they all wait on it. What sets cluster filesystems apart is what they pay to coordinate hosts. The cetrafs source tree has two short benchmarks built to show that cost. Both run fio on every host at the same time, as a cluster of hypervisors uses one datastore, and both work with any shared-disk filesystem: cetrafs, OCFS2, GFS2 or another.

| Benchmark | Test | The question it answers |
|---|---|---|
| `bench/cluster` | **density** | How many busy VMs can the cluster run on this datastore before disk latency goes up? |
| `bench/cluster` | **provision** | How fast can all hosts create and fill new VM disks at once: clones, and new thin disks? |
| `bench/vm` | **a VM disk's life** | How does each phase of a disk's life go when every host runs several VMs: create, install, fill, steady use, random reads, boot? |

A comparison of three filesystems takes about 45 minutes with `bench/cluster` and about 1.5 hours with `bench/vm` (3 passes each), or about 15 minutes each in quick mode (1 pass). The results of both on an FC array and on a spinning-disk NAS are on the [performance page](/docs/concepts/performance/#as-a-shared-vm-datastore-with-ocfs2-and-gfs2).

## What the tests do

- **density** doesn't saturate the array. Each VM asks for a fixed, modest rate (300 I/O per second by default, random 8 KiB, 70% reads, 4 in flight, on its own 1 GiB disk image), and each step adds VMs on every host: 4, 8, 16, then 32 per host. It measures latency at each step. The **knee** is the first step where the p99 passes 10 ms, or less than 95% of the requests are served: the cluster's practical VM capacity on this datastore.
- **provision** makes every host allocate new space at once, where shared-disk filesystems contend most:
  - **clone storm**: each host writes new 4 GiB images from start to end, 1 MiB at a time, as a clone or an image import does;
  - **first writes**: each host writes random 4 KiB blocks into new 16 GiB thin images for 30 seconds, as freshly installed guests do. Nearly every write allocates.

## What you need

- Two or more hosts that see the same shared block device, with each filesystem under test created on it and **mounted at the same path on every host**.
- `fio`, the same version, on every host and on the machine that drives the test, and `python3` on the driving machine.
- A fio server running on every host, reachable on port 8765 from the driving machine:

  ```sh
  nohup fio --server >/dev/null 2>&1 &
  ```

- Free space on each filesystem: about 32 GiB per host for density at the default settings, plus 8 GiB per host for the clone storm. The thin images stay small.

## Run it

List the hosts, one per line:

```text
node1
node2
node3
```

Then name each filesystem and its mount point:

```sh
cd bench/cluster
./run.sh -H hosts.txt cetrafs=/mnt/cetrafs ocfs2=/mnt/ocfs2 gfs2=/mnt/gfs2
```

`-q` runs the quick mode, `-T density` or `-T provision` one test only, and `./run.sh -h` lists every option. The results land in `results-<date>-<time>/`; `summary.md` is printed at the end.

| Option | Default | Meaning |
|---|---|---|
| `-p N` | 3 | Passes. The order of the filesystems rotates every pass. |
| `-s "LIST"` | `"4 8 16 32"` | density: VMs per host at each step |
| `-r IOPS` | 300 | density: I/O per second of each VM |
| `-l MS` | 10 | density: the p99 latency that marks the knee |
| `-t SECS` | 30 | Measured seconds of each density step and of the first-writes run |
| `-c N`, `-C SIZE` | 2, 4g | provision: clones per host, and their size |
| `-f N` | 4 | provision: new thin images per host |
| `-g DEV` | none | Storage gauge, below |

If other tenants share the array, add `-g /dev/...`, the shared device as the first host sees it. Before every measurement the driver reads from it for 5 seconds, read-only, and records the rate beside the result. A run whose gauge is much lower than the others ran while the array was busy elsewhere.

## Follow a VM disk's life: `bench/vm`

`bench/vm` gives each host several VMs (4 by default), each on its own sparse image (8 GiB), and takes them through a disk's life together. All I/O is direct and asynchronous, as qemu issues it with `cache=none`, and a guest's flush becomes an `fsync` on its image.

| Phase | What it simulates | I/O per VM |
|---|---|---|
| **create** | provisioning new VMs | a sparse image, as `qemu-img create -f raw` makes |
| **install** | an OS install, an image import | the first 1 GiB written start to end, 1 MiB at a time, then flushed |
| **fill** | a guest filling its thin disk | random 64 KiB writes, mostly into holes, a flush every 32 writes |
| **steady** | the everyday VM | random 4 KiB, 70% reads, on written data, a flush every 64 writes |
| **randread** | a database, a file server | random 4 KiB reads on written data |
| **boot** | a boot storm | the installed part read back, 1 MiB at a time |

```sh
cd bench/vm
./run.sh -H hosts.txt cetrafs=/mnt/cetrafs ocfs2=/mnt/ocfs2 gfs2=/mnt/gfs2
```

It needs the same fio servers and hosts file as `bench/cluster`, and at least 20 GiB free per filesystem at the defaults. `-n` sets the VMs per host, `-S` the image size, `-I` the installed part, `-t` the seconds of each measured phase, and `-q` the quick mode; `./run.sh -h` lists the rest. **fill** is where shared-disk filesystems differ most: every write may need new space, and every flush has to make it durable, so read its flush latency as well as its rate.

Two settings decide whether the comparison is fair:

- **The write cache.** Check `/sys/block/<dev>/queue/write_cache` on the hosts for every device under test. With `write through` the kernel sends no cache flushes, as with an array whose cache is battery-backed; with `write back` every guest flush reaches the array. It must be the same for every filesystem: OCFS2 sends no flushes by default, so on a volatile cache it would otherwise be measured with a weaker guarantee.
- **What the previous phase left in the array's cache.** `-B hooks/drain-cache.sh` runs a hook after every phase that empties the array's write cache, so one phase's writes don't slow the next. It needs root ssh to every host; `bench/vm/README.md` explains how to set it up.

## Read the results

`summary.md` gives medians over the passes, with the lowest and highest beside them; `runs.csv` has every run.

- **density**: per step, the I/O offered and served, and the p50, p99 and p99.9 latency, plus the p99 of the slowest host. More VMs before the knee is better, and so is a lower p99 at the same step.
- **clone storm**: seconds until every host finished (lower is better), and MiB/s over all hosts.
- **first writes**: I/O per second over all hosts (higher is better), and the p99 latency (lower is better).
- **`bench/vm`**: seconds to create (lower is better); MiB/s for install and boot; I/O per second for fill, steady and randread; p99 latency for each, and the guest flushes' mean and p99 for fill and steady.

## A fair comparison

- Put every filesystem on the same storage: three LUNs from the same pool, the same size, or three equal slices of one LUN. Run nothing else on it, or use `-g`.
- Set every LUN up the same way: the array's write cache, and whether it honours cache flushes.
- Check the network: on 1 Gbit links, sequential phases stop at about 110 MiB/s for every filesystem, and that number is the link.
- Create each filesystem fresh, with its documented settings for VM images, and note the `mkfs` and mount options: OCFS2 with `-T vmstore`, GFS2 with one journal per host, cetrafs with `nofilelock` if VMs migrate live.
- Use the same hosts, kernel and fio for all of them, and let `run.sh` measure one filesystem at a time.
- Use at least 3 passes for numbers you publish. Quick mode is a first look.
- Report the losses too. A test that shows no difference is a result.

## Share what you find

Results from arrays outside our lab help most. Post them in [Discussions](https://github.com/cetrafs/cetrafs/discussions) or as an [issue](https://github.com/cetrafs/cetrafs/issues), with `meta.txt` and `summary.md` from the results directory, the hosts (CPU, memory, kernel, how they reach the storage), the storage (array, link speed, LUN layout), each filesystem's version, `mkfs` command and mount options, and the command line you ran.

`bench/cluster/README.md` and `bench/vm/README.md` in the source tree describe every job file, and how to run a single test by hand without `run.sh`.

## Related

- [Performance model](/docs/concepts/performance/)
- [Validate a storage stack before deployment](/docs/how-tos/validate-storage-stack/)
