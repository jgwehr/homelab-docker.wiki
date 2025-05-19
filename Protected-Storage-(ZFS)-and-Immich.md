# Hardware
## Overview

## Installation

# Software
## ZFS


# Decisions
https://github.com/jgwehr/homelab-docker/issues/104

#### ZFS Mirror vDev
ZFS offers a variety of "RAID" options. Jim Salter is a prolific ZFS advocate; he recommends **Mirror vdevs** ([src](https://jrs-s.net/2015/02/06/zfs-you-should-use-mirror-vdevs-not-raidz/)). This recommendation has not been updated (as of 2025-05-19) for RAIDZ Expansion introduced in [zfs-2.3.0 ](https://github.com/openzfs/zfs/releases/tag/zfs-2.3.0) - which may change _some_ of the decision factors. 

> don’t be greedy. 50% storage efficiency is plenty.
for a given number of disks, a pool of mirrors will significantly outperform a RAIDZ stripe.
a degraded pool of mirrors will severely outperform a degraded RAIDZ stripe.
a degraded pool of mirrors will rebuild tremendously faster than a degraded RAIDZ stripe.
a pool of mirrors is easier to manage, maintain, live with, and upgrade than a RAIDZ stripe.
BACK. UP. YOUR POOL. REGULARLY. TAKE THIS SERIOUSLY.
TL;DR to the TL;DR – unless you are really freaking sure you know what you’re doing… use mirrors. (And if you are really, really sure what you’re doing, you’ll probably change your mind after a few years and wish you’d done it this way to begin with.)