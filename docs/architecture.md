# Lab Architecture & Network Topology

This document details the network topology, IP addressing, segmentation strategy, and routing model used for deploying Wazuh SIEM/XDR within the segmented VirtualBox homelab.

---

## 1. High-Level Network Topology

The cybersecurity homelab runs on a **Kali Linux host** using **VirtualBox**. A centralized **pfSense firewall** acts as the core gateway and router between five internal virtual networks and two host-only management networks.

![Home Lab Network Architecture](images/home_lab_network_architecture.png)

```mermaid
flowchart TD
    subgraph Host["Physical Kali Host"]
        KALI_MGMT["Host Interface (vboxnet0)<br>192.168.56.1"]
        KALI_ATTACK["Attack Interface (vboxnet1)<br>192.168.100.10"]
    end

    subgraph Firewalls["pfSense Gateway & Router"]
        PFSENSE["pfSense Firewall"]
    end

    subgraph LabSegments["Lab Segments"]
        MGMT["MGMT (10.0.0.0/24)<br>Admin Plane"]
        CYBER["Cyber Range (10.10.10.0/24)<br>DMZ / Target Systems"]
        AD["AD Lab (10.20.20.0/24)<br>Domain Controller & Endpoints"]
        SEC["Security (10.30.30.0/24)<br>Wazuh Server: 10.30.30.10"]
        MAL["Malware (10.40.40.0/24)<br>Isolated Detonation Sandboxes"]
    end

    KALI_MGMT -->|Administration| PFSENSE
    KALI_ATTACK -->|Exploitation / Drills| PFSENSE

    PFSENSE --- MGMT
    PFSENSE --- CYBER
    PFSENSE --- AD
    PFSENSE --- SEC
    PFSENSE --- MAL

    CYBER -.->|Agent (1514-1515/TCP)| SEC
    AD -.->|Agent (1514-1515/TCP)| SEC
    CYBER -.->|Syslog (514/UDP)| SEC
```

---

## 2. Segment Subnet Allocations

| Segment | Subnet | Gateway | Purpose | Isolation Policy |
| :--- | :--- | :--- | :--- | :--- |
| **MGMT** | `10.0.0.0/24` | `10.0.0.1` | Management plane | Fully isolated from targets; admin access only |
| **Cyber range** | `10.10.10.0/24` | `10.10.10.1` | DMZ & intentionally vulnerable targets | Restricted to SIEM ports; lateral access blocked |
| **AD lab** | `10.20.20.0/24` | `10.20.20.1` | Active Directory Domain Controllers & joined hosts | Restricted to SIEM ports; separated from malware & range |
| **Security** | `10.30.30.0/24` | `10.30.30.1` | Wazuh SIEM/XDR server (`10.30.30.10`) | Dedicated SIEM monitoring plane; isolated from untrusted nets |
| **Malware** | `10.40.40.0/24` | `10.40.40.1` | Isolated malware analysis & detonation sandbox | Complete quarantine; strict air-gap by default |

---

## 3. Host-Only Access Networks

| Access Network | Subnet | Host Adapter | Target IP / Host | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **HOST_MGMT** | `192.168.56.0/24` | `vboxnet0` | Kali Host (`192.168.56.1`) | Full lab management, pfSense WebGUI, and Wazuh Web Dashboard access |
| **BLACKBOX** | `192.168.100.0/24` | `vboxnet1` | Kali Host (`192.168.100.10`) | Red team / attack simulation plane into DMZ targets only |

---

## 4. Wazuh Server Architecture & Ports

The Wazuh all-in-one deployment consists of three main services running on the Security segment VM (`10.30.30.10`):

1. **Wazuh Indexer**: OpenSearch-based distributed search engine (internal API port `9200/TCP`).
2. **Wazuh Manager**: Central daemon responsible for receiving agent data, parsing decoders, executing detection rules, and active responses (ports `1514/TCP`, `1515/TCP`, `514/UDP`, `55000/TCP`).
3. **Wazuh Dashboard**: Web user interface based on OpenSearch Dashboards (port `443/TCP`).

### Key Communication Ports

| Port | Protocol | Source | Destination | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **443** | TCP | HOST_MGMT (`192.168.56.1`) | `10.30.30.10` | Wazuh Web Dashboard (HTTPS) |
| **1514** | TCP | Agent Endpoints (`CYBER`, `AD`) | `10.30.30.10` | Wazuh Agent event streaming |
| **1515** | TCP | Agent Endpoints (`CYBER`, `AD`) | `10.30.30.10` | Wazuh Agent automatic enrollment & registration |
| **514** | UDP | Network appliances (`pfSense`, targets) | `10.30.30.10` | Syslog ingestion |
| **55000** | TCP | Dashboard / Administrative CLI | `10.30.30.10` | Wazuh Server RESTful API |
| **9200** | TCP | Internal localhost | `10.30.30.10` | Wazuh Indexer REST API (Keep local) |
