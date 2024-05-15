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
* https://hub.crowdsec.net/author/crowdsecurity/collections/pgsql

# Metrics
`docker exec crowdsec cscli metrics`

# Decisions
`docker exec crowdsec cscli decisions list`

# Troubleshooting
In my experience, Crowdsec offers no shortage of opportunities to explore how things break. 

## Verifying a Local API Token works
Install cURL. Confusingly, this requires a few steps:
* `docker exec crowdsec apk add curl` to install curl
* `curl  -H "X-Api-Key: <YOUR_KEY>" -I localhost:8080/v1/decisions` Note: you're inside the container so :8080 is the correct port.
This curl will return 200 on success or 403 on failure.

## Unable to resolve http addresses? Surprise surprise
For some reason the hosts file of Crowdsec LOVES to get corrupted this results in issues such as
> Unable to retrieve latest crowdsec version
> Post "[https://api.crowdsec.net/v3/watchers\](https://api.crowdsec.net/v3/watchers%5C)": dial tcp: lookup api.crowdsec.net on 127.0.0.11:53: read udp 127.0.0.1:36736->127.0.0.11:53: i/o timeout

start with `service docker restart`
