# Jellyfin
* Official Install documentation: https://jellyfin.org/docs/general/administration/installing.html
* https://cyberhost.uk/how-to-self-host-jellyfin/
* Linux Server documentation. Note, for some reason, the configuration for Jellyfin is VERY different from the official image: https://github.com/linuxserver/docker-jellyfin
* Solid example with traefik and many other services (*arr): https://github.com/subdavis/selfhosted/blob/2c958f18ad4a58586fec64c2821dff1b41bab284/docker-compose.yml
* Good explanation of variables: https://www.reddit.com/r/jellyfin/comments/erccwn/jellyfin_on_docker_for_dummies/
* Raspberry Pi optimization: https://www.reddit.com/r/jellyfin/comments/ei6ew6/rpi4_hardware_acceleration_guide/
* For some nefarious reason, the container will create its new cache and config folders as `root` even when `user: UID:GID` is passed as an environment variable. So until I can figure that out, the remedy is to CHOWN both `~/server/cache/jellyfin` and `~/server/config/jellyfin` to the docker UID:GID

## Hardware Acceleration
* https://github.com/Intel-Media-SDK/MediaSDK#media-sdk-support-matrix
* https://github.com/oneapi-src/oneVPL

#Radarr & Sonaar
- Configuration: https://chanfrv.github.io/mediaserver/mediaserver.html