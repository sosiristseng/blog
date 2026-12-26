---
title: Cloudflare
tags:
  - web
created: 2026-12-26, 22:14:19
modified: 2026-12-26, 22:14:58
---

# Cloudflare

Using [clouldflare](https://www.cloudflare.com/) to manage web services.

## Cloudflare for AI agents

- https://github.com/cloudflare/skills : Skills for teaching agents how to build on Cloudflare.
## Serving a website from a local machine

How to host this local webserver (at http://localhost:8000 )via the Cloudflare tunnel. No nginx, no certs, no open ports required. (AI-assisted)

0. Assuming you have bought a domain (`mitotox.org`) and its nameservers (DNS) entries are removed.
1. [Install `cloudflared`](https://developers.cloudflare.com/tunnel/downloads/)
2. Login into your Cloudflare account: `sudo cloudflared tunnel login`
3. Create a tunnel: `cloudflared tunnel create mitotox`. Keep the tunnel ID.
4. Route your tunnel: `cloudflared tunnel route dns mitotox mitotox.org`, `cloudflared tunnel route dns mitotox www.mitotox.org`
5. Create cloud flared config at `/etc/cloudflared/config.yml`

```yml
tunnel: <tunnel-id>
credentials-file: /etc/cloudflared/<tunnel-id>.json
ingress:
  - hostname: mitotox.org
    service: http://localhost:8000
  - hostname: www.mitotox.org
    service: http://localhost:8000
  - service: http_status:404
```

6. Cope the tunnel json file: `sudp cp ~/.cloudflared/<tunnel-id>.json /etc/cloudflared/ && sudo chmod 600 /etc/cloudflared/<tunnel-id>.json`
7. Install `cloudflared` service: `sudo cloudflared service install`
