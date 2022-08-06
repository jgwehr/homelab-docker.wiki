# qBittorrent
https://trash-guides.info/Downloaders/qBittorrent/Basic-Setup/
1. Set Options > Advanced > Network Interface to "proton0"
# Radarr
* **Create a username and password**: Settings --> General --> Security --> Authentication --> Choose Forms --> Set Username and Password--> Save changes.


## Add Download Client
1. Setting --> Download clients --> Add download clients (+) --> Choose qBittorrent from options
1. Add name
1. Port use default, or align to your settings in .env `PORT_TORRENT_UI`
1. Username and Password (default is admin/adminadmin
1. Test --> If test is successful, save.
## Media Management
* Set to Rename Movies: `{Movie TitleThe} ({Release Year}) {Quality Title} {MediaInfo Simple}
* Add Root Folder of ....?

# Prowlarr
## Add Indexers
## Add Application: "Radarr"
* Sync Level = "Add and Remove Only"
* Prowlarr Server = use default, or align to your settings in .env `PORT_PROWLARR_UI`
* API Key = get this from **Radarr **> Settings > General