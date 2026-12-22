---
weight: 519
title: "resnap.cetra"
description: "Snapshot resignaturing for cetrafs: find SAN array snapshots, clones and replicas of a volume that share its UUID and give a copy its own UUID and label. Synopsis, list, resignature, --force and exit codes."
toc: true
---

{{< callout type="info" title="Needs the next release" >}}
`resnap.cetra` comes with the first cetrafs release after 0.11.1.
{{< /callout >}}

## Synopsis

```text
resnap.cetra list
resnap.cetra resignature [-L label] [--force] <device>
```

A snapshot, clone or replica of a cetrafs LUN taken on the storage array is a whole copy of the volume. It carries the original's volume UUID and a copy of its Node Registry as it was at that instant, so every host that had the original mounted still looks registered in it. `resnap.cetra` finds such copies and gives one an identity of its own, so it can be mounted beside the original or at another site. For the whole procedure, see [Resignature an array snapshot](/docs/how-tos/resignature-snapshot/).

## list

Prints every cetrafs volume this host sees: UUID, device, size, the hosts its registry records, and label. Devices that carry the same UUID are copies of one volume and are marked `[same UUID as another device]`. A multipath path isn't listed apart from its multipath device.

| `NODES` | Meaning |
|---|---|
| `mounted here` | This host has the volume mounted. |
| `<n> in` | `<n>` hosts are registered in it. On a copy they are frozen as they were when it was taken. |
| `<n> dead` | `<n>` registrations are recorded as gone, as after `resignature`. The first mount reclaims them. |

## resignature

Makes an unused copy a volume of its own. The volume must be unmounted on every node. Like `fsck.cetra -r` and [`label.cetra`](/docs/reference/label/), it takes the volume's repair claim, so no node can mount it meanwhile, and it refuses if any node is still heartbeating in it. On a copy every registration stands still, and proving that takes up to one stale window, two minutes by default. This check keeps the command from ever changing a volume in use, the original included.

Then it:

1. **Records every host registered in the copy as gone**, as the [`dead=` control](/docs/reference/procfs/) does. A host that had unmounted cleanly is left as it is. Nothing is replayed by the tool: the first mount reclaims the dead registrations at once, replaying their journals and taking their space back, as after a crash.
2. **Writes a new volume UUID and a label** in the superblock and in its copy. The label is `snap-<first 8 hex digits of the old UUID>-<old label>`, cut to 32 bytes, or the one given with `-L`. A copy of the superblock that doesn't verify is left for `fsck.cetra -r` to rewrite.

It prints the old and new UUID and label, and udev relinks the device under `/dev/disk/by-uuid` and `/dev/disk/by-label` on this host.

{{< callout type="danger" title="Name the copy, not the original" >}}
Nothing on the device tells a copy from its original. If the original is unmounted on every node and you name it, the original is resignatured. Check with `resnap.cetra list`, and against the LUN's WWID on the array, which device is the copy.
{{< /callout >}}

If it's stopped after the superblock was written but before its copy, running it again finishes that resignature: it keeps the new UUID and label and writes them to the copy.

A registry row whose checksum fails is reported and left as it is. Check the copy with [`fsck.cetra`](/docs/reference/fsck/) before mounting it.

### After a resignature

- **A host that had the original mounted** finds its own old registration, recorded dead, and takes it back at once, without the stale-window wait.
- **A host that was not in the original cluster**, at a disaster-recovery site for example, takes over one of the dead registrations when no free one is left.

The copy holds the data as the array captured it: the state a sudden power loss of every host would have left. For a consistent guest file system, freeze the guests with the QEMU guest agent before the array takes the snapshot.

## Options

| Option | Meaning |
|---|---|
| `-L label` | The new label, instead of the `snap-` name. Up to 32 bytes of UTF-8. |
| `--force` | Don't check whether a node is using the device, so don't wait the stale window. For a script that already knows the device is an unused copy. Every other check still applies (mounted on this host, held by a repair or grow), but nothing protects a volume another host has mounted: named wrongly, it is resignatured under its nodes, which then stop writing to it. |

## Exit codes

| Exit | Meaning |
|---|---|
| `0` | Done. |
| `1` | The device holds no cetrafs volume that verifies, or a write failed. |
| `2` | Bad arguments. |
| `3` | The device couldn't be used: it can't be opened, it's mounted, a node is heartbeating in it, or a repair or grow holds it. |

## Example

```sh
resnap.cetra list
resnap.cetra resignature /dev/mapper/36000d31000abcdef0000000000000002
mount -t cetrafs /dev/mapper/36000d31000abcdef0000000000000002 /mnt/restore
```
