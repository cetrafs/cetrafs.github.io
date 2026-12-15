---
weight: 320
title: "Check a LUN for atomic CAW"
description: "Probe whether a block device supports SCSI COMPARE AND WRITE, without mounting it, to find out if it can back a multi-node cluster."
toc: true
---

cetrafs coordinates cluster nodes only through atomic **SCSI COMPARE AND WRITE** (opcode `0x89`, also known as ATS). A device without it can still hold a cetrafs volume, but only one host can mount it at a time. Check a LUN before you plan a cluster around it.

## Run the probe

The probe reads what the device can do, writes nothing, and mounts nothing. It is only a diagnostic: every mount detects CAW support by itself.

```sh
sudo modprobe cetrafs
sudo caw-probe.cetra /dev/sdb
echo $?
```

[`caw-probe.cetra`](/docs/reference/caw-probe/) runs the loaded module's own probe, path by path on a multipath device, so its answer is the one a mount will reach. The module stays loaded and mounted volumes keep running, so you can probe a new LUN on a host that is already in production. It prints the module's verdict and exits `0` if the device offers atomic CAW, `1` if it doesn't, and `2` if it couldn't decide.

With a module older than 0.11.1, which can't probe on demand, load it with the probe instead, on a host with no volume mounted:

```sh
sudo modprobe cetrafs caw_probe=/dev/sdb
sudo dmesg | grep 'caw probe'
sudo rmmod cetrafs
```

For a volume that is already mounted, `properties` shows what the mount found:

```sh
grep caw /proc/fs/cetrafs/*/properties
```

## Read the result

```text
/dev/sdb -> class=scsi logical_block_size=512 max_caw_blocks=1 (atomic CAW available)
```

In the kernel log the same line starts with `cetrafs: caw probe:`.

| Result | Meaning |
|---|---|
| `class=scsi`, `max_caw_blocks` ≥ 1 | The LUN supports atomic compare-and-write. It can back a multi-node cluster. One logical block is enough, whether it is 512 bytes or 4 KiB. |
| `logical_block_size=4096` | A 4Kn target, for example TrueNAS with a 4 KiB iSCSI extent. Supported. |
| `max_caw_blocks=0` | No atomic CAW. **Single-node only.** If one host has the volume mounted, a mount on any other host fails with `EBUSY`. |
| A multipath map with no volume yet | The probe asks each SCSI path of the map and prints one line per path, then the result. A mount later checks that the path maps the volume one to one before sending compare-and-write down it. Up to 0.10.6, cetrafs reported `class=none` here instead: probe the map again after `mkfs.cetra`, or probe the path itself with the map flushed. |
| Probed on a partition | A partition is treated as having no CAW: the command addresses the whole disk, so it would land on the wrong block. Put a shared volume on the whole LUN. |
| `class=nvme` | NVMe's fused compare-and-write cannot be called from a kernel module, so cetrafs treats the device as having no CAW. **Single-node only.** |
| `discover(...) failed` | cetrafs couldn't determine the capability. A mount on this device is **refused** rather than assuming either answer. |

On a multipath device with no volume yet, the result names the paths it asked:

```text
/dev/mapper/mpatha: path sdc -> class=scsi max_caw_blocks=1
/dev/mapper/mpatha -> class=scsi logical_block_size=512 max_caw_blocks=1 (atomic CAW available; no cetrafs volume on it yet, so a mount checks that the path maps it 1:1 before sending CAW down it)
```

## Check every node

Run the probe on **each** host that will mount the volume. The capability belongs to the path between the host and the array, and a virtualisation layer can hide it. For example, a LUN passed through VMware ESXi to Proxmox VMs only shows CAW if ESXi passes ATS through. If one node reports `0` and the others report `1`, fix the presentation before you go any further.

On a **512e** LUN (512-byte logical blocks on 4 KiB physical sectors), the array must also make compare-and-write atomic per 512-byte block: two nodes routinely swap neighbouring sectors of one physical sector. Hardware arrays do. A software target may not; test it with the [two-node suite](/docs/how-tos/run-tests/#the-multi-node-suite-ctest) before trusting it.

## Related

- [Cluster coordination](/docs/concepts/coordination/) explains why one primitive is enough.
- [Validate a storage stack before deployment](/docs/how-tos/validate-storage-stack/) also covers cross-host coherency checks.
