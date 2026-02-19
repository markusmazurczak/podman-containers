# OpenLDAP Rootless Podman Container

Automatically managed OpenLDAP container with systemd --user integration.

## ⚠️ CRITICAL SECURITY WARNING

**THIS IMAGE IS OUTDATED AND CONTAINS CRITICAL SECURITY VULNERABILITIES!**

- **Image Version:** `osixia/openldap:1.5.0` (Released 2020)
- **Security Status:** Contains known critical vulnerabilities
- **Intended Use:** LOCAL DEVELOPMENT ONLY
- **Network Exposure:** MUST NOT be accessible from the internet
- **Production Use:** DO NOT USE IN PRODUCTION ENVIRONMENTS

**Recommendations:**
- Use only in isolated development environments
- Keep the container behind a firewall
- Never expose ports 3389 or 6636 to public networks
- Consider using a more recent LDAP server for production (e.g., OpenLDAP 2.6+, 389 Directory Server, or FreeIPA)

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
  - [Podman Installation](#podman-installation)
- [Installation Steps](#installation-steps)
  - [1. Create Configuration Directories](#1-create-configuration-directories)
  - [2. Configure Environment Variables](#2-configure-environment-variables)
  - [3. Install Service File](#3-install-service-file)
  - [4. Enable Linger](#4-enable-linger)
  - [5. Download OpenLDAP Image](#5-download-openldap-image)
  - [6. Create Volumes](#6-create-volumes)
  - [7. Start and Enable Service](#7-start-and-enable-service)
  - [8. Verify Installation](#8-verify-installation)
- [Usage](#usage)
  - [Service Management](#service-management)
  - [Container Management](#container-management)
  - [LDAP Connection](#ldap-connection)
- [Configuration](#configuration)
  - [Environment Variables](#environment-variables)
  - [Network Binding Adjustment](#network-binding-adjustment)
- [Advanced Configuration](#advanced-configuration)
  - [Resource Limits](#resource-limits)
  - [TLS/SSL Configuration](#tlsssl-configuration)
- [Backup and Restore](#backup-and-restore)
  - [LDIF Export (Backup)](#ldif-export-backup)
  - [LDIF Import (Restore)](#ldif-import-restore)
  - [Volume Backup](#volume-backup)
- [Maintenance](#maintenance)
  - [Log Management](#log-management)
  - [Database Maintenance](#database-maintenance)
- [Monitoring](#monitoring)
  - [Container Health](#container-health)
  - [LDAP Server Status](#ldap-server-status)
- [Uninstallation](#uninstallation)

## Overview

This configuration provides a rootless OpenLDAP container that:
- Starts automatically on system boot (via systemd --user)
- Listens on `192.168.56.101:3389` and `127.0.0.1:3389` (LDAP)
- Listens on `192.168.56.101:6636` and `127.0.0.1:6636` (LDAPS)
- Stores persistent data in Podman volumes
- Runs without root privileges (enhanced security)
- Uses port mapping (3389→389, 6636→636) for rootless operation

**Note:** Rootless Podman cannot bind to privileged ports (<1024) without root access. Therefore, we map external ports 3389 and 6636 to internal LDAP ports 389 and 636.

## Prerequisites

- Podman installed
- systemd --user available
- Network interfaces configured (adjust `192.168.56.101` to your needs)
- Sufficient disk space for LDAP data
- `ldap-utils` or `openldap-clients` package for LDAP commands (optional but recommended)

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

**LDAP Client Tools:**

**Fedora/RHEL/CentOS:**
```bash
sudo dnf install openldap-clients
```

**Debian/Ubuntu:**
```bash
sudo apt install ldap-utils
```

**Arch Linux:**
```bash
sudo pacman -S openldap
```

## Installation Steps

### 1. Create Configuration Directories

```bash
mkdir -p ~/.config/openldap
mkdir -p ~/.config/systemd/user
```

### 2. Configure Environment Variables

Create and configure the environment file:

```bash
cp .env.example ~/.config/openldap/openldap.env
vi ~/.config/openldap/openldap.env
```

**Example ~/.config/openldap/openldap.env:**
```bash
# LDAP Organization name
LDAP_ORGANISATION=My Company

# LDAP Domain (will construct base DN)
LDAP_DOMAIN=example.com

# LDAP Base DN (must match domain)
LDAP_BASE_DN=dc=example,dc=com

# LDAP Admin password (for cn=admin,dc=example,dc=com)
LDAP_ADMIN_PASSWORD=secure_admin_password_here

# LDAP Config password (for cn=admin,cn=config)
LDAP_CONFIG_PASSWORD=secure_config_password_here
```

**Important Security Notes:**
- Use strong, unique passwords for both admin accounts
- Avoid special characters that could interfere with shell parsing
- Store the `.env` file securely (it's excluded from git via `.gitignore`)
- Never commit passwords to version control

### 3. Install Service File

```bash
cp container-openldap.service ~/.config/systemd/user/
systemctl --user daemon-reload
```

**Network Interface Adjustment:**

The service file is configured to bind to:
- `127.0.0.1` (localhost)
- `192.168.56.101` (specific network interface)

**Adjust these IP addresses according to your network configuration** before starting the service:

```bash
vi ~/.config/systemd/user/container-openldap.service
```

Modify the `--publish` lines:
```bash
--publish YOUR_IP:3389:389 \
--publish 127.0.0.1:3389:389 \
--publish YOUR_IP:6636:636 \
--publish 127.0.0.1:6636:636 \
```

After changes:
```bash
systemctl --user daemon-reload
```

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

### 5. Download OpenLDAP Image

```bash
podman pull docker.io/osixia/openldap:1.5.0
```

**Security Reminder:** This image is outdated. Use only for local development.

### 6. Create Volumes

```bash
podman volume create openldap-data
podman volume create openldap-config
```

Verify volume creation:
```bash
podman volume ls
podman volume inspect openldap-data
podman volume inspect openldap-config
```

### 7. Start and Enable Service

```bash
# Start the service
systemctl --user start container-openldap

# Wait for container initialization (first start takes longer)
sleep 10

# Check service status
systemctl --user status container-openldap

# Enable auto-start on boot
systemctl --user enable container-openldap
```

### 8. Verify Installation

Check if container is running:
```bash
podman ps --filter name=openldap
```

Check port bindings:
```bash
podman port openldap
# Should show:
# 389/tcp -> 127.0.0.1:3389
# 389/tcp -> 192.168.56.101:3389
# 636/tcp -> 127.0.0.1:6636
# 636/tcp -> 192.168.56.101:6636
```

Test LDAP connection:
```bash
ldapsearch -x -H ldap://127.0.0.1:3389 -b "dc=example,dc=com" -D "cn=admin,dc=example,dc=com" -W
# Enter your LDAP_ADMIN_PASSWORD when prompted
```

Check container logs:
```bash
podman logs openldap
```

## Usage

### Service Management

```bash
# Check status
systemctl --user status container-openldap

# Start service
systemctl --user start container-openldap

# Stop service
systemctl --user stop container-openldap

# Restart service
systemctl --user restart container-openldap

# Enable auto-start
systemctl --user enable container-openldap

# Disable auto-start
systemctl --user disable container-openldap

# View logs
journalctl --user -u container-openldap -f
```

### Container Management

```bash
# Container status
podman ps --filter name=openldap

# Container logs
podman logs openldap
podman logs -f openldap  # Follow mode

# Login to container
podman exec -it openldap bash

# Container statistics
podman stats openldap

# Inspect container
podman inspect openldap
```

### LDAP Connection

**From localhost:**
```bash
# Simple bind
ldapsearch -x -H ldap://127.0.0.1:3389 -b "dc=example,dc=com" -D "cn=admin,dc=example,dc=com" -W

# LDAPS (if configured)
ldapsearch -x -H ldaps://127.0.0.1:6636 -b "dc=example,dc=com" -D "cn=admin,dc=example,dc=com" -W
```

**From network:**
```bash
ldapsearch -x -H ldap://192.168.56.101:3389 -b "dc=example,dc=com" -D "cn=admin,dc=example,dc=com" -W
```

**Connection URI Format:**
```
ldap://127.0.0.1:3389/dc=example,dc=com
ldaps://127.0.0.1:6636/dc=example,dc=com
ldap://192.168.56.101:3389/dc=example,dc=com
```

## Configuration

### Environment Variables

Edit `~/.config/openldap/openldap.env`:

```bash
# Organization and domain
LDAP_ORGANISATION=My Company
LDAP_DOMAIN=example.com
LDAP_BASE_DN=dc=example,dc=com

# Passwords
LDAP_ADMIN_PASSWORD=YourSecurePassword
LDAP_CONFIG_PASSWORD=YourSecureConfigPassword
```

After changes, restart service:
```bash
systemctl --user restart container-openldap
```

**Note:** Changing `LDAP_DOMAIN` or `LDAP_BASE_DN` after initial setup requires recreating the volumes.

### Network Binding Adjustment

Edit `~/.config/systemd/user/container-openldap.service`:

```ini
# Localhost only
--publish 127.0.0.1:3389:389 \
--publish 127.0.0.1:6636:636 \

# Different interface
--publish 192.168.1.100:3389:389 \
--publish 192.168.1.100:6636:636 \

# Multiple interfaces
--publish 192.168.56.101:3389:389 \
--publish 127.0.0.1:3389:389 \
--publish 10.0.0.50:3389:389 \
```

After changes:
```bash
systemctl --user daemon-reload
systemctl --user restart container-openldap
```

## Advanced Configuration

### Resource Limits

The container is configured with the following resource limits:
- **CPU**: 2 CPUs
- **Memory**: 2GB RAM
- **Swap**: 2GB (same as memory to prevent swap usage)

#### Adjusting Resource Limits

To modify resource limits, edit the service file:

```bash
vi ~/.config/systemd/user/container-openldap.service
```

Modify these lines in the `ExecStart` section:

```bash
--cpus=2 \           # Number of CPUs (can be fractional, e.g., 1.5)
--memory=2g \        # Memory limit (use k, m, g for KB, MB, GB)
--memory-swap=2g \   # Total memory + swap limit
```

**Examples:**

Minimal (Development):
```bash
--cpus=1 \
--memory=512m \
--memory-swap=512m \
```

Standard (Small to Medium):
```bash
--cpus=2 \
--memory=2g \
--memory-swap=2g \
```

High Performance (Large Directory):
```bash
--cpus=4 \
--memory=4g \
--memory-swap=4g \
```

After changes:
```bash
systemctl --user daemon-reload
systemctl --user restart container-openldap
```

#### Monitoring Resource Usage

Check current resource usage:

```bash
# Real-time stats
podman stats openldap

# Container resource limits
podman inspect openldap | grep -A 10 "Memory\|Cpu"
```

### TLS/SSL Configuration

The container includes basic TLS support with self-signed certificates. For production use or enhanced security, you should configure proper TLS certificates.

#### Using Self-Signed Certificates

The container automatically generates self-signed certificates on first start. These are suitable for development but will trigger certificate warnings.

**Test LDAPS connection:**
```bash
# Allow self-signed certificates
ldapsearch -x -H ldaps://127.0.0.1:6636 -b "dc=example,dc=com" -D "cn=admin,dc=example,dc=com" -W -o tls_reqcert=allow
```

#### Enforcing TLS

To require TLS for all connections, edit the service file and change:
```bash
--env "LDAP_TLS_ENFORCE=true" \
```

**Warning:** This will disable non-TLS connections on port 389/3389.

#### TLS Client Configuration

Create `~/.ldaprc` for automatic TLS settings:
```bash
TLS_REQCERT allow
TLS_CACERT /path/to/ca.crt
```

Or specify per command:
```bash
LDAPTLS_REQCERT=allow ldapsearch -x -H ldaps://127.0.0.1:6636 ...
```

## Backup and Restore

### LDIF Export (Backup)

**Export entire directory:**
```bash
ldapsearch -x -H ldap://127.0.0.1:3389 -D "cn=admin,dc=example,dc=com" -W \
  -b "dc=example,dc=com" -LLL > backup_$(date +%Y%m%d).ldif
```

**Export using slapcat (inside container):**
```bash
podman exec openldap slapcat -v -l /tmp/backup.ldif
podman cp openldap:/tmp/backup.ldif ./backup_$(date +%Y%m%d).ldif
```

**Automated backup script:**

Create `~/bin/openldap-backup.sh`:
```bash
#!/bin/bash
BACKUP_DIR="$HOME/backups/openldap"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p "$BACKUP_DIR"

# Export LDAP data
ldapsearch -x -H ldap://127.0.0.1:3389 \
  -D "cn=admin,dc=example,dc=com" \
  -w "$(grep LDAP_ADMIN_PASSWORD ~/.config/openldap/openldap.env | cut -d= -f2)" \
  -b "dc=example,dc=com" -LLL | \
  gzip > "$BACKUP_DIR/openldap_backup_$DATE.ldif.gz"

# Delete old backups (older than 30 days)
find "$BACKUP_DIR" -name "openldap_backup_*.ldif.gz" -mtime +30 -delete

echo "Backup created: $BACKUP_DIR/openldap_backup_$DATE.ldif.gz"
```

Make executable:
```bash
chmod +x ~/bin/openldap-backup.sh
```

### LDIF Import (Restore)

**Import LDIF file:**
```bash
ldapadd -x -H ldap://127.0.0.1:3389 -D "cn=admin,dc=example,dc=com" -W -f backup.ldif
```

**Import with continue on error:**
```bash
ldapadd -x -H ldap://127.0.0.1:3389 -D "cn=admin,dc=example,dc=com" -W -c -f backup.ldif
```

**Full restore (requires empty database):**
```bash
# Stop service
systemctl --user stop container-openldap

# Remove volumes
podman volume rm openldap-data openldap-config

# Recreate volumes
podman volume create openldap-data
podman volume create openldap-config

# Start service (initializes database)
systemctl --user start container-openldap
sleep 10

# Import data
ldapadd -x -H ldap://127.0.0.1:3389 -D "cn=admin,dc=example,dc=com" -W -f backup.ldif
```

### Volume Backup

**Backup volumes:**
```bash
# Stop service
systemctl --user stop container-openldap

# Find volume paths
DATA_PATH=$(podman volume inspect openldap-data --format '{{.Mountpoint}}')
CONFIG_PATH=$(podman volume inspect openldap-config --format '{{.Mountpoint}}')

# Create backup
sudo tar -czf openldap-volumes-backup-$(date +%Y%m%d).tar.gz \
  -C "$(dirname $DATA_PATH)" "$(basename $DATA_PATH)" \
  -C "$(dirname $CONFIG_PATH)" "$(basename $CONFIG_PATH)"

# Start service
systemctl --user start container-openldap
```

**Restore volumes:**
```bash
# Stop service
systemctl --user stop container-openldap

# Remove volumes
podman volume rm openldap-data openldap-config

# Recreate volumes
podman volume create openldap-data
podman volume create openldap-config

# Extract backup
sudo tar -xzf openldap-volumes-backup.tar.gz -C ~/.local/share/containers/storage/volumes/

# Fix permissions
sudo chown -R $(id -u):$(id -g) ~/.local/share/containers/storage/volumes/openldap-*

# Start service
systemctl --user start container-openldap
```

## Maintenance

### Log Management

**View logs:**
```bash
# Container logs
podman logs openldap
podman logs -f openldap  # Follow mode
podman logs --tail 100 openldap  # Last 100 lines

# Systemd logs
journalctl --user -u container-openldap -f
journalctl --user -u container-openldap --since "1 hour ago"
```

**Log rotation:**

Logs are automatically managed by systemd. Configuration in `/etc/systemd/journald.conf`:

```ini
[Journal]
SystemMaxUse=500M
SystemMaxFileSize=50M
```

### Database Maintenance

**Check database integrity:**
```bash
podman exec openldap slapcat -v > /dev/null
```

**Reindex database:**
```bash
# Stop service
systemctl --user stop container-openldap

# Reindex (inside stopped container)
podman run --rm \
  -v openldap-data:/var/lib/ldap:Z \
  -v openldap-config:/etc/ldap/slapd.d:Z \
  docker.io/osixia/openldap:1.5.0 \
  slapindex

# Start service
systemctl --user start container-openldap
```

**Compact database:**
```bash
# Export data
ldapsearch -x -H ldap://127.0.0.1:3389 -D "cn=admin,dc=example,dc=com" -W \
  -b "dc=example,dc=com" -LLL > export.ldif

# Stop service and recreate volumes
systemctl --user stop container-openldap
podman volume rm openldap-data openldap-config
podman volume create openldap-data
podman volume create openldap-config

# Start service
systemctl --user start container-openldap
sleep 10

# Import data
ldapadd -x -H ldap://127.0.0.1:3389 -D "cn=admin,dc=example,dc=com" -W -f export.ldif
```

## Monitoring

### Container Health

```bash
# Container status
podman ps --filter name=openldap

# Resource usage
podman stats openldap

# Container inspect
podman inspect openldap

# Health check
podman healthcheck run openldap
```

### LDAP Server Status

```bash
# Check if LDAP is responding
ldapsearch -x -H ldap://127.0.0.1:3389 -b "" -s base "(objectclass=*)" namingContexts

# Check LDAPS
ldapsearch -x -H ldaps://127.0.0.1:6636 -b "" -s base "(objectclass=*)" namingContexts -o tls_reqcert=allow
```

## Uninstallation

```bash
# Stop and disable service
systemctl --user stop container-openldap
systemctl --user disable container-openldap

# Remove service file
rm ~/.config/systemd/user/container-openldap.service
systemctl --user daemon-reload

# Remove container
podman rm -f openldap

# Remove volumes (WARNING: Deletes all data!)
podman volume rm openldap-data openldap-config

# Optional: Remove certificates volume
podman volume rm openldap-certs

# Remove image
podman rmi docker.io/osixia/openldap:1.5.0

# Remove configuration
rm -rf ~/.config/openldap

# Optional: Remove backups
rm -rf ~/backups/openldap
```

---

**Remember:** This container uses an outdated image with known security vulnerabilities. Use only for local development and never expose it to the internet!
