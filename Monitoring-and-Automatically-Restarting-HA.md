### Goals
* Create a portable script to monitor for Home Assistant (HA) uptime and trigger a VirtualBox restart if HA is inaccessible.
* Connect systems using Tailscale MagicDNS.

### Enable PowerShell Remoting on Target Machine
1. In PowerShell, running as administrator, run: 
> `Enable-PSRemoting -Force`
2. Open the firewall for PowerShell Remoting over HTTP: 
> `New-NetFirewallRule -DisplayName "WinRM HTTP over Tailscale" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 5985 -RemoteAddress 100.0.0.0/8`
3. Open the firewall for PowerShell Remoting over HTTPS: 
> `New-NetFirewallRule -DisplayName "WinRM HTTPS over Tailscale" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 5986 -RemoteAddress 100.0.0.0/8`

    Get-Service WinRM
    # Not sure if this is necessary
    Set-Service WinRM -StartupType Automatic

    $Cert = New-SelfSignedCertificate `
        -DnsName "server.tailnet-yourname.ts.net" `
        -CertStoreLocation Cert:\LocalMachine\My
    winrm delete winrm/config/Listener?Address=*+Transport=HTTPS # If already created. Ok if it fails.
    winrm create winrm/config/Listener?Address=*+Transport=HTTPS '@{Hostname="'"$ENV:ComputerName"'";CertificateThumbprint="'"$($Cert.Thumbprint)"'"}'

    # Check for listeners on host.
    winrm enumerate winrm/config/Listener

    # General troubleshooting
    Restart-Service WinRMRestart-Service WinRM


    # On Client
    Set-Item WSMan:\localhost\Client\TrustedHosts -Value "whiteman-ha-server.tail6f714.ts.net" -Concatenate # Adds to trusted hosts.


    # Helpful for testing connection from remote client.
    Test-NetConnection -ComputerName whiteman-ha-server.tail6f714.ts.net -Port 5985
    Test-NetConnection -ComputerName whiteman-ha-server.tail6f714.ts.net -Port 5986

    # Example connecting to PSRemoting
    Enter-PSSession -ComputerName whiteman-ha-server.tail6f714.ts.net -Credential (Get-Credential) # HTTP
    Enter-PSSession -ComputerName whiteman-ha-server.tail6f714.ts.net -UseSSL -Port 5986 -Credential (Get-Credential) -SessionOption (New-PSSessionOption -SkipCACheck -SkipCNCheck -SkipRevocationCheck) # HTTPS
    # Another testing example
    Invoke-Command -ComputerName whiteman-ha-server.tail6f714.ts.net -UseSSL -Port 5986 -Credential (Get-Credential) -ScriptBlock { hostname } -SessionOption (New-PSSessionOption -SkipCACheck -SkipCNCheck -SkipRevocationCheck)

    # Untested, but a way to save creds without gui
    $User = Read-Host "Enter username"
    $Pass = Read-Host "Enter password" -AsSecureString
    $Cred = New-Object System.Management.Automation.PSCredential ($User, $Pass)    



    # TODO later for storing username and password securely
    # One-time setup (run interactively)
    Read-Host "Enter password" -AsSecureString | ConvertFrom-SecureString | Out-File "C:\Scripts\HASecretsPassword.txt"
    # Later (non-interactive)
    $User = "alert@example.com"
    $SecurePassword = Get-Content "C:\Scripts\HASecretsPassword.txt" | ConvertTo-SecureString
    $Cred = New-Object System.Management.Automation.PSCredential ($User, $SecurePassword)
    # OR HOW TO IMMEDIATELY USE BUT IN MEMORY
    $User = Read-Host "Enter username"
    $Pass = Read-Host "Enter password" -AsSecureString
    $Cred = New-Object System.Management.Automation.PSCredential ($User, $Pass)


SSL version of PSRemoting is necessary/required if machines are not joined to a domain.
https://superuser.com/questions/1885304/powershell-exe-does-not-prompt-for-credentials
https://www.koskila.net/winrm-complaining-error-invalid-use-of-command-line-easy-fix/
Options to avoiding self-signed cert errors: https://chatgpt.com/s/t_6914d4b3cb108191a97a21cfb2191d90

