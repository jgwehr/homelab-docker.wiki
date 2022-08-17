# qBittorrent
https://trash-guides.info/Downloaders/qBittorrent/Basic-Setup/
## Downloads
1. Set Options > Advanced > Network Interface to "proton0" ?
1. Delete the .torrent file after it has been added to qBittorrent.\
1. Enable Pre-allocated space
1. Set "Default Torrent Management Mode" = Automatic
1. Set "Default Save Path" = `/data/downloads`
1. Save

## Connections
1. Peer connection to TCP
1. NEED TO FIGURE OUT: how to get protonvpn port? automatic would be incredible

## BitTorrent
1. Configure Seeding Limits as desired, but ensure "then" = "Pause". See below:
>In qB, set it to pause/stop when share ratio is met. In Sonarr/Radarr, enable Complete Download Handler and Failed Download Handler and enable Remove on both. That way, when torrents are done they'll pause and then Sonarr/Radarr will remove them after they've imported.

## Advanced
1. Network Interface = "wg0". This should be the wireguard profile you set up.

## Sanity
An awesome resource to reassure your VPN is working: http://torguard.net/checkmytorrentipaddress.php


# Radarr
* **Create a username and password**: Settings --> General --> Security --> Authentication --> Choose Forms --> Set Username and Password--> Save changes.

## Add Download Client
1. Setting --> Download clients --> Add download clients (+) --> Choose qBittorrent from options
1. Add name
1. Port use default, or align to your settings in .env `PORT_TORRENT_UI`
1. Username and Password (default is admin/adminadmin)
1. Test --> If test is successful, save.

## Media Management
* Set to Rename Movies: `{Movie TitleThe} ({Release Year}) {Quality Title} {MediaInfo Simple}
* Add Root Folder of `/data`


# Sonarr
* **Create a username and password**: Settings --> General --> Security --> Authentication --> Choose Forms --> Set Username and Password--> Save changes.

## Add Download Client
1. Setting --> Download clients --> Add download clients (+) --> Choose qBittorrent from options
1. Add name
1. Port use default, or align to your settings in .env `PORT_TORRENT_UI`
1. Username and Password (default is admin/adminadmin)
1. Test --> If test is successful, save.

## Media Management
* Set to Rename Movies: `{Movie TitleThe} ({Release Year}) {Quality Title} {MediaInfo Simple}
* Add Root Folder of `/data`

# Prowlarr
## Add Indexers
## Add Application: "Radarr"
* Sync Level = "Add and Remove Only"
* Prowlarr Server = use default, or align to your settings in .env `PORT_PROWLARR_UI`
* API Key = get this from **Radarr**> Settings > General
## Add Application: "Sonarr"
* Sync Level = "Add and Remove Only"
* Prowlarr Server = use default, or align to your settings in .env `PORT_PROWLARR_UI`
* API Key = get this from **Sonaarr**> Settings > General

# JellySeer
1. Access the app at `localhost:${PORT_HTPC_REQUESTS}`
1. Provide the url, `localhost:${PORT_HTPC_HTTP}`
1. Provide the admin/password. Email appears to be "decide right now" as jellyfin doesn't have this.
1. Add Radarr.  
   1. 