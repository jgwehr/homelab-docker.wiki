## Add new User and Group for the Automatic Ripping Machine
1. `groupadd ripping` I've changed the default (ARM) to avoid ambiguity. "ARM" has it's own meaning in the server/self-hosted space.
1. `useradd -m ripper -g ripping`
1. `passwd arm`
1. `usermod -aG cdrom,video arm` Add this user  to various groups