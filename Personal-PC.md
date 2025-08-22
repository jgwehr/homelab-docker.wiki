# CachyOS - Install
* BTRFS
* Unsecure Boot
* Limine; https://github.com/diegons490/cachyos-limine-theme
* timeshift install timeshift-autosnap to create a snapshot automatically every time you update.

1. Rank Mirrors
1. System update
1. Install Gaming Packages


# CachyOS - Solving Errors

1. Boot in a CachyOS live environment. I used a CachyOS install flash drive.
1. Ran the `cachy-chroot` command and mounted /root and /boot.
1. run `refind-install` to fix refind
1. run `pacman -Qqu | pacman -S` - to reinstall everything.
src: https://www.reddit.com/r/cachyos/comments/1mrf39o/tonight_i_became_a_cachyos_user_for_life/