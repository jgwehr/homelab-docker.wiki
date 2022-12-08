
## Stage configuration files
copy files from configtemplates/homepage to /srv/docker/config/homepage

## Homepage configuration
1. Modify `/srv/docker/config/homepagedocker.yaml`. Match `port:` to .env's PORT_SOCKY_PROXY

## Widget Configuration
edit `.env` with relevant API Keys and credentials:  

* HOMEPAGE_JELLYFIN_API=
* HOMEPAGE_JELLYSEERR_API=
* HOMEPAGE_QBITTORENT_USERNAME=
* HOMEPAGE_QBITTORENT_PASSWORD=
* HOMEPAGE_PROWLARR_API=
* HOMEPAGE_RADARR_API=
* HOMEPAGE_SONARR_API=
