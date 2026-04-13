# 🛡️ Cybersecurity Home Lab & SOC Portfolio

## 👨‍💻 Executive Summary
Welcome to my technical portfolio. As an aspiring **SOC Analyst** and **Blue Team Specialist**, I have architected and deployed a comprehensive home lab environment to simulate real-world cyber threats and enterprise defense mechanisms.

This repository documents my journey in building a fully functional Security Operations Center (SOC) using industry-standard tools including **IBM QRadar, Splunk, Wazuh, and TheHive**.

![Portfolio Banner Image](portfolio-banner.png)

## 🚀 Project Roadmap & Navigation

| Project | Domain | Status | Key Tech Stack |
| :--- | :--- | :--- | :--- |
| **[01. IBM QRadar SIEM](./01-IBM-QRadar-SIEM/)** | SIEM / Log Management | 🟢 Completed | IBM QRadar CE, WinCollect |
| **[02. Splunk BOTSv2](./02-Splunk-Basics/)** | Threat Hunting | 🟢 Completed | Splunk Enterprise, SPL |
| **[03. Wazuh EDR](./03-Wazuh-EDR/)** | Endpoint Security | 🟢 Completed | Wazuh, Syscheck (FIM) |
| **[04. SOAR Automation](./04-SOAR-TheHive-Shuffle/)** | Incident Response | 🟢 Completed | TheHive, Shuffle, Webhooks |
| **[05. Live SOC Simulation](./05-Live-SOC-Simulation/)** | Red vs Blue Team | 🟢 Completed | Kali Linux, Mimikatz, MITRE ATT&CK |

## 🛠️ Skills Matrix

| Category | Skills Demonstrated |
| :--- | :--- |
| **Detection Engineering** | Writing Snort/Yara Rules, Tuning False Positives, SIGMA Rules |
| **Log Analysis** | SPL (Splunk), KQL, JSON Parsing, Syslog Configuration |
| **Incident Response** | Playbook Creation, Ticket Management, Artifact Analysis |
| **Architecture** | Agent Deployment, Network Segmentation, API Integration |

## 🌐 Network Architecture
Below is the high-level topology of the lab environment I successfully deployed:

```mermaid
graph TD
    subgraph "Attacker Zone"
        A["Kali Linux <br/> IP: 192.168.1.105"]
    end
    
    subgraph "Victim Zone"
        B["Windows 10 Target <br/> IP: 192.168.1.15"]
    end
    
    subgraph "SOC / Defense Zone"
        C["Wazuh Manager"]
        D["Splunk Indexer"]
        E["TheHive (Case Mgmt)"]
        F["Shuffle (Automation)"]
    end
    
    A -- "Brute Force / Malware" --> B
    B -- "Forwarding Logs (Port 1514)" --> C
    B -- "Forwarding Logs (Port 9997)" --> D
    C -- "Alert Webhook" --> F
    F -- "Create Ticket" --> E
    
    style A fill:#ff6961,stroke:#333
    style B fill:#ffb347,stroke:#333
    style C fill:#77dd77,stroke:#333
```
## 📫 Contact

**1. LinkedIn:** https://www.linkedin.com/in/anurag-aditya-soc

**2. Portfolio Website:** https://intelhawk-portfolio.me
