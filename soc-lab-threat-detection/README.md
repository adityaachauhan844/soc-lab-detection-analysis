# SOC Lab – Threat Detection & Analysis

## 📌 Overview
This project demonstrates a hands-on Security Operations Center (SOC) lab built using Wazuh, Kali Linux, and Windows.

The lab simulates real-world cyber attacks and focuses on detecting and analyzing them using SIEM.

---

## 🧠 Architecture

Attacker → Kali Linux  
Monitored endpoint → Windows 10 22H2 (build 19045 family)  
SIEM → Wazuh 4.14.5 on Amazon Linux 2023.11.20260413  

---

## ⚔️ Attacks Simulated

- SSH brute-force attack  
- Failed login attempts  
- Authentication failures  

---

## 🔍 Detection & Analysis

- Monitored logs using Wazuh dashboard  
- Identified repeated failed login attempts  
- Analyzed SSH authentication failure logs  
- Correlated attack patterns using SIEM  

---

## 📸 Screenshots

### 🔹 Attack from Kali Linux
![Kali Attack](screenshots/kali-bruteforce-attack.png)<img width="1920" height="1008" alt="Kali Linux  Running  - Oracle VirtualBox 4_29_2026 2_51_40 PM" src="https://github.com/user-attachments/assets/9d711bb9-54af-442c-b79d-6b0ea9a8d67f" />


### 🔹 Wazuh Dashboard Alerts
![Wazuh Dashboard](screenshots/wazuh-alert-dashboard.png)<img width="1920" height="1032" alt="Screenshots - File Explorer 4_29_2026 2_53_24 PM" src="https://github.com/user-attachments/assets/010b6b8c-47a0-430c-9b1c-56b815e28fb9" />


### 🔹 SSH Failed Login Logs
![Logs](screenshots/ssh-failed-log.png)<img width="1920" height="1032" alt="Wazuh — Mozilla Firefox 4_29_2026 3_07_24 PM" src="https://github.com/user-attachments/assets/44fa41df-620f-4b1e-a7e2-d193e3014328" />


### 🔹 Wazuh Server Status
![Wazuh VM](screenshots/wazuh-server-status.png)<img width="1280" height="859" alt="Wazuh v4 14 5 OVA 1  Running  - Oracle VirtualBox 4_29_2026 2_44_58 PM" src="https://github.com/user-attachments/assets/ebc785d9-7dc7-4b1b-8384-29b315eece45" />


### 🔍 Detected Brute-Force Attack (Multiple Failed SSH Logins)
<img width="1920" height="1032" alt="Oracle VirtualBox Manager 4_29_2026 2_52_45 PM" src="https://github.com/user-attachments/assets/f9a73e5f-c86c-4915-908c-8f424adf5ba4" />


---

## 📄 Incident Report (Summary)

- Source IP: Internal attacker machine  
- Target: Wazuh Server  
- Attack Type: SSH brute-force attempt  
- Observation: Multiple failed login attempts detected  
- Conclusion: Suspicious activity identified and analyzed  

---

## 🛠️ Tools Used

- Wazuh (SIEM)  
- Kali Linux  
- VirtualBox  
- Windows VM  

---

## 🚀 Key Skills Demonstrated

- Log analysis  
- Threat detection  
- SIEM monitoring  
- Incident investigation  

---

## 🛡️ System Hardening — Kali Linux

Kali Linux Rolling 2025.4 (baseline) was hardened to reduce the attack surface.

| Control | Implementation | Status |
|---|---|---|
| Firewall | UFW enabled; default deny incoming, allow outgoing; logging enabled; obsolete TCP 80 rule removed | Verified configuration |
| Services | ModemManager, Docker service and socket disabled | Verified |
| Updates | Package metadata refreshed; full upgrade cancelled due to prolonged downloads | Incomplete; package integrity unverified |
| Privileges | Sudo authentication timeout set to zero | Verified |
| File permissions | Interactive Zsh umask changed from 002 to 077 | Verified |

## Configuration Validation

| Test | Observed result |
|---|---|
| UFW status and outbound HTTPS | Active; HTTPS returned HTTP 200 |
| Service status | ModemManager, Docker service and socket inactive and disabled |
| Sudo policy | visudo configuration check passed; successive commands requested authentication |
| New file permissions | 664 before, 600 after |
| New directory permissions | 775 before, 700 after |

The inbound firewall connection test was skipped; inbound blocking was not independently demonstrated.

## Recovery Method

A VirtualBox snapshot named `Kali snapshot` was verified in a screenshot dated 11 December 2026, 1:14 AM. Its timing relative to all hardening changes is not independently established. Restoration was not performed to preserve the hardening changes. A snapshot is not an independent backup.

---

## 📌 Conclusion

This project demonstrates practical SOC monitoring, threat detection, Linux system hardening, configuration validation and recovery planning in a controlled lab environment.

## Project Deliverables

- [System hardening documentation](system-hardening/README.md)
- [Screenshot evidence index](system-hardening/screenshots/README.md)
- [Project report folder](project-report/)
- [Configuration change log](written-assignments/configuration-change-log.md)
