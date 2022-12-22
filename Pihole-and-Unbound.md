## Port 53 is in use
_Ubuntu has systemd-resolved listening on port 53 by default. In case you want to run your own DNS server, you can't because port 53 is already in use, so you'll get an error similar to this: "listen tcp 0.0.0.0:53: bind: address already in use"._

1. Confirm what is going on: `sudo lsof -i :53`. Should show "systemd-resolve"
1. Edit **/etc/systemd/resolved.conf**
1. Uncomment `DNS=` and provide your server ip (or Pihole IP)
1. `DNSStubListener=no`
1. Save the file; restart the server
