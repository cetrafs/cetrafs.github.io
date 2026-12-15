---
weight: 518
title: "label.cetra"
description: "Show or change the label of an unmounted cetrafs volume, and how volumes are named under /dev/disk/by-label and /dev/disk/by-uuid."
toc: true
---

## Synopsis

```text
label.cetra <device> [label]
```

With only a device, `label.cetra` prints the volume's label, or an empty line if it has none. With a label, it sets it. An empty label (`""`) clears it.

A label is up to 32 bytes of UTF-8, with no control characters. It is kept in the superblock and in its copy, and both are written. [`mkfs.cetra -L`](/docs/reference/mkfs/) sets one at format time.

## The volume must be unmounted

The volume must be unmounted on every node. Like `fsck.cetra -r` and an offline `growfs.cetra`, `label.cetra` takes the volume's repair claim, so no node can mount it while the label changes, and it refuses if any node is still heartbeating.

## Device names

The udev rule in `cetrafs-tools` links every cetrafs volume as `/dev/disk/by-uuid/<uuid>`, and a labelled one as `/dev/disk/by-label/<label>`, on every node that sees the device. `lsblk -f` and `blkid` show the label and UUID.

`label.cetra` relinks the device on the host it runs on before it exits. Every other node relinks it at its next udev event for the device; to give it one at once, run on that node:

```sh
udevadm trigger --action=change /dev/mapper/<wwid>
```

## Exit status

| Code | Meaning |
|---|---|
| `0` | The label was printed or changed |
| `1` | The device holds no cetrafs volume that verifies, or the change failed |
| `2` | Bad arguments, or a label that is too long or not valid UTF-8 |
| `3` | The device couldn't be used: it can't be opened, the volume is mounted, or another repair or grow holds it |

## Examples

```sh
label.cetra /dev/mapper/36000d31000abcdef0000000000000001
label.cetra /dev/mapper/36000d31000abcdef0000000000000001 datastore-01
mount -t cetrafs -o nofilelock /dev/disk/by-label/datastore-01 /mnt/datastore
```
