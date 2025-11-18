I recently experienced an issue where my new-ish Proxmox cluster became unavailable via Web UI, SSH, etc (essentially manifested as a timeout, but only for certain machines on my network. However, individual VMs within Proxmox were accessible, Proxmox had normal outbound network connectivity, and some machines on my network were able to reach it. Ultimately I identified via `arp -a` that the Proxmox cluster's IP had an "invalid" MAC address on the affected machines.

The quick and dirty solution was to disable Tailscale. The Proxmox cluster was immediately accessible.

A secondary solution was to disable "accept routes" on the client with `tailscale up --accept-routes=false --unattended` (`--unattended` was necessary here because the windows CLI indicated all non-default parameters needed to be specified).

Finally, another solution is to adjust the network adapter metrics to prioritize the LAN adapter.
1. Open Network Connections (Win + R → ncpa.cpl)
2. Right-click your LAN adapter → Properties → IPv4 → Advanced
3. Uncheck Automatic metric and set a lower number than Tailscale (e.g., 10)

Tailscale adapter should have a higher metric (default ~50)

In conclusion, the following is a command that could take care of this:
    @echo off
    tailscale up --accept-routes=false --accept-dns=false # I'm not sure about the need to change --accept-dns, I didn't need to.
    netsh interface ipv4 set interface "Ethernet" metric=10
    route print