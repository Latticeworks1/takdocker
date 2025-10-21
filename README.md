# TAK Server Docker Deployment Collection

A comprehensive collection of TAK (Team Awareness Kit) server implementations for situational awareness and tactical communications. Supports ATAK, iTAK, and WinTAK clients.

## 🚀 Quick Start (Recommended)

**Get a TAK server running in under 2 minutes:**

```bash
cd custom-goatak
./start.sh
```

**Access the server:**
- **Web Interface**: http://localhost:8088
- **Login**: admin / admin
- **TAK Protocol Port**: 8999 (for ATAK/iTAK clients)

## 📋 Available Implementations

This repository contains three different TAK server implementations:

| Implementation | Status | Use Case | Requirements |
|---|---|---|---|
| **custom-goatak** | ✅ **VERIFIED WORKING** | Quick deployment, testing | Docker |
| **tak-server** | ✅ Production ready | Enterprise deployment | Docker + TAK release ZIP |
| **goatak** | 🔶 Requires Go 1.24+ | Development, lightweight | Go 1.24+, Make |

## 🎯 Choose Your Implementation

### 1. Custom GoATAK (Recommended for Quick Start)
**Best for**: Testing, development, quick demonstrations

```bash
cd custom-goatak
./start.sh    # Auto-configures everything
./logs.sh     # View logs
./stop.sh     # Stop server
```

**Features:**
- ✅ Auto-detects available ports
- ✅ Simplified English interface
- ✅ Web-based situational awareness
- ✅ One-command deployment
- ✅ No external dependencies

### 2. Official TAK Server (Enterprise)
**Best for**: Production deployments, full feature set

```bash
cd tak-server
# Download TAK server ZIP from https://tak.gov/products/tak-server first
./scripts/setup.sh
docker compose up -d
```

**Features:**
- Full enterprise TAK server capabilities
- PostgreSQL database backend
- Certificate-based authentication
- Mission planning and data sync
- Federation support

### 3. Standard GoATAK (Development)
**Best for**: Development, customization

```bash
cd goatak
make build
./dist/goatak_server -config goatak_server.yml
```

**Requirements:**
- Go 1.24+ (current system has 1.23.2)
- Make build system

## 🔧 Prerequisites

### System Requirements
- **Docker Desktop** (required for custom-goatak and official TAK server)
- **4GB+ RAM** (recommended)
- **macOS/Linux/Windows** with Docker support

### Starting Docker (if needed)
```bash
# macOS
open -a Docker

# Wait for Docker to start, then verify
docker version
```

## 🌐 Access Information

After starting any implementation:

| Service | URL | Credentials |
|---|---|---|
| Web Interface | http://localhost:8088 | admin / admin |
| TAK Protocol | Port 8999 (TCP/UDP) | Certificate or password auth |
| API Endpoint | http://localhost:8080 | Varies by implementation |

## 📱 Connecting Clients

### ATAK/iTAK Mobile Apps
1. **Server**: localhost or your machine's IP
2. **Port**: 8999
3. **Protocol**: TCP
4. **Authentication**: Use server credentials

### WinTAK Desktop
Same connection parameters as mobile apps.

## 🛠 Common Operations

### View Logs
```bash
# Custom GoATAK
cd custom-goatak && ./logs.sh

# Official TAK Server
docker logs tak-server-tak-1 -f

# Standard GoATAK
# Logs output to console
```

### Stop Services
```bash
# Custom GoATAK
cd custom-goatak && ./stop.sh

# Official TAK Server
cd tak-server && docker compose down

# Standard GoATAK
# Ctrl+C to stop
```

### Check Status
```bash
# View running containers
docker ps | grep -E "(tak|goatak)"

# Check ports in use
netstat -an | grep -E "(8088|8089|8999)"
```

## 🔍 Troubleshooting

### Port Conflicts
If ports are in use, custom-goatak automatically finds alternatives:
```bash
cd custom-goatak && ./start.sh
# Will show: "Admin Interface: 18088" if 8088 is busy
```

### Docker Not Running
```bash
# Start Docker Desktop
open -a Docker
sleep 10
docker version  # Verify it's running
```

### Go Version Issues (Standard GoATAK)
```bash
# Check Go version
go version
# Update to Go 1.24+ if needed for standard GoATAK
```

## 📂 Repository Structure

```
takdocker/
├── custom-goatak/     # ✅ Simplified auto-configuring deployment
├── tak-server/        # ✅ Official enterprise TAK server
├── goatak/           # 🔶 Standard GoATAK (requires Go 1.24+)
├── CLAUDE.md         # Detailed development guide
└── README.md         # This file
```

## 🚀 Development

For detailed development information, see [CLAUDE.md](CLAUDE.md) which includes:
- Build commands for each implementation
- Configuration management
- Security considerations
- API integration examples
- Troubleshooting patterns

## 📄 License

This repository contains multiple open-source TAK implementations. See individual LICENSE files in each subdirectory.

## 🤝 Contributing

1. Fork the repository
2. Make your changes
3. Test with the custom-goatak implementation
4. Submit a pull request

## 📞 Support

- **Custom GoATAK**: Based on kdudkov/goatak
- **Official TAK Server**: Visit https://tak.gov for official support
- **Issues**: Report problems in this repository's Issues section

---

**🎯 TL;DR: Run `cd custom-goatak && ./start.sh` then open http://localhost:8088 (admin/admin)**