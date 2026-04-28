# Wazuh SOC Lab - Comprehensive Security Monitoring System

## 👤 Author Information

- **Name:** Nguyen Thanh Trung
- **Institution:** PTIT (Post and Telecommunications Institute of Technology) - Ho Chi Minh City
- **Major:** Information Technology

## 🚀 Project Overview

This repository contains the configuration files and documentation for a completed Security Operations Center (SOC) Lab project. The system utilizes Wazuh SIEM to monitor a Windows 11 endpoint, detect network intrusions, and respond to simulated cyber attacks in real-time.

## 🛠 Tech Stack

- **SIEM Platform:** Wazuh v4.14.5 (Manager, Indexer, Dashboard)
- **Network IDS:** Suricata + Npcap
- **Endpoint Telemetry:** Microsoft Sysmon
- **Threat Intelligence:** VirusTotal API
- **Environments:** Ubuntu (Wazuh Server), Windows 11 (Endpoint Agent), Kali Linux (Attacker VM)

## 📁 Repository Structure

- `/Configs/`: Contains modified configuration files (`ossec.conf`, `suricata.yaml`, `sysmon-config.xml`).
- `/Evidence/`: Screenshots and video demonstrations of attack detections.
- `/Reports/`: Detailed project reports and documentation.

## 🧪 Implemented Security Scenarios

1. **File Integrity Monitoring (FIM):** Real-time tracking of unauthorized file creation, modification, and deletion in critical directories.
2. **Network Intrusion Detection (IDS):** Suricata integration to identify suspicious traffic (e.g., ICMP floods).
3. **Advanced Process Monitoring:** Sysmon integration to log detailed process creation (Event ID 1) and network connections.
4. **Brute Force Detection:** Simulated SSH brute force attacks using `Hydra` from Kali Linux, successfully triggering Level 10 Wazuh alerts.
5. **Malware Analysis:** Automated hash extraction and analysis via VirusTotal API for newly downloaded files.

## ⚙️ Quick Setup Guide

1. Deploy Wazuh Server (Manager & Indexer) on Ubuntu.
2. Install Wazuh Agent on the Windows 11 machine and enroll it using PowerShell.
3. Install Suricata and Npcap. Map the `eve.json` log file in the agent's `ossec.conf`.
4. Install Sysmon with a custom XML configuration and add the event channel to the Wazuh agent.
5. Append your VirusTotal API Key to the Wazuh Manager's configuration block.

---

_Developed for Academic Purposes - PTIT 2026_
