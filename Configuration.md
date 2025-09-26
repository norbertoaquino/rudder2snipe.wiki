# Configuration Guide

Complete guide for configuring rudder2snipe to sync between Rudder and Snipe-IT.

## 📁 Configuration File Locations

rudder2snipe searches for `settings.conf` in the following order:
1. `/opt/rudder2snipe/settings.conf`
2. `/etc/rudder2snipe/settings.conf`
3. `./settings.conf` (current directory)

## 🚀 Quick Start Configuration

```bash
# Copy example configuration
cp settings-rudder.conf.example settings.conf

# Edit with your settings
vim settings.conf
```

## 📝 Configuration Sections

### [rudder] Section

```ini
[rudder]
url = https://your-rudder-server.domain.com
api_token = YOUR-RUDDER-API-TOKEN-HERE
```

**Required Fields:**
- `url`: Full URL to your Rudder server (without trailing slash)
- `api_token`: Rudder API token with read permissions for nodes

#### Getting Rudder API Token

1. Log into Rudder web interface
2. Go to **Administration** → **API Accounts**
3. Create new account or use existing
4. Generate token with **read** permissions
5. Note the token value

### [snipe-it] Section

```ini
[snipe-it]
url = https://your-snipe-instance.domain.com
apikey = YOUR-SNIPE-API-KEY-HERE
manufacturer_id = 2
defaultStatus = 2
computer_model_category_id = 2
```

**Required Fields:**
- `url`: Full URL to your Snipe-IT instance (without trailing slash)
- `apikey`: Snipe-IT API key with create/edit permissions
- `manufacturer_id`: Default manufacturer ID for new assets
- `defaultStatus`: Default status ID for new assets
- `computer_model_category_id`: Category ID for computer models

**Optional Fields:**
- `computer_custom_fieldset_id`: Custom fieldset for computer models
- `asset_tag`: Custom asset tag field (defaults to rudderid-{id})

#### Getting Snipe-IT IDs

##### Manufacturer ID
1. Go to Snipe-IT **Admin** → **Manufacturers**
2. Click column selector and enable **ID** checkbox
3. Note the ID of your default manufacturer

##### Status ID
1. Go to Snipe-IT **Admin** → **Status Labels**
2. Enable **ID** column
3. Note ID for "Ready to Deploy" or similar status

##### Category ID
1. Go to Snipe-IT **Admin** → **Categories**
2. Enable **ID** column
3. Note ID for your computer category

#### Getting Snipe-IT API Key

1. Log into Snipe-IT
2. Go to **Account** → **Manage API Keys**
3. Click **Create New Token**
4. Give it a name and save
5. Copy the generated token

## 🔗 API Mapping Configuration

Maps Rudder node properties to Snipe-IT asset fields.

### [api-mapping] Section

```ini
[api-mapping]
# Basic mappings
name = hostname
_snipeit_mac_address_1 = properties ipHostNumber
_snipeit_os_2 = properties osName
_snipeit_os_version_3 = properties osVersion
_snipeit_machine_type_4 = properties machineType
_snipeit_manufacturer_5 = properties manufacturer
_snipeit_memory_6 = properties memorySize
```

### Standard Snipe-IT Fields

| Snipe-IT Field | Description | Example Mapping |
|----------------|-------------|-----------------|
| `name` | Asset name | `hostname` |
| `serial` | Serial number | `properties serialNumber` |
| `model_id` | Model (auto-managed) | Based on `machineType` |

### Custom Fields

Custom fields use format `_snipeit_fieldname_id`:

#### Getting Custom Field DB Names
1. Go to Snipe-IT **Admin** → **Custom Fields**
2. Click column selector
3. Enable **DB Field** checkbox
4. Copy the DB field name (e.g., `_snipeit_ip_address_1`)

#### Common Custom Field Mappings

```ini
[api-mapping]
# Network information
_snipeit_ip_address_1 = properties ipHostNumber
_snipeit_mac_address_2 = properties macAddress
_snipeit_hostname_3 = hostname

# Operating system
_snipeit_os_name_4 = properties osName
_snipeit_os_version_5 = properties osVersion
_snipeit_os_kernel_6 = properties osKernelVersion

# Hardware details
_snipeit_cpu_model_7 = properties processorModel
_snipeit_cpu_cores_8 = properties processorCount
_snipeit_memory_size_9 = properties memorySize
_snipeit_disk_size_10 = properties diskSize

# System information
_snipeit_timezone_11 = properties timezone
_snipeit_agent_version_12 = properties agentName
_snipeit_last_seen_13 = properties inventoryDate
```

### Available Rudder Properties

| Property Path | Description | Example Value |
|---------------|-------------|---------------|
| `hostname` | Node hostname | `server01.domain.com` |
| `properties osName` | Operating system | `Ubuntu` |
| `properties osVersion` | OS version | `20.04` |
| `properties osKernelVersion` | Kernel version | `5.4.0-42-generic` |
| `properties machineType` | Hardware model | `PowerEdge R640` |
| `properties manufacturer` | Hardware manufacturer | `Dell Inc.` |
| `properties serialNumber` | Serial number | `1234567890` |
| `properties memorySize` | RAM size (MB) | `32768` |
| `properties ipHostNumber` | IP address | `192.168.1.100` |
| `properties macAddress` | MAC address | `00:11:22:33:44:55` |
| `properties processorModel` | CPU model | `Intel Xeon` |
| `properties processorCount` | CPU core count | `8` |
| `properties diskSize` | Disk size (GB) | `500` |
| `properties timezone` | System timezone | `UTC` |
| `properties agentName` | Rudder agent | `cfengine-community` |
| `properties inventoryDate` | Last inventory | `2024-01-15 10:30:00` |

## 👥 User Management Configuration

### [user-mapping] Section

```ini
[user-mapping]
rudder_api_field = properties username
```

Maps Rudder user information to Snipe-IT for automatic asset assignment.

#### Common User Mappings

```ini
# Map by username
rudder_api_field = properties username

# Map by primary user
rudder_api_field = properties primaryUser

# Map by asset owner
rudder_api_field = properties assetOwner

# Map by email
rudder_api_field = properties userEmail
```

## 🔧 Advanced Configuration

### Custom Asset Tags

Default: `rudderid-{node_id}`

```ini
[snipe-it]
# Use serial number as asset tag
asset_tag = properties serialNumber

# Use hostname as asset tag
asset_tag = hostname

# Use custom property
asset_tag = properties customAssetTag
```

### Multiple Environment Configuration

#### Development Environment
```ini
# settings-dev.conf
[rudder]
url = https://rudder-dev.lab.local
api_token = dev_token_here

[snipe-it]
url = https://snipe-dev.lab.local
apikey = dev_key_here
manufacturer_id = 1
defaultStatus = 1
computer_model_category_id = 1
```

#### Production Environment
```ini
# settings-prod.conf
[rudder]
url = https://rudder.company.com
api_token = prod_token_here

[snipe-it]
url = https://assets.company.com
apikey = prod_key_here
manufacturer_id = 2
defaultStatus = 2
computer_model_category_id = 2
```

### SSL Configuration

#### Custom CA Certificate
```bash
export REQUESTS_CA_BUNDLE=/path/to/ca-certificates.crt
python3 rudder2snipe
```

#### Skip SSL Verification (Not Recommended)
```bash
python3 rudder2snipe --do_not_verify_ssl
```

## 📋 Configuration Examples

### Example 1: Small Office

```ini
[rudder]
url = https://rudder.smalloffice.com
api_token = abc123def456

[snipe-it]
url = https://assets.smalloffice.com
apikey = xyz789uvw012
manufacturer_id = 1
defaultStatus = 2
computer_model_category_id = 1

[api-mapping]
name = hostname
_snipeit_ip_1 = properties ipHostNumber
_snipeit_os_2 = properties osName
_snipeit_memory_3 = properties memorySize
```

### Example 2: Enterprise Setup

```ini
[rudder]
url = https://rudder.enterprise.corp
api_token = enterprise_token_here

[snipe-it]
url = https://snipe.enterprise.corp
apikey = enterprise_key_here
manufacturer_id = 3
defaultStatus = 4
computer_model_category_id = 5
computer_custom_fieldset_id = 2

[api-mapping]
name = hostname
_snipeit_ip_address_1 = properties ipHostNumber
_snipeit_mac_address_2 = properties macAddress
_snipeit_os_name_3 = properties osName
_snipeit_os_version_4 = properties osVersion
_snipeit_cpu_model_5 = properties processorModel
_snipeit_memory_size_6 = properties memorySize
_snipeit_serial_number_7 = properties serialNumber
_snipeit_location_8 = properties location
_snipeit_department_9 = properties department

[user-mapping]
rudder_api_field = properties primaryUser
```

### Example 3: Managed Service Provider

```ini
# Client-specific configuration
[rudder]
url = https://rudder.client1.msp.com
api_token = client1_token

[snipe-it]
url = https://snipe.client1.msp.com
apikey = client1_key
manufacturer_id = 2
defaultStatus = 2
computer_model_category_id = 2
asset_tag = properties serialNumber

[api-mapping]
name = hostname
_snipeit_client_id_1 = properties clientId
_snipeit_contract_2 = properties contractNumber
_snipeit_ip_address_3 = properties ipHostNumber
_snipeit_os_4 = properties osName
```

## ✅ Configuration Validation

### Test Configuration
```bash
# Test API connectivity
python3 rudder2snipe --connection_test

# Validate configuration without changes
python3 rudder2snipe --dryrun --verbose

# Check specific field mapping
python3 rudder2snipe --dryrun --debug | grep "Mapping"
```

### Configuration Checklist

#### Rudder Configuration
- [ ] URL is correct (no trailing slash)
- [ ] API token has read permissions
- [ ] Network connectivity to Rudder API
- [ ] API response returns node data

#### Snipe-IT Configuration
- [ ] URL is correct (no trailing slash)
- [ ] API key has create/edit permissions
- [ ] Manufacturer ID exists in Snipe-IT
- [ ] Status ID exists in Snipe-IT
- [ ] Category ID exists in Snipe-IT
- [ ] Custom field DB names are correct

#### API Mapping
- [ ] All custom field DB names exist in Snipe-IT
- [ ] Rudder property paths are valid
- [ ] Required fields are mapped (name, serial)
- [ ] Field types are compatible

### Common Configuration Issues

#### Wrong Field Names
```bash
# Check custom field names in Snipe-IT
curl -H "Authorization: Bearer YOUR-TOKEN" \
     https://snipe.example.com/api/v1/fields
```

#### Invalid IDs
```bash
# Verify manufacturer ID
curl -H "Authorization: Bearer YOUR-TOKEN" \
     https://snipe.example.com/api/v1/manufacturers

# Verify status ID
curl -H "Authorization: Bearer YOUR-TOKEN" \
     https://snipe.example.com/api/v1/statuslabels

# Verify category ID
curl -H "Authorization: Bearer YOUR-TOKEN" \
     https://snipe.example.com/api/v1/categories
```

#### API Permission Issues
- Rudder token needs **read** permissions
- Snipe-IT token needs **create/edit** permissions for assets and models

## 🔒 Security Best Practices

### API Token Security
- Use dedicated service accounts
- Implement least-privilege access
- Rotate tokens regularly
- Store tokens securely (environment variables)

### Configuration File Security
```bash
# Set restrictive permissions
chmod 600 settings.conf
chown rudder:rudder settings.conf
```

### Environment Variables
```bash
# Use environment variables for sensitive data
export RUDDER_TOKEN="your-token-here"
export SNIPE_TOKEN="your-token-here"

# Reference in configuration
[rudder]
api_token = ${RUDDER_TOKEN}

[snipe-it]
apikey = ${SNIPE_TOKEN}
```

---

Next: [Usage Guide](Usage)
