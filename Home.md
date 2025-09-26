# rudder2snipe Wiki

[![MIT License](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Python 3.7+](https://img.shields.io/badge/python-3.7+-blue.svg)](https://www.python.org/downloads/)
[![GitHub stars](https://img.shields.io/github/stars/norbertoaquino/rudder2snipe.svg)](https://github.com/norbertoaquino/rudder2snipe/stargazers)

**rudder2snipe** is a Python tool that synchronizes asset inventory between [Rudder.io](https://rudder.io) configuration management platform and [Snipe-IT](https://snipeitapp.com) asset management system.

## 📖 Overview

This tool eliminates manual data entry by automatically creating, updating, and managing hardware assets in Snipe-IT based on node information from Rudder. It provides bidirectional synchronization with flexible field mapping and user management capabilities.

### Key Benefits
- **🔄 Automated Sync**: Eliminates manual data entry between systems
- **📊 Asset Discovery**: Automatically finds Rudder nodes and creates Snipe-IT assets
- **🎯 Flexible Mapping**: Customizable field mapping between systems
- **👥 User Management**: Automatic asset assignment to users
- **🛡️ Asset Tag Sync**: Bidirectional synchronization with Snipe-IT as authority
- **⏱️ Smart Updates**: Only updates when source data is newer

## 🚀 Quick Start

```bash
# Clone and setup
git clone https://github.com/norbertoaquino/rudder2snipe.git
cd rudder2snipe
pip install -r requirements.txt

# Configure
cp settings-rudder.conf.example settings.conf
# Edit settings.conf with your API credentials

# Test and run
python3 rudder2snipe --connection_test
python3 rudder2snipe --dryrun --verbose
python3 rudder2snipe --verbose
```

## 📚 Documentation Pages

### 🔧 [Installation](Installation)
Complete installation guide for different platforms including:
- System requirements and dependencies
- Virtual environment setup
- Production deployment recommendations

### ⚙️ [Configuration](Configuration)
Detailed configuration guide covering:
- API credentials and endpoints
- Field mapping between Rudder and Snipe-IT
- Custom fields and advanced settings

### 🚀 [Usage](Usage)
Comprehensive usage guide including:
- Command line options and parameters
- Operation modes (dry run, force update, etc.)
- User management and asset assignment

### 💡 [Examples](Examples)
Practical examples for different scenarios:
- Small office setup (50 computers)
- Enterprise deployment (1000+ assets)
- Managed Service Provider configurations
- Development environments

### 🐛 [Troubleshooting](Troubleshooting)
Common issues and solutions:
- Authentication problems
- Connection issues
- Data mapping errors
- Performance optimization

### ❓ [FAQ](FAQ)
Frequently asked questions covering:
- General usage questions
- Technical implementation details
- Best practices and recommendations

## 🛠️ Features

### Core Functionality
- ✅ Asset discovery and creation
- ✅ Model management and categorization
- ✅ Flexible field mapping
- ✅ User assignment automation
- ✅ Asset tag synchronization
- ✅ Timestamp-based updates

### Advanced Features
- ✅ Rate limiting for API calls
- ✅ SSL configuration options
- ✅ Force update capabilities
- ✅ Auto-incrementing asset tags
- ✅ Comprehensive logging
- ✅ Error handling and recovery

## 🚦 System Requirements

- **Python**: 3.7 or higher
- **Network**: HTTPS access to Rudder and Snipe-IT APIs
- **Credentials**: 
  - Rudder API token (read permissions)
  - Snipe-IT API key (create/edit permissions)

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guide](https://github.com/norbertoaquino/rudder2snipe/blob/main/CONTRIBUTING.md) for:
- Development workflow
- Coding standards
- Testing requirements
- Pull request process

## 📞 Support & Community

- **🐛 Issues**: [Report bugs](https://github.com/norbertoaquino/rudder2snipe/issues)
- **💡 Features**: [Request features](https://github.com/norbertoaquino/rudder2snipe/issues/new?template=feature_request.md)
- **💬 Discussions**: [Community forum](https://github.com/norbertoaquino/rudder2snipe/discussions)
- **📖 Documentation**: [Complete guide](Complete-Documentation)

## 📊 Project Status

| Aspect | Status |
|--------|--------|
| **Stability** | ✅ Production Ready |
| **Maintenance** | ✅ Actively Maintained |
| **License** | ✅ MIT (Open Source) |
| **Documentation** | ✅ Comprehensive |
| **Testing** | ✅ CI/CD Pipeline |

## 🏆 Credits

Based on the excellent [jamf2snipe](https://github.com/grokability/jamf2snipe) project by Brian Monroe and contributors, adapted for Rudder.io integration.

---

*Last updated: December 2024*