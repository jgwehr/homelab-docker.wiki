# Hardware
## Installation

## Overview
* Two Seagate IronWolf 8TB NAS (ST8000VNZ04/N004)
* 96GB RAM provides more than enough for the recommended 1GB per 1TB (=8GB)

### Directory Structure
```shell
NAME               ZFS TYPE        LOCATION
my-pool            pool            /mnt/my-pool
    mirror-0       vdev
        sdc        physical
        sdd        physical
    mirror-1       vdev
        sde        physical
        sdf        physical
```

MergerFS is then extended with "/mnt/my-pool":
* from: `/mnt/disk* /mnt/storage ...`
* to: `/mnt/disk*:/mnt/my-pool /mnt/storage ...`

source: https://perfectmediaserver.com/05-advanced/combine-zfs-and-others/#__tabbed_1_1



### Research: Expansion Cards
* https://www.ebay.com/str/theartofserver
* https://www.youtube.com/watch?v=hTbKzQZk21w&list=PL28eVGz5vFQ8lmttOxL17QwJ3KJp05wi6
* https://www.reddit.com/r/DataHoarder/comments/v08ev1/sata_vs_sas_pros_and_cons_or_advice/
* [Power consumption testing Broadcom LSI HBA SAS controllers Part 1 | All internal 8i SAS lane HBA ](https://www.youtube.com/watch?v=tQOI2pUUVDE)

# Software
## ZFS

https://github.com/jgwehr/homelab-docker/wiki/Draft%253A-ZFS-Commands

### Research
* https://arstechnica.com/information-technology/2014/02/ars-walkthrough-using-the-zfs-next-gen-filesystem-on-linux/
* https://jrs-s.net/2018/08/17/zfs-tuning-cheat-sheet/
* https://virtualize.link/Other/zfs/
* https://discourse.practicalzfs.com/
* [ZFS Memory Usage on Proxmox](https://pve.proxmox.com/wiki/ZFS_on_Linux#sysadmin_zfs_limit_memory_usage)
* [ZFS Guide for starters and advanced users. Concepts, pool config, tuning, troubleshooting](https://forum.level1techs.com/t/zfs-guide-for-starters-and-advanced-users-concepts-pool-config-tuning-troubleshooting/196035)

## Sanoid

### 1. Install Sanoid

```bash
sudo apt update
sudo apt install sanoid

```

This will install both `sanoid` (the snapshotting engine) and `syncoid` (the tool used if you ever want to replicate those snapshots to another machine or drive).

### 2. Configure Sanoid

Sanoid relies on a single configuration file located at `/etc/sanoid/sanoid.conf`.

By default, this file might not exist or might contain a massive example template. Let's create a clean, optimized configuration tailored to your two-drive mirrored pool. Assuming your ZFS pool is named `mypool`, run:

```bash
sudo nano /etc/sanoid/sanoid.conf

```

Paste the following configuration into the file:

```ini
# Define the backup policy for your datasets
[mypool]
    use_template = production
    recursive = yes

# Define the "production" template rules
[template_production]
    hourly = 24
    daily = 7
    weekly = 4
    monthly = 3
    yearly = 0
    autosnap = yes
    autoprune = yes

```

#### What this configuration means:

* **`[mypool]`**: Tells Sanoid to monitor your primary ZFS pool.
* **`recursive = yes`**: Sanoid will automatically apply these snapshot rules to your main pool *and any datasets you create inside it* (e.g., `mypool/images`, `mypool/nextcloud`).
* **Retention Policy**: You will always have the last 24 hours of hourly snapshots, the last 7 days of daily ones, 4 weeks of weekly ones, and 3 months of monthly ones. As new snapshots are taken, Sanoid will automatically prune (delete) the oldest ones to save space.

### 3. Validate Your Configuration

Before turning on automation, verify that Sanoid can see your pool and that your syntax is correct by forcing a manual run:

```bash
sudo sanoid --take-snapshots --verbose

```

If it runs without errors, check your ZFS snapshots to see them natively in the system:

```bash
zfs list -t snapshot

```

You should see your first batch of snapshots named something like `mypool@syn_hourly_...`.

### 4. Automate Sanoid with Systemd

When you install Sanoid on Ubuntu, the package automatically sets up a systemd timer to handle the scheduling for you. You just need to make sure it's enabled and running.

Run the following commands:

```bash
# Enable and start the hourly snapshot timer
sudo systemctl enable --now sanoid.timer

```

#### Verify it's scheduled:

To confirm that Ubuntu is executing Sanoid regularly, check the status of your systemd timers:

```bash
systemctl list-timers | grep sanoid

```

You should see `sanoid.timer` listed, showing when it last ran and exactly how many minutes are left until the next hourly execution.


# Decisions
https://github.com/jgwehr/homelab-docker/issues/104
### ZFS
#### ZFS Mirror vDev
ZFS offers a variety of "RAID" options. Jim Salter is a prolific ZFS advocate; he recommends **Mirror vdevs** ([src](https://jrs-s.net/2015/02/06/zfs-you-should-use-mirror-vdevs-not-raidz/)). This recommendation has not been updated (as of 2025-05-19) for RAIDZ Expansion introduced in [zfs-2.3.0 ](https://github.com/openzfs/zfs/releases/tag/zfs-2.3.0) - which may change _some_ of the decision factors. 

> don’t be greedy. 50% storage efficiency is plenty.
for a given number of disks, a pool of mirrors will significantly outperform a RAIDZ stripe.
a degraded pool of mirrors will severely outperform a degraded RAIDZ stripe.
a degraded pool of mirrors will rebuild tremendously faster than a degraded RAIDZ stripe.
a pool of mirrors is easier to manage, maintain, live with, and upgrade than a RAIDZ stripe.
BACK. UP. YOUR POOL. REGULARLY. TAKE THIS SERIOUSLY.
TL;DR to the TL;DR – unless you are really freaking sure you know what you’re doing… use mirrors. (And if you are really, really sure what you’re doing, you’ll probably change your mind after a few years and wish you’d done it this way to begin with.)

> Mirrors are probably the easiest, fastest and most flexible to work with in ZFS. You can add and remove mirrors to the pool and expansion is really easy by just plugging in two new drives. With only 50% storage efficiency, it’s always a hard sell. But the alternatives aren’t without compromises either. No one can escape the magic triangle
https://forum.level1techs.com/t/zfs-guide-for-starters-and-advanced-users-concepts-pool-config-tuning-troubleshooting/196035

https://www.youtube.com/watch?v=kriWtQAfDIQ

#### No SLOG  (discrete `LOG` vdev device)
Database storage is **not** the primary use for this storage.

Pro:
> Offloading ZIL writes to a separate LOG vdev means less contention for IOPS on primary storage, thereby increasing performance for all reads and writes to some degree.

Con:
> https://www.reddit.com/r/zfs/comments/lge2xo/how_to_size_the_slog_and_l2arc_where_would_you/
SLOG is you deciding that your sync writes are so important they can't be lost. Your post explicitly states this is not your use case, so SLOG is pointless for you. Your application probably isn't even doing sync writes, but if it is... just defeat it w/ sync=disabled

#### LZ4 Compression

#### ZFS `recordsize`

> If you’re only reading and writing in fairly large chunks – for example, a collection of 5-8MB JPEG images from a camera, or 100GB movie files, either of which will not be read or written random access – you’ll want to set recordsize=1M
https://jrs-s.net/2018/08/17/zfs-tuning-cheat-sheet/

#### Disable atime
File access time is irrelevant for my use case.

#### ZFS `ashift`

> We strongly recommend even disks that really do use 512 byte sectors should be set ashift=12 or even ashift=13 for future-proofing.

> You can split a 1MB file into 256 pieces or use a large 1M box . Your HDD loves the large ones. But reading and writing the whole MB just to change a bit somewhere in the middle is far from efficient. It’s always a trade-off.
https://forum.level1techs.com/t/zfs-guide-for-starters-and-advanced-users-concepts-pool-config-tuning-troubleshooting/196035

#### To L2ARC or Not?
> The L2ARC needs system RAM to index it—which means that L2ARC comes at the expense of ARC. Since ARC is an order of magnitude or so faster than L2ARC and uses a much better caching algorithm, you need a rather large and hot working set for L2ARC to become worth having.
https://klarasystems.com/articles/openzfs-all-about-l2arc/

> Persistent L2ARC’s performance is excellent and is more or less exactly the same as Bcache. You probably won’t get the same write speeds even with a dedicated SLOG, but you get cache compression and in general a smarter cache and you don’t need to lie to ZFS about the layers which is far safer. Your entire array won’t die by the SSD dying either.
I think the tests show that it’s far better to use L2ARC in this case as ZFS will be on bare metal like it’s designed to be without a underlying filesystem layer beneath it.
https://forum.level1techs.com/t/a-bcached-zfs-pool-weekend-project-what-how-and-benches/173141/2

> It’s usually a no-brainer to use L2ARC because you can cache so much more data. And you don’t need expensive enterprise stuff or redundancy because it just stores copies of stuff already present on (redundant) data vdevs.
L2ARC is probably the highest priority when deciding on what vdev to add to the pool, because caching and accelerating reads is generally desired by most people.
You will find many old guides around ZFS and L2ARC on the internet. Most don’t like L2ARC, but these were often written when L2ARC was some fancy expensive PCIe Accelerator card or very expensive 1st gen 100GB SATA. Just going for more memory was the better deal. This changed with cheap consumer NVMe being sold in supermarkets and gas stations.
You can add or remove a CACHE at any time.
https://forum.level1techs.com/t/zfs-guide-for-starters-and-advanced-users-concepts-pool-config-tuning-troubleshooting/196035

- https://wiki.archlinux.org/title/Bcache#Situation:_4_hard_drives_and_1_read_cache_SSD
- https://www.reddit.com/r/btrfs/comments/ycnocw/recommended_solution_for_caching/
- https://community.bigbeartechworld.com/t/setting-up-ssd-caching-with-bcache-in-linux-a-complete-guide/2645
- https://www.truenas.com/docs/references/l2arc/
- https://blog.programster.org/zfs-add-l2arc

### Other
#### No bcache
My resources showed that L2ARC would be more performant than bcache.

- https://forum.level1techs.com/t/a-bcached-zfs-pool-weekend-project-what-how-and-benches/173141/2
- https://community.bigbeartechworld.com/t/setting-up-ssd-caching-with-bcache-in-linux-a-complete-guide/2645
- https://www.reddit.com/r/btrfs/comments/ycnocw/recommended_solution_for_caching
- https://wiki.archlinux.org/title/Bcache#Situation:_4_hard_drives_and_1_read_cache_SSD

#### ZFS instead of BTRFS
Various recommendations, from both Perfect Media Server ([src](https://perfectmediaserver.com/02-tech-stack/zfs/)) and its Discord unanimously recommend ZFS as the only trusted option for critical data. 

* https://wiki.selfhosted.show/tools/snapraid-btrfs/
* https://www.maketecheasier.com/the-beginners-guide-to-btrfs/
* https://wiki.archlinux.org/title/Btrfs