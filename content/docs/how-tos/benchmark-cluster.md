---
weight: 388
title: "Benchmark cluster filesystems"
linkTitle: "Benchmark a cluster"
description: "Compare cetrafs, OCFS2, GFS2 or any shared-disk filesystem on your own hosts and SAN with bench/cluster: VM density and provisioning, run on every host at once."
toc: true
---

On one host with one array, filesystems mostly tie: once the array is saturated, they all wait on it. What sets cluster filesystems apart is what they pay to coordinate hosts. `bench/cluster` in the cetrafs source tree is a short benchmark built to show that cost. It runs fio on every host at the same time, as a cluster of hypervisors uses one datastore, and works with any shared-disk filesystem: cetrafs, OCFS2, GFS2 or another.

| Test | The question it answers |
|---|---|
| **density** | How many busy VMs can the cluster run on this datastore before disk latency goes up? |
| **provision** | How fast can all hosts create and fill new VM disks at once: clones, and new thin disks? |

A comparison of three filesystems takes about 45 minutes (3 passes), or about 15 in quick mode (1 pass).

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

## Read the results

`summary.md` gives medians over the passes, with the lowest and highest beside them; `runs.csv` has every run.

- **density**: per step, the I/O offered and served, and the p50, p99 and p99.9 latency, plus the p99 of the slowest host. More VMs before the knee is better, and so is a lower p99 at the same step.
- **clone storm**: seconds until every host finished (lower is better), and MiB/s over all hosts.
- **first writes**: I/O per second over all hosts (higher is better), and the p99 latency (lower is better).

## A fair comparison

- Put every filesystem on the same storage: three equal slices of one LUN, or three LUNs from the same pool. Run nothing else on it, or use `-g`.
- Create each filesystem fresh, with its documented settings for VM images, and note the `mkfs` and mount options: OCFS2 with `-T vmstore`, GFS2 with one journal per host, cetrafs with `nofilelock` if VMs migrate live.
- Use the same hosts, kernel and fio for all of them, and let `run.sh` measure one filesystem at a time.
- Use at least 3 passes for numbers you publish. Quick mode is a first look.
- Report the losses too. A test that shows no difference is a result.

## Share what you find

Results from arrays outside our lab help most. Post them in [Discussions](https://github.com/cetrafs/cetrafs/discussions) or as an [issue](https://github.com/cetrafs/cetrafs/issues), with `meta.txt` and `summary.md` from the results directory, the hosts (CPU, memory, kernel, how they reach the storage), the storage (array, link speed, LUN layout), each filesystem's version, `mkfs` command and mount options, and the command line you ran.

`bench/cluster/README.md` in the source tree describes every job file, and how to run a single test by hand without `run.sh`.

## Related

- [Performance model](/docs/concepts/performance/)
- [Validate a storage stack before deployment](/docs/how-tos/validate-storage-stack/)
