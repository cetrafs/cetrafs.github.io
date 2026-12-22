---
weight: 372
title: "Resignature an array snapshot and mount it beside the original"
linkTitle: "Resignature an array snapshot"
aliases: ["/docs/how-tos/mount-array-snapshot/"]
description: "Snapshot resignaturing, as on VMware VMFS: give a SAN snapshot, clone or replica of a cetrafs LUN its own UUID with resnap.cetra, mount it next to the live volume to restore a VM disk, or bring a replica up for disaster recovery."
toc: true
---

Use this to restore files or VM disks from a snapshot your storage array took of a cetrafs LUN, or to bring up a replica at a disaster-recovery site. The copy gets an identity of its own, so it can be mounted on a host that also sees the original.

The job is called **snapshot resignaturing**: the copy gets a new signature, its UUID and label, so it no longer looks like the original.

The example below restores a VM disk on Proxmox VE. The array steps, taking the snapshot and presenting it to a host, depend on your vendor and are left out.

{{< callout type="info" title="Needs the next release" >}}
`resnap.cetra` comes with the first cetrafs release after 0.11.1. Check that you have it with `man resnap.cetra`.
{{< /callout >}}

## Why a copy needs a new identity

A snapshot, clone or replica made by the array is a **whole copy** of the LUN, down to the last block. So it carries:

- the original's **volume UUID**, the name every host uses for the volume, and
- a copy of its **Node Registry** as it was at that instant, so every host that had the original mounted still looks registered in it.

A host that sees both devices can't tell them apart: to cetrafs they are one volume on two LUNs. Mounting the copy as it is would mix the two up.

`resnap.cetra resignature` gives the copy a new UUID and a new label, and records the hosts in its registry as gone. After that it is just another volume.

## The example

A Proxmox VE datastore labelled `vmstore` is mounted on three hosts, `pve1`, `pve2` and `pve3`. The snapshot is presented to `pve1`, which runs every command below as root. Expect it to take about 10 minutes, of which 2 are one wait.

## 1. Take the snapshot

A snapshot taken while VMs run holds their disks as a sudden power loss of every host would have left them. Guests recover from that as from a crash. If you want a clean guest file system in the snapshot, freeze the guests first with the QEMU guest agent:

```sh
qm guest cmd 101 fsfreeze-freeze
# take the snapshot on the array now
qm guest cmd 101 fsfreeze-thaw
```

Take the snapshot on the array, map it to `pve1` as a new LUN, and rescan so the host sees it. These steps depend on your array; on most setups the rescan ends with:

```sh
multipath -r
```

## 2. Find the copy

```sh
resnap.cetra list
```

```text
UUID                                  DEVICE      SIZE      NODES           LABEL
1f4b2c90-62d4-4c9a-9e71-0a5f3d28c4e6  /dev/dm-3   1024.0G   mounted here    backups
9a3d6e51-3e9b-4f06-8a2d-c4b17e09f6a3  /dev/dm-4   1024.0G   mounted here    vmstore  [same UUID as another device]
9a3d6e51-3e9b-4f06-8a2d-c4b17e09f6a3  /dev/dm-5   1024.0G   3 in            vmstore  [same UUID as another device]
.
Devices marked [same UUID as another device] hold copies of one volume (an array
snapshot, clone or replica). Give each copy its own identity with
  resnap.cetra resignature <device>
before mounting it on a host that sees the original.
```

Two devices carry the same UUID: one is the original, the other is the snapshot. Here it's easy to tell:

- `/dev/dm-4` is **mounted here**: that's the live volume.
- `/dev/dm-5` is not mounted, and its registry still lists the **3** hosts that were in the original when the snapshot was taken. That's the copy.

{{< callout type="danger" title="Be sure which device is the copy" >}}
Nothing on the disk tells a copy from its original. `resnap.cetra` refuses a volume that any host is using, but if the original happens to be unmounted everywhere and you name it, it gets resignatured instead. When in doubt, match the device to the snapshot's LUN ID on the array: `multipath -ll` shows the WWID of every device.
{{< /callout >}}

## 3. Resignature it

```sh
resnap.cetra resignature /dev/dm-5
```

```text
  registry claim written by COMPARE AND WRITE (row 3)
/dev/dm-5: checking that no node is using it (this takes up to one stale window)
/dev/dm-5: 3 node registry row(s) look mounted; watching for 120s to see whether they are still heartbeating...
registry row 0 (pve1): recorded as gone; the first mount reclaims it
registry row 1 (pve2): recorded as gone; the first mount reclaims it
registry row 2 (pve3): recorded as gone; the first mount reclaims it
/dev/dm-5: resignatured
  was:   UUID 9a3d6e51-3e9b-4f06-8a2d-c4b17e09f6a3, label "vmstore"
  now:   UUID 73c1f8a4-1f37-4825-b0c3-7d62e81a59fb, label "snap-9a3d6e51-vmstore"
  nodes: 3 registration(s) of the original recorded as gone; the first mount reclaims them
```

What happened:

1. It took the volume's repair claim, so no host can mount the copy while it works.
2. It watched the copy's registry for one stale window, 2 minutes by default. The three hosts it lists stand still in a snapshot, and that's the proof that nobody is using it. This wait is what keeps the command from ever changing a volume in use.
3. It recorded the three hosts as gone, the way a host that watched a peer die would.
4. It wrote a new UUID and the label `snap-<first 8 digits of the old UUID>-<old label>`. To pick your own label, add `-L restore-dec22`.

Nothing was replayed or repaired yet: that's for the first mount.

Look again:

```sh
resnap.cetra list
```

```text
UUID                                  DEVICE      SIZE      NODES           LABEL
1f4b2c90-62d4-4c9a-9e71-0a5f3d28c4e6  /dev/dm-3   1024.0G   mounted here    backups
73c1f8a4-1f37-4825-b0c3-7d62e81a59fb  /dev/dm-5   1024.0G   3 dead          snap-9a3d6e51-vmstore
9a3d6e51-3e9b-4f06-8a2d-c4b17e09f6a3  /dev/dm-4   1024.0G   mounted here    vmstore
```

No more duplicates. The copy has a UUID of its own, and its three registrations are marked dead.

## 4. Mount it

```sh
mkdir -p /mnt/restore
mount -t cetrafs /dev/disk/by-label/snap-9a3d6e51-vmstore /mnt/restore
```

The first mount cleans up the copy as it would after every host crashed at once: it replays the journals of the dead registrations and takes back the space they held. It doesn't wait: `pve1` finds its own old registration, marked dead, and takes it back at once. `dmesg` shows it:

```text
node registration: row 0 carries this machine's identity and is recorded dead -- not watching it
```

A host that wasn't in the original cluster, at a DR site for example, takes over one of the dead registrations instead.

## 5. Copy a VM disk back

The copy holds the datastore exactly as it was at the snapshot:

```sh
ls -l /mnt/restore/images/101/
```

To bring back the disk of VM 101 as it was, stop the VM and copy the file over the live one:

```sh
qm stop 101
cp --sparse=always /mnt/restore/images/101/vm-101-disk-0.qcow2 /mnt/pve/vmstore/images/101/
qm start 101
```

Or copy single files out of it to any other place.

## 6. Clean up

```sh
umount /mnt/restore
```

Then remove the snapshot's LUN from the host and delete the snapshot on the array, as your array does it. After the LUN is gone, `multipath -r` again drops the stale device.

## Coming from VMware vSphere

`resnap.cetra` does what ESXi does for a snapshot LUN of a VMFS datastore, and names the copy the same way, `snap-XXXXXXXX-<name>`:

| VMware vSphere | cetrafs |
|---|---|
| `esxcli storage vmfs snapshot list` | `resnap.cetra list` |
| New Datastore wizard, **Assign a new signature** | `resnap.cetra resignature <device>` |
| `esxcli storage vmfs snapshot resignature -l <name>` | `resnap.cetra resignature <device>`, with `-L <label>` to choose the name |

## At a disaster-recovery site

A replica at another site is a copy like this one, so the steps are the same: `resnap.cetra list`, `resnap.cetra resignature`, mount. The hosts there weren't in the original cluster: each one takes over one of the dead registrations when it mounts, and they recover what the old hosts left, as after a crash. Mount the volume on every DR host, then add it to the platform as a datastore.

If your recovery runs from a script that already knows which device is the replica, `--force` skips the 2-minute check. With `--force` nothing protects a volume another host has mounted: name the wrong device and you resignature a live volume under its hosts, which then stop writing to it.

## See also

- [`resnap.cetra`](/docs/reference/resnap/) for every option and exit code.
- [Recover from a node failure](/docs/how-tos/recover-node-failure/) for what the first mount does with the dead registrations.
- [Check and repair a volume](/docs/how-tos/check-and-repair/) if `resnap.cetra` reports a registry row whose checksum fails.
