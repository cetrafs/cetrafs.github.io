---
weight: 530
title: "Module parameters"
description: "cetrafs kernel module parameters: defaults, bounds, which ones are meant for production, and the test-only parameters a packaged build refuses."
toc: true
---

Set at load time, for example in `/etc/modprobe.d/cetrafs.conf`:

```text
options cetrafs stale_secs=150
```

Parameters marked writable can also be changed at runtime under `/sys/module/cetrafs/parameters/`. A change there affects **new** mounts; for a mount that already exists, use its [`controls`](/docs/reference/procfs/#controls) file.

## Operator parameters

| Parameter | Default | Meaning |
|---|---|---|
| `stale_secs` | 120 | Seconds a peer may be silent before it is treated as dead. The default for every mount. At most 240, and at least 3 × `hb_interval_secs`. Keep production values within 15–240 s, the range `controls` accepts. |
| `hb_interval_secs` | 15 | Seconds between heartbeats. The default for every mount. Clamped to 1–30; keep production values within 5–30 s. |
| `auto_defrag` | 0 | Background defragmentation, off by default. `1` turns it on for every volume; `controls` can still turn it off for one. |
| `auto_defrag_min_mib` | 1024 | Files smaller than this many MiB are never defragmented in the background. `0` removes the limit. |
| `auto_defrag_min_extents` | 1024 | Files with fewer extents than this are never defragmented in the background |
| `auto_defrag_max_avg_kib` | 1024 | Files whose extents average at least this many KiB are never defragmented in the background. `0` removes the limit. |
| `auto_defrag_min_pct` | 200 | Fragmentation threshold: a file's extent count as a percentage of the minimum for its size |
| `auto_defrag_interval_secs` | 3600 | Seconds after a background pass before the same file can be queued again, at most 86400 |
| `auto_defrag_quiet_secs` | 10 | Seconds the background defragmenter leaves alone a file it has just declined |
| `auto_defrag_max_iops` | 0 | The background defragmenter's ceiling on a quiet device, in 4 KiB operations per second. `0` derives it from `auto_defrag_iops_pct`. See [How hard it uses the disk](/docs/how-tos/defragment/#how-hard-it-uses-the-disk). |
| `auto_defrag_iops_pct` | 25 | With `auto_defrag_max_iops=0`, the ceiling as a percentage of the most the device has been seen to do, never under 50 operations per second |
| `auto_defrag_min_iops` | 0 | The floor it keeps to while the device is busy, in 4 KiB operations per second. `0` derives it from `auto_defrag_floor_pct`. |
| `auto_defrag_floor_pct` | 2 | With `auto_defrag_min_iops=0`, the floor as a percentage of the device's peak, never under 20 operations per second |
| `auto_defrag_busy_pct` | 5 | The device counts as busy while other I/O exceeds this percentage of its peak. `0` turns this test off. |
| `auto_defrag_backoff_pct` | 200 | The device also counts as busy once the defragmenter's own I/O takes this percentage of the time it takes on a quiet device, which is how another node's load shows. `0` turns this test off. |
| `handback_grace_secs` | 150 | Seconds a Zone Group this node claimed or allocated in keeps its empty Block Groups before handing them back, 30–1800. The default for new mounts; `controls` `handback_grace=` changes it per mount. |
| `handback_discard_mib` | 4096 | MiB of emptied Block Groups one heartbeat may UNMAP as they are handed back; the rest go on the following heartbeats. `0` removes the cap. The default for new mounts; `controls` `handback_discard_mib=` changes it per mount. |
| `zero_scan` | 1 | Give back the space a guest trimmed while another node had the image open, once no other node has it open. `0` turns it off. See [Space trimmed during a live migration](/docs/how-tos/reclaim-thin-space/#space-trimmed-during-a-live-migration). |
| `space_wait_secs` | 300 | Seconds an overwrite or a last close waits for a full thin pool before the mount stops. `0` waits forever. |
| `trim_quarantine_secs` | 600 | Seconds a run whose `fstrim` UNMAP may still execute is kept from the scrubber, 1–86400 |
| `scrub` | on | Background reclaim of leaked data blocks (marked allocated, referenced by nothing) |
| `scrub_interval_secs` | 1800 | Seconds between scrub cycles, 1–86400 |
| `scrub_gap_secs` | 15 | Gap between the scrubber's two confirming passes, 15–3600. Must be longer than any allocation's commit window; it can't be set below 15. |
| `alloc_run_blocks` | 256 | Blocks reserved ahead of need for each allocation run (1 MiB). `0` disables it. |
| `alloc_run_max_blocks` | 4096 | The largest run a file that keeps writing sequentially grows to (16 MiB) |
| `alloc_align_blocks` | 0 | Where new data is placed, taken at mount. `0` aligns it on the device's minimum I/O size, as the device reports it; `1` doesn't align; a power of two up to 256 aligns on that many blocks. `alloc_align_blocks` in [`info`](/docs/reference/procfs/#performance) shows what a mount uses. |
| `prezero_units` | 128 | Sparse units each mount keeps zeroed in the background, ready for first writes into thin images: 64 MiB with 512 KiB units, 8 MiB with 64 KiB units. `0` turns it off; at most 1024. The stock is given back before any write is refused for lack of space, and at unmount. |
| `prezero_idle_secs` | 300 | Seconds an unused zeroed stock is kept before it is freed |
| `dio_fill_holes` | 1 | An `O_DIRECT` write into a hole or preallocated space stays direct. `0` falls back to a buffered write plus a synchronous flush. See [Performance](/docs/concepts/performance/#direct-writes-into-holes). |
| `node_uuid` | (unset) | Load-time only. This machine's node identity, as a UUID, in place of the one derived from DMI. Set it on machines that share a DMI UUID: cloned VMs, or boards with placeholder firmware. A placeholder DMI UUID, or a model hash with no serial behind it, is refused as an identity, and the mount then asks for this parameter. See [the Node Registry](/docs/concepts/coordination/#the-node-registry). |
| `caw_probe` | (unset) | Load-time only, and only a diagnostic: each mount detects CAW by itself. A device to probe for compare-and-write capability; the result goes to `dmesg` and nothing is mounted. |
| `caw_probe_now` | (write-only) | The same probe on a loaded module: writing a device name runs it at once, without unloading anything. [`caw-probe.cetra`](/docs/reference/caw-probe/) does this and reads the answer back. |
| `log_events` | 0 | Log routine space management (Block Groups and Zone Groups claimed and handed back, races for free space, recounts) at info level. Off, they are debug messages. See [Debug logging](/docs/how-tos/debug-logging/). |

## Internal tuning

Leave these at their defaults unless a developer asks you to change them.

| Parameter | Default | Meaning |
|---|---|---|
| `bg_sweep_min_secs` | 30 | Minimum seconds between refreshes of other nodes' Block Group descriptors when `info` is read |
| `pf_drain_min_ms` | 500 | Minimum milliseconds between on-demand pending-free drains |
| `pf_full_backoff_ms` | 1000 | Milliseconds to skip scanning a pending-free queue already found full. `0` always scans. |
| `own_claim_resweep_secs` | 600 | Seconds after an unclean re-attach before this node sweeps its own claims again, clearing any on files nothing here uses. `0` turns it off. |

## Test-only parameters

The module also has several hundred test-only parameters: fault injection, switches that remove one protection so a suite can prove the protection matters, and timing knobs that compress a suite's waits. Some of them disable safety checks described in this documentation.

**A packaged build refuses all of them.** The DKMS and Debian packages build the module with `CETRAFS_RELEASE=1`, which makes these parameters read-only and refuses any attempt to set one at load time. `properties` shows `test_params: locked` for such a build, and `settable` for a developer build. On a developer build, setting one is logged and taints the kernel.
