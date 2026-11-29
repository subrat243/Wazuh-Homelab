# Wazuh Agent Deployment

This guide outlines deploying Wazuh agents across Linux (Debian/Ubuntu) and Windows endpoints in the segmented homelab environments (`Cyber range` and `AD lab`).

---

## 1. Prerequisites for Agent Enrollment

Before installing agents on target VMs, verify:
1. pfSense allows traffic to the Wazuh Server on ports `1514/TCP` and `1515/TCP`:
   ```bash
   nc -zv 10.30.30.10 1514
   nc -zv 10.30.30.10 1515
   ```
2. The agent machine has internet connectivity (or local packages) for initial package installation.

---

## 2. Linux Agent Deployment (Debian / Ubuntu)

Applicable to Linux targets, web servers, and vulnerable test boxes in the Cyber range (`10.10.10.0/24`):

```bash
# 1. Import Wazuh GPG repository key
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo gpg --no-default-keyring \
  --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import && \
  sudo chmod 644 /usr/share/keyrings/wazuh.gpg

# 2. Add Wazuh repository
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" \
  | sudo tee /etc/apt/sources.list.d/wazuh.list

# 3. Update repositories and install the Wazuh agent with the Manager IP
sudo apt update
sudo WAZUH_MANAGER="10.30.30.10" apt install wazuh-agent -y

# 4. Enable and start the agent service
sudo systemctl daemon-reload
sudo systemctl enable --now wazuh-agent
sudo systemctl status wazuh-agent
```

---

## 3. Windows Agent Deployment (Active Directory / Workstations)

Applicable to Domain Controllers and joined workstations in the AD Lab (`10.20.20.0/24`):

Open an elevated PowerShell window as Administrator:

```powershell
# 1. Download the Wazuh Agent MSI installer
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.x.x-1.msi -OutFile $env:tmp\wazuh-agent.msi

# 2. Silently install the agent pointing to the Wazuh Manager
msiexec.exe /i $env:tmp\wazuh-agent.msi /q WAZUH_MANAGER="10.30.30.10"

# 3. Start the agent service
NET START WazuhSvc
```

### 3.1 Enabling Windows Sysmon Telemetry (Recommended)
To capture rich telemetry for lateral movement, credential access, and process spawning:

1. Download and install [Microsoft Sysinternals Sysmon](https://learn.microsoft.com/sysinternals/downloads/sysmon) using a community configuration (e.g. SwiftOnSecurity).
2. Append the Sysmon EventChannel to `C:\Program Files (x86)\ossec-agent\ossec.conf`:
   ```xml
   <localfile>
     <location>Microsoft-Windows-Sysmon/Operational</location>
     <log_format>eventchannel</log_format>
   </localfile>
   ```
3. Restart the service:
   ```powershell
   Restart-Service -Name wazuh
   ```

---

## 4. Verification & Validation

### 4.1 On the Wazuh Server
Inspect enrolled and active agents using `agent_control`:

```bash
sudo /var/ossec/bin/agent_control -l
```

Expected output:
```text
Wazuh agent_control. List of available agents:
   ID: 000, Name: wazuh-server (server), IP: 127.0.0.1, Active/Local
   ID: 001, Name: web-target-01, IP: 10.10.10.25, Active
   ID: 002, Name: ad-dc01, IP: 10.20.20.10, Active
```

### 4.2 In the Wazuh Dashboard
Navigate to **Server Management** → **Endpoints Summary** or **Agents management**. The status badge for registered machines should read **Active**.
