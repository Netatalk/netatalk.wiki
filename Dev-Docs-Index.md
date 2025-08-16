**WIP - ALL LINKS IN THIS WIKI STRUCTURE ARE CURRENTLY BROKEN DURING WIKI MIGRATION**

# Netatalk Developer Documentation Index

Welcome to the Netatalk developer documentation. This index provides comprehensive navigation across all developer resources to help you understand, build, and contribute to Netatalk.

## Quick Navigation

| Section | Description | Key Topics |
|---------|-------------|------------|
| [**Getting Started**](https://github.com/Netatalk/netatalk/wiki/Dev-Docs-Index) | Essential reading for new developers | Overview, build process, contribution guidelines |
| [**API Reference**](https://github.com/Netatalk/netatalk/wiki/Dev-Docs-API-Libatalk) | Library interfaces and programming APIs | libatalk API, function references |
| [**Architecture**](https://github.com/Netatalk/netatalk/wiki/Dev-Docs-Arch-Overview) | System design and structure | Protocol stack, data flow, component interactions |
| [**Components**](https://github.com/Netatalk/netatalk/wiki/Dev-Docs-Components-Netatalk) | Individual system components | AFP daemon, AppleTalk, authentication, CNID |
| [**Configuration**](https://github.com/Netatalk/netatalk/wiki/Dev-Docs-Config-Setup) | Setup and volume management | Server setup, volume configuration |
| [**Performance**](https://github.com/Netatalk/netatalk/wiki/Dev-Docs-Performance-Network) | Optimization and tuning | High-speed networking, DSI tunables |
| [**Development**](https://github.com/Netatalk/netatalk/wiki/Dev-Docs-Dev-Guidelines) | Contributing to Netatalk | Coding guidelines, testing, patches |
| [**Troubleshooting**](https://github.com/Netatalk/netatalk/wiki/Dev-Docs-Troubleshooting) | Problem diagnosis and resolution | Common issues, debugging techniques |

---

## Getting Started

### [Main Overview](README.md)
**Primary Documentation Entry Point**
- Project overview and architecture summary
- Build instructions and dependencies
- Development environment setup
- Contributing guidelines

**Related Source Code:**
- Build system: [`meson.build`](../../meson.build)
- Main headers: [`include/atalk/`](../../include/atalk/)

---

## API Reference

### [libatalk API Documentation](api/libatalk.md)
**Programming Interface Reference**
- Core library functions and structures
- API usage examples and best practices
- Function signatures and parameters
- Error handling and return codes

**Related Source Code:**
- Library implementation: [`libatalk/`](../../libatalk/)
- Public headers: [`include/atalk/`](../../include/atalk/)
- API definitions: [`include/atalk/globals.h`](../../include/atalk/globals.h)

---

## Architecture

### [System Architecture Overview](architecture/overview.md)
**High-Level System Design**
- Overall system architecture and component relationships
- Protocol implementation strategy
- Data flow patterns and processing pipelines
- Security model and access control

**Related Source Code:**
- Main daemon: [`etc/afpd/`](../../etc/afpd/)
- Protocol handlers: [`libatalk/dsi/`](../../libatalk/dsi/)

### [Protocol Stack Implementation](architecture/protocol-stack.md)
**Network Protocol Layer Analysis**
- AFP (Apple Filing Protocol) implementation
- DSI (Data Stream Interface) layer
- TCP/IP integration and networking
- Protocol state management

**Related Source Code:**
- DSI implementation: [`libatalk/dsi/`](../../libatalk/dsi/)
- AFP protocol: [`etc/afpd/`](../../etc/afpd/)
- Network utilities: [`libatalk/util/`](../../libatalk/util/)

### [Data Flow and Processing](architecture/data-flow.md)
**Request Processing and Data Movement**
- Request/response cycle analysis
- Data transformation pipelines
- Caching and buffering strategies
- I/O optimization techniques

**Related Source Code:**
- Request processing: [`etc/afpd/file.c`](../../etc/afpd/file.c), [`etc/afpd/directory.c`](../../etc/afpd/directory.c)
- Data handling: [`libatalk/adouble/`](../../libatalk/adouble/)
- VFS layer: [`libatalk/vfs/`](../../libatalk/vfs/)

---

## Components

### [AFP Daemon (afpd)](components/afpd.md)
**Core Server Implementation**
- AFP daemon architecture and functionality
- Client connection management
- File and directory operations
- Resource fork handling

**Related Source Code:**
- AFP daemon: [`etc/afpd/`](../../etc/afpd/)
- Main entry: [`etc/afpd/main.c`](../../etc/afpd/main.c)
- Session management: [`etc/afpd/afp_dsi.c`](../../etc/afpd/afp_dsi.c)

### [AppleTalk Implementation](components/appletalk.md)
**Legacy AppleTalk Protocol Support**
- AppleTalk protocol stack
- Network routing and discovery
- Legacy client compatibility
- Migration considerations

**Related Source Code:**
- AppleTalk library: [`libatalk/atp/`](../../libatalk/atp/), [`libatalk/asp/`](../../libatalk/asp/)
- Network utilities: [`bin/`](../../bin/) (AppleTalk tools)

### [Authentication System](components/authentication.md)
**User Authentication and Authorization**
- Authentication methods (PAM, DHX, etc.)
- User account management
- Password handling and security
- Authorization and permissions

**Related Source Code:**
- UAMS (User Authentication Modules): [`etc/uams/`](../../etc/uams/)
- Authentication core: [`libatalk/util/`](../../libatalk/util/)
- Security utilities: [`include/atalk/uam.h`](../../include/atalk/uam.h), [`include/atalk/acl.h`](../../include/atalk/acl.h)

### [CNID Database System](components/cnid-system.md)
**Catalog Node ID Management**
- CNID database architecture
- File/directory indexing system
- Database backends (dbd, mysql, sqlite)
- Performance optimization

**Related Source Code:**
- CNID implementation: [`libatalk/cnid/`](../../libatalk/cnid/)
- Database daemon: [`etc/cnid_dbd/`](../../etc/cnid_dbd/)
- CNID utilities: [`bin/ad/`](../../bin/ad/)

### [Netatalk System Integration](components/netatalk.md)
**System Service and Integration**
- Service initialization and management
- Configuration file processing
- System integration points
- Process coordination

**Related Source Code:**
- Main service: [`etc/netatalk/`](../../etc/netatalk/)
- Configuration: [`etc/afpd/afp_config.c`](../../etc/afpd/afp_config.c), [`libatalk/util/netatalk_conf.c`](../../libatalk/util/netatalk_conf.c)
- System integration: [`distrib/`](../../distrib/)

---

## Configuration

### [Server Setup and Configuration](configuration/setup.md)
**Installation and Initial Configuration**
- Server installation procedures
- Configuration file structure and options
- Network setup and discovery
- Security configuration

**Related Source Code:**
- Configuration parsing: [`etc/afpd/afp_config.c`](../../etc/afpd/afp_config.c)
- Setup utilities: [`bin/misc/`](../../bin/misc/)
- Default configs: [`config/`](../../config/)

### [Volume Configuration](configuration/volumes.md)
**AFP Volume Management**
- Volume definition and properties
- Access control and permissions
- Special volume types (Time Machine, etc.)
- Performance tuning options

**Related Source Code:**
- Volume management: [`etc/afpd/volume.c`](../../etc/afpd/volume.c)
- VFS operations: [`libatalk/vfs/`](../../libatalk/vfs/)
- Extended attributes: [`libatalk/adouble/`](../../libatalk/adouble/)

---

## Performance

### [High-Speed Network Optimization](performance/high-speed-networking.md)
**Performance Tuning for 1-10 Gbps Networks**
- DSI parameter optimization
- TCP buffer tuning and congestion control
- OS-level performance tunables
- ZFS optimization for AFP workloads
- Memory scaling and resource management

**Related Source Code:**
- DSI implementation: [`libatalk/dsi/`](../../libatalk/dsi/)
- Network tuning: [`etc/afpd/afp_dsi.c`](../../etc/afpd/afp_dsi.c)
- Performance tools: [`test/testsuite/`](../../test/testsuite/)

---

## Deployment

### [Platform-Specific Deployment](deployment/platforms.md)
**Cross-Platform Installation and Setup**
- Linux distributions (Ubuntu, CentOS, etc.)
- FreeBSD installation and configuration
- macOS deployment considerations
- Container deployment (Docker)

**Related Source Code:**
- Build system: [`meson.build`](../../meson.build)
- Init scripts: [`distrib/initscripts/`](../../distrib/initscripts/)
- Container support: [`Dockerfile`](../../Dockerfile)

---

## Development

### [Development Guidelines](development/guidelines.md)
**Contributing to Netatalk**
- Coding standards and style guidelines
- Testing procedures and frameworks
- Patch submission process
- Code review requirements

**Related Source Code:**
- Test suite: [`test/`](../../test/)
- Build configuration: [`meson.build`](../../meson.build), [`meson_options.txt`](../../meson_options.txt)
- CI/CD: [`.github/`](../../.github/)

---

## Troubleshooting

### [Common Issues and Debugging](troubleshooting/common-issues.md)
**Problem Diagnosis and Resolution**
- Frequently encountered problems
- Debugging techniques and tools
- Log analysis and interpretation
- Performance troubleshooting

**Related Source Code:**
- Logging utilities: [`libatalk/util/`](../../libatalk/util/)
- Debug tools: [`bin/misc/`](../../bin/misc/)
- Test utilities: [`test/afpd/`](../../test/afpd/)

---

## Documentation Organization

### File Structure
```
doc/developer/
├── index.md                    # This navigation index
├── README.md                   # Main developer overview
├── api/
│   └── libatalk.md            # API reference
├── architecture/
│   ├── overview.md            # System architecture
│   ├── protocol-stack.md      # Protocol implementation
│   └── data-flow.md           # Data processing
├── components/
│   ├── afpd.md                # AFP daemon
│   ├── appletalk.md           # AppleTalk support
│   ├── authentication.md     # Authentication system
│   ├── cnid-system.md        # CNID database
│   └── netatalk.md           # System integration
├── configuration/
│   ├── setup.md              # Server setup
│   └── volumes.md            # Volume configuration
├── deployment/
│   └── platforms.md          # Platform deployment
├── development/
│   └── guidelines.md         # Development process
├── performance/
│   └── high-speed-networking.md # Performance optimization
└── troubleshooting/
    └── common-issues.md      # Problem resolution
```

### How to Use This Documentation

1. **New Contributors**: Start with [README.md](README.md) and [Development Guidelines](development/guidelines.md)
2. **System Understanding**: Review [Architecture](architecture/overview.md) section completely
3. **Component Development**: Focus on specific [Components](components/) documentation
4. **Performance Tuning**: See [Performance](performance/high-speed-networking.md) section
5. **Deployment**: Check [Platform-Specific](deployment/platforms.md) guidance
6. **API Usage**: Reference [libatalk API](api/libatalk.md) documentation

### Source Code Navigation

Each documentation section includes direct links to related source code files. Use these references to:
- Locate implementation details
- Understand code organization
- Find entry points for modifications
- Explore related functionality

### Getting Help

- Check [Common Issues](troubleshooting/common-issues.md) for known problems
- Review [API Documentation](api/libatalk.md) for programming questions
- Consult [Architecture Overview](architecture/overview.md) for design questions
- Follow [Development Guidelines](development/guidelines.md) for contribution process

---

*Last Updated: 2025-01-08*
*Documentation Version: 4.0.0*