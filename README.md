# Podman Container Configurations

A collection of rootless Podman container configurations with systemd --user integration for automated container management.

## Overview

This repository contains production-ready container configurations that:
- Run rootless (enhanced security)
- Auto-start on system boot via systemd --user
- Include comprehensive documentation
- Follow best practices for resource management
- Are easy to deploy and maintain

## Available Containers

### PostgreSQL 16
**Location:** [`postgres/`](postgres/)

Production-ready PostgreSQL 16 database server with:
- Automatic startup via systemd --user
- Network binding on specific interfaces (192.168.56.101:5432, 127.0.0.1:5432)
- Resource limits (4 CPUs, 4GB RAM)
- Persistent data storage
- Health checks
- UTF-8 encoding with en_US.UTF-8 locale

### OpenLDAP
**Location:** [`openldap/`](openldap/)

⚠️ **Development-only** OpenLDAP directory server (uses outdated image with security vulnerabilities):
- Automatic startup via systemd --user
- Network binding on specific interfaces (192.168.56.101:3389/6636, 127.0.0.1:3389/6636)
- Port mapping for rootless operation (3389→389 LDAP, 6636→636 LDAPS)
- Resource limits (2 CPUs, 2GB RAM)
- Persistent data and configuration storage
- TLS/SSL support with self-signed certificates
- Comprehensive user management and ACL documentation
- **FOR LOCAL DEVELOPMENT ONLY - DO NOT EXPOSE TO INTERNET**