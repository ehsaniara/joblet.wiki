# Installation Guide

This guide covers different ways to install and set up Joblet for various environments.

## 📋 Prerequisites

### System Requirements

#### Linux (Production/Server)

- **OS**: Linux with kernel 4.6+ (for cgroup namespaces)
- **Architecture**: x86_64
- **RAM**: 2GB+ recommended
- **Disk**: 1GB+ free space
- **Network**: Port 50051 open for gRPC communication
- **Permissions**: Root access for namespace and cgroup operations

#### macOS/Windows (RNX Client Only)

- **macOS**: 10.14+ (Intel/Apple Silicon)
- **Windows**: Windows 10+
- **RAM**: 512MB+ for RNX client

### Software Dependencies

```bash
# Check kernel version (Linux only)
uname -r  # Should be 4.6+

# Check cgroups v2 support (Linux only)
mount | grep cgroup2

# Check if systemd is available (Linux only)
systemctl --version
```

## 🚀 Quick Install (Automated)

### Option 1: Automated Local Setup

```bash
# Clone the repository
git clone https://github.com/ehsaniara/joblet.git
cd joblet

# Complete local setup (builds, certs, service)
make setup-dev

# Build all components
make all
```

### Option 2: Remote Server Setup

```bash
# Clone locally
git clone https://github.com/ehsaniara/joblet.git
cd joblet

# Deploy to remote server (passwordless sudo required)
make setup-remote-passwordless REMOTE_HOST=your-server.com

# Download client certificates
make config-download
```

## 🔧 Manual Installation

### Step 1: Build Binaries

```bash
# Build all components
make all

# Or build individually
make joblet  # Linux server binary
make rnx     # RNX client (cross-platform)
```

### Step 2: Install Joblet Server (Linux Only)

```bash
# Create installation directory
sudo mkdir -p /opt/joblet

# Copy binary
sudo cp bin/joblet /opt/joblet/
sudo chmod +x /opt/joblet/joblet

# Install systemd service
sudo cp scripts/joblet.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable joblet
```

### Step 3: Generate Certificates

```bash
# Generate certificates with embedded config
export JOBLET_SERVER_ADDRESS="your-server-ip"
sudo ./scripts/certs_gen_embedded.sh

# This creates:
# - /opt/joblet/config/joblet-config.yml (server config with embedded certs)
# - /opt/joblet/config/rnx-config.yml (client config with embedded certs)
```

### Step 4: Start Service

```bash
# Start the service
sudo systemctl start joblet

# Check status
sudo systemctl status joblet

# View logs
sudo journalctl -u joblet -f
```

## 🔧 Platform-Specific Setup

### Ubuntu/Debian

```bash
# Install dependencies
sudo apt update
sudo apt install -y build-essential git openssl

# Enable cgroups v2 if needed
sudo systemctl edit systemd-system.conf
# Add: DefaultCPUAccounting=yes
# Add: DefaultMemoryAccounting=yes
sudo systemctl daemon-reexec
```

### CentOS/RHEL/Rocky

```bash
# Install dependencies
sudo dnf install -y gcc git openssl

# Enable cgroups v2
sudo grubby --update-kernel=ALL --args="systemd.unified_cgroup_hierarchy=1"
sudo reboot
```

### Arch Linux

```bash
# Install dependencies
sudo pacman -S go git openssl

# Cgroups v2 is usually enabled by default
```

## 🔐 Security Configuration

### Firewall Setup

```bash
# UFW (Ubuntu)
sudo ufw allow 50051/tcp

# Firewalld (CentOS/RHEL)
sudo firewall-cmd --permanent --add-port=50051/tcp
sudo firewall-cmd --reload

# iptables
sudo iptables -A INPUT -p tcp --dport 50051 -j ACCEPT
```

### SELinux (if enabled)

```bash
# Allow network connections
sudo setsebool -P nis_enabled 1

# Or create custom policy
sudo semanage port -a -t http_port_t -p tcp 50051
```

## 🧪 Development Setup

### Prerequisites

```bash
# Install Go 1.24+
go version  # Should show 1.24+

# Install development tools
go install github.com/maxbrunsfeld/counterfeiter/v6@latest
```

### Development Build

```bash
# Clone repository
git clone https://github.com/ehsaniara/joblet.git
cd joblet

# Setup development environment
make setup-dev

# Run tests
make test

# Start development server
./bin/joblet
```

## 📱 RNX Client Setup

### Download Pre-built Binary

```bash
# Linux
wget https://github.com/ehsaniara/joblet/releases/latest/download/rnx-linux-amd64.tar.gz
tar -xzf rnx-linux-amd64.tar.gz
sudo mv rnx-linux-amd64 /usr/local/bin/rnx

# macOS (Intel)
wget https://github.com/ehsaniara/joblet/releases/latest/download/rnx-darwin-amd64.tar.gz
tar -xzf rnx-darwin-amd64.tar.gz
sudo mv rnx-darwin-amd64 /usr/local/bin/rnx

# macOS (Apple Silicon)
wget https://github.com/ehsaniara/joblet/releases/latest/download/rnx-darwin-arm64.tar.gz
tar -xzf rnx-darwin-arm64.tar.gz
sudo mv rnx-darwin-arm64 /usr/local/bin/rnx

# Windows
# Download rnx-windows-amd64.exe from releases
```

### Build from Source

```bash
# Any platform
git clone https://github.com/ehsaniara/joblet.git
cd joblet
make rnx
```

## ✅ Verification

### Test Server Installation

```bash
# Check service status
sudo systemctl status joblet

# Test certificate generation
sudo ls -la /opt/joblet/config/

# Test gRPC endpoint
telnet your-server 50051
```

### Test RNX Client

```bash
# Download client config from server
scp user@server:/opt/joblet/config/rnx-config.yml ~/.rnx/

# Test connection
rnx --config ~/.rnx/rnx-config.yml list

# Or use auto-discovery
rnx list  # Will find config/rnx-config.yml automatically
```

## 🔧 Troubleshooting Installation

### Common Issues

**Certificate Permission Errors**

```bash
# Fix certificate permissions
sudo chown $USER:$USER ~/.rnx/rnx-config.yml
chmod 600 ~/.rnx/rnx-config.yml
```

**Service Won't Start**

```bash
# Check logs
sudo journalctl -u joblet -n 50

# Check cgroup permissions
ls -la /sys/fs/cgroup/

# Verify binary permissions
ls -la /opt/joblet/joblet
```

**Connection Refused**

```bash
# Check if service is listening
sudo ss -tlnp | grep 50051

# Test TLS connection
openssl s_client -connect your-server:50051
```

## 🔄 Upgrade Process

### Upgrading Server

```bash
# Stop service
sudo systemctl stop joblet

# Backup current installation
sudo cp -r /opt/joblet /opt/joblet.backup

# Deploy new version
make deploy-passwordless REMOTE_HOST=your-server

# Verify upgrade
sudo systemctl status joblet
```

### Upgrading RNX Client

```bash
# Download latest version
wget https://github.com/ehsaniara/joblet/releases/latest/download/rnx-$(uname -s | tr '[:upper:]' '[:lower:]')-$(uname -m).tar.gz

# Replace existing binary
tar -xzf rnx-*.tar.gz
sudo mv rnx-* /usr/local/bin/rnx
```

---

**Next Steps**: After installation, see the [Basic Usage](Basic-Usage) guide to start using Joblet.