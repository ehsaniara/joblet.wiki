# Basic Usage Guide

This guide covers the fundamental operations for using Joblet to execute and manage remote jobs with resource limits and
real-time monitoring.

## 🚀 Getting Started

### Prerequisites

Before using Joblet, ensure you have:

1. **Server Setup**: Joblet server running on a Linux host
2. **RNX Client**: RNX CLI installed on your local machine
3. **Certificates**: Client certificates configured for authentication (embedded in config)
4. **Network Access**: Connectivity to the server on port 50051

### Basic Connection Test

```bash
# Test connection to server
rnx run echo "Hello, World!"
```

## 🎯 Core Operations

### 1. Running Jobs

#### Simple Command Execution

```bash
# Basic command
rnx run echo "Hello from Joblet"

# Command with arguments
rnx run ls -la /tmp

# Multi-word commands (use quotes)
rnx run bash -c "echo 'Current date:'; date"
```

#### Commands with Resource Limits

```bash
# CPU limit (50% of one core)
rnx run --max-cpu=50 python3 cpu_intensive_script.py

# Memory limit (512 MB)
rnx run --max-memory=512 java -jar large-app.jar

# I/O bandwidth limit (1 MB/s)
rnx run --max-iobps=1000000 dd if=/dev/zero of=/tmp/test bs=1M count=100

# CPU core binding (cores 0-3)
rnx run --cpu-cores="0-3" stress --cpu 4

# Combined limits
rnx run --max-cpu=25 --max-memory=256 --max-iobps=500000 --cpu-cores="1,3" my-app
```

#### Network-Enabled Jobs

All jobs share the host network interface and can communicate freely:

```bash
# Start a web server (accessible on host port 8080)
rnx run python3 -m http.server 8080

# Download files from the internet
rnx run wget https://example.com/file.zip

# Connect to databases
rnx run mysql -h database-server.com -u user -p database_name

# API calls
rnx run curl -X POST https://api.example.com/endpoint -d '{"key":"value"}'
```

### 2. Monitoring Jobs

#### List All Jobs

```bash
# View all jobs
rnx list

# Example output:
# ID  STATUS     START TIME           COMMAND
# --  ---------  -------------------  ---------------------------
# 1   RUNNING    2025-01-20 10:30:15  python3 script.py
# 2   COMPLETED  2025-01-20 10:25:00  echo Hello
# 3   FAILED     2025-01-20 10:20:45  invalid-command
```

#### Get Job Details

```bash
# Get detailed job information
rnx status <job-id>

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
rnx log <job-id>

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
rnx stop <job-id>

# Example output:
# Job stopped successfully:
# ID: 1
# Status: STOPPED
```

## 🔧 Advanced Usage Patterns

### CPU Core Management

```bash
# Bind to specific CPU cores (range)
rnx run --cpu-cores="0-3" python3 training.py          # Use cores 0,1,2,3

# Bind to specific cores (list)
rnx run --cpu-cores="1,3,5,7" simulation_app           # Use cores 1,3,5,7

# Single core allocation
rnx run --cpu-cores="2" lightweight_task               # Use only core 2

# Combine core limiting with other resource limits
rnx run --cpu-cores="0-1" --max-cpu=150 --max-memory=512 heavy_computation

# Reserve cores for system (use all except core 0)
rnx run --cpu-cores="1-7" user_workload                # Leave core 0 for system
```

### Long-Running Services

```bash
# Start a long-running web service
rnx run --max-cpu=100 --max-memory=1024 nginx -g "daemon off;"

# Start a database server
rnx run --max-memory=2048 --max-iobps=10000000 postgres

# Run a monitoring agent
rnx run --max-cpu=25 --max-memory=256 ./monitoring-agent --interval=30s
```

### Batch Processing

```bash
# Data processing pipeline
rnx run --max-cpu=200 --max-memory=4096 python3 process_large_dataset.py

# Video encoding
rnx run --max-cpu=400 --max-memory=2048 ffmpeg -i input.mp4 -c:v libx264 output.mp4

# Database backup
rnx run --max-memory=1024 --max-iobps=50000000 mysqldump --all-databases > backup.sql
```

### Development Environments

```bash
# Start development server
rnx run --max-memory=512 npm start

# Run test suite
rnx run --max-cpu=200 --max-memory=1024 npm test

# Build application
rnx run --max-cpu=400 --max-memory=2048 make build

# Start development database
rnx run --max-memory=512 redis-server --port 6379
```

### Microservice Testing

```bash
# Start multiple services for integration testing
rnx run --max-memory=256 ./auth-service --port=8001
rnx run --max-memory=256 ./user-service --port=8002
rnx run --max-memory=256 ./payment-service --port=8003

# Run integration tests
rnx run --max-memory=512 pytest integration_tests/ --services-ready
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

### CPU Core Binding

```bash
# Core specification formats
--cpu-cores="0"       # Single core (core 0)
--cpu-cores="0-3"     # Core range (cores 0,1,2,3)
--cpu-cores="1,3,5"   # Specific cores (cores 1,3,5)
--cpu-cores="0-1,4-5" # Multiple ranges (cores 0,1,4,5)
```

**CPU Core Behavior**:

- Jobs are bound to specified CPU cores using cpuset cgroup controller
- Provides CPU isolation and NUMA locality
- Useful for performance-critical applications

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
rnx run python3 -c "
import socket
s = socket.socket()
s.bind(('0.0.0.0', 8080))
s.listen(5)
print('Server listening on port 8080')
while True: pass
"

# Access external services
rnx run curl https://api.github.com/users/octocat

# Connect to other services on the host
rnx run redis-cli -h localhost -p 6379 ping

# Use any network protocol
rnx run nc -l 9999  # netcat listener
rnx run ssh user@remote-host "uptime"
```

### Service Discovery

Jobs can discover and communicate with each other:

```bash
# Start a service registry
rnx run etcd --listen-client-urls=http://0.0.0.0:2379

# Register services
rnx run ./register-service --name=auth --port=8001

# Discover services
rnx run ./discover-service --name=auth
```

## 📝 Job Status Reference

### Job States

| Status           | Description                              | Transitions                  |
|------------------|------------------------------------------|------------------------------|
| **INITIALIZING** | Job is being set up                      | → RUNNING, FAILED            |
| **RUNNING**      | Job is actively executing                | → COMPLETED, FAILED, STOPPED |
| **COMPLETED**    | Job finished successfully (exit code 0)  | → (final state)              |
| **FAILED**       | Job finished with error (exit code != 0) | → (final state)              |
| **STOPPED**      | Job was manually terminated              | → (final state)              |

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
rnx list | grep RUNNING

# Follow logs from multiple jobs
for job in $(rnx list | grep RUNNING | awk '{print $1}'); do
    echo "=== Job $job ==="
    rnx log $job &
done
wait
```

### Job Performance Analysis

```bash
# Check resource usage patterns
rnx status <job-id>

# Monitor system resources while job runs
# (run on the server)
sudo systemctl status joblet
sudo journalctl -u joblet -f
```

### Troubleshooting Failed Jobs

```bash
# Get job details for failed job
rnx status <failed-job-id>

# Check job logs for error messages
rnx log <failed-job-id>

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
# Use auto-discovered configuration
rnx run echo "test"  # Uses config/rnx-config.yml

# Use specific configuration file
rnx --config=production-config.yml run echo "test"

# Use specific node from config
rnx --node=production run deploy.sh
```

### Default Resource Limits

When no limits are specified, jobs use these defaults:

- **CPU**: 100% (one full core)
- **Memory**: 512 MB
- **I/O**: Unlimited
- **CPU Cores**: All available cores

```bash
# These commands are equivalent:
rnx run python3 script.py
rnx run --max-cpu=100 --max-memory=512 --max-iobps=0 python3 script.py
```

## 🎯 Best Practices

### Resource Planning

```bash
# Start with conservative limits and adjust
rnx run --max-cpu=50 --max-memory=256 ./my-app

# Monitor resource usage
rnx status <job-id>

# Increase limits if needed
rnx run --max-cpu=100 --max-memory=512 ./my-app
```

### Job Naming and Organization

```bash
# Use descriptive commands for easier identification
rnx run python3 user-data-processor.py --batch=2025-01-20
rnx run ./backup-database.sh --target=production
rnx run nginx -c /etc/nginx/nginx-dev.conf
```

### Error Handling

```bash
# Add error handling to your commands
rnx run bash -c "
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
rnx run mysql -u root -pSECRET_PASSWORD db_name

# Use environment files or configuration files:
rnx run mysql --defaults-file=/secure/my.cnf db_name
```

## 📚 Next Steps

- **[CLI Reference](CLI-Reference)** - Complete command documentation
- **[Security Model](Security-Model)** - Understanding authentication and authorization
- **[Resource Management](Resource-Management)** - Deep dive into limits and isolation
- **[Troubleshooting](Troubleshooting)** - Solving common issues

---

This basic usage guide should get you started with Joblet. For more advanced features and configuration options, explore
the detailed documentation sections linked above.