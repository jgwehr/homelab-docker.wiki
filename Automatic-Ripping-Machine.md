## Add new User and Group for the Automatic Ripping Machine
1. Create a new Group: `groupadd ripping` _I've changed the default (ARM) to avoid ambiguity. "ARM" has it's own meaning in the server/self-hosted space._
1. Create a new User: `useradd -m ripper -g ripping`
1. `passwd arm` You're then prompted to set a password. _For random, try `openssl rand -base64 32`_
1.  Add this user to system-level groups: `usermod -aG cdrom,video,render ripper`

## Add mnt folders
```batch
for dev in /dev/sr?; do
    sudo mkdir -p "/mnt$dev"
done
sudo chown arm:arm /mnt/dev/sr*
```
1. This script is effectively creating a "/mnt/dev/sr0", "/mnt/dev/sr0" directory for each device you have. You can replicate this manually:
   1. `ls /dev/sr?`. In my case this returns only sr0
   1. `mkdir -p "/mnt/dev/sr0"`
1. `sudo chown ripper:ripping /mnt/dev/sr*`

## Setup configuration
1. Get the user id and group ids for the new user: `id ripper`
1. Replace variables in .env with these values:
   1. `RIPPING_UID` = uid(ripper)
   1. `RIPPING_GID` = gid(ripping)
1. Correct mnt volumes
1. Provide the `--cputset-cpus`. Reserve at least one core for the rest of things. To learn how many you have, `cat /proc/cpuinfo`

## Start up 
> You will then need to visit http://WEBSERVER_IP:PORT/setup This will create the db file and folders, it will also create an admin account and password. An admin account is required to view rips and settings. A default one has been created for you.

> Username: admin

> Password: password

## Configuring Notifications and APIs
While there is a way to provide these as files, I found it way easier to just use the in-app settings function.

### Configure Notifications
1. Click **Arm Settings**
1. Click **Apprise config**
1. Configure your apps as needed

### Configure ARM
1. Click **Arm Settings**
1. Click **Ripper Settings**
1. Get an API Key for http://omdbapi.com/. Provide that for: `OMDB_API_KEY`
1. Get an API Key for https://www.themoviedb.org/. Provide that for: `TMDB_API_KEY`
1. Put this in the `APPRISE` key: `/etc/arm/config/apprise.yaml`
1. I've had issues with a DVD being transcoded twice. Set `MAX_CONURRENT_TRANSCODES` to 1
1. If you're not having ripping issues, change `LOGLEVEL` to WARNING or ERROR



