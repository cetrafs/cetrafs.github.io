---
weight: 519
title: "caw-probe.cetra"
description: "Check whether a device offers the atomic COMPARE AND WRITE that sharing a volume between hosts needs, without mounting it or unloading the module."
toc: true
---

## Synopsis

```text
caw-probe.cetra <device> [device...]
```

More than one node can mount a cetrafs volume only if its device offers atomic SCSI COMPARE AND WRITE (also called ATS). Without it a volume is limited to one node. `caw-probe.cetra` asks the loaded cetrafs module whether each device offers it, and prints the answer.

It runs the module's own probe, on every path of a multipath device, so its verdict is the one a mount reaches. Nothing is written to the device, the module stays loaded, and mounted volumes keep running.

It must run as root, with the module loaded (`modprobe cetrafs`). It reads the answer from the kernel log.

## Exit status

| Code | Meaning |
|---|---|
| `0` | Every device offers atomic COMPARE AND WRITE |
| `1` | At least one device doesn't |
| `2` | The probe couldn't decide: a path didn't answer, a name isn't a block device, the module isn't loaded or is too old, or it wasn't run as root |

## Example

```sh
sudo caw-probe.cetra /dev/mapper/36000d31000abcdef0000000000000001
```

To read the result and what it means, see [Check that a device supports COMPARE AND WRITE](/docs/how-tos/check-caw/).

## Without the tool

The module parameter `caw_probe_now` runs the same probe:

```sh
echo /dev/sdb | sudo tee /sys/module/cetrafs/parameters/caw_probe_now
sudo dmesg | tail
```
