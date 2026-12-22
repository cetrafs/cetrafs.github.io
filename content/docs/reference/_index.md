---
weight: 500
title: "Reference"
description: "Exact, complete technical facts: tools, mount options, procfs, module parameters, limits, the on-disk format, and error meanings."
toc: false
---

Reference pages describe what cetrafs *is* and *does*, completely and without opinion. Look things up here while you work. For guidance on *what to do*, see the [how-to guides](/docs/how-tos/); for *why*, see [Concepts](/docs/concepts/).

The volume tools share one exit-code convention:

| Exit | `mkfs.cetra` | `fsck.cetra` | `defrag.cetra` | `growfs.cetra` | `label.cetra` | [`resnap.cetra`](/docs/reference/resnap/) |
|---|---|---|---|---|---|---|
| `0` | Success | Clean | Done | Grown (or dry run completed) | Label printed or changed | Listed or resignatured |
| `1` | Couldn't create | Problems found | Failed | Couldn't grow | No cetrafs volume, or the change failed | No cetrafs volume that verifies, or a write failed |
| `2` | Bad invocation | Bad invocation | Bad invocation | Bad invocation | Bad invocation, or an invalid label | Bad invocation |
| `3` | Device inaccessible, or mounted locally or by a live peer | Couldn't examine the device | n/a | Device inaccessible, or mounted locally or by a live peer | Device inaccessible, mounted, or held by a repair or grow | Device inaccessible, mounted, used by a live peer, or held by a repair or grow |

[`caw-probe.cetra`](/docs/reference/caw-probe/) answers a question instead: `0` if every device offers atomic COMPARE AND WRITE, `1` if one doesn't, `2` if the probe couldn't decide.

Every tool has a man page, installed with the `cetrafs-tools` package: `man mkfs.cetra`, `man label.cetra` and so on.
