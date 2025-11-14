Used Ubuntu server VM (2GB RAM, 12GB HDD)
### Install Cloudflared
* Installed directly via pkg.

Originally tried LXC container. This did not go well based on any instructions.

1. Create new Proxmox LXC container. [Ubuntu "Standard" = server/headless, Privileged (for ease)]
    > Gotcha: Nesting must be enabled or the container will not start properly (e.g. console never loads). [Source](https://forum.proxmox.com/threads/new-privileged-container-no-console.155078/)
2. Blah
    apt update && apt install -y docker.io docker-compose
    systemctl enable --now docker
    mkdir -p /opt/traefik
    cd /opt/traefik