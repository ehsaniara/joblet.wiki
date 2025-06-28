# CLI Reference

Complete command-line interface reference for the Job Worker CLI client.

## 🔧 Global Options

### Connection Options

```bash
# Server connection
--server, -s <host:port>    # Server address (default: 192.168.1.161:50051)

# Certificate authentication (mutual TLS required)
--cert <path>               # Client certificate file
--key <path>                # Client private key file
--ca <path>                 # CA certificate file
```

### Global Flags

```bash
--help, -h                  # Show help information
--version, -v               # Show version information
--verbose                   # Enable verbose output
--quiet, -q                 # Suppress non-essential output
```

## 📋 Commands Overview

| Command  | Purpose           | Authentication |
|----------|-------------------|----------------|
| `run`    | Execute a new job | Admin only     |
| `status` | Get job details   | Admin, Viewer  |
| `list`   | List all jobs     | Admin, Viewer  |
| `log`    | Stream job logs   | Admin, Viewer  |
| `stop`   | Terminate a job   | Admin only     |

## 🚀 run - Execute Jobs

Execute commands remotely with optional resource constraints.

### Syntax

```bash
cli run [FLAGS] <command> [args...]
```

### Resource Limit Flags

```bash
--max-cpu=<percent>         # CPU limit as percentage (default: 100)
--max-memory=<megabytes>    # Memory limit in MB (default: 512)
--max-iobps=<bytes>         # I/O bandwidth limit in bytes/second (default: 0=unlimited)
```

### Examples

#### Basic Execution

```bash
# Simple command
cli run echo "Hello, World!"

# Command with arguments
cli run ls -la /tmp

# Complex command with quotes
cli run bash -c "for i in {1..5}; do echo 'Count: $i'; sleep 1; done"
```

#### Resource-Limited Execution

```bash
# CPU limited to 50% of one core
cli run --max-cpu=50 python3 cpu_intensive.py

# Memory limited to 1GB
cli run --max-memory=1024 java -Xmx900m -jar large-app.jar

# I/O limited to 10MB/s
cli run --max-iobps=10000000 dd if=/dev/zero of=/tmp/test bs=1M count=100

# Combined limits
cli run --max-cpu=200 --max-memory=2048 --max-iobps=50000000 video-processor input.mp4
```

#### Network-Enabled Services

```bash
# Web server (uses host networking)
cli run python3 -m http.server 8080

# Database server
cli run redis-server --port 6379

# API server with custom configuration
cli run node server.js --port=3000 --env=production
```

#### Development Tools

```bash
# Run tests
cli run --max-memory=1024 npm test

# Build application
cli run --max-cpu=400 make -j4

# Start development environment
cli run docker-compose up -d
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
  "maxIOBPS": 0
}
```

### Resource Limit Guidelines

#### CPU Limits

- **1-50%**: Light tasks, monitoring, small scripts
- **50-100%**: Standard applications, web servers
- **100-200%**: CPU-intensive tasks, builds
- **200%+**: Heavy computational work, video processing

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
cli status <job-id>
```

### Examples

```bash
# Get job status
cli status 12345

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
cli list
```

### Examples

```bash
# List all jobs
cli list

# Example output:
# 1 RUNNING StartTime: 2025-01-20T10:30:15Z Command: python3 script.py
# 2 COMPLETED StartTime: 2025-01-20T10:25:00Z Command: echo Hello
# 3 FAILED StartTime: 2025-01-20T10:20:45Z Command: invalid-command
# 4 STOPPED StartTime: 2025-01-20T10:15:30Z Command: long-running-task
```

### Output Format

```
<job-id> <status> StartTime: <timestamp> Command: <command> [args...]
```

### Filtering Examples

```bash
# Filter running jobs (using shell tools)
cli list | grep RUNNING

# Count jobs by status
cli list | cut -d' ' -f2 | sort | uniq -c

# Get job IDs only
cli list | cut -d' ' -f1
```

## 📜 log - Stream Job Output

Stream real-time output from job execution.

### Syntax

```bash
cli log [FLAGS] <job-id>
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
cli log 12345

# Show existing logs only
cli log --no-follow 12345
```

#### Advanced Log Management

```bash
# Follow logs with timestamp (using shell tools)
cli log 12345 | while read line; do
    echo "$(date): $line"
done

# Save logs to file while viewing
cli log 12345 | tee job-12345.log

# Monitor multiple jobs
for job in $(cli list | grep RUNNING | cut -d' ' -f1); do
    cli log $job > "job-$job.log" &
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
cli stop <job-id>
```

### Examples

```bash
# Stop a running job
cli stop 12345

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

## 🔐 Authentication Examples

### Certificate Setup

```bash
# Using custom certificate paths
cli --cert=/path/to/admin-cert.pem \
    --key=/path/to/admin-key.pem \
    --ca=/path/to/ca-cert.pem \
    --server=production:50051 \
    run echo "Authenticated request"

# Using environment variables
export JOB_WORKER_CERT="/path/to/client-cert.pem"
export JOB_WORKER_KEY="/path/to/client-key.pem"
export JOB_WORKER_CA="/path/to/ca-cert.pem"
export JOB_WORKER_SERVER="production:50051"

cli run echo "Using environment config"
```

### Role-Based Access

```bash
# Admin operations (requires admin certificate)
cli run echo "Admin can run jobs"
cli stop 12345

# Viewer operations (works with viewer certificate)
cli list
cli status 12345
cli log 12345

# Viewer restrictions (will fail with permission denied)
cli run echo "Viewers cannot run jobs"  # ERROR
cli stop 12345                          # ERROR
```

## 🌐 Server Connection Examples

### Different Server Configurations

```bash
# Local development server
cli --server=localhost:50051 run echo "Local test"

# Remote production server
cli --server=prod-worker.company.com:50051 run echo "Production job"

# Custom port
cli --server=worker-server:9999 run echo "Custom port"

# IP address
cli --server=192.168.1.100:50051 run echo "Direct IP"
```

### Connection Troubleshooting

```bash
# Test connectivity
telnet your-server 50051

# Test TLS handshake
openssl s_client -connect your-server:50051

# Verify certificate chain
openssl verify -CAfile certs/ca-cert.pem certs/client-cert.pem

# Test with verbose output
cli --verbose run echo "Debug connection"
```

## 📊 Output Formats and Processing

### JSON Output (Future Enhancement)

```bash
# Request JSON output format
cli --output=json status 12345

# Example JSON response
{
  "id": "12345",
  "command": "python3",
  "args": ["script.py"],
  "status": "COMPLETED",
  "startTime": "2025-01-20T10:30:15Z",
  "endTime": "2025-01-20T10:32:30Z",
  "exitCode": 0,
  "resources": {
    "maxCPU": 100,
    "maxMemory": 512,
    "maxIOBPS": 0
  }
}
```

### Shell Integration

```bash
# Get job ID from run command
JOB_ID=$(cli run echo "test" | grep "ID:" | cut -d' ' -f2)

# Wait for job completion
while [ "$(cli status $JOB_ID | grep Status | cut -d' ' -f2)" = "RUNNING" ]; do
    sleep 1
done

# Check if job succeeded
if [ "$(cli status $JOB_ID | grep Status | cut -d' ' -f2)" = "COMPLETED" ]; then
    echo "Job completed successfully"
else
    echo "Job failed"
    cli log $JOB_ID
fi
```

### Batch Operations

```bash
# Start multiple jobs
JOBS=()
for script in script1.py script2.py script3.py; do
    JOB_ID=$(cli run python3 $script | grep "ID:" | cut -d' ' -f2)
    JOBS+=($JOB_ID)
done

# Monitor all jobs
for job in "${JOBS[@]}"; do
    echo "Job $job status: $(cli status $job | grep Status | cut -d' ' -f2)"
done

# Stop all running jobs
cli list | grep RUNNING | cut -d' ' -f1 | xargs -I {} cli stop {}
```

## 🔧 Configuration Files

### Client Configuration File

Create `~/.jobworker/config.yaml`:

```yaml
# Default server configuration
server: "production-worker:50051"

# Certificate paths
certificates:
  cert: "~/.jobworker/certs/client-cert.pem"
  key: "~/.jobworker/certs/client-key.pem"
  ca: "~/.jobworker/certs/ca-cert.pem"

# Default resource limits
defaults:
  maxCPU: 100
  maxMemory: 512
  maxIOBPS: 0

# Output preferences
output:
  format: "table"  # table, json, yaml
  verbose: false
  colors: true
```

### Environment Variables

```bash
# Server connection
export JOB_WORKER_SERVER="your-server:50051"

# Certificate paths
export JOB_WORKER_CERT_DIR="/path/to/certs"
export JOB_WORKER_CERT="/path/to/client-cert.pem"
export JOB_WORKER_KEY="/path/to/client-key.pem"
export JOB_WORKER_CA="/path/to/ca-cert.pem"

# Default limits
export JOB_WORKER_DEFAULT_CPU="100"
export JOB_WORKER_DEFAULT_MEMORY="512"
export JOB_WORKER_DEFAULT_IOBPS="0"

# Output preferences
export JOB_WORKER_OUTPUT_FORMAT="table"
export JOB_WORKER_VERBOSE="false"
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
# Connection errors
"failed to connect to server: connection refused"
"failed to connect to server: connection timeout"

# Authentication errors
"failed to load client cert/key: no such file"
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
# Test certificate validity
openssl x509 -in certs/client-cert.pem -text -noout

# Check certificate expiration
openssl x509 -in certs/client-cert.pem -enddate -noout

# Test server connectivity
nc -zv your-server 50051

# Check client role
openssl x509 -in certs/client-cert.pem -subject -noout | grep OU
```

## 📚 Advanced Usage Patterns

### Automation Scripts

```bash
#!/bin/bash
# deploy.sh - Automated deployment script

set -e

# Configuration
SERVER="production-worker:50051"
DEPLOY_TAG="v1.2.3"

# Build and deploy
echo "Starting deployment of $DEPLOY_TAG..."

# Stop old services
OLD_JOBS=$(cli --server=$SERVER list | grep "web-server" | cut -d' ' -f1)
for job in $OLD_JOBS; do
    echo "Stopping old service: $job"
    cli --server=$SERVER stop $job
done

# Deploy new version
echo "Starting new web server..."
JOB_ID=$(cli --server=$SERVER run \
    --max-cpu=200 \
    --max-memory=1024 \
    docker run --rm -p 8080:8080 myapp:$DEPLOY_TAG \
    | grep "ID:" | cut -d' ' -f2)

echo "Deployed as job $JOB_ID"

# Wait for startup
echo "Waiting for service to start..."
sleep 10

# Health check
if curl -f http://production-worker:8080/health; then
    echo "Deployment successful!"
else
    echo "Health check failed, rolling back..."
    cli --server=$SERVER stop $JOB_ID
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
    RUNNING=$(cli list | grep -c RUNNING || echo 0)
    COMPLETED=$(cli list | grep -c COMPLETED || echo 0)
    FAILED=$(cli list | grep -c FAILED || echo 0)
    
    # Log status
    echo "$TIMESTAMP - Running: $RUNNING, Completed: $COMPLETED, Failed: $FAILED" | tee -a $LOG_FILE
    
    # Alert on failures
    if [ $FAILED -gt 0 ]; then
        echo "WARNING: $FAILED failed jobs detected!"
        cli list | grep FAILED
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
    JOB_ID=$(cli run \
        --max-cpu=50 \
        --max-memory=256 \
        bash -c "for i in {1..100}; do echo 'Job $i iteration \$i'; sleep 1; done" \
        | grep "ID:" | cut -d' ' -f2)
    JOBS+=($JOB_ID)
    echo "Started job $JOB_ID"
done

# Monitor for test duration
sleep $TEST_DURATION

# Stop all test jobs
echo "Stopping test jobs..."
for job in "${JOBS[@]}"; do
    cli stop $job
    echo "Stopped job $job"
done

echo "Load test completed"
```

## 🔍 Performance Tuning

### Optimal Resource Allocation

```bash
# CPU-bound tasks
cli run --max-cpu=400 --max-memory=1024 make -j4

# Memory-bound tasks  
cli run --max-cpu=100 --max-memory=8192 java -Xmx7g BigDataProcessor

# I/O-bound tasks
cli run --max-cpu=50 --max-memory=512 --max-iobps=100000000 backup-script.sh

# Network-bound tasks (unlimited I/O)
cli run --max-cpu=25 --max-memory=256 web-scraper.py
```

### Batch Processing Patterns

```bash
# Sequential processing
for file in data*.csv; do
    cli run --max-memory=2048 python3 process.py "$file"
done

# Parallel processing (limited concurrency)
parallel -j 4 "cli run --max-memory=1024 python3 process.py {}" ::: data*.csv

# Pipeline processing
cli run --max-cpu=200 producer.py | cli run --max-memory=1024 transformer.py | cli run consumer.py
```

## 📖 Integration Examples

### CI/CD Integration

```yaml
# .github/workflows/deploy.yml
name: Deploy to Job Worker
on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Setup Job Worker CLI
        run: |
          wget https://github.com/ehsaniara/job-worker/releases/latest/download/job-worker-cli-linux-amd64.tar.gz
          tar -xzf job-worker-cli-linux-amd64.tar.gz
          chmod +x job-worker-cli-linux-amd64
          sudo mv job-worker-cli-linux-amd64 /usr/local/bin/cli

      - name: Deploy Application
        env:
          JOB_WORKER_SERVER: ${{ secrets.WORKER_SERVER }}
          JOB_WORKER_CERT: ${{ secrets.WORKER_CERT }}
          JOB_WORKER_KEY: ${{ secrets.WORKER_KEY }}
        run: |
          cli run --max-memory=2048 docker build -t myapp:$GITHUB_SHA .
          cli run --max-memory=1024 docker run -d -p 8080:8080 myapp:$GITHUB_SHA
```

### Kubernetes Integration

```yaml
# job-worker-client.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: job-worker-config
data:
  server: "worker.example.com:50051"
---
apiVersion: batch/v1
kind: Job
metadata:
  name: remote-job-executor
spec:
  template:
    spec:
      containers:
        - name: job-worker-cli
          image: job-worker:latest
          command: [ "cli" ]
          args: [ "run", "python3", "data-processor.py" ]
          env:
            - name: JOB_WORKER_SERVER
              valueFrom:
                configMapKeyRef:
                  name: job-worker-config
                  key: server
          volumeMounts:
            - name: certs
              mountPath: /certs
      volumes:
        - name: certs
          secret:
            secretName: job-worker-certs
      restartPolicy: Never
```

---

This CLI reference provides comprehensive documentation for all available commands and usage patterns. For
implementation details and architecture information, see the [System Architecture](System-Architecture)
and [Development Setup](Development-Setup) guides.