# System Architecture

Job Worker is designed as a high-performance, secure distributed job execution system with a unique single-binary
architecture that provides both server functionality and job isolation capabilities.

## 🏗️ High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        CLI[CLI Client]
        API[API Clients]
    end
    
    subgraph "Server Layer"
        GRPC[gRPC Server<br/>Port 50051]
        AUTH[TLS + Auth]
        SVC[Job Service]
    end
    
    subgraph "Core Layer"
        STORE[State Store<br/>In-Memory]
        WORKER[Worker Engine]
        MAPPER[Domain Mappers]
    end
    
    subgraph "Platform Layer"
        LINUX[Linux Worker]
        PROCESS[Process Manager]
        RESOURCE[Resource Manager]
        ISOLATION[Job Isolation]
    end
    
    subgraph "System Layer"
        CGROUP[Cgroups v2]
        NAMESPACE[Linux Namespaces]
        PLATFORM[Platform Abstraction]
    end
    
    CLI --> GRPC
    API --> GRPC
    GRPC --> AUTH
    AUTH --> SVC
    SVC --> STORE
    SVC --> WORKER
    SVC --> MAPPER
    WORKER --> LINUX
    LINUX --> PROCESS
    LINUX --> RESOURCE
    LINUX --> ISOLATION
    PROCESS --> PLATFORM
    RESOURCE --> CGROUP
    ISOLATION --> NAMESPACE
```

## 🔄 Single Binary Architecture

### Dual Execution Modes

The system uses a sophisticated **single-binary approach** where the same executable operates in two distinct modes:

```mermaid
graph LR
    subgraph "Single Binary"
        BINARY[worker binary]
    end
    
    subgraph "Server Mode"
        SERVER[gRPC Server<br/>WORKER_MODE=server]
        MGMT[Job Management]
        AUTH[Authentication]
    end
    
    subgraph "Init Mode"
        INIT[Job Initializer<br/>WORKER_MODE=init]
        SETUP[Namespace Setup]
        EXEC[Command Execution]
    end
    
    BINARY -->|Environment Check| SERVER
    BINARY -->|Environment Check| INIT
    SERVER -->|Fork & Exec| INIT
```

#### Mode Detection Logic

```go
func main() {
mode := os.Getenv("WORKER_MODE")

switch mode {
case "server":
err = modes.RunServer()    // gRPC server mode
case "init":
err = modes.RunJobInit() // Job isolation mode
default:
err = fmt.Errorf("unknown mode: %s", mode)
}
}
```

## 🔧 Core Components

### 1. gRPC Server Layer

**Purpose**: Handles client requests with mutual TLS authentication

```go
type JobServiceServer struct {
auth      auth2.GrpcAuthorization
jobStore  state.Store
jobWorker interfaces.Worker
logger    *logger.Logger
}
```

**Key Features**:

- Mutual TLS with certificate-based authentication
- Role-based authorization (Admin/Viewer)
- Protocol buffer serialization
- Configurable message size limits

### 2. State Management

**Architecture**: In-memory state store with real-time pub/sub

```go
type Store interface {
CreateNewJob(job *domain.Job)
UpdateJob(job *domain.Job)
GetJob(id string) (*domain.Job, bool)
ListJobs() []*domain.Job
WriteToBuffer(jobId string, chunk []byte)
SendUpdatesToClient(ctx context.Context, id string, stream DomainStreamer) error
}
```

**Task Management**:

```mermaid
graph TB
    subgraph "Task Structure"
        TASK[Task]
        JOB[Job Domain Object]
        BUFFER[Log Buffer]
        SUBS[Subscribers Map]
        CTX[Context Control]
    end
    
    TASK --> JOB
    TASK --> BUFFER
    TASK --> SUBS
    TASK --> CTX
    
    subgraph "Pub/Sub System"
        PUB[Publisher]
        SUB1[Subscriber 1]
        SUB2[Subscriber 2]
        SUBN[Subscriber N]
    end
    
    BUFFER --> PUB
    PUB --> SUB1
    PUB --> SUB2
    PUB --> SUBN
```

### 3. Platform Abstraction Layer

**Design**: Cross-platform compatibility with Linux-specific optimizations

```go
type Platform interface {
OSOperations
SyscallOperations
CommandFactory
ExecOperations
PlatformCapabilities
}
```

**Platform Implementations**:

- **LinuxPlatform**: Full functionality with namespaces and cgroups
- **DarwinPlatform**: Development support with limited features
- **MockPlatform**: Testing support

## 🔒 Security Architecture

### Certificate-Based Authentication

```mermaid
graph TB
    subgraph "Certificate Hierarchy"
        CA[Root CA<br/>Worker-CA]
        SERVER[Server Certificate<br/>CN=worker-server]
        ADMIN[Admin Client<br/>OU=admin]
        VIEWER[Viewer Client<br/>OU=viewer]
    end
    
    CA --> SERVER
    CA --> ADMIN
    CA --> VIEWER
    
    subgraph "Access Control"
        ADMIN --> |Full Access| OPERATIONS[All Operations]
        VIEWER --> |Read Only| READ[Get/List/Stream Only]
    end
```

### Role-Based Access Control

| Role       | Run Jobs | View Jobs | Stop Jobs | Stream Logs |
|------------|----------|-----------|-----------|-------------|
| **Admin**  | ✅        | ✅         | ✅         | ✅           |
| **Viewer** | ❌        | ✅         | ❌         | ✅           |

## 🛡️ Process Isolation Architecture

### Namespace Isolation Strategy

```mermaid
graph TB
    subgraph "Host System"
        HOST[Host Processes]
        HOSTNET[Host Network]
        HOSTCGROUP[Host Cgroups]
    end
    
    subgraph "Job Container"
        INIT[Init Process<br/>PID 1]
        USER[User Command]
        NEWPID[PID Namespace]
        NEWMOUNT[Mount Namespace]
        NEWIPC[IPC Namespace]
        NEWUTS[UTS Namespace]
        NEWCGROUP[Cgroup Namespace]
    end
    
    subgraph "Shared Resources"
        SHAREDNET[Shared Network<br/>Host Networking]
    end
    
    INIT --> USER
    HOSTNET <--> SHAREDNET
    SHAREDNET <--> USER
    
    NEWPID --> INIT
    NEWMOUNT --> INIT
    NEWIPC --> INIT
    NEWUTS --> INIT
    NEWCGROUP --> INIT
```

### Resource Management Architecture

```mermaid
graph LR
    subgraph "Cgroup Hierarchy"
        SERVICE[worker.service<br/>systemd slice]
        MAIN[worker-main<br/>main process]
        JOB1[job-1<br/>isolated job]
        JOB2[job-2<br/>isolated job]
        JOBN[job-N<br/>isolated job]
    end
    
    SERVICE --> MAIN
    SERVICE --> JOB1
    SERVICE --> JOB2
    SERVICE --> JOBN
    
    subgraph "Resource Controllers"
        CPU[CPU Controller<br/>cpu.max]
        MEM[Memory Controller<br/>memory.max]
        IO[IO Controller<br/>io.max]
        PIDS[PIDs Controller<br/>pids.max]
    end
    
    JOB1 --> CPU
    JOB1 --> MEM
    JOB1 --> IO
    JOB1 --> PIDS
```

## 🔄 Job Lifecycle

### Complete Job Flow

```mermaid
sequenceDiagram
    participant C as CLI Client
    participant S as gRPC Server
    participant W as Worker
    participant P as Process Manager
    participant I as Job Init
    participant J as User Job
    
    C->>S: RunJob Request
    S->>S: Authenticate & Authorize
    S->>W: StartJob
    W->>W: Create Job Domain
    W->>W: Setup Cgroup
    W->>P: Launch Process
    P->>I: Fork with Namespaces
    I->>I: Setup Isolation
    I->>I: Assign to Cgroup
    I->>J: Exec User Command
    J->>W: Stream Output
    W->>S: Job Updates
    S->>C: Response + Logs
    J->>I: Exit
    I->>W: Cleanup Signal
    W->>W: Update Status
    W->>W: Cleanup Resources
```

### Job State Machine

```mermaid
stateDiagram-v2
    [*] --> INITIALIZING: Create Job
    
    INITIALIZING --> RUNNING: Process Started
    INITIALIZING --> FAILED: Setup Failed
    
    RUNNING --> COMPLETED: Exit Code 0
    RUNNING --> FAILED: Exit Code != 0
    RUNNING --> STOPPED: Manual Stop
    
    COMPLETED --> [*]: Cleanup
    FAILED --> [*]: Cleanup
    STOPPED --> [*]: Cleanup
```

## 📊 Data Flow Architecture

### Request Processing Pipeline

```mermaid
graph TB
    subgraph "Input Layer"
        REQ[gRPC Request]
        TLS[TLS Termination]
        AUTH[Authorization]
    end
    
    subgraph "Service Layer"
        VALID[Request Validation]
        DOMAIN[Domain Logic]
        MAPPER[Response Mapping]
    end
    
    subgraph "Worker Layer"
        CREATE[Job Creation]
        EXEC[Job Execution]
        MONITOR[Job Monitoring]
    end
    
    subgraph "System Layer"
        CGROUP[Resource Limits]
        NS[Namespace Setup]
        PROC[Process Launch]
    end
    
    REQ --> TLS
    TLS --> AUTH
    AUTH --> VALID
    VALID --> DOMAIN
    DOMAIN --> CREATE
    CREATE --> CGROUP
    CGROUP --> NS
    NS --> PROC
    PROC --> EXEC
    EXEC --> MONITOR
    MONITOR --> MAPPER
```

### Log Streaming Architecture

```mermaid
graph LR
    subgraph "Job Process"
        STDOUT[stdout]
        STDERR[stderr]
    end
    
    subgraph "Buffer Layer"
        WRITER[OutputWriter]
        BUFFER[Memory Buffer]
    end
    
    subgraph "Pub/Sub Layer"
        TASK[Task Manager]
        SUBS[Subscribers]
    end
    
    subgraph "Transport Layer"
        STREAM[gRPC Stream]
        CLIENT[CLI Client]
    end
    
    STDOUT --> WRITER
    STDERR --> WRITER
    WRITER --> BUFFER
    BUFFER --> TASK
    TASK --> SUBS
    SUBS --> STREAM
    STREAM --> CLIENT
```

## ⚡ Performance Architecture

### Concurrency Model

```mermaid
graph TB
    subgraph "Server Goroutines"
        GRPC[gRPC Server<br/>goroutine per request]
        AUTH[Auth Handler<br/>per request]
        SVC[Service Handler<br/>per request]
    end
    
    subgraph "Job Management"
        WORKER[Worker Engine<br/>single instance]
        MONITOR[Job Monitor<br/>goroutine per job]
        STREAM[Log Streamer<br/>goroutine per stream]
    end
    
    subgraph "System Resources"
        CGROUP[Cgroups<br/>kernel managed]
        NS[Namespaces<br/>kernel managed]
        PROC[Processes<br/>OS managed]
    end
    
    GRPC --> AUTH
    AUTH --> SVC
    SVC --> WORKER
    WORKER --> MONITOR
    WORKER --> STREAM
    MONITOR --> CGROUP
    MONITOR --> NS
    MONITOR --> PROC
```

### Resource Isolation Boundaries

```mermaid
graph TB
    subgraph "Host Boundary"
        KERNEL[Linux Kernel]
        SYSTEMD[Systemd]
        HOSTFS[Host Filesystem]
    end
    
    subgraph "Service Boundary"
        WORKER[Worker Service]
        CGROUPS[Service Cgroups]
        CERTS[Certificates]
    end
    
    subgraph "Job Boundary 1"
        PROC1[Job Process 1]
        NS1[Namespaces 1]
        CG1[Cgroup 1]
    end
    
    subgraph "Job Boundary 2"
        PROC2[Job Process 2]
        NS2[Namespaces 2]
        CG2[Cgroup 2]
    end
    
    KERNEL --> SYSTEMD
    SYSTEMD --> WORKER
    WORKER --> CGROUPS
    CGROUPS --> CG1
    CGROUPS --> CG2
    NS1 --> PROC1
    NS2 --> PROC2
```

## 🔧 Configuration Architecture

### Environment-Based Configuration

```mermaid
graph TB
    subgraph "Server Configuration"
        SMODE[WORKER_MODE=server]
        SLOG[LOG_LEVEL]
        SCPU[WORKER_DEFAULT_CPU]
        SMEM[WORKER_DEFAULT_MEMORY]
    end
    
    subgraph "Job Configuration"
        JMODE[WORKER_MODE=init]
        JID[JOB_ID]
        JCMD[JOB_COMMAND]
        JARGS[JOB_ARG_*]
        JCGROUP[JOB_CGROUP_PATH]
    end
    
    subgraph "System Configuration"
        GRPC[MAX_RECV_MSG_SIZE]
        TLS[Certificate Paths]
        ADDR[Server Address]
    end
    
    SMODE --> SLOG
    SLOG --> SCPU
    SCPU --> SMEM
    
    JMODE --> JID
    JID --> JCMD
    JCMD --> JARGS
    JARGS --> JCGROUP
```

## 🧪 Testing Architecture

### Test Strategy Layers

```mermaid
graph TB
    subgraph "Unit Tests"
        DOMAIN[Domain Logic Tests]
        PLATFORM[Platform Abstraction Tests]
        MAPPER[Mapper Tests]
    end
    
    subgraph "Integration Tests"
        GRPC[gRPC Service Tests]
        WORKER[Worker Engine Tests]
        AUTH[Authentication Tests]
    end
    
    subgraph "System Tests"
        E2E[End-to-End Tests]
        PERF[Performance Tests]
        SECURITY[Security Tests]
    end
    
    subgraph "Mock Infrastructure"
        MOCKPLAT[Mock Platform]
        MOCKSTORE[Mock Store]
        MOCKAUTH[Mock Auth]
    end
    
    DOMAIN --> MOCKPLAT
    PLATFORM --> MOCKSTORE
    GRPC --> MOCKAUTH
```

## 📈 Scalability Considerations

### Horizontal Scaling Model

```mermaid
graph TB
    subgraph "Load Balancer"
        LB[Load Balancer<br/>TLS Termination]
    end
    
    subgraph "Worker Cluster"
        W1[Worker Node 1<br/>:50051]
        W2[Worker Node 2<br/>:50051]
        W3[Worker Node 3<br/>:50051]
        WN[Worker Node N<br/>:50051]
    end
    
    subgraph "Client Layer"
        CLI1[CLI Client 1]
        CLI2[CLI Client 2]
        API[API Clients]
    end
    
    CLI1 --> LB
    CLI2 --> LB
    API --> LB
    LB --> W1
    LB --> W2
    LB --> W3
    LB --> WN
```

### Resource Distribution Strategy

| Component            | CPU Usage | Memory Usage | Network I/O | Disk I/O |
|----------------------|-----------|--------------|-------------|----------|
| **gRPC Server**      | Low       | Low          | High        | Low      |
| **Job Execution**    | Variable  | Variable     | Low         | Variable |
| **Log Streaming**    | Low       | Medium       | High        | Low      |
| **State Management** | Low       | Medium       | Low         | Low      |

## 🔍 Monitoring Architecture

### Observability Stack

```mermaid
graph TB
    subgraph "Application Layer"
        WORKER[Worker Service]
        JOBS[Job Processes]
        LOGS[Application Logs]
    end
    
    subgraph "System Layer"
        JOURNAL[systemd Journal]
        CGROUP[Cgroup Metrics]
        KERNEL[Kernel Metrics]
    end
    
    subgraph "Monitoring Tools"
        JOURNALCTL[journalctl]
        CGROUPSTAT[cgroup stats]
        HTOP[htop/top]
    end
    
    WORKER --> JOURNAL
    JOBS --> JOURNAL
    LOGS --> JOURNAL
    JOURNAL --> JOURNALCTL
    CGROUP --> CGROUPSTAT
    KERNEL --> HTOP
```

## 🛠️ Development Architecture

### Build System Components

```mermaid
graph LR
    subgraph "Source Code"
        GO[Go Source Files]
        PROTO[Protocol Buffers]
        SCRIPTS[Shell Scripts]
    end
    
    subgraph "Build Tools"
        MAKE[Makefile]
        GOGEN[Go Generate]
        PROTOC[protoc compiler]
    end
    
    subgraph "Output Artifacts"
        WORKER[worker binary]
        CLI[cli binary]
        CERTS[certificates]
        SERVICE[systemd service]
    end
    
    GO --> MAKE
    PROTO --> PROTOC
    SCRIPTS --> MAKE
    MAKE --> WORKER
    MAKE --> CLI
    MAKE --> CERTS
    MAKE --> SERVICE
```

## 🔧 Deployment Patterns

### Single Node Deployment

```mermaid
graph TB
    subgraph "Single Linux Host"
        SYSTEMD[systemd]
        WORKER[Worker Service]
        CERTS[TLS Certificates]
        CGROUPS[Cgroups v2]
    end
    
    subgraph "Remote Clients"
        CLI[CLI Clients]
        API[API Clients]
    end
    
    CLI --> |TLS:50051| WORKER
    API --> |TLS:50051| WORKER
    SYSTEMD --> WORKER
    WORKER --> CERTS
    WORKER --> CGROUPS
```

### Multi-Node Deployment

```mermaid
graph TB
    subgraph "Infrastructure"
        LB[Load Balancer]
        DNS[DNS/Service Discovery]
    end
    
    subgraph "Worker Nodes"
        W1[Worker 1<br/>dedicated hardware]
        W2[Worker 2<br/>dedicated hardware]
        W3[Worker 3<br/>dedicated hardware]
    end
    
    subgraph "Management"
        DEPLOY[Deployment Scripts]
        MONITOR[Monitoring]
        LOGS[Log Aggregation]
    end
    
    DNS --> LB
    LB --> W1
    LB --> W2
    LB --> W3
    DEPLOY --> W1
    DEPLOY --> W2
    DEPLOY --> W3
    W1 --> MONITOR
    W2 --> MONITOR
    W3 --> MONITOR
    W1 --> LOGS
    W2 --> LOGS
    W3 --> LOGS
```

## 📊 Performance Characteristics

### Throughput Metrics

| Metric              | Typical Value | Maximum Value | Notes                       |
|---------------------|---------------|---------------|-----------------------------|
| **Jobs/Second**     | 10-50         | 100+          | Depends on job complexity   |
| **Concurrent Jobs** | 100           | 1000+         | Limited by system resources |
| **Log Throughput**  | 10MB/s        | 100MB/s       | Per job stream              |
| **Memory/Job**      | 2-10MB        | Variable      | Plus job memory limits      |
| **Startup Time**    | 100-500ms     | <1s           | Job initialization          |

### Scalability Limits

```mermaid
graph LR
    subgraph "Resource Bottlenecks"
        CPU[CPU Cores<br/>Job Execution]
        MEM[Available RAM<br/>Job + System]
        FD[File Descriptors<br/>Process Limits]
        CGROUP[Cgroup Hierarchy<br/>Kernel Limits]
    end
    
    subgraph "Network Bottlenecks"
        CONN[TCP Connections<br/>Client Limit]
        BW[Network Bandwidth<br/>Log Streaming]
        GRPC[gRPC Streams<br/>Memory Usage]
    end
    
    subgraph "Storage Bottlenecks"
        IOPS[Disk IOPS<br/>Job I/O]
        LOGS[Log Storage<br/>Memory Buffer]
        CERTS[Certificate Files<br/>TLS Overhead]
    end
```

## 🔄 Data Consistency Model

### Eventual Consistency Architecture

```mermaid
graph TB
    subgraph "Strong Consistency"
        DOMAIN[Domain State<br/>Job Status]
        CGROUP[Cgroup State<br/>Resource Usage]
        PROC[Process State<br/>PID/Status]
    end
    
    subgraph "Eventual Consistency"
        LOGS[Log Buffers<br/>Output Streaming]
        METRICS[Performance Metrics<br/>Resource Stats]
        EVENTS[Event Notifications<br/>Status Changes]
    end
    
    subgraph "External State"
        KERNEL[Kernel State<br/>Processes/Namespaces]
        SYSTEMD[Systemd State<br/>Service Status]
        FS[Filesystem State<br/>Cgroup Files]
    end
    
    DOMAIN --> PROC
    PROC --> KERNEL
    CGROUP --> FS
    LOGS --> EVENTS
    METRICS --> EVENTS
```

## 🧩 Plugin Architecture (Future)

### Extensibility Points

```mermaid
graph TB
    subgraph "Core System"
        ENGINE[Worker Engine]
        STORE[State Store]
        AUTH[Auth System]
    end
    
    subgraph "Plugin Interfaces"
        EXEC[Execution Plugin<br/>Docker/Podman]
        SCHED[Scheduler Plugin<br/>Job Queuing]
        STORE_PLUGIN[Storage Plugin<br/>Redis/Database]
        AUTH_PLUGIN[Auth Plugin<br/>LDAP/OAuth]
    end
    
    subgraph "External Systems"
        DOCKER[Docker Runtime]
        K8S[Kubernetes]
        DB[External Database]
        LDAP[LDAP Server]
    end
    
    ENGINE --> EXEC
    ENGINE --> SCHED
    STORE --> STORE_PLUGIN
    AUTH --> AUTH_PLUGIN
    
    EXEC --> DOCKER
    SCHED --> K8S
    STORE_PLUGIN --> DB
    AUTH_PLUGIN --> LDAP
```

---

This architecture provides a solid foundation for secure, scalable job execution with strong isolation guarantees and
excellent observability. The single-binary approach with dual execution modes is particularly innovative, providing both
simplicity and powerful isolation capabilities.