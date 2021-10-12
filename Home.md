Welcome to the homelab-docker wiki!


## Install Steps
### Lay the foundation with Git
1. `sudo apt install git`
1. `git global --global user.name "your name"`
1. `git global --global user.email "youremail@domain.com"`
1. `git clone https://github.com/jgwehr/homelab-docker.git Docker` *Stores the local contents in a directory named `Docker`*

### Install Docker
1. [Instructions](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository) for Ubuntu 20LTS
1. Assign the user to the Docker Group: `sudo usermod -aG docker ${USER}`
1. Start on boot: `sudo systemctl enable docker.service`
1. Start on boot: `sudo systemctl enable containerd.service`

### Install Docker Compose
1. [Instructions](https://docs.docker.com/compose/install/#install-compose-on-linux-systems) for Ubuntu 20LTS

### Prepare File System
1. Create the **Persistent Data and Configuration** directory: `mkdir ~/server`
1. No action (TBD) for **Finalized Media**: `/media/$USER`


### Configure Environment Variables
_These environmental variables will be referred using {} throughout the docker compose file. You do not need to replace them. Their values will be automatically pulled from the environment file that we created / edited above._
1. execute `id` to learn the UID (user ID) and GID (group ID)
1. execute `cd ~ ; pwd` to learn the User Directory
1. modify `/etc/environment`
1. set `PUID=` to the UID value from (1) above
1. set `PGID=` to the GID value from (1) above
1. set the `TZ=` to the [database name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)
1. set `USERDIR=` to the directory value from (2) above

### Create a Docker folder for apps, etc
1. `mkdir ~/docker`
1. These permissions are wide open, and should be reviewed for security
   1. `sudo setfacl -Rdm g:docker:rwx ~/docker`
   1. `sudo chmod -R 775 ~/docker`

### SSL Certs
1. After Caddyfile has ran successfully, a root.crt is created
1. This needs to be copied from  `<CONFIGDIR>/caddy/pki/authorities/local/` into `<CADDYDIR>` (or as described by the Caddyfile)


## Quality of Life

```# /etc/bash_aliases
# Aliases in this file are available to all users
# To install for one user place in ~/.bash_aliases

# Tail last 50 lines of docker logs
alias dtail='docker logs -tf --tail='50' '

# Shorthand, customise docker-compose.yaml location as needed
alias dcp='docker-compose -f ~/docker-compose.yaml '

# Remove unused images (useful after an upgrade)
alias dprune='docker image prune'

# Remove unused images, unused networks *and data* (use with care)
alias dprunesys='docker system prune --all'```