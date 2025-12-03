### File System Mounts
Add one of the following lines to `/etc/fstab`. I experimented with both CIFS/SMB and NFS due to Plex locking issues.

    # CIFS/SMB Mount Example for Media
    //192.168.1.10/Media /mnt/media cifs credentials=/etc/creds_media,vers=3.0,iocharset=utf8,soft,nounix,noserverino,echo_interval=10,uid=1000,gid=1000 0 0
    # NFS Mount Example for Media

    # Plex Config/Data
    UUID=ea73f1e7-3076-4de0-ac89-7e1e8b0ea6ef /mnt/data ext4 defaults 0 2