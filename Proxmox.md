# Installation

Don't add extra disks during the installation, it initialises them in a useless state

## Intel e1000 network dropouts and crashes

Either:
```
vi /etc/network/interfaces

iface nic0 inet manual
    pre-up ethtool -K vmbr0 tx off rx off tso off gso off gro off

iface vmbr0 inet static
    ...
    bridge-ports nic0
    ...
```

OR

`bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/nic-offloading-fix.sh)"`

# Add storage
! Don't add extra disks during the installation, it initialises them in a useless state !
Use `lvremove /dev/<LVM name>` if you've done this.

1. Datacenter > Host > Disks
2. Select drive > Wipe Disk
3. SElect drive > Initialise Disk with GPT
4. LVM > Create: Volume Group

# Create Windows VM with Virtio

Follow [this guide](https://grimt3ch.com/posts/proxmox---virtualize-windows-11-how-to/)
Additional performance improvements [guide](https://pve.proxmox.com/wiki/Windows_2025_guest_best_practices)

1. Download the latest [Windows ISO](https://www.microsoft.com/en-us/software-download/windows11)
2. Download the [latest virtio-win ISO](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/archive-virtio/)
3. Datacenter > Host > local > ISO Images > Upload both ISOs
4. Create VM (the new Proxmox Win11 profiles have pretty good defaults)

### Additional points
* CPU Type: host
* Add additional drive for VirtIO drivers
* SCSI Controller: VirtIO SCSI Single
* Cache: Write back
* Discard: Enabled
* Bus/Device: VirtIO Block
* Memory (MiB): GB * 1024

### Post-install - Install Guest tools
1. VirtIO CD > virtio-win-guest-tools-guest.exe
2. Install all
3. Reboot

## Mouse sync issues
Using SPICE can create a mouse sync issue
While the VM is running:
* Options > Use tablet for pointer > No > Yes

## Clipboard sync
1. Ensure guest tools are installed into Windows 11 VM
2. Set Display to SPICE, clipboard to VNC
3. Can awkwardly copy/paste via the noVNC UI overlay (pasting into it doesn't trigger a sync, typing does)