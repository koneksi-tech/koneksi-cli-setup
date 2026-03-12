# Koneksi CLI Installation & Usage Guide

## Table of Contents

- [System Requirements](#system-requirements)
- [Installation Methods](#installation-methods)
  - [Linux](#linux)
  - [macOS](#macos)
  - [Windows](#windows)
- [Developer Guide](#developer-guide)
- [Troubleshooting](#troubleshooting)

---

## System Requirements

### Minimum Requirements

- **OS**: Linux (Amazon Linux, Ubuntu, RHEL), macOS 10.15+, Windows Server 2016+, Ubuntu 22.04+
- **Architecture**: x86_64/AMD64 (ARM64 for macOS M1/M2)
- **RAM**: 512MB minimum, 1GB recommended
- **Disk Space**: 100MB for binaries and logs
- **Network**: Internet connection for initial download

### Prerequisites

- **Linux/macOS**: `curl` command-line tool
- **Windows**: `curl` (included in Windows 10/Server 2016+)
- **Optional**: `tmux` or `screen` for Linux/macOS session management

---

## Installation Methods

### Linux

1. **Download the setup script:**

   ```bash
   wget https://raw.githubusercontent.com/koneksi-tech/koneksi-cli-setup/main/setup-linux.sh
   chmod +x setup-linux.sh
   ```
   or get directly from https://github.com/koneksi-tech/koneksi-cli-setup

2. **Run the installer:**

   ```bash
   ./setup-linux.sh
   ```

### macOS

1. **Download the setup script:**

   ```bash
   curl -O https://raw.githubusercontent.com/koneksi-tech/koneksi-cli-setup/main/setup-macos.sh
   chmod +x setup-macos.sh
   ```
   or get directly from https://github.com/koneksi-tech/koneksi-cli-setup

2. **Run the installer:**

   ```bash
   ./setup-macos.sh
   ```

### Windows (using powershell)

1. **Download the setup script:**

   ```powershell
   Invoke-WebRequest -Uri https://raw.githubusercontent.com/koneksi-tech/koneksi-cli-setup/main/setup-windows.ps1 -OutFile setup-windows.ps1
   ```
   or get directly from https://github.com/koneksi-tech/koneksi-cli-setup

2. **Run as Administrator (recommended):**

   ```powershell
   Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
   ./setup-windows.ps1
   ```

### Installation Options
   - Option 1: Install Koneksi Engine & CLI
   - Option 2: Run existing installation
   - Option 3: Install both and run (Recommended for initial installation)
   - Option 4: Exit
---

## Developer Guide

The Koneksi CLI provides various commands for interacting with the engine and managing operations.

**Command reference:**  
- **[Command Guide (GitHub)](https://github.com/koneksi-tech/koneksi-cli/blob/main/docs/COMMANDGUIDE.md)** — Full list of CLI commands and options.  
- [Koneksi CLI Guide (GitBook)](https://koneksi-1.gitbook.io/docs/command-line-tools/unified-cli/command-guides) — Documentation and usage guides.

#### Basic Commands

```bash
# Check version
koneksi version

# Health check
koneksi health
```

#### Authentication

```bash
# Login with credentials
koneksi auth login --email "user@example.com" --password "yourpassword" 

# Logout
koneksi auth logout
```

### Backup & Recovery Scenario

#### Backup Operations
1. File Upload
```bash
# Upload file
koneksi file upload --file-path "/path/to/file.txt"
```
2. Folder Upload
```bash
# Upload directory
koneksi directory upload --path "/path/to/directory"
```
3. Real-time backups
```bash
# Create realtime backup config
koneksi realtime-backup config create --path "/path/to/directory"

# Verify current backup location
koneksi realtime-backup config read

# Synchronize Realtime Backup Config
koneksi realtime-backup config sync

# Verify watcher status
koneksi realtime-backup watcher status

# Verify directory stats
koneksi realtime-backup directory stats --path "/recovery/path"

# Read realtime-backup queues
koneksi realtime-backup queue read

# Retry upload realtime-backup queue
koneksi realtime-backup queue retry-upload --queue-id "6872514c6d0ee8a367c7aa1d"

# Delete realtime-backup queues
koneksi realtime-backup queues delete --queue-id "6872514c6d0ee8a367c7aa1d"

# Start the realtime backup process for configured directories
koneksi realtime-backup realtime start

# Synchronize realtime backups
koneksi realtime-backup realtime sync

```

#### Verify Backups

```bash
# List root directory content
koneksi directory read

# List specific directory content
koneksi directory read --directory-id "6899f1bbdafb251035d62d67"
```

#### Recovery Operations

```bash
# Create recovery request (it will start the initial recovery process)
koneksi recovery request --path "/path/to/recovery-path" --scope "full"

# List recovery requests (view recovery requests history)
koneksi recovery list

# Read recovery request (view a specific recovery request)
koneksi recovery read --request-id "6872514c6d0ee8a367c7aa1d"

# List recovery request queue items (view all pending files to recover)
koneksi recovery list-queue --recovery-id "6899e7cedafb251035d62d66" --page 1 --limit 50

# Process recovery queue
koneksi recovery process-queue --item-id "6872514c6d0ee8a367c7aa1d"

# Update recovery request (Update recovery path or scope)
koneksi recovery update-request --recovery-id "6872514c6d0ee8a367c7aa1d" --path "/recovery/path" --scope "point_in_time" --start-date "2021-01-01T00:00:00Z" --end-date "2021-01-02T23:59:59Z"

# Update Request status
koneksi recovery update-request-status --recovery-id "6872514c6d0ee8a367c7aa1d" --status "in_progress"

# Retrieve the scope or details of a recovery request
koneksi recovery get-request-scope --recovery-id "6872514c6d0ee8a367c7aa1d"

# Read Recovery Queue details
koneksi recovery read-queue --queue-item-id "6872514c6d0ee8a367c7aa1d" --page 1 --limit 50

# Retry all recovery queue items
koneksi recovery retry-all-queue-item --queue-item-id "6872514c6d0ee8a367c7aa1d"

# Retry a recovery queue item
koneksi recovery retry-queue-item --queue-item-id "6872514c6d0ee8a367c7aa1d"

# Start recovery request
koneksi recovery start --request-id "6872514c6d0ee8a367c7aa1d"

# Delete recovery request (force stop ongoing recovery or remove recovery request from history)
koneksi recovery delete --recovery-id "6872514c6d0ee8a367c7aa1d"

# Delete recovery queue item
koneksi recovery delete-queue-item --item-id "6872514c6d0ee8a367c7aa1d"

```

### Engine Service Monitoring

**Monitor logs:**

```bash
# Linux/macOS
tail -f koneksi-engine/koneksi-engine.log

# Windows
//cmd
type koneksi-engine\koneksi-engine.log

// powershell
Get-Content .\koneksi-engine\koneksi-engine.log -Wait
```

**Check process status:**

```bash
# Linux/macOS
ps aux | grep koneksi

# Windows
// cmd
tasklist | findstr /i koneksi

// powershell
Get-Process | Where-Object { $_.Name -like "*koneksi*" } | Select-Object Name, Id, CPU, WorkingSet
```

---

## Troubleshooting

### Common Issues

**1. Permission Denied (Linux/macOS)**

```bash
chmod +x koneksi-engine/koneksi
chmod +x koneksi-cli/koneksi
```

**2. Port Already in Use**

```bash
# Find process using port
lsof -i :3080  # Linux/macOS
netstat -ano | findstr :3080  # Windows

# Kill process
kill -9 <PID>  # Linux/macOS
taskkill /PID <PID> /F  # Windows
```

**3. Connection Refused**

- Check firewall settings
- Verify API_URL in .env file
- Ensure network connectivity

**4. Engine connection failed**
```
request failed: Get "http://localhost:3080/check-health": dial tcp [::1]:3080: connectex: No connection could be made because the target machine actively refused it..
Please ensure the engine service is running and accessible.
```

- Make sure Engine service is running by checking:
```
lsof -i :3080  # Linux/macOS
netstat -ano | findstr :3080  # Windows
```
- If there's no task/service running, we need to run the setup CLI setup again and choose Option 2.
  
---

## Support & Resources

**GitHub Issues**:
  - Engine: [github.com/koneksi-tech/koneksi-engine-updates/issues](https://github.com/koneksi-tech/koneksi-engine-updates/issues)
  - CLI: [github.com/koneksi-tech/koneksi-cli-updates/issues](https://github.com/koneksi-tech/koneksi-cli-updates/issues)
---

## License

Copyright © 2025 Koneksi Tech. All rights reserved.
