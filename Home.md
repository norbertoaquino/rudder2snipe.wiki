# Welcome to the rudder2snipe Wiki! 

[![MIT License](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Python 3.7+](https://img.shields.io/badge/python-3.7+-blue.svg)](https://www.python.org/downloads/)

**rudder2snipe** is a Python tool that synchronizes asset inventory between [Rudder.io](https://rudder.io) and [Snipe-IT](https://snipeitapp.com).

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/norbertoaquino/rudder2snipe.git
cd rudder2snipe

# Install dependencies
pip install -r requirements.txt

# Configure
cp settings-rudder.conf.example settings.conf
# Edit settings.conf with your API credentials

# Test connection
python3 rudder2snipe --connection_test

# Run sync
python3 rudder2snipe --verbose
```

## 📚 Documentation

### 📖 [Complete Documentation](Complete-Documentation)
**Comprehensive guide covering all aspects of rudder2snipe**
- Installation and configuration
- API mapping and field customization
- User management and asset assignment
- Troubleshooting and best practices
- Production deployment examples

### 🤝 [Contributing Guide](https://github.com/norbertoaquino/rudder2snipe/blob/main/CONTRIBUTING.md)
Guidelines for contributing to the project

### 💡 [Usage Examples](https://github.com/norbertoaquino/rudder2snipe/blob/main/example-usage.md)
Basic usage examples and common commands

## ⚡ Key Features

- **🔄 Automated Sync**: Eliminates manual data entry between systems
- **📊 Asset Discovery**: Automatically finds Rudder nodes and creates Snipe-IT assets
- **🎯 Flexible Mapping**: Customizable field mapping between systems
- **👥 User Management**: Automatic asset assignment to users
- **🛡️ Asset Tag Sync**: Bidirectional synchronization with Snipe-IT as authority
- **⏱️ Smart Updates**: Only updates when source data is newer
- **🧪 Dry Run Mode**: Test configuration without making changes
- **🔍 Connection Testing**: Verify API connectivity before operations

## 🚦 Getting Started

1. **Prerequisites**: Python 3.7+, Rudder API token, Snipe-IT API key
2. **Install**: Clone repository and install dependencies
3. **Configure**: Set up API credentials and field mapping
4. **Test**: Run connection test and dry run
5. **Deploy**: Schedule regular synchronization

## 🆘 Need Help?

- **📖 Full Documentation**: See [Complete Documentation](Complete-Documentation)
- **🐛 Issues**: [Report bugs or request features](https://github.com/norbertoaquino/rudder2snipe/issues)
- **💬 Discussions**: [Community discussions](https://github.com/norbertoaquino/rudder2snipe/discussions)

## 📊 Project Status

- **Stable**: Ready for production use
- **Maintained**: Active development and support
- **Open Source**: MIT License, contributions welcome

---

*Based on the excellent [jamf2snipe](https://github.com/grokability/jamf2snipe) project, adapted for Rudder.io*