# 🛡️ Homelab: Wazuh SIEM/XDR in a Segmented Security Network

[![Status](https://img.shields.io/badge/status-in%20progress-yellow)](#-implementation-roadmap)
[![Wazuh](https://img.shields.io/badge/Wazuh-4.14-blue)](https://documentation.wazuh.com/current/)
[![Hypervisor](https://img.shields.io/badge/VirtualBox-Kali%20host-lightgrey)](https://www.virtualbox.org/)
[![Firewall](https://img.shields.io/badge/pfSense-routing-orange)](https://www.pfsense.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

An enterprise-style cybersecurity homelab deploying **Wazuh** (open-source SIEM + XDR) in an isolated, firewall-segmented virtual network behind **pfSense** on a Kali Linux VirtualBox host. 

This repository documents the architecture, least-privilege network policies, server provisioning, agent enrollment across diverse OS environments, and detection engineering use cases.

---

## 📑 Documentation Structure

The lab documentation is organized into focused, modular guides:

| Document | Focus & Key Contents |
| :--- | :--- |
| 🏗️ [**Lab Architecture & Network Topology**](docs/architecture.md) | Subnet allocations, routing model, access planes, and port mapping |
| 🛡️ [**pfSense Firewall & Network Setup**](docs/pfsense-configuration.md) | DHCP static reservation, inter-segment isolation, and firewall rules |
| ⚙️ [**Wazuh Server Installation & Init**](docs/wazuh-installation.md) | VM hardware sizing, unattended installation, credentials, and web access |
| 💻 [**Wazuh Agent Deployment Guide**](docs/agent-deployment.md) | Linux & Windows agent enrollment, Sysmon integration, and status validation |
| 🔬 [**Security Use Cases & Detections**](docs/use-cases-and-detections.md) | FIM, SSH brute force, Active Response auto-blocking, CIS SCA, Sysmon, and custom rules |
| 🧰 [**Operations & Troubleshooting**](docs/troubleshooting.md) | Management commands, log paths, debugging matrix, and `wazuh-logtest` |

---

## 🎯 Lab Objectives

- **Segmented SIEM Deployment**: Deploy a dedicated Wazuh All-in-One server (manager, indexer, and dashboard) in an isolated Security segment (`10.30.30.0/24`).
- **Least-Privilege Network Access**: Control inter-subnet communications using pfSense rules that permit only telemetry streams (`TCP 1514-1515`, `UDP 514`) while blocking lateral movement.
- **Cross-Platform Endpoint Telemetry**: Ingest security events from Linux targets (Cyber range) and Windows Active Directory hosts (Sysmon & Event Log).
- **Adversary Emulation & Detection**: Simulate attacks (brute force, file tampering, lateral probing) from Kali and observe real-time detections and active responses.

---

## 🗺️ Implementation Roadmap

- [x] **Phase 1: Security Segment Infrastructure**
  - [x] Provision Ubuntu VM with hardware acceleration on `Security` internal network
  - [x] Configure pfSense DHCP static mapping (`10.30.30.10`)
  - [x] Configure pfSense firewall rules for host management and segment isolation
- [x] **Phase 2: Wazuh Core Server Deployment**
  - [x] Run unattended all-in-one installation (`wazuh-install.sh`)
  - [x] Validate indexer, manager, dashboard, and filebeat services
  - [x] Access web dashboard over HTTPS from Kali management plane
  - [x] Enable remote syslog receiver (`514/UDP`)
- [ ] **Phase 3: Endpoint Agent Rollout**
  - [ ] Deploy Wazuh agent to Cyber range Linux targets (`10.10.10.0/24`)
  - [ ] Deploy Wazuh agent to AD Domain Controller & Windows workstations (`10.20.20.0/24`)
  - [ ] Deploy and integrate Sysmon with SwiftOnSecurity configuration
- [ ] **Phase 4: Telemetry & Ingestion Hardening**
  - [ ] Forward pfSense system and firewall filter logs to Wazuh via Syslog
  - [ ] Map detections to MITRE ATT&CK framework
- [ ] **Phase 5: Detection Engineering & Threat Hunting**
  - [ ] Implement File Integrity Monitoring (FIM) for sensitive paths
  - [ ] Deploy automated Active Response (temporary IP drop on brute force)
  - [ ] Author custom XML rules and test via `wazuh-logtest`
  - [ ] Conduct Kerberoasting and credential access simulations
- [ ] **Phase 6: Advanced Capabilities**
  - [ ] Integrate Suricata / Zeek for deep packet inspection and network security monitoring
  - [ ] Configure malware sandbox analysis pipeline in the Malware segment (`10.40.40.0/24`)
  - [ ] Implement automated alert forwarding (Email / Discord / Slack webhook)

---

## ⚡ Quick Start / Core Workflow

1. **Review Architecture**: Familiarize yourself with the subnet layout in [Architecture Documentation](docs/architecture.md).
2. **Setup pfSense**: Configure the static lease and firewall filter rules in [pfSense Configuration](docs/pfsense-configuration.md).
3. **Deploy Wazuh**: Spin up the VM and install Wazuh following [Server Installation](docs/wazuh-installation.md).
4. **Enroll Endpoints**: Install agents using commands in [Agent Deployment](docs/agent-deployment.md).
5. **Run Exercises**: Execute the attack and detection scenarios in [Use Cases & Detections](docs/use-cases-and-detections.md).

---

## 🔗 Official References

- [Wazuh Documentation](https://documentation.wazuh.com/current/)
- [Wazuh Installation Assistant Guide](https://documentation.wazuh.com/current/quickstart.html)
- [pfSense Documentation](https://docs.netgate.com/pfsense/en/latest/)
- [MITRE ATT&CK Enterprise Matrix](https://attack.mitre.org/)
- [Microsoft Sysinternals Sysmon](https://learn.microsoft.com/sysinternals/downloads/sysmon)

---

## ⚠️ Lab Safety & Sanitization Note
This repository documents an isolated, simulated homelab environment. Never expose vulnerable endpoints to the public internet, do not commit real passwords or exported `config.xml` files, and always scrub private tokens or identifiable keys before publishing artifacts.

---

## 📄 License
This project is licensed under the [MIT License](LICENSE).
