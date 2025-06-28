# Troubleshooting Guide

This guide helps diagnose and resolve common issues with Job Worker deployment, configuration, and operation.

## 🚨 Quick Diagnostic Commands

### System Health Check

```bash
#!/bin/bash
# Quick system health check script

echo "=== Job Worker Health Check ==="

# Service status
echo "1. Service Status:"
sudo systemctl is-active worker && echo "✅ Service is running" || echo "❌ Service is not running"
sudo systemctl is-enabled worker && echo "✅ Service is enabled" || echo "❌ Service is not enabled"

# Network connectivity
echo -e "\n2. Network Status:"
sudo ss -tlnp | grep 50051 && echo "✅ Service is listening on port 50051" || echo "❌ Service not listening"

# Certificate status
echo -e "\n3. Certificate Status:"
[ -f /opt/worker/certs/server-cert.pem ] && echo "✅ Server certificate exists" || echo "❌ Server certificate missing"
[ -f /opt/worker/certs/ca-cert.pem ] && echo "✅ CA certificate exists" || echo "❌ CA certificate missing"

# Cgroups status
echo -e "\n4. Cgroups Status:"
[ -d /sys/fs/cgroup/worker.slice/worker.service ] && echo "✅ Cgroup delegation working" || echo "❌ Cgroup delegation not working"

# Platform requirements
echo -e "\n5. Platform Requirements:"
uname -r | awk -F. '{if($1>=4 && $2>=6) print "✅ Kernel version sufficient ("$0")"  else print "❌ Kernel too old ("$0"), need 4.6+"}'
mount | grep -q cgroup2 && echo "✅ Cgroups v2 available" || echo "❌ Cgroups v2 not available"

echo -e "\n=== Health Check Complete ==="
```

## 🔧 Service Issues

### Service Won't Start

#### Symptoms

```bash
sudo systemctl start worker
# Job for worker.service failed because the control process exited with error code.
```

#### Diagnosis Steps

```bash
# 1. Check service status
sudo systemctl status worker -l

# 2. Check service logs
sudo journalctl -u worker -n 50 --no-pager

# 3. Check systemd service file
sudo systemctl cat worker

# 4. Verify binary exists and is executable
ls -la /opt/worker/worker
file /opt/worker/worker

# 5. Check dependencies
ldd /opt/worker/worker
```

#### Common Causes and Solutions

**Binary Missing or Not Executable**

```bash
# Fix: Reinstall binary
sudo cp bin/worker /opt/worker/
sudo chmod +x /opt/worker/worker
sudo chown root:root /opt/worker/worker
```

**Certificate Issues**

```bash
# Check certificate files
sudo ls -la /opt/worker/certs/

# Regenerate certificates if missing
sudo /opt/worker/certs_gen.sh

# Fix certificate permissions
sudo chmod 600 /opt/worker/certs/*-key.pem
sudo chmod 644 /opt/worker/certs/*-cert.pem
```

**Port Already in Use**

```bash
# Check what's using port 50051
sudo ss -tlnp | grep 50051
sudo lsof -i :50051

# Kill conflicting process
sudo kill $(sudo lsof -t -i:50051)
```

**Cgroup Issues**

```bash
# Check cgroup hierarchy
ls -la /sys/fs/cgroup/worker.slice/

# Fix systemd delegation
sudo systemctl daemon-reload
sudo systemctl restart systemd

# Verify cgroup controllers
cat /sys/fs/cgroup/worker.slice/worker.service/cgroup.controllers
```

### Service Starts But Can't Connect

#### Symptoms

```bash
./cli run echo test
# failed to connect to server: connection refused
```

#### Diagnosis Steps

```bash
# 1. Verify service is listening
sudo ss -tlnp | grep 50051

# 2. Test local connectivity
telnet localhost 50051

# 3. Test TLS handshake
echo | openssl s_client -connect localhost:50051

# 4. Check firewall
sudo ufw status
sudo iptables -L | grep 50051

# 5. Check service logs for bind errors
sudo journalctl -u worker | grep -i bind
```

#### Solutions

**Service Not Binding to Interface**

```bash
# Check if service is only binding to localhost
sudo ss -tlnp | grep 50051
# Should show 0.0.0.0:50051, not 127.0.0.1:50051

# Fix: Check systemd service file
sudo systemctl edit worker
# Add override if needed:
# [Service]
# Environment="BIND_ADDRESS=0.0.0.0:50051"
```

**Firewall Blocking Connections**

```bash
# UFW
sudo ufw allow 50051/tcp

# iptables
sudo iptables -A INPUT -p tcp --dport 50051 -j ACCEPT

# firewalld
sudo firewall-cmd --permanent --add-port=50051/tcp
sudo firewall-cmd --reload
```

## 🔐 Certificate Issues

### TLS Handshake Failures

#### Symptoms

```bash
./cli run echo test
# failed to connect to server: tls: bad certificate
```

#### Diagnosis Steps

```bash
# 1. Test TLS connection
echo | openssl s_client -connect your-server:50051 -servername worker

# 2. Verify certificate chain
openssl verify -CAfile certs/ca-cert.pem certs/client-cert.pem

# 3. Check certificate expiration
openssl x509 -in certs/client-cert.pem -enddate -noout
openssl x509 -in /opt/worker/certs/server-cert.pem -enddate -noout

# 4. Check certificate subject and SAN
openssl x509 -in /opt/worker/certs/server-cert.pem -text -noout | grep -A 10 "Subject Alternative Name"

# 5. Verify client certificate role
openssl x509 -in certs/client-cert.pem -subject -noout | grep OU
```

#### Common Certificate Problems

**Expired Certificates**

```bash
# Check expiration
for cert in /opt/worker/certs/*-cert.pem certs/*.pem; do
    echo "Checking $cert:"
    openssl x509 -in "$cert" -enddate -noout
done

# Regenerate expired certificates
sudo /opt/worker/certs_gen.sh
make certs-download-admin-simple
```

**Wrong Certificate Authority**

```bash
# Verify CA matches
diff certs/ca-cert.pem <(ssh server "cat /opt/worker/certs/ca-cert.pem")

# Re-download CA certificate
scp server:/opt/worker/certs/ca-cert.pem certs/
```

**Server Name Mismatch**

```bash
# Check server certificate SAN
openssl x509 -in /opt/worker/certs/server-cert.pem -text -noout | grep -A 5 "Subject Alternative Name"

# Should include your server hostname/IP
# If not, regenerate with correct SAN:
sudo /opt/worker/certs_gen.sh
```

**Client Certificate Role Issues**

```bash
# Check client certificate OU (role)
openssl x509 -in certs/client-cert.pem -subject -noout
# Should show: OU=admin or OU=viewer

# Download correct certificate type
make certs-download-admin-simple    # For admin access
make certs-download-viewer          # For viewer access
```

### Certificate Permission Errors

#### Symptoms

```bash
./cli run echo test
# failed to load client cert/key: permission denied
```

#### Solutions

```bash
# Fix local certificate permissions
chmod 600 certs/*-key.pem
chmod 644 certs/*-cert.pem
chown $USER:$USER certs/*

# Fix server certificate permissions
ssh server "sudo chmod 600 /opt/worker/certs/*-key.pem"
ssh server "sudo chmod 644 /opt/worker/certs/*-cert.pem"
ssh server "sudo chown root:root /opt/worker/certs/*"
```

## 🔄 Job Execution Issues

### Jobs Stuck in INITIALIZING

#### Symptoms

```bash
./cli list
# 123 INITIALIZING StartTime: 2025-01-20T10:30:15Z Command: echo test
```

#### Diagnosis Steps

```bash
# 1. Check job logs
./cli log 123

# 2. Check server logs
sudo journalctl -u worker -f

# 3. Check for process
ps aux | grep job-123

# 4. Check cgroup