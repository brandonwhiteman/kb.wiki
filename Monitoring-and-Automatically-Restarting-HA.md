### Goals
* Create a portable script to monitor for Home Assistant (HA) uptime and trigger a VirtualBox restart if HA is inaccessible.
* Connect systems using Tailscale MagicDNS.

### Enable PowerShell Remoting on Target Machine
1. In PowerShell, running as administrator, run: `Enable-PSRemoting -Force`
2. Then run the following to open the firewall for PowerShell Remoting over HTTP: `New-NetFirewallRule -DisplayName "WinRM HTTP over Tailscale" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 5985 -RemoteAddress 100.0.0.0/8`
3. Then run the following to open the firewall for PowerShell Remoting over HTTPS: `New-NetFirewallRule -DisplayName "WinRM HTTPS over Tailscale" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 5986 -RemoteAddress 100.0.0.0/8`

