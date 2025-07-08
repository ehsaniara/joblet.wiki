# RNX CLI Reference

Complete command-line interface reference for the RNX (Remote eXecution) CLI client.

## 🔧 Global Options

### Connection Options

```bash
# Configuration file
--config <path>                 # Path to RNX config file (default: auto-discover)

# Node selection
--node <name>                   # Node name from config file (default: "default")

# Legacy direct connection (deprecated)
--server <host:port>            # Direct server address (not recommended)
--cert <path>                   # Client certificate file (for direct connection)
--key <path>                    # Client private key file (for direct connection)  
--ca <path>                     # CA certificate file (for direct connection)
```

### Global Flags

```bash
--help, -h                      # Show help information
--version, -v                   # Show version information
--verbose                       # Enable verbose output
--quiet, -q                     # Suppress non-essential output
```

## 📋 Commands Overview

| Command  | Purpose           | Authentication |
|----------|-------------------|----------------|
| `run`    | Execute a new job | Admin only     |
| `status` | Get job details   | Admin, Viewer  |
| `list`   | List all jobs     | Admin, Viewer  |
| `log`    | Stream job logs   | Admin, Viewer  |
| `stop`   | Terminate a job   | Admin only     |
| `nodes`  | List config nodes | Any            |
| `config-help` | Show config examples | Any       |

## 🚀 run - Execute Jobs

Execute commands remotely with optional resource constraints.

### Syntax

```bash
rnx run [FLAGS] <command> [args...]
```

### Resource Limit Flags

```bash
--max-cpu=<percent>         # CPU limit as percentage (default: 100)
--max-memory=<megabytes>    # Memory limit in MB (default: 512)
--max-iobps=<bytes>         # I/O bandwidth limit in bytes/second (default: 0=unlimited)
--cpu-cores=<cores>         # CPU cores specification (default: all cores)
```

### Examples

#### Basic Execution

```bash
# Simple command
rnx run echo "Hello, World!"

# Command with arguments
rnx run ls -la /tmp

# Complex command with quotes
rnx run bash -c "for i in {1..5}; do echo 'Count: $i'; sleep 1; done"
```

#### Resource-Limited Execution

```bash
# CPU limited to 50% of one core
rnx run --max-cpu=50 python3 cpu_intensive.py

# Memory limited to 1GB
rnx run --max-memory=1024 java -Xmx900m -jar large-app.jar

# I/O limited to 10MB/s
rnx run --max-iobps=10000000 dd if=/dev/zero of=/tmp/test bs=1M count=100

# CPU cores limited to specific cores
rnx run --cpu-cores="0-3" stress --cpu 4

# Combined limits
rnx run --cpu-cores="2-3" --max-cpu=150 --max-memory=2048 --max-iobps=50000000 video-processor input.mp4
```

#### Network-Enabled Services

```bash
# Web server (uses host networking)
rnx run python3 -m http.server 8080

# Database server
rnx run redis-server --port 6379

# API server with custom configuration
rnx run node server.js --port=3000 --env=production
```

#### Development Tools

```bash
# Run tests
rnx run --max-memory=1024 npm test

# Build application
rnx run --max-cpu=400 make -j4

# Start development environment
rnx run docker-compose up -d
```

### Response Format

```json
{
  "id": "12345",
  "command": "python3",
  "args": [
    "script.py"
  ],
  "status": "RUNNING",
  "startTime": "2025-01-20T10:30:15Z",
  "maxCPU": 100,
  "maxMemory": 512,
  "maxIOBPS": 0,
  "cpuCores": "0-3"
}
```

### Resource Limit Guidelines

#### CPU Limits

- **1-50%**: Light tasks, monitoring, small scripts
- **50-100%**: Standard applications, web servers
- **100-200%**: CPU-intensive tasks, builds
- **200%+**: Heavy computational work, video processing

#### CPU Core Specification

| Format | Description | Cores Used |
|--------|-------------|------------|
| `"0"` | Single core | Core 0 only |
| `"0-3"` | Core range | Cores 0, 1, 2, 3 |
| `"1,3,5"` | Specific cores | Cores 1, 3, 5 only |
| `"0-1,4-5"` | Multiple ranges | Cores 0, 1, 4, 5 |
| `""` or omitted | No restriction | All available cores |

#### Memory Limits

- **64-256 MB**: Simple scripts, utilities
- **256-512 MB**: Small applications, development tools
- **512-2048 MB**: Web applications, databases
- **2048+ MB**: Large applications, data processing

#### I/O Limits

- **1-10 MB/s**: Log processing, small file operations
- **10-100 MB/s**: Database operations, backups
- **100+ MB/s**: Large file transfers, video processing
- **0 (unlimited)**: Network-bound operations

## 📊 status - Get Job Details

Retrieve detailed information about a specific job.

### Syntax

```bash
rnx status <job-id>
```

### Examples

```bash
# Get job status
rnx status 12345

# Example output:
# Id: 12345
# Command: python3 data_processor.py
# ExitCode: 0
# Started At: 2025-01-20T10:30:15Z07:00
# Ended At: 2025-01-20T10:32:30Z07:00
# Status: COMPLETED
# MaxCPU: 100
# MaxMemory: 512
# MaxIOBPS: 1000000
```

### Output Fields

| Field        | Description              | Values                                            |
|--------------|--------------------------|---------------------------------------------------|
| `Id`         | Unique job identifier    | Numeric string                                    |
| `Command`    | Executed command         | Command + arguments                               |
| `ExitCode`   | Process exit status      | 0=success, >0=error                               |
| `Started At` | Job start timestamp      | ISO 8601 format                                   |
| `Ended At`   | Job completion timestamp | ISO 8601 format (if finished)                     |
| `Status`     | Current job state        | INITIALIZING, RUNNING, COMPLETED, FAILED, STOPPED |
| `MaxCPU`     | CPU limit percentage     | 1-10000                                           |
| `MaxMemory`  | Memory limit MB          | 1-1048576                                         |
| `MaxIOBPS`   | I/O limit bytes/sec      | 0=unlimited                                       |

## 📋 list - List All Jobs

Display summary of all jobs with their current status.

### Syntax

```bash
rnx list
```

### Examples

```bash
# List all jobs
rnx list

# Example output:
# ID  STATUS     START TIME           COMMAND
# --  ---------  -------------------  ---------------------------
# 1   RUNNING    2025-01-20 10:30:15  python3 script.py
# 2   COMPLETED  2025-01-20 10:25:00  echo Hello
# 3   FAILED     2025-01-20 10:20:45  invalid-command
# 4   STOPPED    2025-01-20 10:15:30  long-running-task
```

### Output Format

```
<job-id> <status> StartTime: <timestamp> Command: <command> [args...]
```

### Filtering Examples

```bash
# Filter running jobs (using shell tools)
rnx list | grep RUNNING

# Count jobs by status
rnx list | awk '{print $2}' | sort | uniq -c

# Get job IDs only
rnx list | awk '{print $1}'
```

## 📜 log - Stream Job Output

Stream real-time output from job execution.

### Syntax

```bash
rnx log [FLAGS] <job-id>
```

### Flags

```bash
--follow, -f               # Follow log stream (default: true)
--no-follow               # Show existing logs only, then exit
```

### Examples

#### Basic Log Streaming

```bash
# Stream logs in real-time
rnx log 12345

# Show existing logs only
rnx log --no-follow 12345
```

#### Advanced Log Management

```bash
# Follow logs with timestamp (using shell tools)
rnx log 12345 | while read line; do
    echo "$(date): $line"
done

# Save logs to file while viewing
rnx log 12345 | tee job-12345.log

# Monitor multiple jobs
for job in $(rnx list | grep RUNNING | awk '{print $1}'); do
    rnx log $job > "job-$job.log" &
done
```

### Log Behavior

- **Existing Output**: Shows all previous output immediately
- **Real-time Streaming**: Continues to show new output as generated
- **Job Completion**: Stream ends automatically when job finishes
- **Client Disconnect**: Can be interrupted with Ctrl+C
- **Reconnection**: Multiple clients can stream the same job's logs

### Output Format

Raw output from the job's stdout and stderr streams, no additional formatting.

## 🛑 stop - Terminate Jobs

Gracefully terminate a running job.

### Syntax

```bash
rnx stop <job-id>
```

### Examples

```bash
# Stop a running job
rnx stop 12345

# Example output:
# Job stopped successfully:
# ID: 12345
# Status: STOPPED
```

### Stop Behavior

1. **Graceful Termination**: Sends SIGTERM to job process group
2. **Wait Period**: Allows 100ms for graceful shutdown
3. **Force Kill**: Sends SIGKILL if process still running
4. **Cleanup**: Removes cgroup resources and namespace

### Response Format

```json
{
  "id": "12345",
  "status": "STOPPED",
  "endTime": "2025-01-20T10:35:45Z",
  "exitCode": -1
}
```

## 🏢 nodes - List Configuration Nodes

Display all configured nodes and their connection details.

### Syntax

```bash
rnx nodes
```

### Examples

```bash
# List available nodes
rnx nodes

# Example output:
# Available nodes from configuration:
# 
# * default
#    Address: 192.168.1.100:50051
#    Cert:    ***
#    Key:     ***
#    CA:      ***
# 
#   production
#    Address: prod-server:50051
#    Cert:    ***
#    Key:     ***
#    CA:      ***
# 
# Usage examples:
#   rnx list                        # uses 'default' node
#   rnx --node=production list      # uses 'production' node
```

## 📚 config-help - Configuration Examples

Display examples of RNX configuration file format.

### Syntax

```bash
rnx config-help
```

### Examples

```bash
# Show configuration help
rnx config-help

# Shows:
# - Configuration file format with embedded certificates
# - File location search order
# - Usage examples
# - Security notes
```

## 🔐 Authentication Examples

### Configuration-Based Authentication

```bash
# Using default configuration (recommended)
rnx run echo "test"  # Uses config/rnx-config.yml automatically

# Using specific configuration file
rnx --config=prod-config.yml run echo "test"

# Using specific node from configuration
rnx --node=production run deploy.sh
rnx --node=viewer list  # Read-only access
```

### Legacy Direct Connection (Deprecated)

```bash
# Direct connection with separate certificate files (not recommended)
rnx --server=production:50051 \
    --cert=certs/admin-cert.pem \
    --key=certs/admin-key.pem \
    --ca=certs/ca-cert.pem \
    run echo "Direct connection"
```

### Role-Based Access

```bash
# Admin operations (requires admin certificate in config)
rnx run echo "Admin can run jobs"
rnx stop 12345

# Viewer operations (works with viewer certificate in config)
rnx --node=viewer list
rnx --node=viewer status 12345
rnx --node=viewer log 12345

# Viewer restrictions (will fail with permission denied)
rnx --node=viewer run echo "Viewers cannot run jobs"  # ERROR
rnx --node=viewer stop 12345                          # ERROR
```

## 🌐 Server Connection Examples

### Different Node Configurations

```bash
# Local development
rnx --node=local run echo "Local test"

# Remote production server
rnx --node=production run echo "Production job"

# Staging environment
rnx --node=staging run echo "Staging test"

# Multiple environments in one config file
rnx nodes  # Shows all available nodes
```

### Connection Troubleshooting

```bash
# Test connectivity to configured server
telnet $(rnx nodes | grep "Address:" | head -1 | awk '{print $2}' | cut -d: -f1) 50051

# Verify configuration file
rnx config-help

# Test with verbose output
rnx --verbose run echo "Debug connection"
```

## 📊 Output Formats and Processing

### Shell Integration

```bash
# Get job ID from run command
JOB_ID=$(rnx run echo "test" | grep "ID:" | awk '{print $2}')

# Wait for job completion
while [ "$(rnx status $JOB_ID | grep Status | awk '{print $2}')" = "RUNNING" ]; do
    sleep 1
done

# Check if job succeeded
if [ "$(rnx status $JOB_ID | grep Status | awk '{print $2}')" = "COMPLETED" ]; then
    echo "Job completed successfully"
else
    echo "Job failed"
    rnx log $JOB_ID
fi
```

### Batch Operations

```bash
# Start multiple jobs
JOBS=()
for script in script1.py script2.py script3.py; do
    JOB_ID=$(rnx run python3 $script | grep "ID:" | awk '{print $2}')
    JOBS+=($JOB_ID)
done

# Monitor all jobs
for job in "${JOBS[@]}"; do
    echo "Job $job status: $(rnx status $job | grep Status | awk '{print $2}')"
done

# Stop all running jobs
rnx list | grep RUNNING | awk '{print $1}' | xargs -I {} rnx stop {}
```

## 🔧 Configuration Files

### Client Configuration File

The RNX configuration file uses embedded certificates for security:

```yaml
# ~/.rnx/rnx-config.yml or config/rnx-config.yml
version: "3.0"

nodes:
  default:
    address: "192.168.1.100:50051"
    cert: |
      -----BEGIN CERTIFICATE-----
      MIIDXTCCAkWgAwIBAgIJAKoK/heBjcOuMA0GCSqGSIb3DQEBCwUAMEUxCzAJBgNV
      ... (full certificate content) ...
      -----END CERTIFICATE-----
    key: |
      -----BEGIN PRIVATE KEY-----
      MIIEvgIBADANBgkqhkiG9w0BAQEFAASCBKgwggSkAgEAAoIBAQC66iJCE6liQCu+
      ... (full private key content) ...
      -----END PRIVATE KEY-----
    ca: |
      -----BEGIN CERTIFICATE-----
      MIIDQTCCAimgAwIBAgITBmyfz5m/jAo54vB4ikPmljZbyjANBgkqhkiG9w0BAQsF
      ... (full CA certificate content) ...
      -----END CERTIFICATE-----

  production:
    address: "prod-server:50051"
    # ... production certificates
```

### Environment Variables

```bash
# Configuration file location
export RNX_CONFIG="/path/to/rnx-config.yml"

# Default node selection
export RNX_DEFAULT_NODE="production"

# Output preferences
export RNX_OUTPUT_FORMAT="table"
export RNX_VERBOSE="false"
```

## 🚨 Error Codes and Messages

### Exit Codes

| Code | Meaning              | Example                    |
|------|----------------------|----------------------------|
| 0    | Success              | Command completed normally |
| 1    | General error        | Invalid command syntax     |
| 2    | Connection error     | Cannot reach server        |
| 3    | Authentication error | Invalid certificates       |
| 4    | Authorization error  | Permission denied          |
| 5    | Job not found        | Invalid job ID             |
| 6    | Timeout error        | Operation timed out        |

### Common Error Messages

```bash
# Configuration errors
"client configuration file not found: Please create rnx-config.yml"
"node 'production' not found in configuration"

# Connection errors
"failed to connect to server: connection refused"
"failed to connect to server: connection timeout"

# Authentication errors
"failed to create TLS config: failed to parse CA certificate"
"TLS handshake failed: certificate verification failed"

# Authorization errors
"role viewer is not allowed to perform operation run_job"
"role viewer is not allowed to perform operation stop_job"

# Job errors
"job not found: 99999"
"failed to run job: command not found"
"failed to run job: invalid arguments"

# Resource errors
"failed to create cgroup: permission denied"
"job killed: memory limit exceeded"
```

### Debugging Commands

```bash
# Show configuration file locations
rnx config-help

# List available nodes
rnx nodes

# Test with verbose output
rnx --verbose run echo "debug test"

# Check configuration file syntax
cat ~/.rnx/rnx-config.yml | head -20
```

## 📚 Advanced Usage Patterns

### Automation Scripts

```bash
#!/bin/bash
# deploy.sh - Automated deployment script

set -e

# Configuration
NODE="production"
DEPLOY_TAG="v1.2.3"

# Build and deploy
echo "Starting deployment of $DEPLOY_TAG..."

# Stop old services
OLD_JOBS=$(rnx --node=$NODE list | grep "web-server" | awk '{print $1}')
for job in $OLD_JOBS; do
    echo "Stopping old service: $job"
    rnx --node=$NODE stop $job
done

# Deploy new version
echo "Starting new web server..."
JOB_ID=$(rnx --node=$NODE run \
    --max-cpu=200 \
    --max-memory=1024 \
    docker run --rm -p 8080:8080 myapp:$DEPLOY_TAG \
    | grep "ID:" | awk '{print $2}')

echo "Deployed as job $JOB_ID"

# Wait for startup
echo "Waiting for service to start..."
sleep 10

# Health check
if curl -f http://production:8080/health; then
    echo "Deployment successful!"
else
    echo "Health check failed, rolling back..."
    rnx --node=$NODE stop $JOB_ID
    exit 1
fi
```

### Monitoring Scripts

```bash
#!/bin/bash
# monitor.sh - Job monitoring script

INTERVAL=5
LOG_FILE="job-monitor.log"

while true; do
    TIMESTAMP=$(date '+%Y-%m-%d %H:%M:%S')
    
    # Get job counts by status
    RUNNING=$(rnx list | grep -c RUNNING || echo 0)
    COMPLETED=$(rnx list | grep -c COMPLETED || echo 0)
    FAILED=$(rnx list | grep -c FAILED || echo 0)
    
    # Log status
    echo "$TIMESTAMP - Running: $RUNNING, Completed: $COMPLETED, Failed: $FAILED" | tee -a $LOG_FILE
    
    # Alert on failures
    if [ $FAILED -gt 0 ]; then
        echo "WARNING: $FAILED failed jobs detected!"
        rnx list | grep FAILED
    fi
    
    sleep $INTERVAL
done
```

### Load Testing

```bash
#!/bin/bash
# load-test.sh - Generate load for testing

CONCURRENT_JOBS=10
TEST_DURATION=60

echo "Starting load test: $CONCURRENT_JOBS concurrent jobs for $TEST_DURATION seconds"

# Start jobs
JOBS=()
for i in $(seq 1 $CONCURRENT_JOBS); do
    JOB_ID=$(rnx run \
        --max-cpu=50 \
        --max-memory=256 \
        bash -c "for i in {1..100}; do echo 'Job $i iteration \$i'; sleep 1; done" \
        | grep "ID:" | awk '{print $2}')
    JOBS+=($JOB_ID)
    echo "Started job $JOB_ID"
done

# Monitor for test duration
sleep $TEST_DURATION

# Stop all test jobs
echo "Stopping test jobs..."
for job in "${JOBS[@]}"; do
    rnx stop $job
    echo "Stopped job $job"
done

echo "Load test completed"
```

## 🔍 Performance Tuning

### Optimal Resource Allocation

```bash
# CPU-bound tasks
rnx run --max-cpu=400 --max-memory=1024 make -j4

# Memory-bound tasks  
rnx run --max-cpu=100 --max-memory=8192 java -Xmx7g BigDataProcessor

# I/O-bound tasks
rnx run --max-cpu=50 --max-memory=512 --max-iobps=100000000 backup-script.sh

# Network-bound tasks (unlimited I/O)
rnx run --max-cpu=25 --max-memory=256 web-scraper.py

# CPU core isolation
rnx run --cpu-cores="0-3" --max-memory=2048 scientific-computation
```

### Batch Processing Patterns

```bash
# Sequential processing
for file in data*.csv; do
    rnx run --max-memory=2048 python3 process.py "$file"
done

# Parallel processing (limited concurrency)
parallel -j 4 "rnx run --max-memory=1024 python3 process.py {}" ::: data*.csv

# Pipeline processing
rnx run --max-cpu=200 producer.py | rnx run --max-memory=1024 transformer.py | rnx run consumer.py
```

## 📖 Integration Examples

### CI/CD Integration

```yaml
# .github/workflows/deploy.yml
name: Deploy to Joblet
on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Setup RNX CLI
        run: |
          wget https://github.com/ehsaniara/joblet/releases/latest/download/rnx-linux-amd64.tar.gz
          tar -xzf rnx-linux-amd64.tar.gz
          chmod +x rnx-linux-amd64
          sudo mv rnx-linux-amd64 /usr/local/bin/rnx

      - name: Deploy Application
        env:
          RNX_CONFIG: ${{ secrets.RNX_CONFIG }}
        run: |
          echo "$RNX_CONFIG" > rnx-config.yml
          rnx --config=rnx-config.yml run --max-memory=2048 docker build -t myapp:$GITHUB_SHA .
          rnx --config=rnx-config.yml run --max-memory=1024 docker run -d -p 8080:8080 myapp:$GITHUB_SHA
```

### Kubernetes Integration

```yaml
# rnx-client.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: rnx-config
data:
  rnx-config.yml: |
    version: "3.0"
    nodes:
      default:
        address: "joblet.example.com:50051"
        cert: |
          -----BEGIN CERTIFICATE-----
          ...
        # ... rest of embedded certificates
---
apiVersion: batch/v1
kind: Job
metadata:
  name: remote-job-executor
spec:
  template:
    spec:
      containers:
        - name: rnx-client
          image: rnx:latest
          command: [ "rnx" ]
          args: [ "run", "python3", "data-processor.py" ]
          volumeMounts:
            - name: config
              mountPath: /config
      volumes:
        - name: config
          configMap:
            name: rnx-config
      restartPolicy: Never
```

---

This CLI reference provides comprehensive documentation for all available RNX commands and usage patterns. For implementation details and architecture information, see the [System Architecture](System-Architecture) and [Development Setup](Development-Setup) guides.