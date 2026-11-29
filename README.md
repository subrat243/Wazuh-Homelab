# Homelab: Wazuh SIEM/XDR in a Segmented Security Network

[![Status](https://img.shields.io/badge/status-in%20progress-yellow)](#recommended-build-steps)
[![Wazuh](https://img.shields.io/badge/Wazuh-4.14-blue)](https://documentation.wazuh.com/current/)
[![Hypervisor](https://img.shields.io/badge/VirtualBox-Kali%20host-lightgrey)](https://www.virtualbox.org/)
[![Firewall](https://img.shields.io/badge/pfSense-routing-orange)](https://www.pfsense.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

An enterprise-style cybersecurity homelab deploying **Wazuh** (open-source SIEM + XDR) in an isolated, firewall-segmented virtual network behind **pfSense** on a Kali Linux VirtualBox host. 

This repository documents the architecture, least-privilege network policies, server provisioning, agent enrollment across diverse OS environments, and detection engineering use cases.

---

## Lab Objectives

- **Segmented SIEM Deployment**: Deploy a dedicated Wazuh All-in-One server (manager, indexer, and dashboard) in an isolated Security segment (`10.30.30.0/24`).
- **Least-Privilege Network Access**: Control inter-subnet communications using pfSense rules that permit only telemetry streams (`TCP 1514-1515`, `UDP 514`) while blocking lateral movement.
- **Cross-Platform Endpoint Telemetry**: Ingest security events from Linux targets (Cyber range) and Windows Active Directory hosts (Sysmon & Event Log).
- **Adversary Emulation & Detection**: Simulate attacks (brute force, file tampering, lateral probing) from Kali and observe real-time detections and active responses.

---

## Recommended Build Steps

Follow the sequence below. Each guide includes prerequisites, configuration steps, and validation checklists.

| Step | Work | Guide |
| :---: | :--- | :--- |
| **1** | Review topology, trust boundaries, segment allocations, and port mappings | [Network architecture](docs/architecture.md#1-high-level-network-topology) · [Subnet & IP plan](docs/architecture.md#2-segment-subnet-allocations) · [Ports](docs/architecture.md#4-wazuh-server-architecture--ports) |
| **2** | Set up pfSense DHCP static reservation (`10.30.30.10`) for the Wazuh server | [DHCP static mapping](docs/pfsense-configuration.md#1-dhcp-static-mapping-for-the-wazuh-server) · [Netplan DHCP](docs/wazuh-installation.md#2-vm-network-configuration-netplan) |
| **3** | Configure pfSense firewall policy for CYBER, SECURITY, and HOST_MGMT segments | [Firewall rules](docs/pfsense-configuration.md#2-firewall-rules-least-privilege-isolation) · [CYBER rules](docs/pfsense-configuration.md#21-cyber-segment-rules-101010024) · [SECURITY rules](docs/pfsense-configuration.md#22-security-segment-rules-103030024) |
| **4** | Provision the Ubuntu VM, run the unattended Wazuh install, and verify web dashboard | [VM specifications](docs/wazuh-installation.md#1-virtual-machine-hardware-specifications) · [Wazuh installation](docs/wazuh-installation.md#4-wazuh-all-in-one-automated-installation) · [Dashboard login](docs/wazuh-installation.md#6-accessing-the-wazuh-dashboard) |
| **5** | Tune Wazuh for low RAM (4 GB VM / 8 GB host) to stabilize indexer, manager, and dashboard | [Memory budget](docs/low-ram-tuning.md#1-memory-budget) · [Indexer heap tuning](docs/low-ram-tuning.md#2-wazuh-indexer-tuning) · [pfSense syslog](docs/low-ram-tuning.md#8-ingesting-pfsense-logs-via-syslog-agentless) |
| **6** | Deploy Wazuh agents to Linux targets and Windows/AD hosts with Sysmon integration | [Linux agent deployment](docs/agent-deployment.md#2-linux-agent-deployment-debian--ubuntu) · [Windows agent & Sysmon](docs/agent-deployment.md#3-windows-agent-deployment-active-directory--workstations) · [Agent validation](docs/agent-deployment.md#4-verification--validation) |
| **7** | Execute detection use cases: FIM, SSH brute force, Active Response auto-blocking, and custom rules | [File Integrity Monitoring](docs/use-cases-and-detections.md#use-case-1-file-integrity-monitoring-fim) · [Brute force simulation](docs/use-cases-and-detections.md#use-case-2-ssh-brute-force-detection) · [Active Response](docs/use-cases-and-detections.md#use-case-3-automated-active-response-auto-block-attacker) · [Custom rules](docs/use-cases-and-detections.md#use-case-7-custom-detection-rules) |
| **8** | Troubleshoot services, verify connectivity, and inspect live alert logs | [Service operations](docs/troubleshooting.md#1-quick-service-operations) · [Troubleshooting matrix](docs/troubleshooting.md#3-troubleshooting-matrix) · [Rule testing with wazuh-logtest](docs/troubleshooting.md#4-testing-rules-with-wazuh-logtest) |

---

## Documentation Index

| Document | Focus & Key Contents |
| :--- | :--- |
| [**Lab Architecture & Network Topology**](docs/architecture.md) | Subnet allocations, routing model, access planes, and port mapping |
| [**pfSense Firewall & Network Setup**](docs/pfsense-configuration.md) | DHCP static reservation, inter-segment isolation, and firewall rules |
| [**Wazuh Server Installation & Init**](docs/wazuh-installation.md) | VM hardware sizing, unattended installation, credentials, and web access |
| [**Low-RAM Optimization & Tuning**](docs/low-ram-tuning.md) | 4 GB memory budget, JVM heap limits, shard reduction, and swap configuration |
| [**Wazuh Agent Deployment Guide**](docs/agent-deployment.md) | Linux & Windows agent enrollment, Sysmon integration, and status validation |
| [**Security Use Cases & Detections**](docs/use-cases-and-detections.md) | FIM, SSH brute force, Active Response auto-blocking, CIS SCA, Sysmon, and custom rules |
| [**Operations & Troubleshooting**](docs/troubleshooting.md) | Management commands, log paths, debugging matrix, and `wazuh-logtest` |

---

## Official References

- [Wazuh Documentation](https://documentation.wazuh.com/current/)
- [Wazuh Installation Assistant Guide](https://documentation.wazuh.com/current/quickstart.html)
- [pfSense Documentation](https://docs.netgate.com/pfsense/en/latest/)
- [MITRE ATT&CK Enterprise Matrix](https://attack.mitre.org/)
- [Microsoft Sysinternals Sysmon](https://learn.microsoft.com/sysinternals/downloads/sysmon)

---

## Lab Safety & Sanitization Note
This repository documents an isolated, simulated homelab environment. Never expose vulnerable endpoints to the public internet, do not commit real passwords or exported `config.xml` files, and always scrub private tokens or identifiable keys before publishing artifacts.

---

## License
This project is licensed under the [MIT License](LICENSE).
