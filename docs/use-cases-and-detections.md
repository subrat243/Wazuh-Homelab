# Security Use Cases & Detection Engineering

This document provides detection scenarios, attack simulations, file integrity configurations, and active response policies for testing the Wazuh homelab environment.

---

## Use Case 1: File Integrity Monitoring (FIM)

File Integrity Monitoring monitors critical directories for file additions, modifications, and deletions using real-time hashing and filesystem notifications.

### 1.1 Configure Target Directory on Agent
In `/var/ossec/etc/ossec.conf` on the target Linux agent, locate the `<syscheck>` section and define:

```xml
<syscheck>
  <directories check_all="yes" realtime="yes">/root/important</directories>
</syscheck>
```

Restart the agent:
```bash
sudo systemctl restart wazuh-agent
```

### 1.2 Simulation on the Endpoint
```bash
sudo mkdir -p /root/important
echo "baseline-secret" | sudo tee /root/important/secret.txt
echo "tampered-content" | sudo tee -a /root/important/secret.txt
sudo rm /root/important/secret.txt
```

### 1.3 Expected Detection Rules
- **Rule 554**: File added to the system (`/root/important/secret.txt`).
- **Rule 550**: Integrity checksum changed for file.
- **Rule 553**: File deleted.

---

## Use Case 2: SSH Brute Force Detection

Simulate an automated SSH brute force attack against a Cyber range target from the physical Kali machine.

### 2.1 Attack Simulation (from Kali)
```bash
hydra -l root -P /usr/share/wordlists/rockyou.txt ssh://10.10.10.x -t 4
```

### 2.2 Expected Detections
- **Rule 5710 / 5716**: SSH authentication failure.
- **Rule 5763**: SSH brute force attempt (multiple authentication failures within short time window).

Monitor events live on the Wazuh server:
```bash
sudo tail -f /var/ossec/logs/alerts/alerts.json | grep -i "5763"
```

---

## Use Case 3: Automated Active Response (Auto-Block Attacker)

Configure the Wazuh Manager to automatically issue an iptables/firewall block on the target agent when brute force is detected.

### 3.1 Manager Active Response Policy
On the Wazuh Manager (`/var/ossec/etc/ossec.conf`), append:

```xml
<active-response>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>5763</rules_id>
  <timeout>180</timeout>
</active-response>
```

Restart the manager:
```bash
sudo systemctl restart wazuh-manager
```

### 3.2 Verification
On the target machine, observe active response execution:
```bash
sudo tail -f /var/ossec/logs/active-responses.log
sudo iptables -L -n
```
The attacking IP will be temporarily blocked for 180 seconds.

---

## Use Case 4: Vulnerability Detection & Management

Ensure the vulnerability detection module is enabled in `/var/ossec/etc/ossec.conf` on the Wazuh Manager:

```xml
<vulnerability-detection>
  <enabled>yes</enabled>
  <index-status>yes</index-status>
  <feed-update-interval>60m</feed-update-interval>
</vulnerability-detection>
```

> [!NOTE]
> The Wazuh Manager requires outbound HTTPS access (`443/TCP`) to download CVE databases from the central Wazuh Cyber Threat Intelligence feed. Verify that pfSense permits outbound HTTPS from `10.30.30.10`.

---

## Use Case 5: Security Configuration Assessment (SCA)

Wazuh automatically audits agents against CIS (Center for Internet Security) benchmarks.
- In the Wazuh Dashboard, browse to **Endpoint Security** → **Configuration Assessment**.
- View passing, failed, and non-applicable CIS baseline controls per enrolled agent.

---

## Use Case 6: Windows & Active Directory Monitoring

Monitor Domain Controllers and member servers for malicious activity using Windows Event logs and Sysmon telemetry.

### Targeted Windows Event IDs
| Event ID | Provider | Description | Threat Scenario |
| :---: | :--- | :--- | :--- |
| **4625** | Security | An account failed to log on | Password spraying / Brute force |
| **4720** | Security | A user account was created | Persistence / Backdoor account |
| **4728 / 4732** | Security | A member was added to a privileged group | Privilege escalation |
| **1** | Sysmon | Process Creation (CommandLine & ParentImage) | LOLBAS, execution of malicious binaries |
| **3** | Sysmon | Network connection detected | C2 callback, lateral SMB scanning |

---

## Use Case 7: Custom Detection Rules

Create custom organization-specific rules in `/var/ossec/etc/rules/local_rules.xml` on the Wazuh server:

```xml
<group name="local,custom,">
  <rule id="100001" level="10">
    <if_sid>5716</if_sid>
    <match>Failed password for invalid user</match>
    <description>Custom: Failed login attempt for non-existent/invalid user account</description>
  </rule>
</group>
```

Validate and test the rule using `wazuh-logtest`:
```bash
sudo /var/ossec/bin/wazuh-logtest
```
Paste a sample log line:
```text
Dec 10 01:20:00 server sshd[1234]: Failed password for invalid user hacker from 192.168.100.10 port 45678 ssh2
```
Verify the rule matches rule ID `100001` with level 10, then restart the manager:
```bash
sudo systemctl restart wazuh-manager
```
*(Custom rule IDs should reside within `100000`–`120000`).*
