# Basic Usage Guide

This guide covers the fundamental operations for using Job Worker to execute and manage remote jobs with resource limits and real-time monitoring.

## 🚀 Getting Started

### Prerequisites

Before using Job Worker, ensure you have:

1. **Server Setup**: Job Worker server running on a Linux host
2. **CLI Client**: Job Worker CLI installed on your local machine
3. **Certificates**: Client certificates configured for authentication
4. **Network Access**: Connectivity to the server on port 50051

### Basic Connection Test

```bash
# Test connection to server
./cli --server your-server:50051 run echo "Hello, World!"
```

## 🎯 Core Operations

### 1. Running Jobs

#### Simple Command Execution

```bash
# Basic command
./cli run echo "Hello from Job Worker"

# Command with arguments
./cli run ls -la /tmp

# Multi-word commands (use quotes)
./cli run bash -c "echo 'Current date:'; date"
```

#### Commands with Resource Limits

```bash
# CPU limit (50% of one core)
./cli run --max-cpu=50 python3 cpu_intensive_script.py

# Memory limit (512 MB)
./cli run --max-memory=512 java -jar large-app.jar

# I/O bandwidth limit (1 MB/s)
./cli run --max-iobps=1000000 dd if=/dev/zero of=/tmp/test bs=1M count=100

# Combined limits
./cli run --max-cpu=25 --max-memory=256 --max-iobps=500000 my-app
```

#### Network-Enabled Jobs

All jobs share the host network interface and can communicate freely:

```bash
# Start a web server (accessible on host port 8080)
./cli run python3 -m http.server 8080

# Download files from the internet
./cli run wget https://example.com/file.zip

# Connect to databases
./cli run mysql -h database-server.com -u user -p database_name

# API calls
./cli run curl -X POST https://api.example.com/endpoint -d '{"key":"value"}'
```

### 2. Monitoring Jobs

#### List All Jobs

```bash
# View all jobs
./cli list

# Example output:
# 1 RUNNING StartTime: 2025-01-20T10:30:15Z Command: python3 script.py
# 2 COMPLETED StartTime: 2025-01-20T10:25:00Z Command: echo Hello
# 3 FAILED StartTime: 2025-01-20T10:20:45Z Command: invalid-command
```

#### Get Job Details

```bash
# Get detailed job information
./cli status <job-id>

# Example output:
# Id: 1
# Command: python3 script.py
# ExitCode: 0
# Started At: 2025-01-20T10:30:15Z07:00
# Ended At: 2025-01-20T10:32:30Z07:00
# Status: COMPLETED
# MaxCPU: 100
# MaxMemory: 512
# MaxIOBPS: 0
```

#### Stream Job Logs

```bash
# Follow job output in real-time
./cli log <job-id>

# The log command will:
# 1. Show existing output immediately
# 2. Stream new output as it's generated
# 3. Exit automatically when job completes
# 4. Can be interrupted with Ctrl+C
```

### 3. Managing Jobs

#### Stop Running Jobs

```bash
# Gracefully stop a job
./cli stop <job-id>

# Example output:
# Job stopped successfully:
# ID: 1
# Status: STOPPED
```

## 🔧 Advanced Usage Patterns

### Long-Running Services

```bash
# Start a long-running web service
./cli run --max-cpu=100 --max-memory=1024 nginx -g "daemon off;"

# Start a database server
./cli run --max-memory=2048 --max-iobps=10000000 postgres

# Run a monitoring agent
./cli run --max-cpu=25 --max-memory=256 ./monitoring-agent --interval=30s
```

### Batch Processing

```bash
# Data processing pipeline
./cli run --max-cpu=200 --max-memory=4096 python3 process_large_dataset.py

# Video encoding
./cli run --max-cpu=400 --max-memory=2048 ffmpeg -i input.mp4 -c:v libx264 output.mp4

# Database backup
./cli run --max-memory=1024 --max-iobps=50000000 mysqldump --all-databases > backup.sql
```

### Development Environments

```bash
# Start development server
./cli run --max-memory=512 npm start

# Run test suite
./cli run --max-cpu=200 --max-memory=1024 npm test

# Build application
./cli run --max-cpu=400 --max-memory=2048 make build

# Start development database
./cli run --max-memory=512 redis-server --port 6379
```

### Microservice Testing

```bash
# Start multiple services for integration testing
./cli run --max-memory=256 ./auth-service --port=8001
./cli run --max-memory=256 ./user-service --port=8002
./cli run --max-memory=256 ./payment-service --port=8003

# Run integration tests
./cli run --max-memory=512 pytest integration_tests/ --services-ready
```

## 📊 Understanding Resource Limits

### CPU Limits

```bash
# CPU limit is specified as percentage of one core
--max-cpu=50    # 50% of one CPU core
--max-cpu=100   # 100% of one CPU core (default)
--max-cpu=200   # 200% (can use up to 2 cores)
--max-cpu=400   # 400% (can use up to 4 cores)
```

**CPU Limit Behavior**:
- Jobs are throttled when they exceed the CPU limit
- Limits are enforced using Linux cgroups v2
- Multiple jobs can run simultaneously with different limits

### Memory Limits

```bash
# Memory limit is specified in megabytes (MB)
--max-memory=256   # 256 MB
--max-memory=512   # 512 MB (default)
--max-memory=1024  # 1 GB
--max-memory=4096  # 4 GB
```

**Memory Limit Behavior**:
- Jobs are killed if they exceed memory limits (OOM killer)
- Includes all memory used by the job process tree
- Both RSS and cache memory are counted

### I/O Bandwidth Limits

```bash
# I/O limit is specified in bytes per second
--max-iobps=1000000     # 1 MB/s
--max-iobps=10000000    # 10 MB/s
--max-iobps=100000000   # 100 MB/s
--max-iobps=0           # Unlimited (default)
```

**I/O Limit Behavior**:
- Throttles both read and write operations
- Applies to all storage devices
- Network I/O is not limited (host networking)

## 🌐 Network Capabilities

### Host Networking Features

Since all jobs use host networking, they can:

```bash
# Bind to any available port
./cli run python3 -c "
import socket
s = socket.socket()
s.bind(('0.0.0.0', 8080))
s.listen(5)
print('Server listening on port 8080')
while True: pass
"

# Access external services
./cli run curl https://api.github.com/users/octocat

# Connect to other services on the host
./cli run redis-cli -h localhost -p 6379 ping

# Use any network protocol
./cli run nc -l 9999  # netcat listener
./cli run ssh user@remote-host "uptime"
```

### Service Discovery

Jobs can discover and communicate with each other:

```bash
# Start a service registry
./cli run etcd --listen-client-urls=http://0.0.0.0:2379

# Register services
./cli run ./register-service --name=auth --port=8001

# Discover services
./cli run ./discover-service --name=auth
```

## 📝 Job Status Reference

### Job States

| Status | Description | Transitions |
|--------|-------------|-------------|
| **INITIALIZING** | Job is being set up | → RUNNING, FAILED |
| **RUNNING** | Job is actively executing | → COMPLETED, FAILED, STOPPED |
| **COMPLETED** | Job finished successfully (exit code 0) | → (final state) |
| **FAILED** | Job finished with error (exit code != 0) | → (final state) |
| **STOPPED** | Job was manually terminated | → (final state) |

### Exit Codes

```bash
# Common exit codes and their meanings:
# 0   - Success
# 1   - General error
# 2   - Misuse of shell command
# 126 - Command not executable
# 127 - Command not found
# 128+n - Fatal error signal "n"
# 130 - Process terminated by Ctrl+C (SIGINT)
# 137 - Process killed (SIGKILL)
# 143 - Process terminated (SIGTERM)
```

## 🔍 Monitoring and Debugging

### Real-time Monitoring

```bash
# Monitor job execution
./cli list | grep RUNNING

# Follow logs from multiple jobs
for job in $(./cli list | grep RUNNING | cut -d' ' -f1); do
    echo "=== Job $job ==="
    ./cli log $job &
done
wait
```

### Job Performance Analysis

```bash
# Check resource usage patterns
./cli status <job-id>

# Monitor system resources while job runs
# (run on the server)
sudo systemctl status worker
sudo journalctl -u worker -f
```

### Troubleshooting Failed Jobs

```bash
# Get job details for failed job
./cli status <failed-job-id>

# Check job logs for error messages
./cli log <failed-job-id>

# Common failure reasons:
# - Command not found (exit code 127)
# - Permission denied (exit code 126)
# - Out of memory (killed by OOM)
# - Resource limit exceeded
# - Invalid command syntax
```

## 🔧 Configuration and Customization

### Client Configuration

```bash
# Default server configuration
export JOB_WORKER_SERVER="your-server:50051"
export JOB_WORKER_CERT_DIR="./certs"

# Use custom server
./cli --server=production-server:50051 run echo "test"

# Use different certificate path
./cli --cert=/path/to/client-cert.pem --key=/path/to/client-key.pem run echo "test"
```

### Default Resource Limits

When no limits are specified, jobs use these defaults:
- **CPU**: 100% (one full core)
- **Memory**: 512 MB
- **I/O**: Unlimited

```bash
# These commands are equivalent:
./cli run python3 script.py
./cli run --max-cpu=100 --max-memory=512 --max-iobps=0 python3 script.py
```

## 🎯 Best Practices

### Resource Planning

```bash
# Start with conservative limits and adjust
./cli run --max-cpu=50 --max-memory=256 ./my-app

# Monitor resource usage
./cli status <job-id>

# Increase limits if needed
./cli run --max-cpu=100 --max-memory=512 ./my-app
```

### Job Naming and Organization

```bash
# Use descriptive commands for easier identification
./cli run python3 user-data-processor.py --batch=2025-01-20
./cli run ./backup-database.sh --target=production
./cli run nginx -c /etc/nginx/nginx-dev.conf
```

### Error Handling

```bash
# Add error handling to your commands
./cli run bash -c "
set -e  # Exit on any error
echo 'Starting data processing...'
python3 process.py || exit 1
echo 'Processing completed successfully'
"
```

### Security Considerations

```bash
# Avoid sensitive data in command lines (visible in job list)
# Instead of:
./cli run mysql -u root -pSECRET_PASSWORD db_name

# Use environment files or configuration files:
./cli run mysql --defaults-file=/secure/my.cnf db_name
```

## 📚 Next Steps

- **[CLI Reference](CLI-Reference)** - Complete command documentation
- **[Security Model](Security-Model)** - Understanding authentication and authorization
- **[Resource Management](Resource-Management)** - Deep dive into limits and isolation
- **[Troubleshooting](Troubleshooting)** - Solving common issues

---

This basic usage guide should get you started with Job Worker. For more advanced features and configuration options, explore the detailed documentation sections linked above.