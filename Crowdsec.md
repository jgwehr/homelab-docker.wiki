# Installation
These steps may need to be followed as part of regular maintenance as well. So far, Crowdsec seems to have "forgotten" enrollment and Bouncers over time. Though, new images may be at fault.

1. tbd
1. Enroll in Console


# Updating
`docker exec crowdsec cscli hub update`
`docker exec crowdsec cscli hub upgrade`
`docker exec crowdsec cscli collections upgrade`

### Hub repos to keep an eye on:
* https://github.com/hslatman/caddy-crowdsec-bouncer/tree/main
* https://github.com/crowdsecurity/hub/blob/master/collections/crowdsecurity/caddy.yaml
* https://github.com/crowdsecurity/hub/blob/master/collections/timokoessler/uptime-kuma.yaml

# Metrics
`docker exec crowdsec cscli metrics`

# Decisions
`docker exec crowdsec cscli decisions list`

