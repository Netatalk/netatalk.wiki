# Netatalk Developer Documentation Index

Welcome to the Netatalk developer documentation. This index provides comprehensive navigation across all developer resources to help you understand, build, and contribute to Netatalk.

## Quick Navigation

| Section | Description | Key Topics |
|---------|-------------|------------|
| [**Getting Started**](https://github.com/Netatalk/netatalk/wiki/Dev-Docs) | Essential reading for new developers | Overview, build process, contribution guidelines |
| [**API Reference**](https://github.com/Netatalk/netatalk/wiki/Dev-Docs-API-Libatalk) | Library interfaces and programming APIs | libatalk API, function references |
| [**Architecture**](https://github.com/Netatalk/netatalk/wiki/Dev-Docs-Arch-Overview) | System design and structure | Protocol stack, data flow, component interactions |
| [**Components**](https://github.com/Netatalk/netatalk/wiki/Dev-Docs-Components-Netatalk) | Individual system components | AFP daemon, AppleTalk, authentication, CNID |
| [**Configuration**](https://github.com/Netatalk/netatalk/wiki/Dev-Docs-Config-Setup) | Setup and volume management | Server setup, volume configuration |
| [**Performance**](https://github.com/Netatalk/netatalk/wiki/Dev-Docs-Performance-Network) | Optimization and tuning | High-speed networking, DSI tunables |
| [**Development**](https://github.com/Netatalk/netatalk/wiki/Dev-Docs-Dev-Guidelines) | Contributing to Netatalk | Coding guidelines, testing, patches |
| [**Troubleshooting**](https://github.com/Netatalk/netatalk/wiki/Dev-Docs-Troubleshooting) | Problem diagnosis and resolution | Common issues, debugging techniques |

---

## Getting Started

**Primary Documentation Entry Point**
- Project overview and architecture summary
- Build instructions and dependencies
- Development environment setup
- Contributing guidelines

**Related Source Code:**
- Build system: [`meson.build`](../../blob/netatalk/main/meson.build)
- Main headers: [`include/atalk/`](../../blob/netatalk/main/include/atalk/)

---

## API Reference

**Programming Interface Reference**
- Core library functions and structures
- API usage examples and best practices
- Function signatures and parameters
- Error handling and return codes

**Related Source Code:**
- Library implementation: [`libatalk/`](../../blob/netatalk/main/libatalk/)
- Public headers: [`include/atalk/`](../../blob/netatalk/main/include/atalk/)
- API definitions: [`include/atalk/globals.h`](../../blob/netatalk/main/include/atalk/globals.h)

---

## Architecture

**High-Level System Design**
- Overall system architecture and component relationships
- Protocol implementation strategy
- Data flow patterns and processing pipelines
- Security model and access control

**Related Source Code:**
- Main daemon: [`etc/afpd/`](../../blob/netatalk/main/etc/afpd/)
- Protocol handlers: [`libatalk/dsi/`](../../blob/netatalk/main/libatalk/dsi/)

**Network Protocol Layer Analysis**
- AFP (Apple Filing Protocol) implementation
- DSI (Data Stream Interface) layer
- TCP/IP integration and networking
- Protocol state management

**Related Source Code:**
- DSI implementation: [`libatalk/dsi/`](../../blob/netatalk/main/libatalk/dsi/)
- AFP protocol: [`etc/afpd/`](../../blob/netatalk/main/etc/afpd/)
- Network utilities: [`libatalk/util/`](../../blob/netatalk/main/libatalk/util/)

**Request Processing and Data Movement**
- Request/response cycle analysis
- Data transformation pipelines
- Caching and buffering strategies
- I/O optimization techniques

**Related Source Code:**
- Request processing: [`etc/afpd/file.c`](../../blob/netatalk/main/etc/afpd/file.c), [`etc/afpd/directory.c`](../../blob/netatalk/main/etc/afpd/directory.c)
- Data handling: [`libatalk/adouble/`](../../blob/netatalk/main/libatalk/adouble/)
- VFS layer: [`libatalk/vfs/`](../../blob/netatalk/main/libatalk/vfs/)

---

## Components

**Core Server Implementation**
- AFP daemon architecture and functionality
- Client connection management
- File and directory operations
- Resource fork handling

**Related Source Code:**
- AFP daemon: [`etc/afpd/`](../../blob/netatalk/main/etc/afpd/)
- Main entry: [`etc/afpd/main.c`](../../blob/netatalk/main/etc/afpd/main.c)
- Session management: [`etc/afpd/afp_dsi.c`](../../blob/netatalk/main/etc/afpd/afp_dsi.c)

**Legacy AppleTalk Protocol Support**
- AppleTalk protocol stack
- Network routing and discovery
- Legacy client compatibility
- Migration considerations

**Related Source Code:**
- AppleTalk library: [`libatalk/atp/`](../../blob/netatalk/main/libatalk/atp/), [`libatalk/asp/`](../../blob/netatalk/main/libatalk/asp/)
- Network utilities: [`bin/`](../../blob/netatalk/main/bin/) (AppleTalk tools)

**User Authentication and Authorization**
- Authentication methods (PAM, DHX, etc.)
- User account management
- Password handling and security
- Authorization and permissions

**Related Source Code:**
- UAMS (User Authentication Modules): [`etc/uams/`](../../blob/netatalk/main/etc/uams/)
- Authentication core: [`libatalk/util/`](../../blob/netatalk/main/libatalk/util/)
- Security utilities: [`include/atalk/uam.h`](../../blob/netatalk/main/include/atalk/uam.h), [`include/atalk/acl.h`](../../blob/netatalk/main/include/atalk/acl.h)

**Catalog Node ID Management**
- CNID database architecture
- File/directory indexing system
- Database backends (dbd, mysql, sqlite)
- Performance optimization

**Related Source Code:**
- CNID implementation: [`libatalk/cnid/`](../../blob/netatalk/main/libatalk/cnid/)
- Database daemon: [`etc/cnid_dbd/`](../../blob/netatalk/main/etc/cnid_dbd/)
- CNID utilities: [`bin/ad/`](../../blob/netatalk/main/bin/ad/)

**System Service and Integration**
- Service initialization and management
- Configuration file processing
- System integration points
- Process coordination

**Related Source Code:**
- Main service: [`etc/netatalk/`](../../blob/netatalk/main/etc/netatalk/)
- Configuration: [`etc/afpd/afp_config.c`](../../blob/netatalk/main/etc/afpd/afp_config.c), [`libatalk/util/netatalk_conf.c`](../../blob/netatalk/main/libatalk/util/netatalk_conf.c)
- System integration: [`distrib/`](../../blob/netatalk/main/distrib/)

---

## Configuration

**Installation and Initial Configuration**
- Server installation procedures
- Configuration file structure and options
- Network setup and discovery
- Security configuration

**Related Source Code:**
- Configuration parsing: [`etc/afpd/afp_config.c`](../../blob/netatalk/main/etc/afpd/afp_config.c)
- Setup utilities: [`bin/misc/`](../../blob/netatalk/main/bin/misc/)
- Default configs: [`config/`](../../blob/netatalk/main/config/)

**AFP Volume Management**
- Volume definition and properties
- Access control and permissions
- Special volume types (Time Machine, etc.)
- Performance tuning options

**Related Source Code:**
- Volume management: [`etc/afpd/volume.c`](../../blob/netatalk/main/etc/afpd/volume.c)
- VFS operations: [`libatalk/vfs/`](../../blob/netatalk/main/libatalk/vfs/)
- Extended attributes: [`libatalk/adouble/`](../../blob/netatalk/main/libatalk/adouble/)

---

## Performance

**Performance Tuning for 1-10 Gbps Networks**
- DSI parameter optimization
- TCP buffer tuning and congestion control
- OS-level performance tunables
- ZFS optimization for AFP workloads
- Memory scaling and resource management

**Related Source Code:**
- DSI implementation: [`libatalk/dsi/`](../../blob/netatalk/main/libatalk/dsi/)
- Network tuning: [`etc/afpd/afp_dsi.c`](../../blob/netatalk/main/etc/afpd/afp_dsi.c)
- Performance tools: [`test/testsuite/`](../../blob/netatalk/main/test/testsuite/)

---

## Deployment

**Cross-Platform Installation and Setup**
- Linux distributions (Ubuntu, CentOS, etc.)
- FreeBSD installation and configuration
- macOS deployment considerations
- Container deployment (Docker)

**Related Source Code:**
- Build system: [`meson.build`](../../blob/netatalk/main/meson.build)
- Init scripts: [`distrib/initscripts/`](../../blob/netatalk/main/distrib/initscripts/)
- Container support: [`Dockerfile`](../../blob/netatalk/main/Dockerfile)

---

## Development

**Contributing to Netatalk**
- Coding standards and style guidelines
- Testing procedures and frameworks
- Patch submission process
- Code review requirements

**Related Source Code:**
- Test suite: [`test/`](../../blob/netatalk/main/test/)
- Build configuration: [`meson.build`](../../blob/netatalk/main/meson.build), [`meson_options.txt`](../../blob/netatalk/main/meson_options.txt)
- CI/CD: [`.github/`](../../blob/netatalk/main/.github/)

---

## Troubleshooting

**Problem Diagnosis and Resolution**
- Frequently encountered problems
- Debugging techniques and tools
- Log analysis and interpretation
- Performance troubleshooting

**Related Source Code:**
- Logging utilities: [`libatalk/util/`](../../blob/netatalk/main/libatalk/util/)
- Debug tools: [`bin/misc/`](../../blob/netatalk/main/bin/misc/)
- Test utilities: [`test/afpd/`](../../blob/netatalk/main/test/afpd/)
