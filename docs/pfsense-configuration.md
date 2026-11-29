# pfSense Firewall & Network Configuration

This guide details configuring pfSense interfaces, DHCP static mappings, and inter-segment firewall filtering rules to ensure least-privilege communication between lab endpoints and the Wazuh SIEM server.

---

## 1. DHCP Static Mapping for the Wazuh Server

Instead of hardcoding a static IP inside Ubuntu, configure a DHCP reservation on pfSense. This keeps addressing centralized and consistent across lab rebuilds.

### 1.1 Obtain the VM MAC Address
From VirtualBox:
- Select **Ubuntu Sec** VM → **Settings** → **Network** → **Adapter** → **Advanced** → **MAC Address**.
- Or execute inside the VM:
  ```bash
  ip link show
  ```

### 1.2 Enable DHCP on the SECURITY Interface
1. In pfSense, navigate to **Services** → **DHCP Server** → **SECURITY**.
2. Check **Enable DHCP server on SECURITY interface**.
3. Set the dynamic address pool:
   - **Range from:** `10.30.30.100`
   - **Range to:** `10.30.30.200`
   *(Addresses `10.30.30.1`–`10.30.30.99` remain unassigned for static reservations; `10.30.30.1` is the gateway and `10.30.30.10` is reserved for Wazuh).*
4. Click **Save**.

### 1.3 Add the Static DHCP Mapping
1. Under **DHCP Static Mappings for this Interface**, click **Add**.
2. Configure the mapping parameters:
   - **MAC Address:** `<Wazuh VM MAC Address>` (e.g., `08:00:27:...`)
   - **IP Address:** `10.30.30.10`
   - **Hostname:** `wazuh-server`
   - **Description:** `Wazuh SIEM server`
3. Click **Save** and then **Apply Changes**.

---

## 2. Firewall Rules (Least-Privilege Isolation)

pfSense processes firewall rules **top-to-bottom, first match wins**. By default, all traffic between isolated segments is blocked. Pass rules must be positioned strictly above block rules.

### 2.1 CYBER Segment Rules (`10.10.10.0/24`)

| Order | Action | Protocol | Source | Destination | Port | Purpose / Notes |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1** | ✅ **Pass** | TCP/UDP | CYBER net | CYBER address | `53` | DNS resolution via pfSense Unbound resolver |
| **2** | ⏸ *Disabled* | Any | CYBER net | `!RFC1918` | Any | Temporary outbound internet for apt package updates |
| **3** | ✅ **Pass** | UDP | CYBER net | `10.30.30.10` | `514` | Ingest syslog into Wazuh |
| **4** | ✅ **Pass** | TCP | CYBER net | `10.30.30.10` | `1514:1515` | Wazuh agent registration (1515) & event streaming (1514) |
| **5** | ⏸ *Disabled* | TCP | CYBER net | `10.30.30.10` | `5044` | Beats/Logstash log shipping (keep disabled if not using Beats) |
| **6** | ⏸ *Disabled* | Any | CYBER net | AD subnets | Any | Lateral pivot drill rule (enable only during red-team exercises) |
| **7** | ❌ **Block** | Any | CYBER net | MGMT subnets | Any | Prevent target compromise from reaching administrative plane |
| **8** | ❌ **Block** | Any | CYBER net | MALWARE subnets | Any | Isolate targets from detonating malware samples |
| **9** | ❌ **Block** | Any | CYBER net | SECURITY subnets | Any | Catch-all block preventing unauthorized access to the SIEM segment |

> [!IMPORTANT]
> The pass rules for Wazuh (Rules 3, 4, 5) must sit directly **above** the block rule for SECURITY (Rule 9). This enables endpoints to send telemetry to Wazuh without accessing the underlying management plane or host services.

---

### 2.2 SECURITY Segment Rules (`10.30.30.0/24`)

| Order | Action | Protocol | Source | Destination | Port | Purpose / Notes |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1** | ✅ **Pass** | TCP/UDP | SECURITY net | SECURITY address | `53` | Local DNS resolution |
| **2** | ✅ **Pass** | TCP/UDP | `10.30.30.10` | `Internal_Lab_Subnets` | `SIEM_Scoped_ports` | Active vulnerability scans & agent health polling |
| **3** | ✅ **Pass** | TCP/UDP | `10.30.30.10` | `!RFC1918_Networks` | `80, 443` | Threat intelligence feeds & vulnerability database downloads |
| **4** | ❌ **Block** | Any | SECURITY net | Any | Any | Default deny all other egress traffic |

---

### 2.3 MGMT Segment Rules (`10.0.0.0/24`)

| Order | Action | Protocol | Source | Destination | Port | Purpose / Notes |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1** | ✅ **Pass** | Any | MGMT net | Any | Any | Administrative plane (Default anti-lockout & full routing) |

---

### 2.4 HOST_MGMT Segment Rules (`192.168.56.0/24`)

| Order | Action | Protocol | Source | Destination | Port | Purpose / Notes |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1** | ✅ **Pass** | Any | `192.168.56.1` (Kali) | Any | Any | Full admin access from physical Kali host to all subnets & Wazuh Web UI |

---

### 2.5 AD Lab & Malware Segment Policies

- **AD Lab (`10.20.20.0/24`)**: Mirrors the CYBER segment rule template. Pass `TCP 1514-1515` to `10.30.30.10`, pass `UDP 514`, and place a drop rule to MGMT, MALWARE, and the rest of SECURITY.
- **Malware (`10.40.40.0/24`)**: Fully isolated sandbox. Egress to the SIEM should remain disabled until intentionally conducting monitored detonation drills.

---

## 3. Verifying Connectivity from Endpoints

From any target VM in the Cyber range or AD lab:

```bash
# Test TCP agent communication port
nc -zv 10.30.30.10 1514

# Test agent registration port
nc -zv 10.30.30.10 1515

# Confirm that unauthorized ports remain blocked
nc -zv -w 2 10.30.30.10 22
# Result should time out or be rejected by pfSense
```
