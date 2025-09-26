# Usage Guide

Complete guide for using rudder2snipe command line tool and its various options.

## 🚀 Basic Usage

```bash
python3 rudder2snipe [OPTIONS]
```

## 📋 Command Line Options

### Help and Information
```bash
-h, --help              # Show help message and exit
--version               # Show version and exit
```

### Logging Options
```bash
-v, --verbose           # Enable INFO level logging
-d, --debug             # Enable DEBUG level logging (most detailed)
```

### Operation Modes
```bash
--dryrun               # Test run without making any changes
--connection_test      # Test API connectivity only
-f, --force           # Force update regardless of timestamps
```

### Network Options
```bash
--do_not_verify_ssl   # Skip SSL certificate verification
-r, --ratelimited     # Enable rate limiting (120 requests/minute)
--do_not_update_rudder # Don't sync asset tags back to Rudder
```

### Asset Tag Options
```bash
--auto_incrementing   # Use Snipe-IT auto-incrementing asset tags
```

### User Management Options
```bash
-u, --users           # Check out assets to users if not deployed
-ui, --users_inverse  # Check out assets to users if already deployed
-uf, --users_force    # Force check out assets to users regardless
-uns, --users_no_search # Don't search for users if fields don't match
```

## 💡 Common Usage Examples

### Initial Setup and Testing

#### 1. Test API Connectivity
```bash
python3 rudder2snipe --connection_test
```
Tests connection to both Rudder and Snipe-IT APIs without making changes.

#### 2. Dry Run (Recommended First Step)
```bash
python3 rudder2snipe --dryrun --verbose
```
Simulates the sync process and shows what would be done without making actual changes.

#### 3. Debug Dry Run
```bash
python3 rudder2snipe --dryrun --debug
```
Provides detailed debugging information during dry run.

### Regular Operations

#### 4. Standard Sync
```bash
python3 rudder2snipe --verbose
```
Performs normal synchronization with informational logging.

#### 5. Rate-Limited Sync (Large Environments)
```bash
python3 rudder2snipe --ratelimited --verbose
```
Adds delays between API calls to respect rate limits (recommended for large deployments).

#### 6. Force Update All Assets
```bash
python3 rudder2snipe --force --verbose
```
Updates all assets regardless of timestamps (use sparingly).

### User Management

#### 7. Sync with User Assignment
```bash
python3 rudder2snipe --users --verbose
```
Assigns assets to users if they're not already deployed.

#### 8. Force User Assignment
```bash
python3 rudder2snipe --users_force --verbose
```
Forces assignment of assets to users regardless of current status.

#### 9. Inverse User Assignment
```bash
python3 rudder2snipe --users_inverse --verbose
```
Assigns assets to users only if they're already deployed.

### Advanced Usage

#### 10. Skip SSL Verification (Temporary)
```bash
python3 rudder2snipe --do_not_verify_ssl --verbose
```
Bypasses SSL certificate verification (not recommended for production).

#### 11. Auto-Incrementing Asset Tags
```bash
python3 rudder2snipe --auto_incrementing --verbose
```
Uses Snipe-IT's auto-incrementing feature for asset tags.

#### 12. One-Way Sync (No Rudder Updates)
```bash
python3 rudder2snipe --do_not_update_rudder --verbose
```
Prevents updating asset tags in Rudder from Snipe-IT.

## 📊 Output and Logging

### Log Levels

#### WARNING (Default)
- Shows only errors and warnings
- Minimal output
- Best for automated scripts

#### INFO (--verbose)
```bash
python3 rudder2snipe --verbose
```
- Shows operation progress
- Asset creation/update information
- API call summaries
- Recommended for manual execution

#### DEBUG (--debug)
```bash
python3 rudder2snipe --debug
```
- Detailed API request/response information
- Field mapping details
- Troubleshooting information
- Use for problem diagnosis

### Sample Output

#### Connection Test
```
$ python3 rudder2snipe --connection_test
INFO:root:SSL Verification is set to: True
INFO:root:Running tests to see if hosts are up.
INFO:root:We were able to get a good response from your Snipe-IT instance.
INFO:root:We were able to get a good response from your Rudder instance.
INFO:root:Setting the Rudder API headers.
INFO:root:Finished running our tests.
Connection Test: Complete.
```

#### Dry Run
```
$ python3 rudder2snipe --dryrun --verbose
INFO:root:Starting rudder2snipe with a dry run where no assets will be updated.
INFO:root:Getting a list of computer models that snipe knows about.
INFO:root:Our list of models has 15 entries.
INFO:root:Getting list of nodes from Rudder.
INFO:root:Received a list of Rudder nodes that had 45 entries.
INFO:root:Processing entry 1 out of 45 - NodeID: node1 - NAME: server01.example.com
INFO:root:Creating a new asset in snipe for Rudder ID node1 - server01.example.com
Dry run: Would have created asset with data: {'asset_tag': 'rudderid-node1', 'model_id': 5, 'name': 'server01.example.com', 'status_id': 2, 'serial': 'ABC123456'}
```

#### Normal Operation
```
$ python3 rudder2snipe --verbose
INFO:root:Getting a list of computer models that snipe knows about.
INFO:root:Our list of models has 15 entries.
INFO:root:Processing entry 1 out of 45 - NodeID: node1 - NAME: server01.example.com
INFO:root:Creating a new asset in snipe for Rudder ID node1 - server01.example.com
INFO:root:Successfully created asset ID 1234 for server01.example.com
INFO:root:Asset creation successful. Snipe ID: 1234
```

## 🔄 Operational Workflows

### Initial Deployment Workflow

1. **Configuration Setup**
```bash
cp settings-rudder.conf.example settings.conf
# Edit settings.conf with your credentials
```

2. **Connectivity Testing**
```bash
python3 rudder2snipe --connection_test
```

3. **Configuration Validation**
```bash
python3 rudder2snipe --dryrun --debug
```

4. **Small Test Run**
```bash
# Limit to a few assets for initial testing
python3 rudder2snipe --dryrun --verbose | head -50
```

5. **First Live Sync**
```bash
python3 rudder2snipe --verbose
```

6. **Verification**
- Check Snipe-IT for created assets
- Verify field mappings are correct
- Confirm asset tags are synchronized

### Production Workflow

#### Daily Automated Sync
```bash
# Cron job example
0 8 * * * /opt/rudder2snipe/.venv/bin/python /opt/rudder2snipe/rudder2snipe --ratelimited --verbose >> /var/log/rudder2snipe.log 2>&1
```

#### Weekly Full Sync
```bash
# Force update all assets weekly
0 2 * * 0 /opt/rudder2snipe/.venv/bin/python /opt/rudder2snipe/rudder2snipe --force --ratelimited --verbose >> /var/log/rudder2snipe-weekly.log 2>&1
```

#### Monthly User Sync
```bash
# Reassign users monthly
0 3 1 * * /opt/rudder2snipe/.venv/bin/python /opt/rudder2snipe/rudder2snipe --users_force --ratelimited --verbose >> /var/log/rudder2snipe-users.log 2>&1
```

## 🕐 Timing and Performance

### Rate Limiting

When using `--ratelimited`, the tool:
- Adds 0.5 second delay between API calls
- Respects Snipe-IT's 120 requests/minute limit
- Automatically handles rate limit responses
- Recommended for large environments (>100 assets)

#### Performance Comparison
| Environment Size | Without Rate Limiting | With Rate Limiting |
|------------------|----------------------|-------------------|
| 50 assets | 2-3 minutes | 4-5 minutes |
| 200 assets | 8-10 minutes | 15-20 minutes |
| 500 assets | 20-25 minutes | 35-45 minutes |
| 1000+ assets | May hit rate limits | 60-90 minutes |

### Timestamp Checking

By default, rudder2snipe only updates assets when:
- Rudder has newer timestamp than Snipe-IT
- Asset doesn't exist in Snipe-IT
- Using `--force` flag

This prevents unnecessary API calls and reduces sync time.

## 📝 Logging and Monitoring

### Log File Management

#### Redirect to File
```bash
python3 rudder2snipe --verbose > /var/log/rudder2snipe.log 2>&1
```

#### Append to Log
```bash
python3 rudder2snipe --verbose >> /var/log/rudder2snipe.log 2>&1
```

#### Separate Error Log
```bash
python3 rudder2snipe --verbose > /var/log/rudder2snipe.log 2> /var/log/rudder2snipe-error.log
```

### Log Rotation
```bash
# /etc/logrotate.d/rudder2snipe
/var/log/rudder2snipe*.log {
    daily
    missingok
    rotate 30
    compress
    delaycompress
    notifempty
    create 644 rudder rudder
}
```

### Monitoring Scripts

#### Success Monitoring
```bash
#!/bin/bash
# check-rudder2snipe.sh
LOGFILE="/var/log/rudder2snipe.log"
ERRORS=$(grep -i error "$LOGFILE" | tail -5)

if [ -n "$ERRORS" ]; then
    echo "rudder2snipe errors found:"
    echo "$ERRORS"
    exit 1
else
    echo "rudder2snipe completed successfully"
    exit 0
fi
```

#### Nagios/Icinga Check
```bash
#!/bin/bash
# check_rudder2snipe_nagios.sh
LOGFILE="/var/log/rudder2snipe.log"
HOURS_AGO=25  # Check if sync ran in last 25 hours

LAST_RUN=$(stat -f %m "$LOGFILE" 2>/dev/null || stat -c %Y "$LOGFILE" 2>/dev/null)
CURRENT_TIME=$(date +%s)
HOURS_SINCE=$((($CURRENT_TIME - $LAST_RUN) / 3600))

if [ $HOURS_SINCE -gt $HOURS_AGO ]; then
    echo "CRITICAL: rudder2snipe last run $HOURS_SINCE hours ago"
    exit 2
fi

if grep -q "error\|ERROR\|failed\|FAILED" "$LOGFILE"; then
    echo "WARNING: rudder2snipe errors detected"
    exit 1
fi

echo "OK: rudder2snipe running normally"
exit 0
```

## 🔧 Exit Codes

| Exit Code | Meaning | Description |
|-----------|---------|-------------|
| 0 | Success | Operation completed successfully |
| 1 | General Error | Configuration or runtime error |
| 2 | Connection Error | Cannot connect to APIs |
| 3 | Authentication Error | Invalid credentials |
| 4 | Configuration Error | Invalid configuration file |

### Error Handling in Scripts

```bash
#!/bin/bash
python3 rudder2snipe --verbose
EXIT_CODE=$?

case $EXIT_CODE in
    0)
        echo "Sync completed successfully"
        ;;
    1)
        echo "General error occurred"
        exit 1
        ;;
    2)
        echo "Connection error - check network/URLs"
        exit 1
        ;;
    3)
        echo "Authentication error - check API keys"
        exit 1
        ;;
    4)
        echo "Configuration error - check settings.conf"
        exit 1
        ;;
    *)
        echo "Unknown error code: $EXIT_CODE"
        exit 1
        ;;
esac
```

## 🔄 Integration Examples

### Jenkins Pipeline
```groovy
pipeline {
    agent any
    stages {
        stage('Sync Assets') {
            steps {
                script {
                    sh '''
                    cd /opt/rudder2snipe
                    source .venv/bin/activate
                    python3 rudder2snipe --ratelimited --verbose
                    '''
                }
            }
        }
    }
    post {
        failure {
            emailext (
                subject: "rudder2snipe sync failed",
                body: "Asset sync failed. Check logs.",
                to: "admin@company.com"
            )
        }
    }
}
```

### Ansible Playbook
```yaml
---
- name: Run rudder2snipe sync
  hosts: management_server
  tasks:
    - name: Execute rudder2snipe
      command: >
        /opt/rudder2snipe/.venv/bin/python
        /opt/rudder2snipe/rudder2snipe
        --ratelimited --verbose
      register: sync_result
      
    - name: Check sync result
      fail:
        msg: "rudder2snipe sync failed"
      when: sync_result.rc != 0
```

---

Next: [Examples](Examples)
