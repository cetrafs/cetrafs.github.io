---
weight: -20261214
title: "14 December 2026: cetrafs, OCFS2 and GFS2 as a VM datastore"
linkTitle: "14 Dec 2026: VM datastore"
description: "cetrafs 0.11.1, OCFS2 and GFS2 measured on 14 December 2026 as shared storage for VM disks, on three Proxmox VE nodes: an all-flash Fibre Channel array and a small NAS with three 5,400 rpm disks."
toc: true
---

**Measured on 14 December 2026** with cetrafs {{< version >}}, OCFS2 1.8.8 and GFS2 3.6.1.

The question: you have three Proxmox VE hosts and one shared disk array, and you want to keep your VMs' disks on it. All three hosts run VMs at the same time. Which filesystem gets the most out of the array?

## In short

<div class="bench-results">
  <div class="br"><b>28,295</b><span>writes per second when new VMs start writing to their disks, on flash. OCFS2: 5,262. GFS2: 3,053.</span></div>
  <div class="br"><b>12,360</b><span>writes per second filling empty space in VM disks, on flash. OCFS2: 10,219. GFS2: 2,464.</span></div>
  <div class="br"><b>6.7 ms</b><span>99 in 100 requests answered within this time, with 96 busy VMs. GFS2: 8.9 ms. OCFS2: 15.3 ms.</span></div>
</div>

- **New VMs and growing disks** is where the three differ most. VM disks are *thin*: they take space only as the guest writes. Every write into a part of the disk never written before needs the filesystem to find and hand out space, and to agree with the other hosts about it. cetrafs does this without asking the other hosts, so it keeps up.
- **Reading, and rewriting data that's already there**, is close between all three on flash. The array does most of the work there.
- **On the slow NAS**, cetrafs fills disks at 995 writes per second, against 624 for OCFS2 and 563 for GFS2, and new VMs' first writes run at 1,908 per second, against 633 and 1,367.

## How to read the charts

<div class="bench-legend">
  <span class="fs-cetrafs"><i></i>cetrafs {{< version >}}</span>
  <span class="fs-ocfs2"><i></i>OCFS2 1.8.8</span>
  <span class="fs-gfs2"><i></i>GFS2 3.6.1</span>
</div>

- **Writes, reads or operations per second**: how many small requests the VMs got done each second, added up over the three hosts. Longer is better.
- **MiB/s**: how much data moved per second, for big sequential transfers. Longer is better.
- **Wait time, 99 in 100** (the 99th percentile): 99 requests out of 100 were answered within this time; only 1 in 100 waited longer. Long waits are what a user notices as a hiccup. Shorter is better.
- Every test ran **three times**. The bar is the middle result. The thin line across the bar's end runs from the worst run to the best one, and its length tells you how steady the filesystem is:
  - a **short line** means every run gave about the same result: the performance is stable and you can count on it;
  - a **long line** means the results varied a lot from one run to the next: the performance is unstable, and on a bad moment you get the low end, not the bar.

  For example, filling disks on flash, cetrafs ran between 11,267 and 13,136 writes a second, while OCFS2 ran between 3,724 and 10,576. The flash array was also serving other work, so part of a long line can come from the array; see [How fair is it](#how-fair-is-it).

## What was tested

<figure>
<svg class="diagram" viewBox="0 0 760 270" role="img" aria-label="Three Proxmox VE nodes, each with VMs, all connected to one shared array; on the array each filesystem has its own area" xmlns="http://www.w3.org/2000/svg" style="font-family:var(--font-sans);font-size:13px">
  <defs><marker id="bah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="var(--muted)"/></marker></defs>
  <g>
    <rect x="30" y="16" width="200" height="84" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="130" y="44" text-anchor="middle" font-weight="700" fill="var(--text)">Proxmox node 1</text>
    <text x="130" y="68" text-anchor="middle" fill="var(--muted)">4 VMs, each with</text>
    <text x="130" y="86" text-anchor="middle" fill="var(--muted)">its own thin disk</text>
    <rect x="280" y="16" width="200" height="84" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="380" y="44" text-anchor="middle" font-weight="700" fill="var(--text)">Proxmox node 2</text>
    <text x="380" y="68" text-anchor="middle" fill="var(--muted)">4 VMs, each with</text>
    <text x="380" y="86" text-anchor="middle" fill="var(--muted)">its own thin disk</text>
    <rect x="530" y="16" width="200" height="84" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="630" y="44" text-anchor="middle" font-weight="700" fill="var(--text)">Proxmox node 3</text>
    <text x="630" y="68" text-anchor="middle" fill="var(--muted)">4 VMs, each with</text>
    <text x="630" y="86" text-anchor="middle" fill="var(--muted)">its own thin disk</text>
  </g>
  <line x1="130" y1="100" x2="130" y2="166" stroke="var(--muted)" stroke-width="1.5" marker-end="url(#bah)"/>
  <line x1="380" y1="100" x2="380" y2="166" stroke="var(--muted)" stroke-width="1.5" marker-end="url(#bah)"/>
  <line x1="630" y1="100" x2="630" y2="166" stroke="var(--muted)" stroke-width="1.5" marker-end="url(#bah)"/>
  <rect x="250" y="120" width="260" height="22" fill="var(--bg)"/>
  <text x="380" y="136" text-anchor="middle" fill="var(--muted)" font-size="12">all at the same time · Fibre Channel or iSCSI</text>
  <rect x="30" y="170" width="700" height="86" rx="14" fill="var(--brand-fill)"/>
  <text x="380" y="194" text-anchor="middle" fill="#fff" font-weight="700" font-size="14">One shared disk array</text>
  <g font-size="12.5" fill="#fff" font-weight="600">
    <rect x="50" y="206" width="212" height="36" rx="7" fill="var(--fs-cetrafs)" stroke="rgba(255,255,255,.5)"/><text x="156" y="229" text-anchor="middle">cetrafs</text>
    <rect x="274" y="206" width="212" height="36" rx="7" fill="var(--fs-ocfs2)" stroke="rgba(255,255,255,.5)"/><text x="380" y="229" text-anchor="middle">OCFS2</text>
    <rect x="498" y="206" width="212" height="36" rx="7" fill="var(--fs-gfs2)" stroke="rgba(255,255,255,.5)"/><text x="604" y="229" text-anchor="middle">GFS2</text>
  </g>
</svg>
<figcaption>Each filesystem got its own freshly formatted area of the same array, and was tested on its own, with the same hosts, the same VMs and the same tests.</figcaption>
</figure>

Two very different arrays:

| | Fast: all-flash array | Slow: small NAS |
|---|---|---|
| Hosts | 3 × Xeon Gold 5420+, 1 TiB RAM | 3 small desktop-class PCs (Core i7), 16–32 GiB RAM |
| Connection | 32 Gbit Fibre Channel, 4 paths | 1 Gbit Ethernet, iSCSI |
| Disks | enterprise all-flash array | three 5,400 rpm spinning disks |
| Space per filesystem | 682 GiB | 50 GiB |
| Linux kernel | Proxmox VE 7.3.6 | Proxmox VE 7.3.8 |

Each filesystem was set up the way its own documentation recommends for VM disks. cetrafs was formatted with plain `mkfs.cetra` and mounted with `nofilelock`, the setting for a datastore whose VMs live-migrate.

## The tests: a VM disk's life

<figure>
<svg class="diagram" viewBox="0 0 760 118" role="img" aria-label="The test phases in order: create, install, fill, everyday use, random reads, boot" xmlns="http://www.w3.org/2000/svg" style="font-family:var(--font-sans);font-size:12.5px">
  <defs><marker id="bph" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0 0L10 5L0 10z" fill="var(--muted)"/></marker></defs>
  <g text-anchor="middle">
    <rect x="4" y="10" width="110" height="98" rx="10" fill="var(--surface)" stroke="var(--border)"/>
    <text x="59" y="36" font-weight="700" fill="var(--text)" font-size="14">1 · create</text>
    <text x="59" y="62" fill="var(--muted)">make 12 empty</text><text x="59" y="80" fill="var(--muted)">8 GiB disks</text>
    <rect x="133" y="10" width="110" height="98" rx="10" fill="var(--surface)" stroke="var(--border)"/>
    <text x="188" y="36" font-weight="700" fill="var(--text)" font-size="14">2 · install</text>
    <text x="188" y="62" fill="var(--muted)">write the first</text><text x="188" y="80" fill="var(--muted)">1 GiB in order</text>
    <rect x="262" y="10" width="110" height="98" rx="10" fill="var(--surface)" stroke="var(--border)"/>
    <text x="317" y="36" font-weight="700" fill="var(--text)" font-size="14">3 · fill</text>
    <text x="317" y="62" fill="var(--muted)">random writes</text><text x="317" y="80" fill="var(--muted)">into empty space</text>
    <rect x="391" y="10" width="110" height="98" rx="10" fill="var(--surface)" stroke="var(--border)"/>
    <text x="446" y="36" font-weight="700" fill="var(--text)" font-size="14">4 · everyday</text>
    <text x="446" y="62" fill="var(--muted)">70% reads,</text><text x="446" y="80" fill="var(--muted)">30% rewrites</text>
    <rect x="520" y="10" width="110" height="98" rx="10" fill="var(--surface)" stroke="var(--border)"/>
    <text x="575" y="36" font-weight="700" fill="var(--text)" font-size="14">5 · reads</text>
    <text x="575" y="62" fill="var(--muted)">random small</text><text x="575" y="80" fill="var(--muted)">reads only</text>
    <rect x="649" y="10" width="107" height="98" rx="10" fill="var(--surface)" stroke="var(--border)"/>
    <text x="702" y="36" font-weight="700" fill="var(--text)" font-size="14">6 · boot</text>
    <text x="702" y="62" fill="var(--muted)">read the</text><text x="702" y="80" fill="var(--muted)">installed part</text>
  </g>
  <g stroke="var(--muted)" stroke-width="1.5">
    <line x1="116" y1="59" x2="130" y2="59" marker-end="url(#bph)"/><line x1="245" y1="59" x2="259" y2="59" marker-end="url(#bph)"/>
    <line x1="374" y1="59" x2="388" y2="59" marker-end="url(#bph)"/><line x1="503" y1="59" x2="517" y2="59" marker-end="url(#bph)"/>
    <line x1="632" y1="59" x2="646" y2="59" marker-end="url(#bph)"/>
  </g>
</svg>
<figcaption>Four VMs per host, twelve in all, go through these steps together. Install runs until each VM has written its 1 GiB; the other steps run for a minute each. While filling, every VM asks for its writes to be made safe every 32 writes, as a database or a file save does.</figcaption>
</figure>

Three more tests stress the moments that hurt most in real clusters:

- **Many VMs at once**: more and more VMs per host, each asking for a steady 300 small reads and writes a second, like a busy web or database server. A filesystem keeps up as long as it serves all of it and answers 99 in 100 requests within 10 ms.
- **New VMs' first writes**: four brand-new thin disks per host, written at random, as freshly deployed VMs start using them.
- **Clone storm**: every host writes two new 4 GiB disks at the same time, as when you clone a template to several hosts at once.

The VMs' I/O is generated the way Proxmox's qemu issues it with the default `cache=none` setting, so the page cache doesn't flatter any result.

## Fast storage: all-flash array over Fibre Channel

### Growing disks and new VMs

This is where cetrafs is built to be different.

{{< bench-bars run="2026-12-14" chart="fc-fill" >}}

{{< bench-bars run="2026-12-14" chart="fc-first" >}}

{{< bench-bars run="2026-12-14" chart="fc-first-p99" >}}

{{< bench-bars run="2026-12-14" chart="fc-install" >}}

{{< bench-bars run="2026-12-14" chart="fc-clone" >}}

### Many VMs at once

All three served every request at every step. What differs is how long the VMs had to wait.

{{< bench-groups run="2026-12-14" chart="fc-density" >}}

At 32 VMs per host, 96 VMs asking for 28,800 operations a second, cetrafs answered 99 in 100 requests within 7 ms.

### Everyday use and reads

Once the data is on disk, reading it and rewriting it in place is mostly the array's job, and all three are close.

{{< bench-bars run="2026-12-14" chart="fc-steady" >}}

{{< bench-bars run="2026-12-14" chart="fc-randread" >}}

{{< bench-bars run="2026-12-14" chart="fc-boot" >}}

## Slow storage: a small NAS with three 5,400 rpm disks

The same tests on a small NAS with three 5,400 rpm disks, over 1 Gbit Ethernet. A disk like that manages somewhere around 50 to 80 random operations a second, and the NAS's cache can only stretch that so far, so here every filesystem is fighting for very little. The question is how much of it each one leaves to the VMs.

Big sequential transfers (install and boot) stop at about 110 MiB/s for all three: that's the speed of a 1 Gbit network, not of the filesystem, so they aren't shown.

{{< bench-bars run="2026-12-14" chart="nas-fill" >}}

{{< bench-bars run="2026-12-14" chart="nas-first" >}}

{{< bench-bars run="2026-12-14" chart="nas-first-p99" >}}

On OCFS2, 1 in 100 of the new VMs' first writes waited more than 10 seconds.

{{< bench-bars run="2026-12-14" chart="nas-steady" >}}

{{< bench-bars run="2026-12-14" chart="nas-randread" >}}

## How fair is it

- **Same everything.** On each rig, the three filesystems ran on the same hosts, kernel, array and tests. Each was freshly formatted with its own recommended settings for VM disks.
- **Taking turns.** Each test ran three times, and the order of the filesystems changed every time, so none always got the array fresh or tired. On the NAS, GFS2 ran right after the other two, twice.
- **Same safety.** The NAS keeps writes in a cache that a power cut would lose, and OCFS2 doesn't ask it to save that cache by default. So that all three were measured with the same guarantee, the cache was set to write straight through for every filesystem, and emptied between steps so one step's leftovers couldn't slow the next. The flash array has a battery-backed cache and writes through on its own.
- **A busy array.** The flash array is shared with other work. Before every test, one host measured how fast the raw array answered reads. It varied from about 73,000 to 173,000 reads a second. In one of the three runs OCFS2's and GFS2's fill and install were much lower than in the others, and the array was busier than usual for some of those tests. One low run doesn't move the middle of three, and no run was dropped: you can see them all in the range lines.
- **An old-kernel problem with OCFS2.** On the NAS, OCFS2 first ran on kernel 7.0.14 and locked up on all three hosts, three times out of three, needing a reboot each time. The source notes trace it to a deadlock in OCFS2's space allocator, fixed in Linux 7.3.6. Every result on this page is from 7.3.6 or later, where OCFS2 completed every run.

## Run it yourself

Everything on this page can be repeated on your own cluster. The test scripts are in the cetrafs source repository on GitHub:

- [`bench/vm`](https://github.com/cetrafs/cetrafs/tree/main/bench/vm): a VM disk's life (create, install, fill, everyday use, reads, boot).
- [`bench/cluster`](https://github.com/cetrafs/cetrafs/tree/main/bench/cluster): many VMs at once, new VMs' first writes and the clone storm.

Each folder has a README that explains every step. The scripts don't format or mount anything, so they can test any filesystem. You prepare each one on every host, start a `fio` server on every host, and run the script from one machine:

```sh
git clone https://github.com/cetrafs/cetrafs.git
cd cetrafs

# hosts.txt lists the hosts, one per line; each filesystem is mounted
# at the same path on every host
FS="cetrafs=/mnt/vmb-cetrafs ocfs2=/mnt/vmb-ocfs2 gfs2=/mnt/vmb-gfs2"
(cd bench/vm      && ./run.sh -p 3 -H hosts.txt -o out-vm      $FS)
(cd bench/cluster && ./run.sh -p 3 -H hosts.txt -o out-cluster $FS)
```

`-p 3` runs everything three times, taking turns, as on this page. When it finishes, `report.py` in each folder turns the raw results into tables.

- [Benchmark cluster filesystems](/docs/how-tos/benchmark-cluster/) walks through the setup step by step and explains what makes a comparison fair.
- [`docs/benchmark-2026-12-14.md`](https://github.com/cetrafs/cetrafs/blob/main/docs/benchmark-2026-12-14.md) has the complete results of this page, with every value and the exact `mkfs`, mount and `run.sh` commands for both rigs, including the NAS settings.

If you run them, results from other arrays help most: post them in [Discussions](https://github.com/cetrafs/cetrafs/discussions).
