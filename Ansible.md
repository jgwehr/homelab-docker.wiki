## Setting up SSH
Directions: https://youtu.be/-Q4T9wLsvOQ?list=PLT98CRl2KxKEUHie1m24-wkyHpEsa4Y70
Tips: https://blog.ktz.me/ssh-tips-and-tricks/
1. Creating a new OpenSSH Key for Ansible: `ssh-keygen -t ed25519 -C "ansible"`
1. Set the path: `/home/<user>/.ssh/ansible`
1. Do not create a passphrase
1. Copy the SSH Key to the target server: `ssh-copy-id -i /.ssh/ansible.pub <target_ip>`