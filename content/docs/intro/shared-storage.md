---
weight: 15
title: "Shared storage for virtualization: every option compared"
linkTitle: "Shared storage compared"
description: "Shared LVM, LVM-thin, ZFS, ZFS over iSCSI, NFS, Ceph, GFS2, OCFS2 and cetrafs for the disks of qemu/KVM virtual machines, in plain words: what each one can do, what it costs you, and which to pick."
aliases: ["/docs/concepts/proxmox-shared-storage/", "/docs/concepts/shared-storage/"]
toc: true
---

Every Linux virtualization platform built on qemu and KVM, from Proxmox VE to libvirt and virt-manager, OpenNebula, oVirt and Incus, can keep VM disks on a long list of storage types, and the list is confusing. This page puts them side by side and explains, in plain words, what each one gives you and what it costs.

## Three ideas you need first

**1. Shared storage is what lets a VM move.** If every host sees the same disks, a VM can move from one host to another while it runs (live migration), and restart on another host if its host dies (HA). If the disks live inside one host, they go down with it.

**2. A VM disk is either a slice of disk or a file.**

<figure>
<svg class="diagram" viewBox="0 0 760 230" role="img" aria-label="Block storage gives each VM a raw slice of the disk; file storage keeps each VM disk as a file, which can be qcow2" xmlns="http://www.w3.org/2000/svg" style="font-family:var(--font-sans);font-size:13px">
  <rect x="10" y="10" width="360" height="210" rx="14" fill="var(--surface)" stroke="var(--border)"/>
  <text x="190" y="38" text-anchor="middle" font-weight="700" fill="var(--text)" font-size="15">Block: a slice of disk</text>
  <text x="190" y="58" text-anchor="middle" fill="var(--muted)" font-size="12">shared LVM, LVM-thin, ZFS, Ceph RBD</text>
  <rect x="34" y="78" width="312" height="44" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
  <rect x="40" y="84" width="92" height="32" rx="6" fill="var(--muted)" opacity=".55"/><text x="86" y="105" text-anchor="middle" fill="#fff" font-size="12">VM 101</text>
  <rect x="138" y="84" width="120" height="32" rx="6" fill="var(--muted)" opacity=".55"/><text x="198" y="105" text-anchor="middle" fill="#fff" font-size="12">VM 102</text>
  <rect x="264" y="84" width="76" height="32" rx="6" fill="var(--muted)" opacity=".55"/><text x="302" y="105" text-anchor="middle" fill="#fff" font-size="12">VM 103</text>
  <text x="190" y="150" text-anchor="middle" fill="var(--text)">The disk is a piece of the device.</text>
  <text x="190" y="170" text-anchor="middle" fill="var(--muted)" font-size="12">Snapshots and clones only if the storage</text>
  <text x="190" y="188" text-anchor="middle" fill="var(--muted)" font-size="12">underneath knows how to make them.</text>
  <rect x="390" y="10" width="360" height="210" rx="14" fill="var(--surface)" stroke="var(--fs-cetrafs)" stroke-width="2"/>
  <text x="570" y="38" text-anchor="middle" font-weight="700" fill="var(--text)" font-size="15">File: one file per disk</text>
  <text x="570" y="58" text-anchor="middle" fill="var(--muted)" font-size="12">cetrafs, NFS, GFS2, OCFS2</text>
  <g font-size="12" fill="#fff" text-anchor="middle">
    <rect x="414" y="80" width="96" height="40" rx="6" fill="var(--fs-cetrafs)"/><text x="462" y="104">101.qcow2</text>
    <rect x="522" y="80" width="96" height="40" rx="6" fill="var(--fs-cetrafs)"/><text x="570" y="104">102.qcow2</text>
    <rect x="630" y="80" width="96" height="40" rx="6" fill="var(--fs-cetrafs)"/><text x="678" y="104">103.qcow2</text>
  </g>
  <text x="570" y="150" text-anchor="middle" fill="var(--text)">The disk is a file, and qemu runs it as qcow2.</text>
  <text x="570" y="170" text-anchor="middle" fill="var(--muted)" font-size="12">Snapshots, clones and thin disks come from qcow2,</text>
  <text x="570" y="188" text-anchor="middle" fill="var(--muted)" font-size="12">on any storage that holds files.</text>
</svg>
<figcaption>Block storage hands each VM a raw piece of the device. File storage keeps each VM disk as a file, and that file can be qcow2.</figcaption>
</figure>

**3. When several hosts share one disk, something has to stop them writing over each other.** Who does that job decides how fragile the setup is.

<figure>
<svg class="diagram" viewBox="0 0 760 236" role="img" aria-label="Three ways hosts coordinate: a server in the middle (NFS), a lock manager over the network (GFS2 and OCFS2), or the shared disk itself (cetrafs)" xmlns="http://www.w3.org/2000/svg" style="font-family:var(--font-sans);font-size:12.5px">
  <defs><marker id="pah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="var(--muted)"/></marker></defs>
  <g>
    <rect x="6" y="6" width="240" height="224" rx="14" fill="var(--surface)" stroke="var(--border)"/>
    <text x="126" y="32" text-anchor="middle" font-weight="700" fill="var(--text)" font-size="14">A server in the middle</text>
    <text x="126" y="50" text-anchor="middle" fill="var(--muted)" font-size="12">NFS</text>
    <rect x="30" y="64" width="54" height="30" rx="6" fill="var(--surface-2)" stroke="var(--border)"/><text x="57" y="84" text-anchor="middle" fill="var(--text)">host</text>
    <rect x="99" y="64" width="54" height="30" rx="6" fill="var(--surface-2)" stroke="var(--border)"/><text x="126" y="84" text-anchor="middle" fill="var(--text)">host</text>
    <rect x="168" y="64" width="54" height="30" rx="6" fill="var(--surface-2)" stroke="var(--border)"/><text x="195" y="84" text-anchor="middle" fill="var(--text)">host</text>
    <line x1="57" y1="94" x2="116" y2="128" stroke="var(--muted)" marker-end="url(#pah)"/><line x1="126" y1="94" x2="126" y2="126" stroke="var(--muted)" marker-end="url(#pah)"/><line x1="195" y1="94" x2="136" y2="128" stroke="var(--muted)" marker-end="url(#pah)"/>
    <rect x="66" y="130" width="120" height="32" rx="6" fill="var(--warn)" opacity=".9"/><text x="126" y="151" text-anchor="middle" fill="#fff" font-weight="700">file server</text>
    <text x="126" y="190" text-anchor="middle" fill="var(--text)">Every write passes</text>
    <text x="126" y="208" text-anchor="middle" fill="var(--text)">through one machine.</text>
  </g>
  <g>
    <rect x="260" y="6" width="240" height="224" rx="14" fill="var(--surface)" stroke="var(--border)"/>
    <text x="380" y="32" text-anchor="middle" font-weight="700" fill="var(--text)" font-size="14">A lock manager on the network</text>
    <text x="380" y="50" text-anchor="middle" fill="var(--muted)" font-size="12">GFS2, OCFS2</text>
    <rect x="284" y="64" width="54" height="30" rx="6" fill="var(--surface-2)" stroke="var(--border)"/><text x="311" y="84" text-anchor="middle" fill="var(--text)">host</text>
    <rect x="353" y="64" width="54" height="30" rx="6" fill="var(--surface-2)" stroke="var(--border)"/><text x="380" y="84" text-anchor="middle" fill="var(--text)">host</text>
    <rect x="422" y="64" width="54" height="30" rx="6" fill="var(--surface-2)" stroke="var(--border)"/><text x="449" y="84" text-anchor="middle" fill="var(--text)">host</text>
    <line x1="338" y1="79" x2="353" y2="79" stroke="var(--danger)" stroke-width="2" stroke-dasharray="3 3"/><line x1="407" y1="79" x2="422" y2="79" stroke="var(--danger)" stroke-width="2" stroke-dasharray="3 3"/>
    <text x="380" y="114" text-anchor="middle" fill="var(--danger)" font-size="11.5">locks over the network (DLM)</text>
    <rect x="290" y="130" width="180" height="32" rx="6" fill="var(--brand-fill)"/><text x="380" y="151" text-anchor="middle" fill="#fff" font-weight="700">shared disk</text>
    <text x="380" y="190" text-anchor="middle" fill="var(--text)">A network hiccup</text>
    <text x="380" y="208" text-anchor="middle" fill="var(--text)">becomes a storage problem.</text>
  </g>
  <g>
    <rect x="514" y="6" width="240" height="224" rx="14" fill="var(--surface)" stroke="var(--fs-cetrafs)" stroke-width="2"/>
    <text x="634" y="32" text-anchor="middle" font-weight="700" fill="var(--text)" font-size="14">The disk itself</text>
    <text x="634" y="50" text-anchor="middle" fill="var(--muted)" font-size="12">cetrafs, like VMFS</text>
    <rect x="538" y="64" width="54" height="30" rx="6" fill="var(--surface-2)" stroke="var(--border)"/><text x="565" y="84" text-anchor="middle" fill="var(--text)">host</text>
    <rect x="607" y="64" width="54" height="30" rx="6" fill="var(--surface-2)" stroke="var(--border)"/><text x="634" y="84" text-anchor="middle" fill="var(--text)">host</text>
    <rect x="676" y="64" width="54" height="30" rx="6" fill="var(--surface-2)" stroke="var(--border)"/><text x="703" y="84" text-anchor="middle" fill="var(--text)">host</text>
    <line x1="565" y1="94" x2="565" y2="128" stroke="var(--muted)" marker-end="url(#pah)"/><line x1="634" y1="94" x2="634" y2="128" stroke="var(--muted)" marker-end="url(#pah)"/><line x1="703" y1="94" x2="703" y2="128" stroke="var(--muted)" marker-end="url(#pah)"/>
    <rect x="544" y="130" width="180" height="32" rx="6" fill="var(--fs-cetrafs)"/><text x="634" y="151" text-anchor="middle" fill="#fff" font-weight="700">shared disk</text>
    <text x="634" y="190" text-anchor="middle" fill="var(--text)">Each host asks the disk directly,</text>
    <text x="634" y="208" text-anchor="middle" fill="var(--text)">with one atomic SCSI command.</text>
  </g>
</svg>
<figcaption>Hosts sharing one disk need a referee. cetrafs uses the disk itself, so there is no extra server and no extra network protocol to fail.</figcaption>
</figure>

## Everything side by side

✅ works well · 🟡 works, with a catch · ❌ no, or painful

<div class="compare-table">

| | **cetrafs** | Shared LVM | LVM-thin | ZFS (local) | ZFS over iSCSI | NFS | Ceph RBD | GFS2 / OCFS2 |
|---|---|---|---|---|---|---|---|---|
| **VMs can move between hosts** | ✅ | ✅ | ❌ one host at a time | 🟡 copies, not shared | ✅ | ✅ | ✅ | ✅ |
| **Uses the SAN you already have** | ✅ iSCSI or FC | ✅ | ❌ | ❌ | 🟡 only a ZFS server | ❌ needs a file server | ❌ needs disks in every host | ✅ |
| **Thin disks** (space used only when written) | ✅ | ❌ full size from day one | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Snapshots** | ✅ qcow2 | 🟡 Proxmox 9.3+, as qcow2 volume chains | ✅ | 🟡 going back to an older one deletes the newer ones | 🟡 going back to an older one deletes the newer ones | ✅ qcow2 | ✅ | ✅ qcow2 |
| **Clones from a template** | ✅ | ❌ full copies | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Disks as qcow2 files** | ✅ | 🟡 inside volumes, on some platforms | ❌ | ❌ | ❌ | ✅ | ❌ | ✅ |
| **Extra things to run** | ✅ nothing | ✅ nothing | ✅ nothing | ✅ nothing | 🟡 root SSH into the storage, or TrueNAS's own plugin | 🟡 a file server | ❌ a storage cluster | ❌ lock manager and fencing |
| **Drives you buy per TB of VMs** | ✅ the array's RAID | ✅ the array's RAID | ✅ | ✅ | ✅ | ✅ | ❌ about 3 TB | ✅ the array's RAID |
| **When a host dies, VMs on the other hosts…** | ✅ keep running | ✅ keep running | ✅ keep running | ✅ keep running | ✅ keep running | ✅ keep running | ✅ keep running | 🟡 freeze until it's fenced |
| **…and its own VMs** | ✅ boot on another host | ✅ boot on another host | ❌ wait for that host to come back | 🟡 boot on another host from the last copy | ✅ boot on another host | ✅ boot on another host | ✅ boot on another host | ✅ boot on another host |
| **Ready to use** | 🟡 a plugin for Proxmox; a shared folder elsewhere | ✅ | ✅ | ✅ | 🟡 Proxmox only | ✅ | ✅ | ❌ you build the cluster stack |

</div>

A dead host's VMs are lost from memory and boot again from their disks on another host; no storage avoids that (only a feature that mirrors a VM's memory to a second host, like VMware Fault Tolerance, does). On every shared option they boot only after your HA manager has fenced the dead host, powered it off, so it can't write to their disks any more.

Read the table by column: every option except cetrafs has at least one ❌ that matters for a cluster of hosts on a SAN.

## Why qcow2 matters

qemu, the program that runs the VMs on every one of these platforms, has its own disk format: **qcow2**. It's a file that behaves like a disk, with features built in:

- **Snapshots**: take as many as you want, and go back to any of them, not just the latest.
- **Clones**: a new VM from a template in seconds, sharing the template's data until it changes.
- **Thin by itself**: the file grows as the VM writes.
- **One file per disk**: you can see it, copy it, move it to other storage and inspect it with ordinary tools.

qcow2 is at home on storage that holds **files**. On block storage like shared LVM, the disk is a raw slice: no snapshots and no clones, unless the storage underneath makes them itself. Platforms have started to bolt qcow2 onto shared LVM to get snapshots back, writing it inside logical volumes, but the disks still take their full size, and every snapshot is one more volume to manage.

cetrafs holds files, on your SAN, shared by every host. That's the combination nothing else on this page gives you without a file server or a lock manager.

## Each option in short

### cetrafs

A cluster filesystem built for one job: VM disks on a shared SAN LUN. Every host mounts the same LUN, and the hosts coordinate through the LUN itself, with the same atomic SCSI command VMware's VMFS uses.

- **Good:** thin qcow2 disks with snapshots and clones, on the SAN you already have. No file server, no lock manager, no storage cluster. Fastest of the cluster filesystems when filling new disks: see [Benchmarks](/docs/benchmarks/2026-12-vm-datastore/).
- **What it asks:** the LUN must support SCSI COMPARE AND WRITE, as arrays with VMware VAAI support do ([check yours](/docs/how-tos/check-caw/)). It's a kernel module from outside the Linux tree. On Proxmox VE a plugin makes it a storage type; on libvirt, OpenNebula and others it's a folder mounted on every host. When a host dies, the others keep working; its own files are taken over once its lease runs out, about 2 minutes, or at once when your HA manager confirms it has powered the host off. The HA manager still has to fence a hung host, as with any storage ([Fencing](/docs/concepts/fencing/)).

### Shared LVM

The usual answer for a SAN: one volume group on the LUN, one logical volume per disk.

- **Good:** simple, available everywhere, as fast as the array.
- **Hurts:** every disk takes its full size from day one, and plain volumes have no snapshots and no linked clones. Some platforms put qcow2 inside the logical volumes to get snapshots back: oVirt does, and Proxmox VE supports it for production since 9.3 ("snapshots as volume chains"). Each snapshot is then a new logical volume holding the changes since the one before, a chain the platform has to manage for you, and the disks stay thick.

### LVM-thin

Thin logical volumes with snapshots, on disks inside one host.

- **Good:** thin, snapshots, fast.
- **Hurts:** it can't be shared. A thin pool keeps a table of which piece of disk belongs to which volume, and only one host at a time can keep that table, even on a SAN LUN every host can see. A VM moves only by copying its whole disk to the other host, and its disks are unreachable when its host is down.

### ZFS (local)

ZFS on the disks inside each host, with a replication job (Proxmox's, or `zfs send` elsewhere) copying the disks to another host on a schedule.

- **Good:** thin, checksums, snapshots, compression. Great for a single host.
- **Hurts:** it isn't shared. After a host dies, its VMs restart from the last copy, and everything written since is lost. Going back to an older snapshot deletes every snapshot taken after it.

### ZFS over iSCSI and the TrueNAS plugin (Proxmox VE)

Proxmox drives a ZFS storage server, creating a volume for each disk and exporting it over iSCSI. The built-in ZFS over iSCSI storage type does it by logging in to the server as root over SSH. TrueNAS's own plugin, installed separately on every node, does it through the TrueNAS API instead, with no SSH, and can also use NVMe/TCP.

- **Good:** shared, thin, snapshots, clones.
- **Hurts:** Proxmox only, and only with a storage server running ZFS: the built-in type with one of the iSCSI targets Proxmox knows, the plugin with TrueNAS 25.10 or later. Not with a typical FC or iSCSI array. Going back to an older snapshot deletes every snapshot taken after it.

### NFS

A file server exports a folder, and every host mounts it.

- **Good:** easy to understand, files and qcow2, snapshots and clones.
- **Hurts:** the file server sits in the path of every write of every VM. If it isn't highly available itself, it's the single point of failure for the whole cluster. And it doesn't use a block SAN directly.

### Ceph RBD

The hosts' own disks become one replicated storage cluster.

- **Good:** shared, thin, snapshots, survives losing a host. The answer when you have no SAN at all.
- **Hurts:** by default it keeps **three copies** of everything, so 30 TB of drives give you 10 TB for VMs. A SAN with RAID needs a fraction of that, and with drive prices where they are, that's the biggest line on the bill. It also wants at least three hosts, a fast dedicated network, and CPU and memory on every host.

### GFS2 and OCFS2

General-purpose cluster filesystems that put files on a shared LUN.

- **Good:** files and qcow2 on the SAN directly, no file server.
- **Hurts:** the hosts coordinate through a lock manager over the network, which depends on a cluster stack (corosync and DLM). When a host hangs, the whole filesystem waits until that host is fenced. Few virtualization platforms set them up for you, so you build and upgrade that stack yourself. Slower than cetrafs at filling new disks: see [Benchmarks](/docs/benchmarks/2026-12-vm-datastore/) and [cetrafs vs GFS2](/docs/concepts/vs-gfs2/).

## Which one should I pick?

- **You have an iSCSI or FC SAN, or a NAS that exports iSCSI:** **cetrafs.** Thin qcow2 disks, snapshots, clones and live migration, on the storage you already paid for, with nothing extra to run.
- **You have no shared storage, at least three hosts, and the money to buy three times the space you need:** Ceph.
- **One host, or VMs that never need to move:** ZFS or LVM-thin on local disks.
- **You can live with thick disks, and want only what your platform ships:** shared LVM, with snapshots as volume chains on Proxmox VE 9.3 and later.

To get started with cetrafs, [check that your LUN supports COMPARE AND WRITE](/docs/how-tos/check-caw/), then:

- **on Proxmox VE:** [install cetrafs and the plugin](/docs/how-tos/install-proxmox/) and [add the storage](/docs/how-tos/proxmox-plugin/). [Build a Proxmox VE shared datastore](/docs/tutorials/proxmox-datastore/) walks through every step by hand;
- **on libvirt, OpenNebula or any other qemu/KVM platform:** [install the packages](/docs/how-tos/install-packages/) on every host, [mount the volume](/docs/how-tos/mount-volume/) at the same path on each, and add that path as shared file storage.
