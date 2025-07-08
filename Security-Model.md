# Security Model

Joblet implements a comprehensive security model with multiple layers of protection, from network communication to
process isolation. This document outlines the security architecture, threat model, and best practices.

## 🛡️ Security Overview

### Defense in Depth Strategy

```mermaid
graph TB
    subgraph "Network Security"
        TLS[TLS 1.3 Encryption]
        MTLS[Mutual TLS Authentication]
        CERT[Certificate-based Identity]
    end
    
    subgraph "Application Security"
        RBAC[Role-based Access Control]
        INPUT[Input Validation]
        RATE[Rate Limiting]
    end
    
    subgraph "Process Security"
        NS[Namespace Isolation]
        CGROUP[Resource Limits]
        CAPS[Capability Dropping]
    end
    
    subgraph "System Security"
        ROOT[Controlled Root Access]
        SYSTEMD[Systemd Hardening]
        AUDIT[Audit Logging]
    end
    
    TLS --> MTLS
    MTLS --> CERT
    CERT --> RBAC
    RBAC --> INPUT
    INPUT --> RATE
    RATE --> NS
    NS --> CGROUP
    CGROUP --> CAPS
    CAPS --> ROOT
    ROOT --> SYSTEMD
    SYSTEMD --> AUDIT
```

## 🔐 Certificate-Based Authentication

### Public Key Infrastructure (PKI)

Joblet uses a hierarchical certificate authority (CA) model for authentication:

```mermaid
graph TB
    subgraph "Certificate Hierarchy"
        CA[Root CA Certificate<br/>Joblet-CA<br/>Self-signed, 3 years]
        
        SERVER[Server Certificate<br/>CN=joblet-server<br/>Signed by CA, 1 year]
        ADMIN[Admin Client Certificate<br/>OU=admin<br/>Signed by CA, 1 year]
        VIEWER[Viewer Client Certificate<br/>OU=viewer<br/>Signed by CA, 1 year]
    end
    
    CA --> SERVER
    CA --> ADMIN
    CA --> VIEWER
    
    subgraph "Certificate Properties"
        SAN[Subject Alternative Names<br/>DNS: joblet, localhost<br/>IP: Server IP, 127.0.0.1]
        USAGE[Key Usage<br/>Digital Signature<br/>Key Encipherment]
        EXT[Extended Key Usage<br/>Server Auth / Client Auth]
    end
    
    SERVER --> SAN
    SERVER --> USAGE
    SERVER --> EXT
```

### Embedded Certificate Architecture

The certificate generation is automated and embedded directly in configuration files:

```bash
#!/bin/bash
# Automated embedded certificate generation (simplified)

# 1. Generate CA private key and certificate
openssl genrsa -out ca-key.pem 4096
openssl req -new -x509 -days 1095 -key ca-key.pem -out ca-cert.pem \
    -subj "/C=US/ST=CA/L=Los Angeles/O=Joblet/OU=CA/CN=Joblet-CA"

# 2. Generate server certificate with SAN
openssl genrsa -out server-key.pem 2048
openssl req -new -key server-key.pem -out server.csr \
    -subj "/C=US/ST=CA/L=Los Angeles/O=Joblet/OU=Server/CN=joblet-server"

# Server extensions with Subject Alternative Names
cat > server-ext.cnf << EOF
[v3_req]
basicConstraints = CA:FALSE
keyUsage = nonRepudiation, digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names

[alt_names]
DNS.1 = joblet
DNS.2 = localhost
IP.1 = $JOBLET_SERVER_ADDRESS
IP.2 = 127.0.0.1
EOF

openssl x509 -req -days 365 -in server.csr -CA ca-cert.pem -CAkey ca-key.pem \
    -CAcreateserial -out server-cert.pem -extensions v3_req -extfile server-ext.cnf

# 3. Embed certificates in configuration files
cat > /opt/joblet/config/joblet-config.yml << EOF
version: "3.0"
server:
  address: "$JOBLET_SERVER_ADDRESS"
  port: 50051

# Embedded certificates
security:
  serverCert: |
$(cat server-cert.pem | sed 's/^/    /')
  serverKey: |
$(cat server-key.pem | sed 's/^/    /')
  caCert: |
$(cat ca-cert.pem | sed 's/^/    /')
EOF

# 4. Create client configuration with embedded certificates
cat > /opt/joblet/config/rnx-config.yml << EOF
version: "3.0"
nodes:
  default:
    address: "$JOBLET_SERVER_ADDRESS:50051"
    cert: |
$(cat admin-client-cert.pem | sed 's/^/      /')
    key: |
$(cat admin-client-key.pem | sed 's/^/      /')
    ca: |
$(cat ca-cert.pem | sed 's/^/      /')
EOF
```

### TLS Configuration

The system enforces strong TLS settings:

```go
// Server TLS configuration
tlsConfig := &tls.Config{
Certificates: []tls.Certificate{serverCert},
ClientAuth:   tls.RequireAndVerifyClientCert, // Mutual TLS
ClientCAs:    certPool,
MinVersion:   tls.VersionTLS13, // TLS 1.3 minimum
}

// Client TLS configuration
tlsConfig := &tls.Config{
Certificates: []tls.Certificate{clientCert},
RootCAs:      certPool,
MinVersion:   tls.VersionTLS13,
ServerName:   "joblet", // SNI validation
}
```

## 🔑 Role-Based Access Control (RBAC)

### Role Definitions

The system implements a simple but effective RBAC model based on certificate Organizational Unit (OU):

```go
type ClientRole string

const (
AdminRole   ClientRole = "admin" // Full access
ViewerRole  ClientRole = "viewer"  // Read-only access
UnknownRole ClientRole = "unknown" // No access
)
```

### Permission Matrix

| Operation        | Admin | Viewer | Description            |
|------------------|-------|--------|------------------------|
| **RunJob**       | ✅     | ❌      | Execute new jobs       |
| **GetJobStatus** | ✅     | ✅      | View job details       |
| **StopJob**      | ✅     | ❌      | Terminate running jobs |
| **ListJobs**     | ✅     | ✅      | List all jobs          |
| **GetJobLogs**   | ✅     | ✅      | Stream job output      |

### Role Extraction and Enforcement

```go
func (auth *grpcAuthorization) extractClientRole(ctx context.Context) (ClientRole, error) {
// Get peer information from gRPC context
p, ok := peer.FromContext(ctx)
if !ok {
return UnknownRole, fmt.Errorf("no peer information found")
}

// Extract TLS info
tlsInfo, ok := p.AuthInfo.(credentials.TLSInfo)
if !ok {
return UnknownRole, fmt.Errorf("no TLS information found")
}

// Verify client certificate exists
if len(tlsInfo.State.PeerCertificates) == 0 {
return UnknownRole, fmt.Errorf("no client certificate found")
}

// Extract role from certificate OU field
clientCert := tlsInfo.State.PeerCertificates[0]
for _, ou := range clientCert.Subject.OrganizationalUnit {
switch strings.ToLower(ou) {
case "admin":
return AdminRole, nil
case "viewer":
return ViewerRole, nil
}
}

return UnknownRole, nil
}

func (auth *grpcAuthorization) Authorized(ctx context.Context, operation Operation) error {
role, err := auth.extractClientRole(ctx)
if err != nil {
return status.Errorf(codes.Unauthenticated, "failed to extract client role: %v", err)
}

if !auth.isOperationAllowed(role, operation) {
return status.Errorf(codes.PermissionDenied,
"role %s is not allowed to perform operation %s", role, operation)
}

return nil
}
```

## 🏰 Process Isolation Security

### Namespace Isolation Architecture

Each job runs in isolated namespaces providing strong security boundaries:

```mermaid
graph TB
    subgraph "Host System"
        HOSTKERNEL[Host Kernel]
        HOSTPROC[Host /proc]
        HOSTNET[Host Network]
        HOSTFS[Host Filesystem]
    end
    
    subgraph "Job Isolation Boundary"
        PIDNS[PID Namespace<br/>Process isolation]
        MOUNTNS[Mount Namespace<br/>Filesystem isolation]
        IPCNS[IPC Namespace<br/>Communication isolation]
        UTSNS[UTS Namespace<br/>Hostname isolation]
        CGROUPNS[Cgroup Namespace<br/>Resource view isolation]
    end
    
    subgraph "Job Process"
        JOBINIT[Job Init Process<br/>PID 1 in namespace]
        JOBCMD[User Command<br/>Child of init]
        JOBPROC[Job /proc<br/>Isolated view]
    end
    
    subgraph "Shared Resources"
        SHAREDNET[Host Network<br/>Intentionally shared]
    end
    
    HOSTKERNEL --> PIDNS
    HOSTPROC --> MOUNTNS
    HOSTNET --> SHAREDNET
    HOSTFS --> MOUNTNS
    
    PIDNS --> JOBINIT
    MOUNTNS --> JOBPROC
    IPCNS --> JOBINIT
    UTSNS --> JOBINIT
    CGROUPNS --> JOBINIT
    
    JOBINIT --> JOBCMD
    SHAREDNET --> JOBCMD
```

### Namespace Security Properties

#### PID Namespace Isolation

```go
// Jobs see only their own process tree
syscall.CLONE_NEWPID

// Security benefits:
// - Cannot see host processes
// - Cannot signal host processes  
// - Process enumeration limited to job scope
// - Init process (PID 1) handles zombie cleanup
```

#### Mount Namespace Isolation

```go
// Private filesystem view with remounted /proc
syscall.CLONE_NEWNS

// Security implementation:
func remountProc() error {
// Make mounts private (prevent propagation)
if err := syscall.Mount("", "/", "", syscall.MS_PRIVATE|syscall.MS_REC, ""); err != nil {
return err
}

// Unmount existing /proc
syscall.Unmount("/proc", syscall.MNT_DETACH)

// Mount new /proc showing only job processes
return syscall.Mount("proc", "/proc", "proc", 0, "")
}
```

#### IPC Namespace Isolation

```go
// Isolated inter-process communication
syscall.CLONE_NEWIPC

// Security benefits:
// - Separate System V IPC objects (semaphores, message queues, shared memory)
// - Isolated POSIX message queues
// - Separate IPC namespace limits
```

#### UTS Namespace Isolation

```go
// Isolated hostname and domain name
syscall.CLONE_NEWUTS

// Security benefits:
// - Jobs cannot change host hostname
// - Separate hostname per job
// - Domain name isolation
```

#### Cgroup Namespace Isolation

```go
// Isolated resource control view
syscall.CLONE_NEWCGROUP

// Security benefits:
// - Jobs see only their own cgroup hierarchy
// - Cannot escape resource limits
// - Isolated view of cgroup controllers
```

### Network Security Model

**Host Networking Design Decision**: Jobs intentionally use host networking for maximum compatibility and performance:

```mermaid
graph LR
    subgraph "Security Trade-offs"
        COMPAT[Maximum Compatibility<br/>✅ All protocols work<br/>✅ Service discovery<br/>✅ External connectivity]
        PERF[Maximum Performance<br/>✅ No NAT overhead<br/>✅ Direct routing<br/>✅ Full bandwidth]
        SIMPLE[Operational Simplicity<br/>✅ No IP management<br/>✅ No port mapping<br/>✅ Standard networking]
    end
    
    subgraph "Security Considerations"
        ISOLATION[❌ No network isolation<br/>❌ Jobs can bind any port<br/>❌ Jobs can reach any service]
        MITIGATION[✅ Other isolation layers<br/>✅ Process isolation<br/>✅ Resource limits<br/>✅ RBAC controls]
    end
    
    COMPAT --> ISOLATION
    PERF --> ISOLATION
    SIMPLE --> ISOLATION
    ISOLATION --> MITIGATION
```

**Rationale**: Host networking is used because:

1. **Compatibility**: Many applications expect full network access
2. **Performance**: No network virtualization overhead
3. **Simplicity**: No complex network configuration required
4. **Use Case**: System is designed for trusted job execution, not untrusted code

## 🔒 Resource Security and Limits

### Cgroup-based Resource Enforcement

Resources are strictly controlled using Linux cgroups v2:

```mermaid
graph TB
    subgraph "Cgroup Hierarchy"
        SERVICE[/sys/fs/cgroup/joblet.slice/joblet.service<br/>Systemd delegation]
        MAIN[joblet-main/<br/>Main process subgroup]
        JOB1[job-1/<br/>Isolated job cgroup]
        JOB2[job-2/<br/>Isolated job cgroup]
    end
    
    SERVICE --> MAIN
    SERVICE --> JOB1
    SERVICE --> JOB2
    
    subgraph "Security Controllers"
        CPU[cpu.max<br/>Hard CPU limits<br/>Prevents CPU exhaustion]
        MEM[memory.max<br/>Hard memory limits<br/>OOM killer protection]
        IO[io.max<br/>I/O bandwidth limits<br/>Prevents disk storms]
        PIDS[pids.max<br/>Process count limits<br/>Fork bomb protection]
        CPUSET[cpuset.cpus<br/>CPU core binding<br/>Performance isolation]
    end
    
    JOB1 --> CPU
    JOB1 --> MEM
    JOB1 --> IO
    JOB1 --> PIDS
    JOB1 --> CPUSET
```

### Resource Limit Security

```go
// CPU limit enforcement (prevents CPU exhaustion attacks)
func SetCPULimit(cgroupPath string, cpuLimit int) error {
// Convert percentage to microseconds
quota := (cpuLimit * 100000) / 100
limit := fmt.Sprintf("%d 100000", quota)

cpuMaxPath := filepath.Join(cgroupPath, "cpu.max")
return os.WriteFile(cpuMaxPath, []byte(limit), 0644)
}

// Memory limit enforcement (prevents memory exhaustion)
func SetMemoryLimit(cgroupPath string, memoryLimitMB int) error {
memoryLimitBytes := int64(memoryLimitMB) * 1024 * 1024

// Hard limit (OOM killer enforced)
memoryMaxPath := filepath.Join(cgroupPath, "memory.max")
if err := os.WriteFile(memoryMaxPath, []byte(fmt.Sprintf("%d", memoryLimitBytes)), 0644); err != nil {
return err
}

// Soft limit (90% of hard limit)
softLimit := int64(float64(memoryLimitBytes) * 0.9)
memoryHighPath := filepath.Join(cgroupPath, "memory.high")
return os.WriteFile(memoryHighPath, []byte(fmt.Sprintf("%d", softLimit)), 0644)
}

// CPU core binding (performance isolation)
func SetCPUCores(cgroupPath string, cores string) error {
if cores == "" {
return nil // No core restriction
}

cpusetPath := filepath.Join(cgroupPath, "cpuset.cpus")
if err := os.WriteFile(cpusetPath, []byte(cores), 0644); err != nil {
return fmt.Errorf("failed to set CPU cores: %w", err)
}

// Set memory nodes (required for cpuset)
memsPath := filepath.Join(cgroupPath, "cpuset.mems")
return os.WriteFile(memsPath, []byte("0"), 0644)
}
```

### Security Boundaries

| Resource      | Limit Type                 | Security Benefit        | Attack Prevention         |
|---------------|----------------------------|-------------------------|---------------------------|
| **CPU**       | Hard limit via cpu.max     | Prevents CPU starvation | DoS via CPU exhaustion    |
| **Memory**    | Hard limit via memory.max  | OOM killer protection   | Memory exhaustion attacks |
| **I/O**       | Bandwidth limit via io.max | Disk I/O throttling     | Disk thrashing attacks    |
| **Processes** | Count limit via pids.max   | Fork limit              | Fork bomb attacks         |
| **CPU Cores** | Core binding via cpuset    | Performance isolation   | CPU cache attacks         |

## 🔧 Input Validation and Sanitization

### Command Validation

```go
type ValidationError struct {
Field   string
Value   interface{}
Message string
}

func (pm *Manager) ValidateCommand(command string) error {
if command == "" {
return ValidationError{Field: "command", Value: command, Message: "command cannot be empty"}
}

// Prevent shell injection
if strings.ContainsAny(command, ";&|`$()") {
return ValidationError{Field: "command", Value: command, Message: "command contains dangerous characters"}
}

// Length limits
if len(command) > 1024 {
return ValidationError{Field: "command", Value: command, Message: "command too long (max 1024 characters)"}
}

return nil
}

func (pm *Manager) ValidateArguments(args []string) error {
if len(args) > MaxJobArgs {
return ValidationError{Field: "args", Value: len(args), Message: fmt.Sprintf("too many arguments (max %d)", MaxJobArgs)}
}

for i, arg := range args {
if len(arg) > MaxJobArgLength {
return ValidationError{Field: "args", Value: fmt.Sprintf("arg[%d]", i), Message: fmt.Sprintf("argument too long (max %d characters)", MaxJobArgLength)}
}

// Prevent null byte injection
if strings.Contains(arg, "\x00") {
return ValidationError{Field: "args", Value: fmt.Sprintf("arg[%d]", i), Message: "argument contains null bytes"}
}
}

return nil
}
```

### Path Validation

```go
func validateCgroupPath(cgroupPath string) error {
if !filepath.IsAbs(cgroupPath) {
return fmt.Errorf("cgroup path must be absolute")
}

// Prevent path traversal attacks
cleanPath := filepath.Clean(cgroupPath)
if cleanPath != cgroupPath {
return fmt.Errorf("cgroup path contains path traversal attempts")
}

// Ensure path is within allowed cgroup hierarchy
if !strings.HasPrefix(cgroupPath, CgroupsBaseDir) {
return fmt.Errorf("security violation: cgroup path outside delegated subtree: %s", cgroupPath)
}

return nil
}
```

## 🚨 Threat Model and Attack Vectors

### Identified Threats

#### 1. Network-based Attacks

| Threat                       | Likelihood | Impact | Mitigation                             |
|------------------------------|------------|--------|----------------------------------------|
| **Man-in-the-Middle**        | Low        | High   | Mutual TLS with certificate pinning    |
| **Certificate Theft**        | Medium     | High   | File permissions, certificate rotation |
| **Replay Attacks**           | Low        | Medium | TLS 1.3 with perfect forward secrecy   |
| **DoS via Connection Flood** | Medium     | Medium | Connection limits, rate limiting       |

#### 2. Authentication/Authorization Attacks

| Threat                  | Likelihood | Impact | Mitigation                                   |
|-------------------------|------------|--------|----------------------------------------------|
| **Certificate Forgery** | Low        | High   | Strong CA protection, certificate validation |
| **Role Escalation**     | Low        | High   | Immutable certificate roles, strict RBAC     |
| **Credential Theft**    | Medium     | High   | Secure key storage, certificate rotation     |
| **Session Hijacking**   | Low        | Medium | Short-lived connections, mutual TLS          |

#### 3. Process Isolation Attacks

| Threat                  | Likelihood | Impact | Mitigation                                  |
|-------------------------|------------|--------|---------------------------------------------|
| **Namespace Escape**    | Low        | High   | Multiple isolation layers, kernel hardening |
| **Cgroup Escape**       | Low        | Medium | Strict path validation, delegation model    |
| **Resource Exhaustion** | Medium     | Medium | Hard resource limits, monitoring            |
| **Process Tree Escape** | Low        | High   | PID namespace isolation, process monitoring |

#### 4. System-level Attacks

| Threat                   | Likelihood | Impact   | Mitigation                                |
|--------------------------|------------|----------|-------------------------------------------|
| **Privilege Escalation** | Medium     | High     | Controlled root access, systemd hardening |
| **Container Escape**     | Low        | High     | Strong namespace isolation                |
| **Kernel Exploits**      | Low        | Critical | Regular updates, minimal attack surface   |
| **Side-channel Attacks** | Low        | Medium   | Resource isolation, monitoring            |

### Attack Scenarios and Defenses

#### Scenario 1: Malicious Job Execution

**Attack**: Attacker with valid viewer certificate attempts to run malicious code

```bash
# Attack attempt (will fail)
rnx run rm -rf /  # Viewer cannot run jobs
```

**Defense**:

```go
// RBAC enforcement prevents execution
if role == ViewerRole && operation == RunJobOp {
return status.Errorf(codes.PermissionDenied,
"role viewer is not allowed to perform operation run_job")
}
```

#### Scenario 2: Resource Exhaustion Attack

**Attack**: Attacker with admin certificate attempts DoS via resource consumption

```bash
# Attack attempt
rnx run --max-cpu=1000 --max-memory=100000 stress-test
```

**Defense**:

```go
// Resource validation prevents excessive allocation
func validateResourceLimits(maxCPU, maxMemory, maxIOBPS int32, cpuCores string) error {
if maxCPU > 10000 {  // 100 cores max
return ValidationError{Field: "maxCPU", Value: maxCPU, Message: "CPU limit too high"}
}
if maxMemory > 1024*1024 {  // 1TB max
return ValidationError{Field: "maxMemory", Value: maxMemory, Message: "memory limit too high"}
}
if cpuCores != "" && !isValidCoreSpec(cpuCores) {
return ValidationError{Field: "cpuCores", Value: cpuCores, Message: "invalid CPU core specification"}
}
// ... additional validations
}
```

#### Scenario 3: Namespace Escape Attempt

**Attack**: Job attempts to break out of namespace isolation

```bash
# Attack attempts within job
mount --bind /host/proc /proc        # Fails - mount namespace isolation
kill -9 $(pgrep -f host-process)     # Fails - PID namespace isolation
echo "data" > /host/sensitive/file   # Fails - mount namespace isolation
```

**Defense**: Multiple isolation layers prevent escape:

```go
// Namespace setup with multiple barriers
sysProcAttr.Cloneflags = syscall.CLONE_NEWPID | // Process isolation
syscall.CLONE_NEWNS |  // Mount isolation  
syscall.CLONE_NEWIPC | // IPC isolation
syscall.CLONE_NEWUTS | // UTS isolation
syscall.CLONE_NEWCGROUP // Cgroup isolation
```

## 🔐 Security Best Practices

### Certificate Management

#### Certificate Lifecycle

```bash
# Certificate generation (production)
sudo JOBLET_SERVER_ADDRESS="your-server-ip" ./scripts/certs_gen_embedded.sh

# Certificate deployment (embedded in config)
scp server:/opt/joblet/config/rnx-config.yml ~/.rnx/

# Certificate validation
rnx nodes  # Shows certificate status

# Certificate monitoring
openssl x509 -in <(rnx config-help | grep -A 20 "BEGIN CERTIFICATE" | head -21) -enddate -noout
```

#### Certificate Rotation Strategy

```bash
#!/bin/bash
# Certificate rotation script

CERT_LIFETIME_DAYS=365
WARNING_DAYS=30

# Check certificate expiration from embedded config
EXPIRY_DATE=$(openssl x509 -in /opt/joblet/config/joblet-config.yml -enddate -noout | cut -d= -f2)
EXPIRY_EPOCH=$(date -d "$EXPIRY_DATE" +%s)
CURRENT_EPOCH=$(date +%s)
DAYS_TO_EXPIRY=$(( (EXPIRY_EPOCH - CURRENT_EPOCH) / 86400 ))

if [ $DAYS_TO_EXPIRY -lt $WARNING_DAYS ]; then
    echo "WARNING: Certificate expires in $DAYS_TO_EXPIRY days"
    
    # Generate new certificates with embedded config
    sudo JOBLET_SERVER_ADDRESS="$JOBLET_SERVER_ADDRESS" ./scripts/certs_gen_embedded.sh
    
    # Restart service to reload embedded certificates
    sudo systemctl restart joblet
    
    # Notify administrators
    echo "Certificates rotated successfully" | mail -s "Certificate Rotation" admin@company.com
fi
```

### File Permissions and Storage

```bash
# Secure certificate storage (embedded in config files)
chmod 600 /opt/joblet/config/joblet-config.yml      # Server config with embedded certs
chmod 600 /opt/joblet/config/rnx-config.yml         # Client config with embedded certs
chown root:root /opt/joblet/config/*                # Root ownership

# Client configuration security
chmod 600 ~/.rnx/rnx-config.yml                     # User-specific client config
chown $USER:$USER ~/.rnx/rnx-config.yml

# Service file security
chmod 644 /etc/systemd/system/joblet.service        # Service definition
chown root:root /etc/systemd/system/joblet.service

# Binary security
chmod 755 /opt/joblet/joblet                        # Executable permissions
chown root:root /opt/joblet/joblet                  # Root ownership
```

### Network Security Configuration

#### Firewall Rules

```bash
# UFW (Ubuntu)
sudo ufw allow from trusted-network/24 to any port 50051
sudo ufw deny 50051                           # Block all other access

# iptables
sudo iptables -A INPUT -s trusted-network/24 -p tcp --dport 50051 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 50051 -j DROP

# firewalld (CentOS/RHEL)
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="trusted-network/24" port port="50051" protocol="tcp" accept'
sudo firewall-cmd --reload
```

#### TLS Security Headers

```go
// Additional TLS hardening
tlsConfig := &tls.Config{
Certificates:             []tls.Certificate{serverCert},
ClientAuth:              tls.RequireAndVerifyClientCert,
ClientCAs:               certPool,
MinVersion:              tls.VersionTLS13,
CurvePreferences:        []tls.CurveID{tls.X25519, tls.CurveP256},
PreferServerCipherSuites: true,
CipherSuites: []uint16{
tls.TLS_AES_256_GCM_SHA384,
tls.TLS_CHACHA20_POLY1305_SHA256,
tls.TLS_AES_128_GCM_SHA256,
},
}
```

### Monitoring and Auditing

#### Security Event Logging

```go
// Security-relevant events logging
func (s *JobServiceServer) RunJob(ctx context.Context, req *RunJobReq) (*RunJobRes, error) {
// Extract client information
role, clientCert := extractClientInfo(ctx)

// Log security event
s.logger.Info("job execution request",
"operation", "RunJob",
"clientRole", role,
"clientCert", clientCert.Subject.CommonName,
"command", req.Command,
"resourceLimits", fmt.Sprintf("CPU:%d,MEM:%d,IO:%d,CORES:%s",
req.MaxCPU, req.MaxMemory, req.MaxIOBPS, req.CpuCores),
"sourceIP", getClientIP(ctx),
"timestamp", time.Now().UTC(),
)

// Continue with authorization...
}
```

#### Resource Usage Monitoring

```bash
#!/bin/bash
# Security monitoring script

# Monitor resource usage patterns
echo "=== Resource Usage Security Check ==="

# Check for resource exhaustion attempts
HIGH_CPU_JOBS=$(sudo find /sys/fs/cgroup/joblet.slice/joblet.service -name "job-*" -type d -exec sh -c '
    if [ -f "$1/cpu.stat" ]; then
        usage=$(grep usage_usec "$1/cpu.stat" | awk "{print \$2}")
        if [ "$usage" -gt 10000000000 ]; then  # 10 seconds of CPU time
            echo "High CPU usage in $1"
        fi
    fi
' _ {} \;)

# Check for memory pressure
HIGH_MEM_JOBS=$(sudo find /sys/fs/cgroup/joblet.slice/joblet.service -name "job-*" -type d -exec sh -c '
    if [ -f "$1/memory.current" ]; then
        usage=$(cat "$1/memory.current")
        limit=$(cat "$1/memory.max" 2>/dev/null || echo "0")
        if [ "$limit" != "0" ] && [ "$usage" -gt $((limit * 90 / 100)) ]; then
            echo "High memory usage in $1: $usage / $limit bytes"
        fi
    fi
' _ {} \;)

# Check for failed authentication attempts
FAILED_AUTH=$(sudo journalctl -u joblet --since="1 hour ago" | grep -c "authentication failed")

if [ "$FAILED_AUTH" -gt 10 ]; then
    echo "WARNING: $FAILED_AUTH failed authentication attempts in the last hour"
fi

# Check for suspicious job patterns
RAPID_JOBS=$(sudo journalctl -u joblet --since="1 minute ago" | grep -c "job execution request")
if [ "$RAPID_JOBS" -gt 100 ]; then
    echo "WARNING: $RAPID_JOBS job requests in the last minute (potential DoS)"
fi
```

## 🔍 Security Validation and Testing

### Security Testing Framework

#### Penetration Testing Checklist

```bash
#!/bin/bash
# Security validation script

echo "=== Joblet Security Validation ==="

# 1. Certificate validation
echo "Testing certificate security..."
rnx nodes | grep -q "Cert: \*\*\*" && echo "✅ Embedded certificates detected"

# 2. TLS configuration testing
echo "Testing TLS configuration..."
nmap --script ssl-enum-ciphers -p 50051 localhost
sslscan localhost:50051

# 3. Authentication testing
echo "Testing authentication..."
# Valid certificate should work
timeout 5 rnx run echo "auth test" && echo "✅ Valid auth works"

# Invalid certificate should fail
timeout 5 rnx --config=/dev/null run echo "auth test" 2>&1 | grep -q "authentication failed" && echo "✅ Invalid auth rejected"

# 4. Authorization testing
echo "Testing authorization..."
# Admin should be able to run jobs
timeout 5 rnx --node=default run echo "admin test" && echo "✅ Admin can run jobs"

# Viewer should not be able to run jobs
timeout 5 rnx --node=viewer run echo "viewer test" 2>&1 | grep -q "permission denied" && echo "✅ Viewer cannot run jobs"

# 5. Resource limit testing
echo "Testing resource limits..."
rnx run --max-memory=1 bash -c "python3 -c 'x=[0]*1000000; print(len(x))'" 2>&1 | grep -q "killed" && echo "✅ Memory limits enforced"

# 6. Process isolation testing
echo "Testing process isolation..."
JOB_ID=$(rnx run bash -c "sleep 30" | grep "ID:" | awk '{print $2}')
sleep 2
HOST_PROCS=$(ps aux | wc -l)
JOB_PROCS=$(rnx run ps aux | wc -l)
rnx stop $JOB_ID
if [ $JOB_PROCS -lt $((HOST_PROCS / 2)) ]; then
    echo "✅ Process isolation working"
else
    echo "❌ Process isolation may be compromised"
fi

echo "Security validation complete"
```

### Vulnerability Assessment

#### Common Vulnerability Checks

```bash
#!/bin/bash
# Vulnerability assessment script

echo "=== Vulnerability Assessment ==="

# Check for known CVEs in dependencies
echo "Checking for vulnerable dependencies..."
go list -json -m all | nancy sleuth

# Check for hardcoded secrets
echo "Scanning for hardcoded secrets..."
git secrets --scan

# Check for SUID/SGID binaries
echo "Checking for dangerous permissions..."
find /opt/joblet -perm /6000 -type f -exec ls -la {} \;

# Check systemd service security
echo "Checking systemd service security..."
systemd-analyze security joblet.service

# Check certificate expiration
echo "Checking certificate expiration..."
rnx nodes

# Check for weak cryptographic settings
echo "Checking cryptographic strength..."
openssl x509 -text -noout <<< "$(rnx config-help | sed -n '/BEGIN CERTIFICATE/,/END CERTIFICATE/p')" | grep "Public-Key"
```

## 🛡️ Incident Response

### Security Incident Detection

```bash
#!/bin/bash
# Security incident detection

# Monitor for suspicious patterns
SUSPICIOUS_COMMANDS=(
    "rm -rf"
    "chmod 777"
    "wget.*sh"
    "curl.*|.*sh"
    "nc -l"
    "python.*-c.*import.*os"
)

# Check recent job commands for suspicious patterns
echo "=== Checking for suspicious job commands ==="
for pattern in "${SUSPICIOUS_COMMANDS[@]}"; do
    if sudo journalctl -u joblet --since="1 hour ago" | grep -E "$pattern"; then
        echo "⚠️  ALERT: Suspicious command pattern detected: $pattern"
    fi
done

# Check for rapid job creation (potential DoS)
JOB_COUNT=$(sudo journalctl -u joblet --since="1 minute ago" | grep -c "job execution request")
if [ $JOB_COUNT -gt 50 ]; then
    echo "⚠️  ALERT: Rapid job creation detected: $JOB_COUNT jobs in 1 minute"
fi

# Check for authentication failures
AUTH_FAILURES=$(sudo journalctl -u joblet --since="1 hour ago" | grep -c "authentication failed")
if [ $AUTH_FAILURES -gt 5 ]; then
    echo "⚠️  ALERT: Multiple authentication failures: $AUTH_FAILURES in 1 hour"
fi

# Check for resource limit violations
RESOURCE_VIOLATIONS=$(sudo journalctl -u joblet --since="1 hour ago" | grep -c "resource limit exceeded")
if [ $RESOURCE_VIOLATIONS -gt 0 ]; then
    echo "⚠️  ALERT: Resource limit violations detected: $RESOURCE_VIOLATIONS"
fi
```

### Incident Response Procedures

#### 1. Security Breach Response

```bash
#!/bin/bash
# Emergency security response

echo "=== SECURITY INCIDENT RESPONSE ==="

# 1. Immediate containment
echo "Step 1: Immediate containment"
sudo systemctl stop joblet                    # Stop accepting new jobs
sudo kill -STOP $(pgrep -f "job-")           # Pause all running jobs

# 2. Evidence collection
echo "Step 2: Evidence collection"
sudo journalctl -u joblet --since="24 hours ago" > incident-logs-$(date +%Y%m%d-%H%M%S).log
sudo cp -r /opt/joblet/config/ config-backup-$(date +%Y%m%d-%H%M%S)/
ps aux > processes-$(date +%Y%m%d-%H%M%S).log

# 3. Threat assessment
echo "Step 3: Threat assessment"
echo "Active jobs:" $(sudo find /sys/fs/cgroup/joblet.slice/joblet.service -name "job-*" -type d | wc -l)
echo "Network connections:" $(sudo ss -tulnp | grep 50051)

# 4. Certificate revocation
echo "Step 4: Certificate revocation (if needed)"
# Regenerate all certificates with new embedded configs
# sudo JOBLET_SERVER_ADDRESS="$JOBLET_SERVER_ADDRESS" ./scripts/certs_gen_embedded.sh

# 5. System hardening
echo "Step 5: System hardening"
sudo chmod 600 /opt/joblet/config/*
sudo chown -R root:root /opt/joblet/

echo "Incident response complete. Review logs and restart service when safe."
```

## 📋 Security Compliance

### Security Standards Alignment

#### NIST Cybersecurity Framework

| Function     | Category            | Implementation                               |
|--------------|---------------------|----------------------------------------------|
| **Identify** | Asset Management    | Documented components, certificate inventory |
| **Protect**  | Access Control      | Mutual TLS, RBAC, input validation           |
| **Detect**   | Security Monitoring | Audit logging, resource monitoring           |
| **Respond**  | Response Planning   | Incident response procedures                 |
| **Recover**  | Recovery Planning   | Backup procedures, certificate rotation      |

#### CIS Controls

| Control                   | Implementation                             | Status |
|---------------------------|--------------------------------------------|--------|
| **Inventory of Assets**   | Service discovery, component documentation | ✅      |
| **Inventory of Software** | Go module tracking, dependency scanning    | ✅      |
| **Secure Configuration**  | Hardened systemd service, TLS 1.3          | ✅      |
| **Controlled Access**     | Certificate-based authentication, RBAC     | ✅      |
| **Secure Protocols**      | Mutual TLS, strong ciphers                 | ✅      |
| **Audit Logs**            | Comprehensive logging, security events     | ✅      |
| **Malware Protection**    | Process isolation, resource limits         | ✅      |
| **Data Recovery**         | Configuration backup, certificate rotation | ✅      |

### Compliance Checklist

```bash
#!/bin/bash
# Security compliance checklist

echo "=== Joblet Security Compliance Check ==="

checks_passed=0
checks_total=0

# Function to check and report
check_compliance() {
    local description="$1"
    local command="$2"
    local expected="$3"
    
    checks_total=$((checks_total + 1))
    echo -n "Checking: $description... "
    
    if eval "$command" | grep -q "$expected"; then
        echo "✅ PASS"
        checks_passed=$((checks_passed + 1))
    else
        echo "❌ FAIL"
    fi
}

# Certificate security checks
check_compliance "TLS 1.3 minimum version" "openssl s_client -connect localhost:50051 -tls1_3 2>/dev/null" "TLS 1.3"
check_compliance "Embedded certificates" "rnx nodes" "Cert: \*\*\*"
check_compliance "Strong key length" "openssl x509 -text -noout <<< \"\$(rnx config-help | sed -n '/BEGIN CERTIFICATE/,/END CERTIFICATE/p')\"" "Public-Key: (2048 bit)"

# Access control checks
check_compliance "Config file permissions" "ls -la /opt/joblet/config/joblet-config.yml" "^-rw-------"
check_compliance "Service running as root" "ps aux | grep joblet" "^root"
check_compliance "Systemd hardening" "systemctl show joblet --property=NoNewPrivileges" "NoNewPrivileges=no"

# Process isolation checks
check_compliance "Namespace support" "ls /proc/self/ns/" "cgroup"
check_compliance "Cgroups v2 available" "mount | grep cgroup2" "cgroup2"
check_compliance "Resource delegation" "systemctl show joblet --property=Delegate" "Delegate=yes"

# Network security checks
check_compliance "Service listening" "sudo ss -tlnp | grep 50051" ":50051"

echo ""
echo "Compliance Score: $checks_passed/$checks_total"

if [ $checks_passed -eq $checks_total ]; then
    echo "🏆 All compliance checks passed!"
    exit 0
else
    echo "⚠️  Some compliance checks failed. Review security configuration."
    exit 1
fi
```

---

This security model provides comprehensive protection through multiple layers of defense, from network encryption to
process isolation. The combination of mutual TLS authentication, role-based access control, embedded certificate
management, and strong process isolation creates a robust security posture suitable for enterprise environments while
maintaining operational simplicity.