# Ubuntu / Bare metal
1. `apt install zfsutils-linux`
1. `whereis zfs`
1. Check installed drives: `ls -lha /dev/disk/by-uuid`
1. Create a mirrored pool `zpool create new-pool mirror -m /mnt/zfs_pool1 -o ashift=12 /dev/disk/by-uuid /dev/disk/by-uuid`
    1. `-m <location>` allows a custom mounting location. The default is "/<poolName>"
    1. Replace "new-pool" with an appropriate pool name.
    1. Replace "by-uuid" with the appropriate drives.
1. Check ZFS Pool status `zpool status`
1. Disable atime `zfs set atime=off new-pool`
1. Check atime `zfs get all new-pool | grep time`
1. Set compression algorithm `zfs set compression=lz4 new-pool`

#### Notes
##### Expansion and naming the Mount Point
Additional drives can be added in pairs via `zpool add new-pool mirror /dev/disk/by-uuid /dev/disk/by-uuid -f`. This suggests, for my needs where the pool will only ever serve **one purpose** (but could be expanded), the mount point sits at the same topological level as `/mnt/storage`. "/mnt/pool" as opposed to "/mnt/pool1". Mounting the individual drives seems unnecessary - the pool is mounted instead.

# File Systems
## ZFS
1. Creating a Filesystem in the pool: `zfs create new-pool/projects`
1. Set compression algorithm `zfs set compression=lz4 new-pool/projects`

> When you create [a pool], you also get one base-level filesystem that all the other filesystems you create will inherit properties (such as compression algorithm to use, etc.) from.
> Usually you group logically similar data into the same filesystem, since that way you can treat all that data the same w.r.t. compression, snapshotting, etc. You can share filesystems to other computers over the network through NFS.
> https://stackoverflow.com/questions/49935413/zfs-filesystem-vs-zfs-pool

## Extending MergerFS
1. `nano /etc/fstab`
1. 

# Snapshotting
1. Create a Snapshot `zfs snapshot -r new-pool/projects@snap1`
1. List Snapshots `zfs list -t snapshot`
1. Rollback `zfs rollback new-pool/projects@snap1`
1. Destroy a snapshot `zfs destroy new-pool/projects@snap1`. Notice this is the SAME command to destroy the pool itself; be aware of typos!!
1. Sending the Snapshot to a backup: `zfs send new-pool/projects@snap2 > ~/projects-snap.zfs`

# Resources
* [Setup a ZFS storage pool - Ubuntu](https://ubuntu.com/tutorials/setup-zfs-storage-pool#1-overview)
* [Ubuntu ZFS Kernel docs](https://wiki.ubuntu.com/Kernel/Reference/ZFS)