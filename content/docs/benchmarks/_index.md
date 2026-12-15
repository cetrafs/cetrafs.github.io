---
weight: 450
title: "Benchmarks"
description: "cetrafs measured against other shared-disk filesystems on real clusters. Each page is one dated set of measurements; the newest is first."
toc: false
---

Each page here is one set of measurements, dated, with the cetrafs version, the hardware and the exact commands. A page is not updated after it's published: newer measurements get a new page, so you can always see what was measured when.

Everything here comes from the two benchmarks in the cetrafs source tree, [`bench/vm` and `bench/cluster`](/docs/how-tos/benchmark-cluster/). You can run them on your own cluster and compare.

For why some operations are fast and others slow on cetrafs, see the [performance model](/docs/concepts/performance/).

<!-- Dated pages: weight is minus the date (weight: -20261214), so the newest sorts first. -->
