# PostgreSQL 16 Rootless Podman Container

Automatically managed PostgreSQL 16 container with systemd --user integration.

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
  - [Podman Installation](#podman-installation)
- [Installation Steps](#installation-steps)
  - [1. Create Configuration Directories](#1-create-configuration-directories)
  - [2. Configure Environment Variables](#2-configure-environment-variables)
  - [3. Install Service File](#3-install-service-file)
  - [4. Enable Linger](#4-enable-linger)
  - [5. Download PostgreSQL Image](#5-download-postgresql-image)
  - [6. Create Volume](#6-create-volume)
  - [7. Start and Enable Service](#7-start-and-enable-service)
  - [8. Verify Installation](#8-verify-installation)
- [Usage](#usage)
  - [Service Management](#service-management)
  - [Container Management](#container-management)
  - [Database Connection](#database-connection)
- [Configuration](#configuration)
  - [Environment Variables](#environment-variables)
  - [Network Binding Adjustment](#network-binding-adjustment)
- [Advanced Configuration](#advanced-configuration)
  - [Resource Limits](#resource-limits)
  - [Database Encoding and Locale](#database-encoding-and-locale)
- [Backup and Restore](#backup-and-restore)
  - [Logical Backup (pg_dump)](#logical-backup-pg_dump)
  - [Restore](#restore)
  - [Volume Backup](#volume-backup)
  - [Automated Backup Script](#automated-backup-script)
- [Maintenance](#maintenance)
  - [Container Update](#container-update)
  - [Log Rotation](#log-rotation)
  - [Database Maintenance](#database-maintenance)
- [Monitoring](#monitoring)
  - [Container Health Check](#container-health-check)
  - [Monitor Connections](#monitor-connections)
  - [Database Size](#database-size)
  - [Performance Metrics](#performance-metrics)
- [Troubleshooting](#troubleshooting)
  - [Service Won't Start](#service-wont-start)
  - [Port Already in Use](#port-already-in-use)
  - [Connection Fails](#connection-fails)
  - [Container Doesn't Run After Reboot](#container-doesnt-run-after-reboot)
  - [Data Loss](#data-loss)
  - [Performance Issues](#performance-issues)
- [Security](#security)
  - [Best Practices](#best-practices)
  - [Access Control](#access-control)
- [Uninstallation](#uninstallation)
- [Additional Resources](#additional-resources)
- [Support](#support)


## Overview

This configuration provides a rootless PostgreSQL 16 container that:
- Starts automatically on system boot (via systemd --user)
- Listens on `192.168.56.101:5432` and `127.0.0.1:5432`
- Stores persistent data in Podman volumes
- Runs without root privileges (enhanced security)

## Prerequisites

- Podman installed
- systemd --user available
- Interface `enp0s8` with IP `192.168.56.101` (or adjust service file)
- Sufficient disk space for PostgreSQL data

### Podman Installation

**Fedora/RHEL/CentOS:**
```bash
sudo dnf install podman
```

**Debian/Ubuntu:**
```bash
sudo apt install podman
```

**Arch Linux:**
```bash
sudo pacman -S podman
```

## Installation Steps

### 1. Create Configuration Directories

```bash
mkdir -p ~/.config/postgres
mkdir -p ~/.config/systemd/user
```

### 2. Configure Environment Variables

Create and configure the environment file:

```bash
mkdir -p ~/.config/postgres
cp .env.example ~/.config/postgres/postgres.env
vi ~/.config/postgres/postgres.env
```

Set at least `POSTGRES_PASSWORD` to a secure password.

**Example ~/.config/postgres/postgres.env:**
```bash
# PostgreSQL superuser password (REQUIRED)
POSTGRES_PASSWORD=your_secure_password_here

# PostgreSQL username (default: postgres)
POSTGRES_USER=postgres

# Initial database (default: postgres)
POSTGRES_DB=postgres
```

**Important:** The password must not contain special characters that could interfere with shell parsing. Use alphanumeric characters and basic symbols like `-`, `_`, `.`, `!`, `@`, `#`, `%`, `^`, `&`, `*`, `+`, `=`.

### 3. Install Service File

```bash
cp container-postgres.service ~/.config/systemd/user/
systemctl --user daemon-reload
```

**Note:** The service file includes default database initialization arguments (`--encoding=UTF8 --locale=en_US.UTF-8`). If you need different encoding or locale settings, edit the service file before starting the container for the first time:

```bash
vi ~/.config/systemd/user/container-postgres.service
# Modify the line: --env "POSTGRES_INITDB_ARGS=--encoding=UTF8 --locale=en_US.UTF-8"
```

Common locale options:
- `en_US.UTF-8` - English (US)
- `de_DE.UTF-8` - German (Germany)
- `C.UTF-8` - Default C locale with UTF-8

**Important:** These settings only apply during initial database creation. Once the database is initialized, you cannot change them without recreating the volume.

### 4. Enable Linger

This ensures the container starts automatically after system reboot:

```bash
loginctl enable-linger $USER
```

Verify linger is enabled:
```bash
loginctl show-user $USER | grep Linger
# Should show: Linger=yes
```

### 5. Download PostgreSQL Image

```bash
podman pull docker.io/library/postgres:16
```

### 6. Create Volume

```bash
podman volume create postgres-data
```

Verify volume creation:
```bash
podman volume ls
podman volume inspect postgres-data
```

### 7. Start and Enable Service

```bash
# Start the service
systemctl --user start container-postgres

# Wait a few seconds for container to start
sleep 5

# Check service status
systemctl --user status container-postgres

# Enable auto-start on boot
systemctl --user enable container-postgres
```

### 8. Verify Installation

Check if container is running:
```bash
podman ps --filter name=postgres
```

Check port bindings:
```bash
podman port postgres
# Should show:
# 5432/tcp -> 127.0.0.1:5432
# 5432/tcp -> 192.168.56.101:5432
```

Test database connection:
```bash
podman exec postgres pg_isready -U postgres
# Should show: /var/run/postgresql:5432 - accepting connections
```

## Usage

### Service Management

```bash
# Check status
systemctl --user status container-postgres

# Start service
systemctl --user start container-postgres

# Stop service
systemctl --user stop container-postgres

# Restart service
systemctl --user restart container-postgres

# Enable auto-start
systemctl --user enable container-postgres

# Disable auto-start
systemctl --user disable container-postgres

# View logs
journalctl --user -u container-postgres -f
```

### Container Management

```bash
# Container status
podman ps --filter name=postgres

# Container logs
podman logs postgres
podman logs -f postgres  # Follow mode

# Login to container
podman exec -it postgres bash

# PostgreSQL CLI
podman exec -it postgres psql -U postgres

# Container statistics
podman stats postgres
```

### Database Connection

**From localhost:**
```bash
psql -h 127.0.0.1 -U postgres -d postgres
```

**From network (192.168.56.101):**
```bash
psql -h 192.168.56.101 -U postgres -d postgres
```

**Connection String:**
```
postgresql://postgres:password@192.168.56.101:5432/postgres
postgresql://postgres:password@127.0.0.1:5432/postgres
```


### Resource Limits

The container is configured with the following resource limits:
- **CPU**: 4 CPUs
- **Memory**: 4GB RAM
- **Swap**: 4GB (same as memory to prevent swap usage)

These limits ensure the PostgreSQL container doesn't consume all system resources and provides predictable performance.

#### Adjusting Resource Limits

To modify resource limits, edit the service file:

```bash
vi ~/.config/systemd/user/container-postgres.service
```

Modify these lines in the `ExecStart` section:

```bash
--cpus=4 \           # Number of CPUs (can be fractional, e.g., 2.5)
--memory=4g \        # Memory limit (use k, m, g for KB, MB, GB)
--memory-swap=4g \   # Total memory + swap limit
```

**Examples:**

Minimal (Development):
```bash
--cpus=1 \
--memory=1g \
--memory-swap=1g \
```

Standard (Small to Medium):
```bash
--cpus=2 \
--memory=2g \
--memory-swap=2g \
```

High Performance (Large Workloads):
```bash
--cpus=8 \
--memory=8g \
--memory-swap=8g \
```

After changes:
```bash
systemctl --user daemon-reload
systemctl --user restart container-postgres
```

#### Monitoring Resource Usage

Check current resource usage:

```bash
# Real-time stats
podman stats postgres

# Container resource limits
podman inspect postgres | grep -A 10 "Memory\|Cpu"
```

## Configuration

### Environment Variables

Edit `~/.config/postgres/postgres.env`:

```bash
# Required
POSTGRES_PASSWORD=YourSecurePassword

# Optional
POSTGRES_USER=postgres
POSTGRES_DB=postgres
```

After changes, restart service:
```bash
systemctl --user restart container-postgres
```

### Network Binding Adjustment

Edit `~/.config/systemd/user/container-postgres.service`:

```ini
# Localhost only
--publish 127.0.0.1:5432:5432 \

# Different interface
--publish 192.168.1.100:5432:5432 \

# All interfaces (NOT recommended)
--publish 5432:5432 \
```

After changes:
```bash
systemctl --user daemon-reload
systemctl --user restart container-postgres
```

## Backup and Restore

### Logical Backup (pg_dump)

**Single database:**
```bash
podman exec postgres pg_dump -U postgres dbname > backup_$(date +%Y%m%d).sql
```

**All databases:**
```bash
podman exec postgres pg_dumpall -U postgres > backup_all_$(date +%Y%m%d).sql
```

**With compression:**
```bash
podman exec postgres pg_dump -U postgres -Fc dbname > backup_$(date +%Y%m%d).dump
```

### Restore

**SQL file:**
```bash
cat backup.sql | podman exec -i postgres psql -U postgres dbname
```

**Custom format:**
```bash
cat backup.dump | podman exec -i postgres pg_restore -U postgres -d dbname
```

### Volume Backup

**Backup volume:**
```bash
# Stop service
systemctl --user stop container-postgres

# Find volume path
podman volume inspect postgres-data | grep Mountpoint

# Create backup
sudo tar -czf postgres-data-backup-$(date +%Y%m%d).tar.gz \
  -C ~/.local/share/containers/storage/volumes/postgres-data/_data .

# Start service
systemctl --user start container-postgres
```

**Restore volume:**
```bash
# Stop service
systemctl --user stop container-postgres

# Remove and recreate volume
podman volume rm postgres-data
podman volume create postgres-data

# Extract backup
sudo tar -xzf postgres-data-backup.tar.gz \
  -C ~/.local/share/containers/storage/volumes/postgres-data/_data

# Fix permissions
sudo chown -R $(id -u):$(id -g) \
  ~/.local/share/containers/storage/volumes/postgres-data/_data

# Start service
systemctl --user start container-postgres
```

### Automated Backup Script

Create `~/bin/postgres-backup.sh`:

```bash
#!/bin/bash
BACKUP_DIR="$HOME/backups/postgres"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p "$BACKUP_DIR"

# Create backup
podman exec postgres pg_dumpall -U postgres | \
  gzip > "$BACKUP_DIR/postgres_backup_$DATE.sql.gz"

# Delete old backups (older than 30 days)
find "$BACKUP_DIR" -name "postgres_backup_*.sql.gz" -mtime +30 -delete

echo "Backup created: $BACKUP_DIR/postgres_backup_$DATE.sql.gz"
```

Make executable:
```bash
chmod +x ~/bin/postgres-backup.sh
```

Automate with cron:
```bash
# Daily at 2 AM
0 2 * * * ~/bin/postgres-backup.sh
```

## Maintenance

### Container Update

```bash
# Download new image
podman pull docker.io/library/postgres:16

# Stop service
systemctl --user stop container-postgres

# Remove old container (data remains)
podman rm postgres

# Start service (uses new image)
systemctl --user start container-postgres
```

### Log Rotation

Logs are automatically managed by systemd. Configuration in `/etc/systemd/journald.conf`:

```ini
[Journal]
SystemMaxUse=500M
SystemMaxFileSize=50M
```

### Database Maintenance

```bash
# Vacuum
podman exec postgres psql -U postgres -c "VACUUM ANALYZE;"

# Reindex
podman exec postgres psql -U postgres -c "REINDEX DATABASE postgres;"

# Update statistics
podman exec postgres psql -U postgres -c "ANALYZE;"
```

## Monitoring

### Container Health Check

```bash
# Check health status
podman inspect postgres | grep -A 5 Health

# Manual health check
podman exec postgres pg_isready -U postgres
```

### Monitor Connections

```bash
podman exec postgres psql -U postgres -c \
  "SELECT * FROM pg_stat_activity;"
```

### Database Size

```bash
podman exec postgres psql -U postgres -c \
  "SELECT pg_database.datname, 
          pg_size_pretty(pg_database_size(pg_database.datname)) AS size 
   FROM pg_database;"
```

### Performance Metrics

```bash
# Cache hit rate
podman exec postgres psql -U postgres -c \
  "SELECT sum(heap_blks_read) as heap_read, 
          sum(heap_blks_hit) as heap_hit, 
          sum(heap_blks_hit) / (sum(heap_blks_hit) + sum(heap_blks_read)) as ratio 
   FROM pg_statio_user_tables;"
```

## Troubleshooting

### Service Won't Start

```bash
# Check logs
journalctl --user -u container-postgres -n 100 --no-pager

# Container logs
podman logs postgres

# Systemd status
systemctl --user status container-postgres -l
```

### Port Already in Use

```bash
# Check which process uses port 5432
ss -tlnp | grep 5432

# Or
lsof -i :5432
```

### Connection Fails

```bash
# Check firewall
sudo firewall-cmd --list-all

# Open port (if needed)
sudo firewall-cmd --add-port=5432/tcp --permanent
sudo firewall-cmd --reload

# Check network binding
podman port postgres

# PostgreSQL logs
podman logs postgres | grep -i error
```

### Container Doesn't Run After Reboot

```bash
# Check linger status
loginctl show-user $USER | grep Linger

# Enable linger
loginctl enable-linger $USER

# Service status
systemctl --user status container-postgres
```

### Data Loss

```bash
# Check volume
podman volume inspect postgres-data

# Show volume contents
podman run --rm -v postgres-data:/data alpine ls -la /data

# Volume mountpoint
podman volume inspect postgres-data | grep Mountpoint
```

### Performance Issues

```bash
# Check container resources
podman stats postgres

# Adjust PostgreSQL configuration
podman exec -it postgres bash
vi /var/lib/postgresql/data/postgresql.conf

# Important parameters:
# shared_buffers = 256MB
# effective_cache_size = 1GB
# maintenance_work_mem = 64MB
# max_connections = 100
```

## Uninstallation

```bash
# Stop and disable service
systemctl --user stop container-postgres
systemctl --user disable container-postgres

# Remove service file
rm ~/.config/systemd/user/container-postgres.service
systemctl --user daemon-reload

# Remove container
podman rm -f postgres

# Remove volume (WARNING: Deletes all data!)
podman volume rm postgres-data

# Remove image
podman rmi docker.io/library/postgres:16

# Remove configuration
rm -rf ~/.config/postgres
```