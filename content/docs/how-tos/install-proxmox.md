---
weight: 306
title: "Install cetrafs on Proxmox VE"
linkTitle: "Install on Proxmox VE"
description: "Quick install of the cetrafs packages, the pve-storage-cetrafs storage plugin and its web UI integration from the cetrafs apt repository, on every node of a Proxmox VE cluster."
toc: true
---

A Proxmox VE node needs these packages, all in the [cetrafs apt repository](https://cetrafs.com/apt-registry/):

| Package | Contents |
|---|---|
| `cetrafs-dkms` | The kernel module, built by DKMS for each kernel. |
| `cetrafs-tools` | `mkfs.cetra`, `fsck.cetra`, `defrag.cetra`, `growfs.cetra`, `label.cetra`, `resnap.cetra` (from the release after 0.11.1) and `caw-probe.cetra`. |
| `pve-storage-cetrafs` | The Proxmox VE storage plugin: adds a `cetrafs` storage type. |
| `pve-storage-cetrafs-ui` | Optional: the `cetrafs` storage type in the web UI, under **Datacenter → Storage → Add → CetraFS**. Needs Proxmox VE 9. |

The repository is run by the cetrafs project at `cetrafs.com`, signed with the cetrafs key, and rebuilt from the [cetrafs]({{< param repoURL >}}/releases) and [cetrafs-proxmox]({{< param pluginRepoURL >}}/releases) GitHub releases each time one is published. Every released version stays in it, so you can install an older one to roll back.

The [storage plugin](/docs/how-tos/proxmox-plugin/) is optional but recommended. Without it, you mount the volume yourself and register it as directory storage, as in the [Proxmox datastore tutorial](/docs/tutorials/proxmox-datastore/).

The web UI package is optional too. Without it the storage works the same, but you manage it with `pvesm`, and the web UI lists it with type "Unknown". The commands below install it; to leave it out, drop `pve-storage-cetrafs-ui` from them. See [the web UI](/docs/how-tos/proxmox-plugin/#the-web-ui) for how it works.

## Install on every node

{{< callout type="warning" title="Every node, not just one" >}}
cetrafs and the plugin must be installed on **every** node of the cluster before you add a `cetrafs` storage. The storage configuration is shared by the whole cluster, and a node without the plugin can't use, or even parse, a `cetrafs` entry. A node without the module can't mount the volume.
{{< /callout >}}

### 1. Add the repository and install, on one node

As root, on any one node:

```sh
mkdir -p /etc/apt/keyrings
curl -fsSL https://cetrafs.com/apt-registry/cetrafs.asc -o /etc/apt/keyrings/cetrafs.asc
gpg --show-keys /etc/apt/keyrings/cetrafs.asc
```

Before you trust it, check that the fingerprint `gpg` prints, on the line under `pub`, is the cetrafs signing key:

```text
55B345703869995CB9BE8FD738911A78339C4A37
```

Then add the repository and install the packages:

```sh
echo "deb [signed-by=/etc/apt/keyrings/cetrafs.asc] https://cetrafs.com/apt-registry trixie main" \
    > /etc/apt/sources.list.d/cetrafs.list
apt-get update
apt-get install -y proxmox-default-headers          # kernel headers, so DKMS can build the module
apt-get install -y cetrafs-dkms cetrafs-tools pve-storage-cetrafs pve-storage-cetrafs-ui
```

### 2. Do the same on the other nodes

Log in to each of the other nodes and run step 1 there.

Or, since cluster nodes already trust each other's root SSH keys, let the first node do it: it copies the key and the repository entry it has just checked, and installs the packages, on one node after another:

```sh
(
    # every other node of the cluster, as "name address", from corosync.conf
    NODES=$(awk '/^[[:space:]]*name:/ {n=$2} /ring0_addr:/ {print n, $2}' /etc/pve/corosync.conf |
            grep -v "^$(hostname) ")

    echo "$NODES" | while read -r node addr; do
        echo "=== $node ($addr)"
        o="-o HostKeyAlias=$node -o UserKnownHostsFile=/etc/pve/nodes/$node/ssh_known_hosts"
        ssh -n $o root@$addr "mkdir -p /etc/apt/keyrings" &&
        scp -q $o /etc/apt/keyrings/cetrafs.asc root@$addr:/etc/apt/keyrings/ &&
        scp -q $o /etc/apt/sources.list.d/cetrafs.list root@$addr:/etc/apt/sources.list.d/ &&
        ssh -n $o root@$addr "apt-get update &&
            apt-get install -y proxmox-default-headers &&
            apt-get install -y cetrafs-dkms cetrafs-tools pve-storage-cetrafs pve-storage-cetrafs-ui" ||
        echo "*** $node FAILED: run step 1 there by hand"
    done
)
```

Each node's host key is checked against the one the cluster has recorded for it, the way Proxmox's own migrations do. The script reports any node where the install fails.

### Nodes without internet access

Download the packages from the GitHub releases on a machine that has access, and copy them to every node:

```sh
VER={{< version >}} PVER={{< plugin-version >}}
URL={{< param repoURL >}}/releases/download/$VER
curl -fsSL --remote-name-all $URL/cetrafs-dkms_${VER}_all.deb $URL/cetrafs-tools_${VER}_amd64.deb
URL={{< param pluginRepoURL >}}/releases/download/$PVER
curl -fsSL --remote-name-all $URL/pve-storage-cetrafs_${PVER}_all.deb $URL/pve-storage-cetrafs-ui_${PVER}_all.deb
```

Then, on each node, in the directory holding them:

```sh
apt-get install -y proxmox-default-headers
apt-get install -y ./cetrafs-dkms_*_all.deb ./cetrafs-tools_*_amd64.deb \
                   ./pve-storage-cetrafs_*_all.deb ./pve-storage-cetrafs-ui_*_all.deb
```

### About the packages

`proxmox-default-headers` follows the default Proxmox kernel series, so the headers for each new kernel arrive with the kernel and DKMS rebuilds the module automatically. If a node runs a kernel other than the default one, install its headers too: `apt-get install -y proxmox-headers-$(uname -r)`.

DKMS builds cetrafs only for kernels 7.0 to 7.3. Pin the kernel on each node (`proxmox-boot-tool kernel pin <version>`), and move the pin only once `dkms status cetrafs` lists the module as installed for the new kernel. A node that boots a kernel without the module can't mount the volume.

If Secure Boot is enabled on a node, enroll the DKMS signing key there once, or the kernel refuses the module with `Key was rejected by service`. See [Load the module with Secure Boot](/docs/how-tos/secure-boot/).

Installing the plugin restarts the Proxmox API services (`pvedaemon`, `pveproxy`, `pvestatd`, `pvescheduler`) so they load it. Running guests are not affected.

`pve-storage-cetrafs-ui` must be the same version as `pve-storage-cetrafs`. After installing or upgrading it, reload the Proxmox web UI in your browser (Ctrl+F5) to see the CetraFS storage type.

## Verify

From any node, check every node of the cluster, this one included. Each node prints one line:

```sh
awk '/^[[:space:]]*name:/ {n=$2} /ring0_addr:/ {print n, $2}' /etc/pve/corosync.conf |
while read -r node addr; do
    printf '%-12s ' "$node"
    ssh -n -o HostKeyAlias=$node -o UserKnownHostsFile=/etc/pve/nodes/$node/ssh_known_hosts \
        root@$addr '
            for p in cetrafs-dkms cetrafs-tools pve-storage-cetrafs pve-storage-cetrafs-ui; do
                s=$(dpkg-query -W -f="\${db:Status-Abbrev}\${Version}" $p 2>/dev/null)
                case "$s" in
                    ii*) printf "%s=%s " $p "${s#ii }" ;;
                    *)   printf "%s=MISSING " $p ;;
                esac
            done
            if dkms status cetrafs -k "$(uname -r)" 2>/dev/null | grep -q installed
            then echo "module=built"
            else echo "module=NOT-BUILT"
            fi' ||
    echo "UNREACHABLE"
done
```

A healthy cluster looks like this, with the same versions on every node:

```text
pve1         cetrafs-dkms={{< version >}} cetrafs-tools={{< version >}} pve-storage-cetrafs={{< plugin-version >}} pve-storage-cetrafs-ui={{< plugin-version >}} module=built
pve2         cetrafs-dkms={{< version >}} cetrafs-tools={{< version >}} pve-storage-cetrafs={{< plugin-version >}} pve-storage-cetrafs-ui={{< plugin-version >}} module=built
pve3         cetrafs-dkms={{< version >}} cetrafs-tools={{< version >}} pve-storage-cetrafs={{< plugin-version >}} pve-storage-cetrafs-ui={{< plugin-version >}} module=built
```

`MISSING` means that package isn't installed on the node. That is expected for `pve-storage-cetrafs-ui` if you chose not to install it. `module=NOT-BUILT` means DKMS has no module for the kernel the node is running: install that kernel's headers (`apt-get install -y proxmox-headers-$(uname -r)`) and check `dkms status cetrafs` there.

`module=built` only means DKMS built it. If `modprobe cetrafs` then fails with `Key was rejected by service`, the node has Secure Boot enabled and the DKMS key isn't enrolled: see [Load the module with Secure Boot](/docs/how-tos/secure-boot/).

## Upgrade

{{< callout type="warning" title="Read the release notes first" >}}
If the on-disk format version changed, as it did from 0.9.x to 0.10, the new module can't mount the old volume: you have to [move the data and reformat](/docs/how-tos/upgrade-reformat/) instead.
{{< /callout >}}

With the repository in place, a routine `apt full-upgrade` also upgrades cetrafs and the plugin. To choose when that happens, hold the packages on every node:

```sh
apt-mark hold cetrafs-dkms cetrafs-tools pve-storage-cetrafs pve-storage-cetrafs-ui
```

When you decide to upgrade, on each node:

```sh
apt-mark unhold cetrafs-dkms cetrafs-tools pve-storage-cetrafs pve-storage-cetrafs-ui
apt-get update
apt-get install -y cetrafs-dkms cetrafs-tools pve-storage-cetrafs pve-storage-cetrafs-ui
apt-mark hold cetrafs-dkms cetrafs-tools pve-storage-cetrafs pve-storage-cetrafs-ui
```

Keep `cetrafs-dkms` and `cetrafs-tools` at the same version, and `pve-storage-cetrafs` and `pve-storage-cetrafs-ui` likewise. Installing them together, as above, does that.

Within one format version, nodes can be upgraded one at a time. A new `cetrafs-dkms` builds the new module, but a mounted volume keeps running the old one until it is unmounted and the module is reloaded. The simplest way is to migrate the guests away and reboot the node, one node at a time.

To roll back, install a named version: `apt-get install cetrafs-dkms=<version> cetrafs-tools=<version>`. `apt list -a cetrafs-tools` lists the versions available.

## Next

- [Check that the LUN supports atomic CAW](/docs/how-tos/check-caw/).
- [Add cetrafs storage with the Proxmox plugin](/docs/how-tos/proxmox-plugin/).
- [Configure VM disks for cetrafs](/docs/how-tos/configure-vm-disks/).
