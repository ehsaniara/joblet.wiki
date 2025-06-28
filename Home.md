# Job Worker Wiki

Welcome to the **Job Worker** documentation! This is a high-performance distributed job execution system built in Go
that provides secure remote command execution with comprehensive resource management and real-time monitoring
capabilities.

## 🚀 Quick Start

- **[Installation Guide](Installation-Guide)** - Get up and running quickly
- **[Basic Usage](Basic-Usage)** - Learn the fundamentals
- **[CLI Reference](CLI-Reference)** - Complete command reference

## 📚 Core Documentation

### Architecture & Design

- **[System Architecture](System-Architecture)** - High-level system design and components
- **[Security Model](Security-Model)** - Authentication, authorization, and isolation
- **[Process Isolation](Process-Isolation)** - Namespace and cgroup isolation details
- **[Resource Management](Resource-Management)** - CPU, memory, and I/O limiting

### Development & Operations

- **[Development Setup](Development-Setup)** - Setting up development environment
- **[Deployment Guide](Deployment-Guide)** - Production deployment strategies
- **[Configuration Reference](Configuration-Reference)** - All configuration options
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

### API & Integration

- **[gRPC API](gRPC-API)** - Complete API documentation
- **[Platform Abstraction](Platform-Abstraction)** - Cross-platform compatibility layer
- **[Authentication & Authorization](Authentication-Authorization)** - Certificate-based security

## 🛠️ Advanced Topics

- **[Performance Tuning](Performance-Tuning)** - Optimize for your workload
- **[Monitoring & Observability](Monitoring-Observability)** - Logging and metrics
- **[Contributing](Contributing)** - How to contribute to the project
- **[Changelog](Changelog)** - Version history and changes

## 🔧 Key Features

| Feature                              | Description                                                   |
|--------------------------------------|---------------------------------------------------------------|
| **🎛️ Advanced Resource Management** | Linux Cgroups v2 with CPU, memory, and I/O bandwidth limiting |
| **🔒 Process Isolation**             | PID, mount, IPC, and UTS namespaces per job                   |
| **🌐 Host Networking**               | Jobs use host network interface for maximum compatibility     |
| **📡 Real-Time Operations**          | Live log streaming and comprehensive monitoring               |
| **🔐 Mutual TLS Security**           | Certificate-based authentication with role-based access       |
| **⚡ High Performance**               | gRPC communication with configurable limits                   |

## 💡 Use Cases

- **CI/CD Pipelines** - Execute build and deployment jobs with resource limits
- **Batch Processing** - Run data processing tasks with isolation
- **Development Environments** - Provide isolated development containers
- **Microservice Testing** - Test services in controlled environments
- **Educational Platforms** - Safe code execution for learning environments

## 🏗️ Architecture Overview

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   CLI Client    │────│  gRPC Server    │────│   Job Worker    │
│  (Admin/Viewer) │    │  (TLS + Auth)   │    │   (Linux Only)  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                               │                        │
                               │                        │
                       ┌───────▼────────┐      ┌────────▼────────┐
                       │  State Store   │      │  Process Mgmt   │
                       │  (In-Memory)   │      │ (Namespaces +   │
                       └────────────────┘      │   Cgroups)      │
                                              └─────────────────┘
```

## 🎯 Quick Example

```bash
# Start a simple job
./cli run echo "Hello, World!"

# Run with resource limits
./cli run --max-cpu=50 --max-memory=512 python3 script.py

# Monitor job status
./cli list
./cli log <job-id>

# Stop a job
./cli stop <job-id>
```

## 📖 Getting Help

- **Issues**: Report bugs and request features on [GitHub Issues](https://github.com/ehsaniara/worker/issues)
- **Discussions**: Ask questions in [GitHub Discussions](https://github.com/ehsaniara/worker/discussions)
- **Security**: Report security issues privately to the maintainers

---

**Note**: This system requires Linux for full functionality. macOS is supported for CLI client and limited development
use only.