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