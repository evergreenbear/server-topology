# Server Topology
This document aims to outline how my server works. This includes [...]
NOTE: start using `:Z,U` for volume mounts in user mode!!!!!

## Outline
### Services
### Public
- cloudflared
  - provudes gateway between local services and greater internet
- filestash (public instance)
  - file server
- cloudflared
  - provides gateway to the greater internet for public services
- syncthing
  - continuous backup between phone and server
- chhoto-url
  - PUBLIC: my own url shortener
  - connects w/ cloudflared
 
## cloudflared configuration
### Reasoning
I found cloudflare tunnelling to be a suitable method for exposing selected containers to the internet for the following reasons:
- Port forwarding provides a direct connection between your LAN and the wider internet, which is by its nature a vulnerability that I do not have the expertise to properly mititgate;
- The traffic load of these public-facing containers would likely never be heavy enough to tunnels to become rate-limited; at least not any more so than my ISP already does (40mbit/s upload cap);
- I had already transfered my domain's nameservers from the registrar to cloudflare for its threat monitoring features
This meant that cloudflare tunnels connected directly to chosen containers provided immense security benefit (containers remain bound exclusively to LAN) without worsening bandwidth
### Setting up
#### Prerequisites
- You must have a domain name which is under cloudlare's nameserves to be able to create tunnels using the domain.
  - I did this by renting a domain through Porkbun, since it is <$10 to renew the domain anually and there were no problems moving it to cloudflare

## filestash
- Only `pub` subdirectory of user-facing data shared to the pub container:
  - ```
    volumes:
      volumes:
      - /media/srv/data/filestash-pub:/app/data/state
      - /media/srv/store/pub:/app/storage/
    ```
