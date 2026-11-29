# Operations, Troubleshooting & Command Reference

This document provides administrative commands, log file locations, service troubleshooting steps, and operational guidelines for running the Wazuh homelab environment.

---

## 1. Quick Service Operations

### Wazuh Server (All-in-One)
```bash
# Check status of core components
sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard filebeat

# Restart Wazuh Manager
sudo systemctl restart wazuh-manager

# Comprehensive Wazuh control tool
sudo /var/ossec/bin/wazuh-control status

# List registered and active agents
sudo /var/ossec/bin/agent_control -l
```

### Wazuh Linux Agent
```bash
# Restart Wazuh Agent
sudo systemctl restart wazuh-agent

# Check agent status
sudo systemctl status wazuh-agent
```

### Wazuh Windows Agent
```powershell
# Restart agent service
Restart-Service -Name wazuh

# Query service status
Get-Service -Name wazuh
```

---

## 2. Key Log and Configuration Paths

| Component / Path | Description |
| :--- | :--- |
| `/var/ossec/etc/ossec.conf` | Primary Wazuh Manager / Agent configuration file |
| `/var/ossec/etc/rules/local_rules.xml` | Custom detection rules (IDs `100000`–`120000`) |
| `/var/ossec/etc/decoders/local_decoder.xml` | Custom log decoders |
| `/var/ossec/logs/ossec.log` | Manager internal runtime and daemon log |
| `/var/ossec/logs/alerts/alerts.json` | Live indexed security alerts in JSON format |
| `/var/ossec/logs/active-responses.log` | Manager/Agent active response action history |
| `/var/log/wazuh-indexer/` | OpenSearch/Indexer cluster and search logs |
| `/var/log/filebeat/` | Filebeat shipping logs |
| `/usr/share/wazuh-dashboard/data/` | Wazuh Dashboard configuration & plugins |

---

## 3. Troubleshooting Matrix

| Problem | Potential Root Cause | Corrective Action |
| :--- | :--- | :--- |
| **Dashboard unreachable from Kali** | pfSense filtering or IP routing issue | Verify `HOST_MGMT` rule passes `192.168.56.1` to `10.30.30.10`. Verify VM received `10.30.30.10`. Test with `curl -k https://10.30.30.10:443`. |
| **VM receives unexpected dynamic IP** | MAC address mismatch in pfSense DHCP reservation, or Netplan static override | Verify VM MAC in VirtualBox matches pfSense static mapping. Verify `/etc/netplan/` has `dhcp4: true` and execute `sudo networkctl renew enp0s3`. |
| **Agent Disconnected or cannot enroll** | pfSense blocking agent communication or wrong rule order | Pass rule (`TCP 1514-1515`) must be above the SECURITY block rule. Verify socket from agent: `nc -zv 10.30.30.10 1514`. |
| **Agent is Active but no events in Dashboard** | Filebeat stopped or cannot connect to Indexer | Check status: `sudo systemctl status filebeat`. Test connection: `sudo filebeat test output`. |
| **Indexer fails to start or crashes (OOM)** | Low system memory on the 4 GB VM | Check logs in `/var/log/wazuh-indexer/`. Ensure JVM heap does not exceed 50% RAM (`/etc/wazuh-indexer/jvm.options`). Increase VM RAM in VirtualBox. |
| **`apt update` fails on Ubuntu 24.10** | Interim Ubuntu release reached End-of-Life | Update `/etc/apt/sources.list` to use `old-releases.ubuntu.com`, or migrate to an LTS release (Ubuntu 22.04 / 24.04). |
| **Vulnerability detection database empty** | No outbound internet access from Security segment | Ensure pfSense allows outbound HTTPS from `10.30.30.10` to `!RFC1918` on ports 80/443. Check `/var/ossec/logs/ossec.log` for feed sync errors. |
| **Custom rule not firing** | Decoder mismatch or rule syntax errors | Test test logs against rules using `sudo /var/ossec/bin/wazuh-logtest`. Inspect `/var/ossec/logs/ossec.log`. |

---

## 4. Testing Rules with `wazuh-logtest`

To safely evaluate new log formats and custom rules without restarting services:

```bash
sudo /var/ossec/bin/wazuh-logtest
```
Example interactive run:
```text
Type one log per line

Dec 10 14:00:00 range-box sshd[2841]: Failed password for invalid user admin from 192.168.100.10 port 55122 ssh2

**Phase 1: Completed pre-decoding.
       full event: 'Dec 10 14:00:00 range-box sshd[2841]: Failed password for invalid user admin from 192.168.100.10 port 55122 ssh2'
       timestamp: 'Dec 10 14:00:00'
       hostname: 'range-box'
       program_name: 'sshd'

**Phase 2: Completed decoding.
       name: 'sshd'
       parent: 'sshd'
       dstuser: 'admin'
       srcip: '192.168.100.10'

**Phase 3: Completed filtering (rules).
       id: '5716'
       level: '5'
       description: 'sshd: authentication failed.'
       groups: '['syslog', 'sshd', 'authentication_failed']'
```
