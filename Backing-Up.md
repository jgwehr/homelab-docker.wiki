# Immich

1. Insert thumbdrive (or other media)
1. `lsblk` to identify the drive
1. Temporary mount the drive: `mount /dev/sdf1 /mnt/usb`
1. The container should be down before backing up the database `docker compose down`
1. [backup and zip the database](https://docs.immich.app/administration/backup-and-restore). Replace <DB_USERNAME> with the database username - usually postgres unless you have changed it.
`sudo docker exec -t immich_postgres pg_dumpall --clean -U postgres | gzip > immich_postgres-20251116.sql.gz`
1. You're now ready to copy the actual files: `rsync -ahl --ignore-existing --progress /mnt/storage/photos/upload/<>/ /mnt/usb/images/`
1. Check file sizes `du -hs /mnt/storage/photos/upload/ && du -hs /mnt/usb/images/
1. Unmount the device umount /mnt/usb/