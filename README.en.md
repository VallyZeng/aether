# Aether

> A unified parent project for the IoT platform, refactored from [JetLinks Community Edition](https://github.com/jetlinks/jetlinks-community) for learning purposes

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
![Java](https://img.shields.io/badge/Java-21-orange.svg)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4.7-green.svg)

## Overview

Aether is a unified parent project for an IoT platform, refactored and extended from [JetLinks Community Edition](https://github.com/jetlinks/jetlinks-community). It integrates the following core modules:

- **hsweb-utils** - Core utility library
- **hsweb-easy-orm** - Reactive ORM framework
- **hsweb-framework** - Enterprise backend management framework
- **reactor-ql** - SQL-driven reactive data processing engine
- **reactor-excel** - Reactive Excel/CSV import/export
- **jetlinks** - JetLinks core modules (device management, protocol adapters, rule engine)
- **jetlinks-plugin** - Plugin framework
- **jetlinks-sdk** - Device SDK
- **jetlinks-official-protocol** - Official protocol adapters
- **jetlinks-community** - Community edition application

## Tech Stack

- **Java** - 21
- **Spring Boot** - 3.4.x
- **Spring WebFlux** - Reactive web framework
- **R2DBC** - Reactive database drivers
- **Netty / Vert.x** - High-performance networking
- **Project Reactor** - Reactive programming
- **Redis** - Caching
- **PostgreSQL / TimescaleDB** - Time-series data storage
- **Elasticsearch** - Full-text search (optional)

## Architecture

```
Aether (Unified Parent)
├── hsweb-utils          # Foundation utilities layer
├── hsweb-easy-orm       # ORM framework layer
├── hsweb-framework       # Business framework layer
├── hsweb-expands        # Framework extensions
├── reactor-ql           # Data processing engine
├── reactor-excel        # Excel/CSV import/export
├── jetlinks             # Core layer
│   ├── rule-engine       # Rule engine
│   ├── jetlinks-core     # Core APIs
│   └── jetlinks-supports # Default implementations
├── jetlinks-plugin       # Plugin system layer
├── jetlinks-sdk         # SDK layer
├── jetlinks-official-protocol  # Official protocol layer
└── jetlinks-community    # Community application layer
    ├── jetlinks-components   # Component library
    ├── jetlinks-manager      # Management modules
    └── jetlinks-standalone  # Standalone application
```

## Core Features

### Unified Device Access
- Support for multiple protocols: TCP/UDP/MQTT/HTTP, etc.
- TLS/DTLS encrypted transmission
- Unified device management and message routing
- Flexible protocol adapter extension mechanism

### Rule Engine
- SQL-driven data processing (Reactor QL)
- Visual rule configuration
- Device alerts and scenario orchestration
- Support for custom rule models

### Reactive Architecture
- Based on Spring WebFlux + Reactor
- Fully asynchronous, non-blocking design
- High concurrency performance
- Unified reactive data access

### Plugin System
- Hot-pluggable plugin architecture
- Dynamic feature extension
- Plugin isolation mechanism

## Quick Start

### Prerequisites

- JDK 21+
- Maven 3.8+
- Redis 6+
- PostgreSQL 13+ or TimescaleDB

### Clone Repository

```bash
git clone https://gitee.com/yfengJ/aether.git
cd aether
```

### Build Project

```bash
# Build all modules
mvn clean install

# Skip tests
mvn clean install -DskipTests

# Build specific module
cd jetlinks-community/jetlinks-standalone
mvn clean package
```

### Run Project

Refer to individual module READMEs for detailed startup instructions:

- [jetlinks-community](./jetlinks-community/README.md) - Complete IoT platform application
- [reactor-ql](./reactor-ql/README.md) - Data processing engine
- [reactor-excel](./reactor-excel/README.md) - Excel/CSV import/export
- [jetlinks-plugin](./jetlinks-plugin/README.md) - Plugin system
- [hsweb-framework](./hsweb-framework/README.md) - Business framework

## Module Overview

| Module | Description | Status |
|---------|-------------|--------|
| hsweb-utils | Core utilities, caching, concurrency wrappers | ✅ |
| hsweb-easy-orm | R2DBC ORM wrapper, supports H2/MySQL/PostgreSQL | ✅ |
| hsweb-framework | Reactive permission management, data permissions, dynamic datasources | ✅ |
| hsweb-expands | Framework extensions (security, scripts, templates, etc.) | ✅ |
| reactor-ql | SQL-driven reactive data processing | ✅ |
| reactor-excel | Reactive Excel/CSV import/export | ✅ |
| jetlinks-core | Device registry, message definitions, protocol SPI | ✅ |
| jetlinks-supports | Default implementations for core modules | ✅ |
| rule-engine | Rule-based reactive data processing engine | ✅ |
| jetlinks-plugin | Reactive plugin framework | ✅ |
| jetlinks-sdk | Device access SDK | ✅ |
| jetlinks-official-protocol | Official protocol adapters | ✅ |
| jetlinks-community | Complete IoT platform application | ✅ |

## Development Guidelines

### Code Style

- Follow existing code conventions
- Use Java 21 features (Records, Pattern Matching, etc.)
- Reactive programming best practices

### Commit Convention

```
feat: new feature
fix: bug fix
docs: documentation update
style: code formatting
refactor: code refactoring
test: testing related
chore: build/tool related
```

## Acknowledgments

This project is refactored from the following open-source projects:

- [JetLinks Community](https://github.com/jetlinks/jetlinks-community) - IoT platform
- [HSWeb Framework](https://github.com/hs-web/hsweb-framework) - Enterprise framework
- [Reactor QL](https://github.com/jetlinks/reactor-ql) - SQL-driven reactive data processing

Thanks to all contributors!

## License

This project is refactored from JetLinks Community Edition for learning purposes and follows the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).

- [View Full License](./LICENSE)
- [JetLinks Original License](https://github.com/jetlinks/jetlinks-community/blob/master/LICENSE)
- [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)

## Contact

- **Author**: yifengJ (Vally)
- **Email**: zzyyfeng@gmail.com
- **Repository**: https://gitee.com/yfengJ/aether

## Project Note

> ⚠️ **This project is for learning purposes only**

This is a learning/refactoring project based on JetLinks Community Edition. If you need to use it for production:

1. Follow Apache 2.0 license terms
2. Retain original copyright notices
3. Mark your modifications clearly
4. Do not use JetLinks trademarks

## Star History

[![Stargazers over time](https://starchart.cc/yfengJ/aether?variant=adaptive)](https://gitee.com/yfengJ/aether/stargazers)
