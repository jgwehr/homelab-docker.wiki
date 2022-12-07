
## Stage configuration files
copy files from staticconfig/homepage to /srv/docker/config/homepage

## Homepage configuration
1. Modify `/srv/docker/config/homepagedocker.yaml`. Match `port:` to .env's PORT_SOCKY_PROXY

## Widget Configuration
1. Create a **Jellyfin API Key** in the Jellyfin app/container. Paste this in your .env file: `HOMEPAGE_API_JELLYFIN`
1. Create a **Jellyseerr API Key** in the Jellyseerr app/container. Paste this in your .env file: `HOMEPAGE_API_JELLYSEERR`
