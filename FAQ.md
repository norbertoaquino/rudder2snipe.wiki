# Frequently Asked Questions (FAQ)

Common questions and answers about rudder2snipe implementation and usage.

## 📋 Table of Contents

- [General Questions](#general-questions)
- [Installation and Setup](#installation-and-setup)
- [Configuration](#configuration)
- [Operation and Usage](#operation-and-usage)
- [Troubleshooting](#troubleshooting)
- [Performance and Scaling](#performance-and-scaling)
- [Security and Best Practices](#security-and-best-practices)

---

## 🤔 General Questions

### Q: What is rudder2snipe?
**A:** rudder2snipe is a Python tool that synchronizes asset inventory between Rudder.io (configuration management platform) and Snipe-IT (asset management system). It automatically creates, updates, and manages hardware assets in Snipe-IT based on node information from Rudder.

### Q: How is this different from jamf2snipe?
**A:** rudder2snipe is based on jamf2snipe but adapted for Rudder.io instead of Jamf Pro. While jamf2snipe syncs Apple device management data, rudder2snipe works with Rudder's configuration management data for any type of system (Linux, Windows, etc.).

### Q: What systems does rudder2snipe support?
**A:** rudder2snipe can sync data for any system managed by Rudder, including:
- Linux servers and workstations
- Windows machines
- Network devices
- Virtual machines
- Any system with a Rudder agent

### Q: Is rudder2snipe officially supported by Rudder or Snipe-IT?
**A:** No, rudder2snipe is a community project and not officially supported by either Rudder.io or Snipe-IT. However, it uses official APIs from both systems.

### Q: Can I use rudder2snipe in production?
**A:** Yes, rudder2snipe is stable and ready for production use. Many organizations use it successfully to manage hundreds or thousands of assets. Always test in a development environment first.

---

## 🔧 Installation and Setup

### Q: What are the minimum system requirements?
**A:** 
- Python 3.7 or higher
- 512MB RAM minimum
- Network access to both Rudder and Snipe-IT APIs (HTTPS)
- API credentials for both systems

### Q: Can I run rudder2snipe on Windows?
**A:** Yes, rudder2snipe runs on Windows with Python 3.7+. The installation process is similar to Linux/macOS, but use Windows-specific virtual environment commands.

### Q: Do I need to install rudder2snipe on the Rudder server?
**A:** No, rudder2snipe can run on any system with network access to both Rudder and Snipe-IT APIs. Many users run it on a dedicated management server or their workstation.

### Q: Can I run multiple instances of rudder2snipe?
**A:** It's not recommended to run multiple instances simultaneously against the same Snipe-IT instance due to API rate limits and potential conflicts. However, you can run separate instances for different Rudder environments or clients.

### Q: How do I update rudder2snipe?
**A:** For git-based installations:
```bash
cd rudder2snipe
git pull origin main
pip install -r requirements.txt
```

---

## ⚙️ Configuration

### Q: Where should I place the configuration file?
**A:** rudder2snipe searches for `settings.conf` in this order:
1. `/opt/rudder2snipe/settings.conf` (recommended for production)
2. `/etc/rudder2snipe/settings.conf`
3. `./settings.conf` (current directory)

### Q: How do I get the required API tokens?
**A:** 
- **Rudder**: Administration → API Accounts → Create account with read permissions
- **Snipe-IT**: User Account → Manage API Keys → Create New Token

### Q: What permissions do the API tokens need?
**A:**
- **Rudder token**: Read permissions for nodes endpoint
- **Snipe-IT token**: Create/edit permissions for assets, models, and users

### Q: How do I find the Snipe-IT manufacturer_id and other IDs?
**A:** 
1. Go to the relevant section in Snipe-IT (Manufacturers, Status Labels, Categories)
2. Click the column selector button
3. Enable the "ID" checkbox
4. Note the ID numbers

### Q: Can I map custom properties from Rudder?
**A:** Yes, you can map any Rudder node property using the path format `properties propertyName`. Check Rudder's API documentation for available properties.

### Q: How do I create custom fields in Snipe-IT for mapping?
**A:**
1. Go to Admin → Custom Fields → Create New
2. After creation, enable "DB Field" column to see the database name
3. Use the DB field name (e.g., `_snipeit_custom_field_1`) in your mapping

---

## 🚀 Operation and Usage

### Q: How often should I run rudder2snipe?
**A:** It depends on your needs:
- **Hourly**: For environments with frequent changes
- **Daily**: Most common for standard operations
- **Weekly**: For stable environments with few changes

Always use `--ratelimited` for frequent runs.

### Q: What happens if I run rudder2snipe multiple times?
**A:** rudder2snipe compares timestamps and only updates assets when Rudder has newer data than Snipe-IT. This prevents unnecessary updates and reduces API calls.

### Q: Does rudder2snipe delete assets from Snipe-IT?
**A:** No, rudder2snipe only creates and updates assets. It never deletes assets from Snipe-IT. You'll need to manually clean up decommissioned assets.

### Q: Can I sync only specific Rudder nodes?
**A:** Currently, rudder2snipe syncs all nodes from Rudder. You can implement filtering by modifying the script or using Rudder groups/queries to limit the scope.

### Q: What happens if Rudder or Snipe-IT is unavailable?
**A:** rudder2snipe will fail with appropriate error messages. The sync will resume normally once both systems are available again.

### Q: Can I run rudder2snipe without making changes?
**A:** Yes, use the `--dryrun` flag to simulate the sync process without making any actual changes. This is highly recommended for testing.

---

## 🔍 Troubleshooting

### Q: Why am I getting "401 Unauthorized" errors?
**A:** This indicates authentication issues:
- Verify your API tokens are correct
- Check that tokens haven't expired
- Ensure tokens have the required permissions
- Verify the API URLs are correct

### Q: Why are my custom fields not updating?
**A:** Common causes:
- Incorrect custom field DB name in mapping
- Field is read-only in Snipe-IT
- Data type mismatch (e.g., text in a number field)
- API user lacks permissions to update the field

### Q: Why is rudder2snipe running slowly?
**A:** Performance factors:
- Large number of assets (use `--ratelimited`)
- Network latency between systems
- Snipe-IT database performance
- System resources on the machine running rudder2snipe

### Q: What does "rate limited" mean?
**A:** Snipe-IT limits API calls to 120 requests per minute. Use `--ratelimited` to automatically respect this limit with delays between calls.

### Q: Why are some assets not being created?
**A:** Common reasons:
- Missing serial number in Rudder (assets without serials are skipped)
- Duplicate serial numbers in Snipe-IT
- API permission issues
- Network connectivity problems

---

## 📈 Performance and Scaling

### Q: How many assets can rudder2snipe handle?
**A:** rudder2snipe can handle thousands of assets. Performance depends on:
- Network latency
- Snipe-IT database performance
- System resources
- Use of rate limiting

### Q: How long does a sync take?
**A:** Approximate times:
- 50 assets: 2-5 minutes
- 200 assets: 8-20 minutes  
- 500 assets: 20-45 minutes
- 1000+ assets: 60-90 minutes (with rate limiting)

### Q: Can I speed up the sync process?
**A:** Optimization strategies:
- Run during off-peak hours
- Optimize Snipe-IT database (indexes, tuning)
- Use dedicated server with good network connection
- Only sync when necessary (avoid force updates)

### Q: Should I use rate limiting?
**A:** Use rate limiting (`--ratelimited`) when:
- You have more than 100 assets
- Running frequent syncs
- Sharing Snipe-IT instance with others
- Experiencing rate limit errors

### Q: Can I run rudder2snipe in parallel for different environments?
**A:** Yes, you can run separate instances with different configurations for different Rudder environments, as long as they target different Snipe-IT instances or don't conflict.

---

## 🔒 Security and Best Practices

### Q: How should I store API tokens securely?
**A:** Best practices:
- Use environment variables for sensitive data
- Set restrictive file permissions (600) on config files
- Use dedicated service accounts
- Rotate tokens regularly
- Don't commit tokens to version control

### Q: Should I use SSL verification?
**A:** Always use SSL verification in production. Only disable (`--do_not_verify_ssl`) for testing with self-signed certificates, and implement proper SSL certificates for production use.

### Q: What user should run rudder2snipe?
**A:** Create a dedicated service user:
```bash
sudo useradd -r -s /bin/false -d /opt/rudder2snipe rudder
```
This follows the principle of least privilege.

### Q: How do I secure the configuration file?
**A:** 
```bash
chmod 600 settings.conf
chown rudder:rudder settings.conf
```

### Q: Should I log rudder2snipe output?
**A:** Yes, logging is recommended for:
- Monitoring sync status
- Debugging issues
- Compliance and auditing
- Performance analysis

---

## 🔧 Advanced Usage

### Q: Can I customize which assets get synced?
**A:** Currently, rudder2snipe syncs all Rudder nodes. You can modify the script or use Rudder's grouping features to limit scope.

### Q: Can I sync to multiple Snipe-IT instances?
**A:** Not simultaneously with a single configuration. You'd need separate configuration files and run rudder2snipe multiple times.

### Q: How do I handle asset tags?
**A:** rudder2snipe offers several options:
- Default: `rudderid-{node_id}`
- Custom field: Set `asset_tag` in configuration
- Auto-incrementing: Use `--auto_incrementing` flag

### Q: Can I map one Rudder field to multiple Snipe-IT fields?
**A:** Not directly in the configuration. You'd need to modify the script or use Snipe-IT's custom field features.

### Q: How do I handle different machine types?
**A:** rudder2snipe automatically creates models in Snipe-IT based on Rudder's machine type. Each unique machine type becomes a separate model.

### Q: Can I exclude certain fields from syncing?
**A:** Simply don't include them in the `[api-mapping]` section. Only mapped fields are synchronized.

---

## 🔄 Integration and Automation

### Q: Can I integrate rudder2snipe with CI/CD?
**A:** Yes, rudder2snipe works well in automated environments. Use exit codes to detect success/failure in scripts.

### Q: How do I monitor rudder2snipe in production?
**A:** Monitoring strategies:
- Log analysis scripts
- Nagios/Icinga checks
- Email alerts on failures
- Dashboard integration

### Q: Can I run rudder2snipe with Docker?
**A:** Yes, you can containerize rudder2snipe. See the [Examples](Examples) page for Docker configurations.

### Q: How do I handle multiple time zones?
**A:** rudder2snipe uses the system timezone. For multi-site deployments, consider running separate instances or coordinating execution times.

---

## 📊 Data and Compliance

### Q: What data does rudder2snipe sync?
**A:** Only the data you configure in the `[api-mapping]` section. Common data includes:
- Hostname and network information
- Operating system details
- Hardware specifications
- Location and organizational data

### Q: Does rudder2snipe store any data locally?
**A:** No, rudder2snipe only transfers data between Rudder and Snipe-IT. It doesn't maintain local databases or caches.

### Q: How does rudder2snipe handle sensitive data?
**A:** rudder2snipe only transfers data you explicitly configure. Avoid mapping sensitive fields and ensure your API tokens have minimal required permissions.

### Q: Is rudder2snipe compliant with GDPR/privacy regulations?
**A:** rudder2snipe itself doesn't impose compliance requirements, but you should:
- Only map necessary data
- Ensure proper data handling in both systems
- Follow your organization's privacy policies
- Document data flows for compliance

---

## 🆘 Getting Help

### Q: Where can I get support?
**A:** Support options:
- **Documentation**: [Complete Documentation](Complete-Documentation)
- **Issues**: [GitHub Issues](https://github.com/norbertoaquino/rudder2snipe/issues)
- **Discussions**: [GitHub Discussions](https://github.com/norbertoaquino/rudder2snipe/discussions)
- **Troubleshooting**: [Troubleshooting Guide](Troubleshooting)

### Q: How do I report bugs?
**A:** Use the [GitHub Issues](https://github.com/norbertoaquino/rudder2snipe/issues) with:
- Detailed problem description
- Environment information
- Error messages
- Steps to reproduce

### Q: Can I contribute to rudder2snipe?
**A:** Yes! See the [Contributing Guide](https://github.com/norbertoaquino/rudder2snipe/blob/main/CONTRIBUTING.md) for:
- Development workflow
- Coding standards
- Testing requirements

### Q: How do I request new features?
**A:** Use [GitHub Issues](https://github.com/norbertoaquino/rudder2snipe/issues/new?template=feature_request.md) with:
- Clear feature description
- Use case explanation
- Potential implementation ideas

---

## 📚 Related Resources

- **[Installation Guide](Installation)**: Complete setup instructions
- **[Configuration Guide](Configuration)**: Detailed configuration options
- **[Usage Guide](Usage)**: Command line options and workflows
- **[Examples](Examples)**: Real-world configuration examples
- **[Troubleshooting](Troubleshooting)**: Common issues and solutions

---

*Can't find what you're looking for? Check the [Complete Documentation](Complete-Documentation) or ask in [GitHub Discussions](https://github.com/norbertoaquino/rudder2snipe/discussions).*
