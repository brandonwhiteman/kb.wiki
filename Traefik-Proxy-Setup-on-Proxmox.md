Used Ubuntu server VM (2GB RAM, 12GB HDD)
### Install Cloudflared
* Installed directly via pkg.
* Note that this approach is a completely locally managed version of cloudflare tunnels. You cannot manage them in the web UI at all, but can later perform a one-way migration if you choose.
First setup repo to download
1. sudo mkdir -p --mode=0755 /usr/share/keyrings
2. This did not work as expected so instead of this, I did #3 and just added the repo as trusted.
    curl -fsSL https://pkg.cloudflare.com/cloudflare-public-v2.gpg | sudo tee /usr/share/keyrings/cloudflare-public-v2.pgp >/dev/null
    echo "deb [signed-by=/usr/share/keyrings/cloudflare-public-v2.gpg] https://pkg.cloudflare.com/cloudflared any main" | sudo tee /etc/apt/sources.list.d/cloudflared.list
    sudo apt-get update && sudo apt-get install cloudflared
3. Add repo as trusted in `/etc/apt/sources.list.d/cloudflared.list
    deb [trusted=yes] https://pkg.cloudflare.com/cloudflared any main
4. Login to generate login URL, then sign into cloudflare and approve.
    cloudflared tunnel login
5. Create tunnel
    cloudflared tunnel create NAME # in my case I chose traefik-proxy
6. Create/update the config file in ~/.cloudflared/config.yml (add ingress).
Example

> tunnel: dc5aa5ad-93b2-4605-b99a-8094c0f2364a
> credentials-file: /etc/cloudflared/dc5aa5ad-93b2-4605-b99a-8094c0f2364a.json

> ingress:
>   - hostname: proxmox.bpw.co
>     service: https://192.168.1.165:8006
>   - hostname: traefik.bpw.co
>     service: http://localhost:8080
>   - hostname: proxy.bpw.co
>     service: http://localhost
>   - hostname: whois.bpw.co
>     service: http://localhost
>   - hostname: whoami.bpw.co
>     service: http://localhost
>   - hostname: docs.bpw.co
>     service: http://localhost
>   - hostname: synology.bpw.co
>     service: http://localhost
>   - hostname: d.bpw.co
>     service: http://localhost
>   - hostname: docs.bpw.co
>     service: http://localhost
>   - service: http_status:404

7. After adding each ingress hostname, you must run `cloudflared tunnel route dns <UUID or NAME> HOSTNAME`. Then this will appear as a CNAME on your cloudflare managed domain. TODO how to update or remove records (manage here: https://dash.cloudflare.com/0139ead1cdeeb33c0ce9a3ad96cf38e9/bpw.co/dns/records)
8. In order to productionize and run the cloudflared service automatically, I had to
    - move the config.yml and UUID.json (credentials file) from `~/.cloudflared/` to a new `/etc/cloudflared/` directory.
    - update the config.yml to point to the `/etc/cloudflared/UUID.json` version of the credentials.
9. install as service
    sudo cloudflared --config /etc/cloudflared/config.yml service install
10. Now the service can be managed as usual
    systemctl start cloudflared.service
    systemctl enable cloudflared.service

Notes
* Cloudflared has to be restarted when adding new ingresses.


### Install Traefik (in Docker)
Unverified instructions
1. Install docker-ce/docker-compose
2. Create a docker compose file and up it (using `docker compose` NOT `docker-compose`).
This example shows how to route to another docker app. It also introduces the file watcher for real config.
> # docker-compose.yml
> services:
>   traefik:
>     image: traefik:v3.6
>     command:
>       - "--providers.file.directory=/etc/traefik/dynamic"
>       - "--providers.file.watch=true"
>       - "--api.insecure=true"
>       - "--providers.docker=true"
>       - "--providers.docker.exposedbydefault=false"
>       - "--providers.docker.network=proxy"
>       - "--entryPoints.web.address=:80"
>     networks:
>       - proxy
>     ports:
>       - "80:80"
>       - "8080:8080"
>     volumes:
>       - /var/run/docker.sock:/var/run/docker.sock
>       - /etc/traefik/dynamic:/etc/traefik/dynamic:ro
>   whoami:
>     image: "traefik/whoami"
>     restart: unless-stopped
>     networks:
>       - proxy
>     labels:
>       - "traefik.enable=true"
>       - "traefik.http.routers.whoami.rule=Host(`whoami.bpw.co`)"
>       - "traefik.http.routers.whoami.entrypoints=web"

> networks:
>   proxy:
>     name: proxy

3. Create the dynamic config file in `/etc/traefik/dynamic/internal.yml

http:
  routers:
    synology-docs-router:
      rule: "Host(`docs.bpw.co`) || Host(`d.bpw.co`)"
      entryPoints:
        - web
      service: synology-docs-service
    photos-router:
      rule: "Host(`pics.bpw.co`) || Host(`photos.bpw.co`) || Host(`p.bpw.co`)"
      entryPoints:
        - web
      service: photos-service
  services:
    synology-docs-service:
      loadBalancer:
        servers:
          - url: "https://192.168.1.10:10003"
        passHostHeader: true
        serversTransport: insecure-transport
    photos-service:
      loadBalancer:
        servers:
          - url: "http://localhost"
        passHostHeader: true
        serversTransport: insecure-transport
  serversTransports:
    insecure-transport:
      insecureSkipVerify: true
***

4. Create the static config file in `/etc/traefik/dynamic/traefik.yml`. This can contain things like plugin configuration (e.g. https://plugins.traefik.io/plugins/62e97498e2bf06d4675b9443/real-ip-from-cloudflare-proxy-tunnel).
5. `sudo docker compose up -d`

Notes
* Traefik does not need to be restarted when adding to the internal.yml config.
* It's useful to review the logs of the docker container when your changes to the config aren't populating.



During this process, I also installed/enabled SSH
1. 
    sudo systemctl enable --now ssh
    

Originally tried LXC container. This did not go well based on any instructions.

1. Create new Proxmox LXC container. [Ubuntu "Standard" = server/headless, Privileged (for ease)]
    > Gotcha: Nesting must be enabled or the container will not start properly (e.g. console never loads). [Source](https://forum.proxmox.com/threads/new-privileged-container-no-console.155078/)
2. Blah
    apt update && apt install -y docker.io docker-compose
    systemctl enable --now docker
    mkdir -p /opt/traefik
    cd /opt/traefik