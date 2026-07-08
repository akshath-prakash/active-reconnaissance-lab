# Active Reconnaissance Lab

> Active Directory enumeration and enterprise network reconnaissance performed in a controlled **NDG NETLAB+** environment using **PowerShell** and **Nmap**.

![Platform](https://img.shields.io/badge/Platform-NDG%20NETLAB+-blue)
![OS](https://img.shields.io/badge/Environment-Windows%20Server%20%7C%20Kali%20Linux-success)
![Tools](https://img.shields.io/badge/Tools-PowerShell%20%7C%20Nmap-orange)
![Focus](https://img.shields.io/badge/Focus-Active%20Reconnaissance-red)

---

# Overview

This project demonstrates active reconnaissance techniques against a simulated network. Using **PowerShell** and **Nmap**, I enumerated Active Directory objects, identified privileged accounts, discovered live hosts, enumerated exposed services, and analyzed the organization's attack surface.

The lab was completed within **NDG NETLAB+**.

> **Note:** All activities were performed in an authorized educational lab environment.

---

# Objectives

- Enumerate Active Directory users and groups
- Identify privileged accounts
- Gather domain and forest information
- Discover live hosts across multiple network segments
- Enumerate open ports and running services
- Perform operating system fingerprinting
- Analyze security risks based on reconnaissance findings

---

# Technologies & Tools

- Windows Server
- Active Directory
- PowerShell
- Kali Linux
- Nmap
- Ubuntu Server
- pfSense Firewall
- Security Onion IDS
- NDG NETLAB+

---

# Lab Environment

| Machine | IP Address | Role |
|----------|------------|------|
| Kali Linux | 203.0.113.2 | Attack Workstation |
| UbuntuSRV | 172.16.1.10 | Ubuntu Mail & Web Server |
| pfSense | 172.16.1.1 | Firewall / Router |
| WinOS | 192.168.0.50 | Active Directory Domain Controller |
| Security Onion | 192.168.0.6 | Intrusion Detection System |

---

# Active Directory Enumeration

Using PowerShell, I gathered information about the Active Directory environment and identified privileged users, domain configuration, and group memberships.

### Activities Performed

- Enumerated domain users
- Identified Domain Administrator accounts
- Retrieved domain information
- Enumerated forest structure
- Profiled user accounts
- Enumerated group memberships

### Key Findings

- Discovered **5 domain user accounts**
- Identified **2 Domain Administrator accounts**
- Retrieved the Domain SID
- Identified the Primary Domain Controller
- Confirmed **lab-user** belonged to:
  - Domain Admins
  - Server Operators
  - Remote Desktop Users

---

## Active Directory Enumeration

### PowerShell Environment

![PowerShell](images/01-powershell.png)

---

### Domain Enumeration

![Domain Enumeration](images/02-domain-enumeration.png)

---

### Forest Enumeration

![Forest Enumeration](images/03-forest-enumeration.png)

---

# Network Reconnaissance

Using **Nmap** from Kali Linux, I performed host discovery, service enumeration, and operating system fingerprinting against the enterprise network.

### Reconnaissance Activities

- Host discovery
- Ping sweeps
- TCP port scanning
- Service version detection
- Operating system fingerprinting
- Interface enumeration

---

## Operating System Detection

![OS Detection](images/04-nmap-os-detection.png)

---

## Service Version Detection

![Service Enumeration](images/05-nmap-service-enumeration.png)

---

# Key Findings

| Host | Observation |
|------|-------------|
| UbuntuSRV | Multiple web and mail services exposed (SSH, SMTP, HTTP, POP3, IMAP, HTTPS) |
| pfSense | Web management interface detected |
| Security Onion | Scan traffic filtered by IDS/firewall |
| Internal Firewall | Successfully blocked reconnaissance traffic |

---

# Security Assessment

The most significant finding was that the **lab-user** account belonged to both the **Domain Admins** and **Remote Desktop Users** groups.

If this account were compromised, an attacker could potentially:

- Gain full administrative control of Active Directory
- Remotely access servers through RDP
- Move laterally throughout the enterprise network
- Maintain privileged persistence

During a professional penetration test, this configuration would typically be classified as a **Critical** finding.

---

# Skills Demonstrated

- Active Directory Enumeration
- Windows Administration
- PowerShell
- Network Reconnaissance
- Host Discovery
- Network Enumeration
- Service Enumeration
- Operating System Fingerprinting
- Nmap
- Security Analysis
- Attack Surface Assessment

---

# What I Learned

Through this lab, I gained hands-on experience performing reconnaissance against a Windows enterprise environment. I learned how Active Directory can be enumerated to identify users, groups, and privileged accounts, and how Nmap can be used to discover hosts, fingerprint operating systems, and enumerate exposed services. I also observed how defensive technologies such as firewalls and intrusion detection systems can limit reconnaissance activities and reduce an organization's attack surface.

---


## Project Summary

This project demonstrates practical experience with enterprise reconnaissance techniques commonly used during the information gathering phase of penetration testing and security assessments. By combining PowerShell-based Active Directory enumeration with Linux-based network reconnaissance, I developed a stronger understanding of how attackers identify valuable targets and how organizations can reduce exposure through proper privilege management and network security controls.

---

*Completed in a controlled NDG NETLAB+ educational environment for cybersecurity training and skill development.*
