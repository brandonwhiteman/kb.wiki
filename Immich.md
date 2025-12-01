#!/bin/bash
VMID=10001
VMNAME="postgres"
ISO="local:iso/ubuntu-24.04.3-live-server-amd64.iso"
STORAGE="local-zfs"
DISK_SIZE="32"

qm create $VMID \
    --name $VMNAME \
    --memory 4096 \
    --cores 2 \
    --net0 virtio,bridge=vmbr0 \
    --scsihw virtio-scsi-single \
    --agent 1 \
    --ostype l26

qm set $VMID --cdrom $ISO
qm set $VMID --scsi0 $STORAGE:$DISK_SIZE --boot order=scsi0
qm set $VMID --serial0 socket --vga serial0

echo "VM $VMID ($VMNAME) created. Install Debian via console. After OS install, SSH in and run the inside‑VM script."


-------------------


set -e

echo "=== Update & prerequisites ==="
sudo apt update
sudo apt install -y wget curl gnupg2 ca-certificates build-essential

echo "=== Add PostgreSQL Apt repo ==="
wget -qO- https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo tee /etc/apt/trusted.gpg.d/pg.asc
echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main 18" | \
  sudo tee /etc/apt/sources.list.d/pgdg.list

sudo apt update

echo "=== Install PostgreSQL 18 + pgvector ==="
sudo apt install -y postgresql-18 postgresql-18-pgvector

echo "=== Install VectorChord ==="
ARCH=$(dpkg --print-architecture)
# adjust version if newer
VCHORD_VERSION="0.5.3"
wget https://github.com/tensorchord/VectorChord/releases/download/${VCHORD_VERSION}/postgresql-18-vchord_${VCHORD_VERSION}-1_${ARCH}.deb
sudo apt install -y ./postgresql-18-vchord_${VCHORD_VERSION}-1_${ARCH}.deb

echo "=== Configure PostgreSQL to preload VectorChord ==="
PG_CONF="/etc/postgresql/18/main/postgresql.conf"
sudo sed -i "s/^#shared_preload_libraries =.*/shared_preload_libraries = 'vchord.so'/" $PG_CONF

echo "=== Restart PostgreSQL ==="
sudo systemctl restart postgresql


----
Enable remote access to postgres for the local network and tailscale
sudo nano /etc/postgresql/18/main/postgresql.conf
change: listen_addresses = '*' or listen_addresses = '0.0.0.0'

sudo nano /etc/postgresql/18/main/pg_hba.conf
host    all             all             192.168.1.0/24        scram-sha-256 #local
host    all     all     100.64.0.0/10      scram-sha-256 #tailscale
sudo systemctl restart postgresql

Setup superuser

sudo -u postgres psql
CREATE ROLE brandonwhiteman WITH LOGIN SUPERUSER CREATEDB CREATEROLE PASSWORD 'mypassword';
connect with this username and pass, and a known default db.

----
Create immich db

sudo -u postgres psql 
CREATE USER immich WITH PASSWORD 'yourStrongPassword' SUPERUSER;
CREATE DATABASE immich OWNER immich;
\c immich
CREATE EXTENSION IF NOT EXISTS vchord CASCADE;
CREATE EXTENSION IF NOT EXISTS vector;
CREATE EXTENSION IF NOT EXISTS pgcrypto;
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

I DIDN'T DO THESE YET
echo "=== Performance tuning ==="
sudo sed -i 's/#shared_buffers = 128MB/shared_buffers = 1GB/' $PG_CONF
sudo sed -i 's/#work_mem = 4MB/work_mem = 16MB/' $PG_CONF
sudo sed -i 's/#maintenance_work_mem = 64MB/maintenance_work_mem = 512MB/' $PG_CONF
sudo sed -i 's/#wal_level = replica/wal_level = replica/' $PG_CONF
sudo sed -i 's/#max_wal_size = 1GB/max_wal_size = 4GB/' $PG_CONF


To Start

docker compose up -d # in the ~/immich-app dir.

====
Resources

https://docs.immich.app/install/docker-compose
https://docs.immich.app/administration/storage-template/
https://docs.immich.app/administration/backup-and-restore/#asset-types-and-storage-locations