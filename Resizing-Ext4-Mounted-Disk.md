My Plex setup uses an `ext4` disk to store Plex library data (metadata, not media). It occasionally needs to be expanded as my library grows.

Resize the disk in proxmox.

    qm resize <VMID> scsi1 +100G
    
Resize and utilize the additional disk space in the VM.

    lsblk OR echo 1 | sudo tee /sys/class/block/sdb/device/rescan #rescan
    sudo growpart /dev/sdb 1 #grow the partition
    sudo resize2fs /dev/sdb1 #grow the filesystem
    df -h /mnt/data #verify
    lsblk #verify