### File System Mounts
Add one of the following lines to `/etc/fstab`. I experimented with both CIFS/SMB and NFS due to Plex locking issues.

    # CIFS/SMB Mount Example for Media
    //192.168.1.10/Media /mnt/media cifs credentials=/etc/creds_media,vers=3.0,iocharset=utf8,soft,nounix,noserverino,echo_interval=10,uid=1000,gid=1000 0 0
    # NFS Mount Example for Media
    
192.168.1.10:/volume1/Media /mnt/media-nfs nfs ro,soft,bg,noatime,tcp,rsize=1048576,wsize=1048576,_netdev 0 0

    # Plex Config/Data
    UUID=ea73f1e7-3076-4de0-ac89-7e1e8b0ea6ef /mnt/data ext4 defaults 0 2


### Monitoring Script for Mounts
I've added monitoring scripts for the SMB/NFS mounts that report status to Uptime Kuma and can automatically stop and restart Plex if the mount becomes unavailable.

Add script to `/usr/local/bin/myscript.sh` and allow execution.

    sudo chmod +x /usr/local/bin/myscript.sh


    sudo nano /etc/systemd/system/media_mount_monitor.service

    [Unit]
    Description=Runs a script to monitor the remote mounts (SMB/NFS) for media files for Plex.

    [Service]
    Type=oneshot
    ExecStart=/usr/local/bin/media_mount_monitor_nfs.sh
    User=root


    sudo nano /etc/systemd/system/media_mount_monitor.timer

    [Unit]
    Description=Runs media mount monitoring script regularly.

    [Timer]
    # Runs at every minute at 00s, and at every minute at 30s
    OnCalendar=*-*-* *:*:00
    OnCalendar=*-*-* *:*:30
    Unit=media_mount_monitor.service
    Persistent=false

    [Install]
    WantedBy=timers.target


    Enable and start
    sudo systemctl daemon-reload
    sudo systemctl enable --now myscript.timer

Tail Logs

    # Recent
    journalctl -u myscript.service -u myscript.timer

    # Live
    journalctl -u myscript.service -f