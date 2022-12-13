# New Drive
## Bad blocks

### Initial Setup
`git clone https://github.com/Spearfoot/disk-burnin-and-testing`

### Each drive
1. `ls -la /dev/disk/by-id`
1. Dry Run: `./disk-burnin-sh /dev/<disk mount>`
1. WARNING: Disk erasure: `./disk-burnin-sh -f -o ~Documents/burn-logs /dev/<disk mount>`


## Installation
1. Physically install the drive
1. CLI instructions via [perfectmediaserver](https://perfectmediaserver.com/installation/manual-install-ubuntu/#identifying-drives). **However**, when I did this things broke. I had better luck through the Ubuntu GUI - obviously that's not always possible or ideal. Problem for another day.

## Mounting
1. `ls -la /dev/disk/by-id` to get the disk's proper name
1. `mkdir /mnt/disk<number>` choose your own name, but it needs to be unique
1. `mount /dev/disk/by-id/<diskname> /mnt/disk<number>` include the "part1"
1. The drive should now be found via `ls /mnt/disk<number>`
1. Confirm with `df -h`

## Prep for MergerFS and SnapRAID
via PMS:
> We recommended /mnt/diskN because it makes the fstab entry for MergerFS simpler

1. `mkdir /mnt/parity1` # adjust this command based on your parity setup
1. `mkdir /mnt/storage` # this will be the main mergerfs mountpoint

## fstab







