# 🛡️ Wazuh SIEM Home Lab: Centralized Endpoint Monitoring, FIM & Threat Detection

**Internship Program:** ITSimplera Institute Internship Program (Batch 02)  
**Role:** Blue Team Intern  
**Task:** Week 01 – Wazuh SIEM Deployment, Endpoint Onboarding & Alert Validation  

---

## 📌 Project Overview

This repository documents the end-to-end deployment and configuration of **Wazuh SIEM (v4.14.11)** in a virtualized Security Operations Center (SOC) lab. The objective of this project is to establish centralized log management, enroll cross-platform endpoints (**Windows** and **Linux**), implement real-time **File Integrity Monitoring (FIM)**, and validate **Threat Detection** alerts within the Wazuh Dashboard.

---

## 🏗️ Lab Architecture & Network Topology

To ensure isolated, deterministic communication between the Wazuh Manager and monitored endpoints without external Wi-Fi DHCP restrictions, the environment runs on a **VirtualBox Host-Only Network (`192.168.56.0/24`)** with a secondary **NAT adapter** on the Linux endpoint for package updates.

| Component | Agent / Host Name | Operating System | IP Address | Network Adapter |
| :--- | :--- | :--- | :--- | :--- |
| **Wazuh SIEM Server** | `wazuh-server` | Amazon Linux 2023 (Wazuh v4.14.11 OVA) | `192.168.56.101` | Host-Only Adapter |
| **Windows Endpoint** | `Windows-Endpoint` (ID: `002`) | Microsoft Windows 10 Pro | `192.168.56.1` | Host-Only Adapter |
| **Linux Endpoint** | `Kali-Endpoint` (ID: `003`) | Kali GNU/Linux 2026.3 | `192.168.56.102` | Host-Only + NAT |

---

## 🚀 Step-by-Step Implementation

### 1. Wazuh Manager Deployment
1. Imported the **Wazuh v4.14.11 OVA** into **Oracle VM VirtualBox** and attached it to the **VirtualBox Host-Only Ethernet Adapter**.
2. Restarted `systemd-networkd` inside the appliance console to acquire its static/DHCP Host-Only IP (`192.168.56.101`):
   ```bash
   sudo systemctl restart systemd-networkd
   ip a
   ```
3. Verified that `wazuh-manager`, `wazuh-authd` (TCP `1515`), and `wazuh-remoted` (TCP `1514`) were active:
   ```bash
   sudo systemctl status wazuh-manager
   ```
4. Accessed the Wazuh Web Dashboard via `https://192.168.56.101`.

---

### 2. Endpoint Onboarding & Agent Registration

#### Windows Endpoint (`Windows-Endpoint`)
1. Navigated to **Agents management > Summary > Deploy new agent** and selected **Windows (MSI)** with Manager IP `192.168.56.101`.
2. Executed the generated `Invoke-WebRequest` installation command in **Administrator PowerShell** and started the service:
   ```powershell
   NET START WazuhSvc
   ```

#### Linux Endpoint (`Kali-Endpoint`)
1. Selected **Linux > DEB amd64** in the Wazuh Dashboard using Manager IP `192.168.56.101` and agent name `Kali-Endpoint`.
2. Installed the package on Kali Linux and enabled the background service:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable wazuh-agent
   sudo systemctl start wazuh-agent
   ```

📸 **Verification:** Both endpoints successfully enrolled and reported an **Active** status in the Wazuh Dashboard.  
![Active Agents Dashboard](active-agents.png)

---

### 3. Real-Time File Integrity Monitoring (FIM)

Configured custom `<syscheck>` directories on both endpoints to detect unauthorized file creation, modification, and deletion in real time.

#### Windows FIM Configuration (`C:\Program Files (x86)\ossec-agent\ossec.conf`)
1. Created the monitored directory:
   ```powershell
   New-Item -Path "C:\SecretDocs" -ItemType Directory -Force
   ```
2. Added the real-time directive inside `<syscheck>`:
   ```xml
   <directories check_all="yes" realtime="yes">C:\SecretDocs</directories>
   ```
3. Restarted the Windows agent:
   ```powershell
   Restart-Service -Name wazuh
   ```

#### Linux FIM Configuration (`/var/ossec/etc/ossec.conf`)
1. Created the monitored directory:
   ```bash
   mkdir -p /root/secret_files
   ```
2. Added the real-time directive inside `<syscheck>`:
   ```xml
   <directories check_all="yes" realtime="yes">/root/secret_files</directories>
   ```
3. Restarted the Linux agent:
   ```bash
   systemctl restart wazuh-agent
   ```

---

### 4. Alert Validation & Threat Detection

Simulated file tampering and authentication events across both endpoints to confirm real-time rule matching:

* **Linux File Tampering Test:**
  ```bash
  echo "secret password 123" > /root/secret_files/test.txt
  echo "extra line added" >> /root/secret_files/test.txt
  rm /root/secret_files/test.txt
  ```
* **Windows File Tampering Test:** Created, modified, and deleted `secret.txt` inside `C:\SecretDocs`.
* **Authentication / Threat Event Test:** Simulated failed authentication attempts (`su -`) on `Kali-Endpoint`.

#### Key Wazuh Rules Triggered:
* **Rule 554 (Level 5):** *File added to the system*
* **Rule 550 (Level 7):** *Integrity checksum changed (File modified)*
* **Rule 553 (Level 7):** *File deleted*

📸 **FIM Events Verification:** Real-time alerts captured across both endpoints under **Endpoint security > File Integrity Monitoring > Events**.  
![FIM Events Dashboard](fim-events.png)

📸 **Threat Detection Verification:** Security and authentication events monitored under **Threat intelligence > Threat Hunting > Events**.  
![Threat Detection Dashboard](threat-detection.png)

---

## 🛠️ Troubleshooting & Lessons Learned

* **Bridged vs. Host-Only Networking:** Restrictive external Wi-Fi networks block Bridged VM DHCP leases. Switching to a **VirtualBox Host-Only Adapter (`192.168.56.0/24`)** resolved connectivity issues and ensured stable communication on ports `1514` and `1515`.
* **Clean Agent Re-Enrollment:** Resolved a `Duplicate agent name` enrollment error by verifying `wazuh-manager` service health, removing stale agent records via `wazuh-authd`, clearing `client.keys`, and restarting `WazuhSvc`.
