
Ensure pre-requisites are installed.

    sudo apt update && sudo apt install nfs-common OR sudo apt install -y nfs-common

Create mount and test.

    sudo mkdir -p /mnt/photos
    sudo mount -t nfs -o rw,soft,bg,noatime,tcp,rsize=1048576,wsize=1048576 192.168.1.10:/volume1/Photos /mnt/photos

---
Make permanent in `/etc/fstab`.

    sudo nano /etc/fstab
    NAS_IP:/volume1/Photos  /mnt/photos  nfs  rw,hard,bg,noatime,tcp,rsize=1048576,wsize=1048576,_netdev  0  0
    sudo mount -a # Test

---

didn't try alternative
sudo mount -t nfs -o rw,soft,bg,noatime,rsize=65536,wsize=65536 192.168.1.10:/volume1/Photos /mnt/photos


--- 
Unmount

     umount /mount/point