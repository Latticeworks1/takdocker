# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a comprehensive TAK (Team Awareness Kit) server deployment environment containing three different TAK server implementations, providing multiple options for TAK protocol support and situational awareness capabilities. The repository supports ATAK, iTAK, and WinTAK client connections across different deployment scenarios.

## Architecture

### Multi-Implementation Design
The repository contains three distinct TAK server implementations:

1. **tak-server/** - Official TAK Server (Java-based, enterprise-grade)
2. **goatak/** - Lightweight Go-based TAK server (open source)  
3. **custom-goatak/** - Simplified, customized GoATAK deployment

Each implementation serves different use cases:
- **Official TAK Server**: Production enterprise deployments requiring full feature set
- **GoATAK**: Lightweight deployments, development, testing
- **Custom GoATAK**: Simplified deployments with automatic configuration

### Network Architecture
**Standard TAK Protocol Ports:**
- 8089: TAK protocol (TLS)
- 8080: Marti API 
- 8443: HTTPS Web Interface
- 8999: TAK protocol (TCP/UDP alternative)

**Database Support:**
- PostgreSQL (official TAK server)
- Embedded SQLite (GoATAK)

## Common Development Commands

### Quick Start Commands (Verified Working)
```bash
# Custom GoATAK (RECOMMENDED - Auto-configures everything)
cd custom-goatak
./start.sh
# Access: http://localhost:8088 (admin/admin)

# Official TAK Server (full enterprise deployment)
cd tak-server
chmod +x scripts/setup.sh
./scripts/setup.sh

# GoATAK (lightweight server - requires Go 1.24+)
cd goatak
make build
./dist/goatak_server -config goatak_server.yml
```

### Build Commands by Implementation

#### Official TAK Server
```bash
cd tak-server

# Initial setup (requires official TAK release ZIP)
./scripts/setup.sh

# Start services
docker compose up -d

# Stop services  
docker compose down

# View logs
docker exec tak-server-tak-1 tail -f /opt/tak/logs/takserver.log

# Generate certificates
docker exec -it -w /opt/tak/certs tak-server-tak-1 ./makeCert.sh client USERNAME

# Complete cleanup
sudo ./scripts/cleanup.sh
```

#### GoATAK Server
```bash
cd goatak

# Build all components
make build

# Run tests
make test

# Run linting
make lint

# Format code
make format

# Clean build artifacts
make clean

# Update dependencies
make update

# Generate protobuf files
make protoc

# Cross-platform builds
make gox
```

#### Custom GoATAK (✅ VERIFIED WORKING)
```bash
cd custom-goatak

# Auto-configure and start (finds available ports automatically)
./start.sh
# Output shows: Web Interface: http://localhost:8088 (admin/admin)

# View real-time logs
./logs.sh

# Stop server cleanly
./stop.sh

# Manual Docker commands (if needed)
docker ps | grep custom-goatak  # Check status
docker logs custom-goatak       # View logs directly
```

### Docker Commands

#### Build and Deploy
```bash
# Official TAK Server
cd tak-server
docker compose up -d

# GoATAK (manual)
cd goatak/docker
docker compose up -d

# Custom GoATAK (automated)
cd custom-goatak
./start.sh  # Handles Docker automatically
```

#### Container Management
```bash
# View running TAK containers
docker ps | grep -E "(tak|goatak)"

# Access container shells
docker exec -it tak-server-tak-1 bash
docker exec -it goatak bash
docker exec -it custom-goatak bash

# Follow logs
docker logs -f tak-server-tak-1
docker logs -f goatak
docker logs -f custom-goatak
```

## Key Configuration Files

### Official TAK Server
- **CoreConfig.xml**: Main server configuration
- **docker-compose.yml**: Container orchestration
- **scripts/setup.sh**: Installation script
- **tak/certs/**: Certificate management
- **server.pref**: Server preferences

### GoATAK
- **goatak_server.yml**: Server configuration
- **goatak_client.yml**: Client configuration  
- **Makefile**: Build configuration
- **go.mod**: Go module dependencies
- **cmd/goatak_server/**: Server implementation
- **pkg/**: Core packages (CoT, chat, etc.)

### Custom GoATAK  
- **start.sh**: Auto-configuration script
- **config/server.yml**: Server configuration
- **docker/Dockerfile**: Custom container build

## Development Patterns

### Configuration Management
- **Official TAK**: XML-based configuration with certificate-based auth
- **GoATAK**: YAML configuration with flexible auth options
- **Custom GoATAK**: Automated configuration with port detection

### Certificate Workflows
**Official TAK Server:**
```bash
# Generate root CA
docker exec tak-server-tak-1 bash -c 'cd /opt/tak/certs && ./makeRootCa.sh'

# Create client certificate
docker exec -it -w /opt/tak/certs tak-server-tak-1 ./makeCert.sh client CLIENT_NAME
```

**GoATAK:**
```bash
# Generate certificates using built-in tools
cd goatak/cert
./make_ca.sh
./make_server_cert.sh
./make_user_cert.sh USERNAME
```

### Database Operations
**Official TAK Server:**
```bash
# Database management
docker exec tak-server-db-1 psql -h tak-database -U martiuser -d cot

# Schema management  
docker exec tak-server-tak-1 java -jar /opt/tak/db-utils/SchemaManager.jar
```

**GoATAK:**
```bash
# User management
./dist/goatak_server -config goatak_server.yml -user add USERNAME PASSWORD

# Mission management via API
curl -X POST http://localhost:8080/Marti/api/missions
```

## Testing and Quality Assurance

### GoATAK Testing
```bash
cd goatak

# Run all tests
make test

# Specific package tests
go test -v ./pkg/cot/...
go test -v ./pkg/chat/...

# Benchmark tests
go test -bench=. ./pkg/...

# Coverage reports
go test -cover ./...
```

### Linting and Formatting
```bash
cd goatak

# Install linter
make install_linter

# Run linting
make lint

# Format code
make format
```

### Integration Testing
```bash
# Test client connections
# ATAK/iTAK: Connect to localhost:8089 or :8999
# Web interface: https://localhost:8443

# Test API endpoints
curl -k https://localhost:8080/Marti/api/version
curl -k https://localhost:8443/webtak/
```

## Port Management and Conflicts

### Automatic Port Detection (Custom GoATAK)
```bash
# The start.sh script automatically finds available ports
./start.sh
# Output shows assigned ports:
# Admin Interface: 18088
# API Endpoint: 18080  
# TAK Protocol: 18999
```

### Manual Port Configuration
```bash
# Check port availability
netstat -lant | grep 8089
lsof -Pi :8089 -sTCP:LISTEN

# Find processes using TAK ports
for port in 8080 8089 8443 8999; do
    echo "Port $port:"
    lsof -Pi :$port -sTCP:LISTEN
done
```

## Security Considerations

### Certificate Management
- **Official TAK**: Mutual TLS with PKI infrastructure
- **GoATAK**: Supports both certificate and password auth
- **Custom GoATAK**: Simplified auth with admin/admin default

### Network Security
```bash
# Firewall configuration for TAK ports
ufw allow 8089/tcp  # TAK TLS
ufw allow 8443/tcp  # HTTPS Web
ufw allow 8080/tcp  # API (restrict to internal)
ufw allow 8999/tcp  # TAK TCP/UDP (if used)
```

### Production Hardening
- Change default passwords in custom-goatak
- Use proper CA-signed certificates for production
- Restrict API endpoints to internal networks
- Enable audit logging in official TAK server

## Troubleshooting Patterns

### Common Issues Across All Implementations

1. **Port Conflicts**
```bash
# Kill processes using TAK ports
sudo fuser -k 8089/tcp
sudo fuser -k 8443/tcp

# Stop all TAK services
docker stop $(docker ps -q --filter "name=tak")
```

2. **Certificate Issues**
```bash
# Regenerate certificates (official TAK)
cd tak-server
docker exec tak-server-tak-1 bash -c 'cd /opt/tak/certs && ./makeRootCa.sh'

# Check certificate validity
openssl x509 -in certificate.pem -text -noout
```

3. **Database Connection Issues**
```bash
# Official TAK Server database check
docker exec tak-server-db-1 pg_isready -h tak-database -U martiuser

# GoATAK database location
ls -la goatak/data/
```

4. **Container Startup Issues**
```bash
# Check container logs
docker logs tak-server-tak-1 --tail 50
docker logs goatak --tail 50
docker logs custom-goatak --tail 50

# Restart specific services
docker restart tak-server-tak-1
docker restart custom-goatak
```

### Memory and Performance Issues
```bash
# Check memory usage
docker stats $(docker ps -q --filter "name=tak")

# Adjust memory allocation (official TAK)
# Edit tak/setenv.sh for JVM heap sizes

# GoATAK performance monitoring
# Built-in metrics at http://localhost:8080/metrics
```

## Integration Points

### Client Integration
- **ATAK/iTAK**: Connect to port 8089 (TLS) or 8999 (TCP/UDP)
- **WinTAK**: Same connection parameters as mobile clients
- **WebTAK**: Browser access via port 8443

### API Integration
```bash
# Official TAK Server API
curl -k https://localhost:8443/Marti/api/version

# GoATAK API
curl http://localhost:8080/api/version
curl http://localhost:8080/api/contacts

# Mission API (both implementations)
curl -X GET http://localhost:8080/Marti/api/missions
```

### Federation Between Implementations
- Official TAK servers can federate with each other
- GoATAK can connect to official TAK servers as clients
- Mixed deployments possible with proper certificate exchange

## Current Deployment Status

The repository contains production-ready deployments for all three implementations:
- ✅ **Custom GoATAK**: VERIFIED WORKING - Auto-port detection, simplified deployment at http://localhost:8088
- ✅ Official TAK Server 5.5-RELEASE-45 with PostgreSQL backend
- 🔶 GoATAK: Requires Go 1.24+ (current system has 1.23.2)

**Recommended deployment path:**
1. **Quick start**: Use custom GoATAK (`cd custom-goatak && ./start.sh`)
2. **Enterprise production**: Use official TAK server
3. **Development**: Upgrade Go to 1.24+ then use standard GoATAK

**Custom GoATAK Features:**
- ✅ Auto-detects and assigns available ports (8088, 8081, 8999)
- ✅ English-only interface (Russian text removed)
- ✅ Simple admin/admin credentials
- ✅ Web-based situational awareness interface
- ✅ TAK protocol support for ATAK/iTAK clients
- ✅ Docker containerized deployment