# Installation Guide

This guide covers installing rudder2snipe on different platforms and environments.

## 📋 System Requirements

### Minimum Requirements
- **Python**: 3.7 or higher
- **Operating System**: Linux, macOS, or Windows
- **Memory**: 512MB RAM minimum
- **Storage**: 100MB free space
- **Network**: HTTPS access to Rudder and Snipe-IT instances

### API Access Requirements
- **Rudder API Token**: Read permissions for nodes endpoint
- **Snipe-IT API Key**: Create/edit permissions for assets, models, and users
- **Network Connectivity**: Port 443 (HTTPS) access to both systems

## 🐍 Python Dependencies

### Required Packages
```bash
pip install requests configparser argparse
```

### Using Requirements File
```bash
pip install -r requirements.txt
```

The `requirements.txt` includes:
- `requests` - HTTP library for API calls
- `configparser` - Configuration file parsing
- `argparse` - Command line argument parsing

## 💻 Installation Methods

### Method 1: Git Clone (Recommended)

```bash
# Clone repository
git clone https://github.com/norbertoaquino/rudder2snipe.git
cd rudder2snipe

# Verify files
ls -la
```

### Method 2: Download Archive

```bash
# Download latest release
wget https://github.com/norbertoaquino/rudder2snipe/archive/main.zip
unzip main.zip
cd rudder2snipe-main
```

### Method 3: Production Installation (Linux)

```bash
# Install to /opt (recommended for production)
sudo mkdir -p /opt/rudder2snipe
sudo cp -r * /opt/rudder2snipe/
sudo chown -R rudder:rudder /opt/rudder2snipe

# Create symbolic link
sudo ln -s /opt/rudder2snipe/rudder2snipe /usr/local/bin/rudder2snipe
```

## 🔧 Environment Setup

### Virtual Environment (Recommended)

#### Linux/macOS
```bash
# Create virtual environment
python3 -m venv ~/.virtualenv/rudder2snipe

# Activate environment
source ~/.virtualenv/rudder2snipe/bin/activate

# Install dependencies
pip install -r requirements.txt
```

#### Windows
```cmd
# Create virtual environment
python -m venv %USERPROFILE%\.virtualenv\rudder2snipe

# Activate environment
%USERPROFILE%\.virtualenv\rudder2snipe\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### System-wide Installation

```bash
# Install dependencies system-wide (not recommended for production)
sudo pip3 install -r requirements.txt
```

## 🖥️ Platform-Specific Instructions

### macOS

#### Prerequisites
```bash
# Install Python 3.7+ using Homebrew
brew install python3

# Or download from python.org
# https://www.python.org/downloads/macos/
```

#### Installation
```bash
# Clone repository
git clone https://github.com/norbertoaquino/rudder2snipe.git
cd rudder2snipe

# Create virtual environment
python3 -m venv ~/.virtualenv/rudder2snipe
source ~/.virtualenv/rudder2snipe/bin/activate

# Install dependencies
pip install -r requirements.txt

# Test installation
python3 rudder2snipe --help
```

### Ubuntu/Debian

#### Prerequisites
```bash
# Update package list
sudo apt update

# Install Python 3 and pip
sudo apt install python3 python3-pip python3-venv git

# Install additional dependencies
sudo apt install python3-dev libssl-dev libffi-dev
```

#### Installation
```bash
# Clone repository
git clone https://github.com/norbertoaquino/rudder2snipe.git
cd rudder2snipe

# Create virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Test installation
python3 rudder2snipe --version
```

### CentOS/RHEL

#### Prerequisites
```bash
# Install EPEL repository
sudo yum install epel-release

# Install Python 3 and development tools
sudo yum install python3 python3-pip python3-devel git
sudo yum groupinstall "Development Tools"
```

#### Installation
```bash
# Clone repository
git clone https://github.com/norbertoaquino/rudder2snipe.git
cd rudder2snipe

# Create virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### Windows

#### Prerequisites
1. Download Python 3.7+ from [python.org](https://www.python.org/downloads/)
2. Install with "Add Python to PATH" option checked
3. Install Git for Windows

#### Installation
```cmd
# Clone repository
git clone https://github.com/norbertoaquino/rudder2snipe.git
cd rudder2snipe

# Create virtual environment
python -m venv .venv
.venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Test installation
python rudder2snipe --help
```

## 🚀 Production Deployment

### Service User Creation

```bash
# Create dedicated user
sudo useradd -r -s /bin/false -d /opt/rudder2snipe rudder

# Set ownership
sudo chown -R rudder:rudder /opt/rudder2snipe
```

### Directory Structure

```bash
/opt/rudder2snipe/
├── rudder2snipe           # Main script
├── requirements.txt       # Dependencies
├── settings.conf         # Configuration file
├── .venv/                # Virtual environment
├── logs/                 # Log files
└── backups/              # Configuration backups
```

### Systemd Service (Linux)

```bash
# Create service file
sudo tee /etc/systemd/system/rudder2snipe.service > /dev/null <<EOF
[Unit]
Description=Rudder to Snipe-IT Sync
After=network.target

[Service]
Type=oneshot
User=rudder
Group=rudder
WorkingDirectory=/opt/rudder2snipe
ExecStart=/opt/rudder2snipe/.venv/bin/python /opt/rudder2snipe/rudder2snipe --ratelimited --verbose
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
EOF

# Create timer for regular execution
sudo tee /etc/systemd/system/rudder2snipe.timer > /dev/null <<EOF
[Unit]
Description=Run rudder2snipe hourly
Requires=rudder2snipe.service

[Timer]
OnCalendar=hourly
Persistent=true

[Install]
WantedBy=timers.target
EOF

# Enable and start timer
sudo systemctl daemon-reload
sudo systemctl enable rudder2snipe.timer
sudo systemctl start rudder2snipe.timer
```

### Cron Job Alternative

```bash
# Edit crontab for rudder user
sudo -u rudder crontab -e

# Add hourly sync (example)
0 * * * * /opt/rudder2snipe/.venv/bin/python /opt/rudder2snipe/rudder2snipe --ratelimited >> /var/log/rudder2snipe.log 2>&1
```

## ✅ Installation Verification

### Basic Verification

```bash
# Check Python version
python3 --version

# Verify script execution
python3 rudder2snipe --help

# Check version
python3 rudder2snipe --version
```

### Configuration Test

```bash
# Copy example configuration
cp settings-rudder.conf.example settings.conf

# Edit configuration with your credentials
vim settings.conf

# Test connection
python3 rudder2snipe --connection_test
```

### Full Test Run

```bash
# Dry run test
python3 rudder2snipe --dryrun --verbose

# Check logs for any issues
tail -f /var/log/rudder2snipe.log
```

## 🔍 Troubleshooting Installation

### Common Issues

#### Python Version Issues
```bash
# Check available Python versions
python3 --version
python3.7 --version
python3.8 --version

# Use specific version if needed
python3.8 -m venv .venv
```

#### Permission Issues
```bash
# Fix ownership
sudo chown -R $USER:$USER ~/.virtualenv/rudder2snipe

# Fix permissions
chmod +x rudder2snipe
```

#### SSL Certificate Issues
```bash
# Update certificates (Ubuntu/Debian)
sudo apt update && sudo apt install ca-certificates

# Update certificates (CentOS/RHEL)
sudo yum update ca-certificates
```

#### Network Connectivity
```bash
# Test API endpoints
curl -k https://your-rudder-instance.com/api/info
curl -k https://your-snipe-instance.com/api/v1/models
```

### Getting Help

If you encounter issues:

1. Check the [Troubleshooting](Troubleshooting) page
2. Review the [FAQ](FAQ) section
3. Search [existing issues](https://github.com/norbertoaquino/rudder2snipe/issues)
4. Create a [new issue](https://github.com/norbertoaquino/rudder2snipe/issues/new) with:
   - Operating system and version
   - Python version
   - Error messages
   - Installation method used

## 🔄 Updating

### Git-based Installation
```bash
cd rudder2snipe
git pull origin main
pip install -r requirements.txt
```

### Archive-based Installation
```bash
# Backup configuration
cp settings.conf settings.conf.backup

# Download new version
wget https://github.com/norbertoaquino/rudder2snipe/archive/main.zip
unzip main.zip

# Restore configuration
cp settings.conf.backup rudder2snipe-main/settings.conf
```

---

Next: [Configuration Guide](Configuration)
