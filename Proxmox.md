# Installation

Don't add extra disks during the installation, it initialises them in a useless state


# Add storage
! Don't add extra disks during the installation, it initialises them in a useless state !
Use `lvremove /dev/<LVM name>` if you've done this.

1. Datacenter > Host > Disks
2. Select drive > Wipe Disk
3. SElect drive > Initialise Disk with GPT
4. LVM > Create: Volume Group
