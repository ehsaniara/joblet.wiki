# Installation Guide

This guide covers different ways to install and set up Job Worker for various environments.

## 📋 Prerequisites

### System Requirements

#### Linux (Production/Server)
- **OS**: Linux with kernel 4.6+ (for cgroup namespaces)
- **Architecture**: x86_64
- **RAM**: 2GB+ recommended
- **Disk**: 1GB+ free space
- **Network**: Port 50051 open for gRPC communication
- **Permissions**: Root access for namespace and cgroup operations

#### macOS/Windows (CLI Client Only)
- **macOS**: 10.14+ (Intel/Apple Silicon)
- **Windows**: Windows 10+
- **RAM**: 512MB+ for CLI client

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
git clone https://github.com/ehsaniara/worker.git
cd worker

# Complete local setup (builds, certs, service)
make deploy

# Setup CLI certificates
make setup-cli
```

### Option 2: Remote Server Setup

```bash
# Clone locally
git clone https://github.com/ehsaniara/worker.git
cd worker

# Deploy to remote server (passwordless sudo required)
make setup-remote-passwordless REMOTE_HOST=your-server.com

# Download client certificates
make certs-download-admin-simple
```

## 🔧 Manual Installation

### Step 1: Build Binaries

```bash
# Build all components
make all

# Or build individually
make worker  # Linux server binary
make cli     # CLI client (cross-platform)
```

### Step 2: Install Server (Linux Only)

```bash
# Create installation directory
sudo mkdir -p /opt/worker

# Copy binary
sudo cp bin/worker /opt/worker/
sudo chmod +x /opt/worker/worker

# Install systemd service
sudo cp worker.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable worker
```

### Step 3: Generate Certificates

```bash
# Generate all certificates
make certs-local

# Or manually
chmod +x etc/certs_gen.sh
sudo ./etc/certs_gen.sh
```

### Step 4: Start Service

```bash
# Start the service
sudo systemctl start worker

# Check status
sudo systemctl status worker

# View logs
sudo journalctl -u worker -f
```

## 🐳 Container Installation

### Docker Deployment

```dockerfile
# Dockerfile
FROM golang:1.21-alpine AS builder
WORKDIR /app
COPY . .
RUN go build -o worker ./cmd/worker

FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /opt/worker
COPY --from=builder /app/worker .
COPY --from=builder /app/etc/certs_gen.sh ./certs_gen.sh
RUN chmod +x worker certs_gen.sh
EXPOSE 50051
CMD ["./worker"]
```

```bash
# Build and run
docker build -t worker .
docker run -d \
  --name worker \
  --privileged \
  --pid=host \
  -p 50051:50051 \
  -v /sys/fs/cgroup:/sys/fs/cgroup:rw \
  -e WORKER_MODE=server \
  worker
```

### Docker Compose

```yaml
# docker-compose.yml
version: '3.8'
services:
  worker:
    build: .
    container_name: worker
    privileged: true
    pid: host
    ports:
      - "50051:50051"
    volumes:
      - /sys/fs/cgroup:/sys/fs/cgroup:rw
      - ./certs:/opt/worker/certs
    environment:
      - WORKER_MODE=server
      - LOG_LEVEL=INFO
    restart: unless-stopped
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
# Install Go 1.21+
go version  # Should show 1.21+

# Install development tools
go install github.com/maxbrunsfeld/counterfeiter/v6@latest
```

### Development Build

```bash
# Clone repository
git clone https://github.com/ehsaniara/worker.git
cd worker

# Setup development environment
make setup-dev

# Run tests
make test

# Start development server
./bin/worker
```

## 📱 CLI Client Setup

### Download Pre-built Binary

```bash
# Linux
wget https://github.com/ehsaniara/worker/releases/latest/download/worker-cli-linux-amd64.tar.gz
tar -xzf worker-cli-linux-amd64.tar.gz
sudo mv worker-cli-linux-amd64 /usr/local/bin/worker-cli

# macOS (Intel)
wget https://github.com/ehsaniara/worker/releases/latest/download/worker-cli-darwin-amd64.tar.gz
tar -xzf worker-cli-darwin-amd64.tar.gz
sudo mv worker-cli-darwin-amd64 /usr/local/bin/worker-cli

# macOS (Apple Silicon)
wget https://github.com/ehsaniara/worker/releases/latest/download/worker-cli-darwin-arm64.tar.gz
tar -xzf worker-cli-darwin-arm64.tar.gz
sudo mv worker-cli-darwin-arm64 /usr/local/bin/worker-cli
```

### Build from Source

```bash
# Any platform
git clone https://github.com/ehsaniara/worker.git
cd worker
make cli
```

## ✅ Verification

### Test Server Installation

```bash
# Check service status
sudo systemctl status worker

# Test certificate generation
sudo ls -la /opt/worker/certs/

# Test gRPC endpoint
telnet your-server 50051
```

### Test CLI Client

```bash
# Setup certificates (from server)
scp user@server:/opt/worker/certs/ca-cert.pem ./certs/
scp user@server:/opt/worker/certs/admin-client-cert.pem ./certs/client-cert.pem
scp user@server:/opt/worker/certs/admin-client-key.pem ./certs/client-key.pem

# Test connection
./cli --server your-server:50051 run echo "Hello World"
```

## 🔧 Troubleshooting Installation

### Common Issues

**Certificate Permission Errors**
```bash
# Fix certificate permissions
sudo chown $USER:$USER ./certs/*
chmod 600 ./certs/*-key.pem
chmod 644 ./certs/*-cert.pem
```

**Service Won't Start**
```bash
# Check logs
sudo journalctl -u worker -n 50

# Check cgroup permissions
ls -la /sys/fs/cgroup/

# Verify binary permissions
ls -la /opt/worker/worker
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
sudo systemctl stop worker

# Backup current installation
sudo cp -r /opt/worker /opt/worker.backup

# Deploy new version
make deploy-passwordless REMOTE_HOST=your-server

# Verify upgrade
sudo systemctl status worker
```

### Upgrading CLI

```bash
# Download latest version
wget https://github.com/ehsaniara/worker/releases/latest/download/worker-cli-$(uname -s | tr '[:upper:]' '[:lower:]')-$(uname -m).tar.gz

# Replace existing binary
tar -xzf worker-cli-*.tar.gz
sudo mv worker-cli-* /usr/local/bin/worker-cli
```

---

**Next Steps**: After installation, see the [Basic Usage](Basic-Usage) guide to start using Job Worker.