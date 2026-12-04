# Wazuh Server Installation & Initialization

This guide covers preparing the Ubuntu Virtual Machine, configuring networking, and executing the Wazuh All-in-One unattended installation.

---

## 1. Virtual Machine Hardware Specifications

The Wazuh Server runs as a dedicated VM inside VirtualBox, attached to the internal `Security` network segment.

![Wazuh VirtualBox VM Specifications](images/wazuh-vm-specs.png)

| Setting | Value / Configuration | Notes |
| :--- | :--- | :--- |
| **VM Name** | `Ubuntu Sec` | VirtualBox VM label |
| **VM Group** | `Security` | Logical grouping in VirtualBox |
| **OS** | Ubuntu 24.10 (Oracular Oriole), 64-bit | *See OS sizing & support notes below* |
| **vCPU** | 2 Processors | Minimum for testing; 4 vCPU recommended for high throughput |
| **Base Memory** | 4096 MB (4 GB) | Minimum functional size; 8 GB recommended for production |
| **Storage** | 50.00 GB (VDI, SATA Controller) | Stores OS, Wazuh Manager logs, and Elasticsearch/OpenSearch indices |
| **Acceleration** | Nested Paging, KVM Paravirtualization | Standard hardware virtualization options |
| **Network Adapter** | Internal Network (`Security`) | Assigned to `10.30.30.0/24` behind pfSense |

> [!TIP]
> **Sizing Recommendations**: Wazuh officially recommends **4 vCPU / 8 GB RAM** for an all-in-one setup. A 2 vCPU / 4 GB VM is sufficient for a lab with a few endpoints, but dashboard queries may feel sluggish under heavy indexing. Increase RAM first if indexing bottlenecks occur.
>
> **OS Lifecycle Note**: Ubuntu 24.10 is an interim release. For persistent setups, Ubuntu 22.04 LTS or 24.04 LTS provides long-term stability and upstream package repository availability.

---

## 2. VM Network Configuration (Netplan)

Ensure the VM uses DHCP to receive the static lease (`10.30.30.10`) provisioned in pfSense:

```bash
# Update netplan configuration
sudo nano /etc/netplan/50-cloud-init.yaml
```

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
```

Apply the network configuration:
```bash
sudo netplan apply
sudo networkctl renew enp0s3
ip a show enp0s3
```

Verify reachability to the pfSense Security gateway:
```bash
ping -c 3 10.30.30.1
```

---

## 3. Host Preparation

Update system packages and install required extraction utilities:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install curl tar unzip -y
sudo hostnamectl set-hostname wazuh-server
```

---

## 4. Wazuh All-in-One Automated Installation

Wazuh provides a single-command automated installer (`wazuh-install.sh`) that installs:
- Wazuh Indexer
- Wazuh Server / Manager
- Filebeat
- Wazuh Dashboard

Execute the installer:

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

![Wazuh All-in-One Installation Execution](images/wazuh-installation-summary.png)

During execution, the installer will:
1. Validate minimum hardware requirements.
2. Install the Wazuh APT repository and GPG keys.
3. Generate root, indexer, filebeat, and dashboard TLS certificates.
4. Package security credentials into `wazuh-install-files.tar`.
5. Install and initialize `wazuh-indexer` service.
6. Install and configure `wazuh-manager` service.
7. Configure and start `filebeat`.
8. Install and initialize `wazuh-dashboard`.

### 4.1 Retrieving Web Credentials
Upon completion, the installer prints the admin user summary:

```text
INFO: --- Summary ---
INFO: You can access the web interface https://<wazuh-dashboard-ip>:443
User: admin
Password: <ADMIN_PASSWORD>
INFO: Installation finished.
```

To view or restore passwords at any time:
```bash
sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
```

### 4.2 Changing the Admin Password
To rotate or update the `admin` user password (or other Wazuh internal users) using the Wazuh passwords tool:

```bash
sudo /usr/share/wazuh-indexer/plugins/opensearch-security/tools/wazuh-passwords-tool.sh -u admin -p 'NewStrongPassword'
```

> [!NOTE]
> If the tool path differs on your version, check the Wazuh documentation for "change the password of Wazuh users".

> [!CAUTION]
> Never commit `wazuh-install-files.tar`, `wazuh-passwords.txt`, or real passwords to any Git repository.

---

## 5. Enable Syslog Ingestion on Manager

If you plan to ingest network syslogs from pfSense or non-agent devices, configure the remote syslog listener in `/var/ossec/etc/ossec.conf`:

```xml
<ossec_config>
  <remote>
    <connection>syslog</connection>
    <port>514</port>
    <protocol>udp</protocol>
    <allowed-ips>10.10.10.0/24</allowed-ips>
    <local_ip>10.30.30.10</local_ip>
  </remote>
</ossec_config>
```

Restart the Wazuh Manager to apply the configuration:
```bash
sudo systemctl restart wazuh-manager
```

---

## 6. Accessing the Wazuh Dashboard

From your administrative machine (Physical Kali Host on `HOST_MGMT`, `192.168.56.1`):

1. Open a browser and navigate to:
   ```url
   https://10.30.30.10
   ```
2. Accept the self-signed TLS security warning.
3. Enter credentials:
   - **Username:** `admin`
   - **Password:** `<Extracted admin password>`

![Wazuh Dashboard Authentication Page](images/wazuh-dashboard-login.png)

Once authenticated, the main dashboard provides complete visibility over system status, active agents, compliance modules, and threat hunting feeds.

![Wazuh Security Operations Dashboard](images/wazuh-dashboard-home.png)
