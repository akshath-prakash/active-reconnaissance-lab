Active Reconnaissance
Lab Writeup
 Performing Active Reconnaissance
Platform	NDG NETLAB+ (professional virtual lab environment)
Date	July 4, 2026
Aligns to	CompTIA Security+ SY0-601 objectives 1.7, 1.8, 4.1

Summary: I performed active reconnaissance against a multi-machine enterprise network using PowerShell Active Directory enumeration on Windows and Nmap network scanning on Kali Linux.


1. Environment & Network Topology

The lab used a multi-machine NETLAB+ environment with three network segments.

Machine	IP Address	Role	Network
Kali Linux	203.0.113.2	Attack machine	External (203.0.113.0/29)
UbuntuSRV	172.16.1.10	Ubuntu mail/web server	DMZ (172.16.1.0/28)
pfSense	172.16.1.1	Firewall / router	All segments
WinOS	192.168.0.50	Windows AD server	Internal (192.168.0.0/24)
SecOnion	192.168.0.6	Security Onion IDS	Internal (192.168.0.0/24)


2. Windows Active Directory Enumeration

Used PowerShell on the Windows Server to enumerate Active Directory. This helped me identify domain users, admin accounts, group memberships, and domain structure.

Step 1 — Enumerate domain users
Get-ADGroupMember -Credential $cred -server WinOS "Domain Users" | select samaccountname
Result: Discovered 5 domain accounts — Administrator, krbtgt, lab-user, lab2-user, lab-user-id.

Step 2 — Identify Domain Admin members
Get-ADGroupMember -Credential $cred -server WinOS "Domain Admins" | select samaccountname
Result: Two Domain Admins found — Administrator and lab-user. 
Step 3 — Enumerate the domain
Get-ADDomain
Key findings from output:
•	Domain name: netlab.local
•	Domain SID: S-1-5-21-1222461175-3389185341-2936950729
•	Domain Controller: WinOS.netlab.local
•	Domain Mode: Windows2016Domain
•	PDC Emulator: WinOS.netlab.local

Step 4 — Profile specific user accounts
Get-ADUser -filter 'samaccountname -eq "lab2-user"'
Result: Confirmed lab2-user is enabled. Full name is John Deere, UPN is lab2-user@netlab.local.

Step 5 — Check group memberships
Get-ADPrincipalGroupMembership lab-user
Result: lab-user belongs to Domain Users, Remote Desktop Users, Domain Admins, and Server Operators.
Step 6 — Enumerate forest and domain structure
[System.DirectoryServices.ActiveDirectory.Forest]::GetCurrentForest()
[System.DirectoryServices.ActiveDirectory.Domain]::GetCurrentDomain()
Result: Forest name is netlab.local. Single-domain forest with WinOS.netlab.local as the sole domain controller. Schema and naming role owners both point to WinOS.netlab.local.

3. Linux Network Scanning with Nmap

Using Nmap from Kali Linux to scan the DMZ and internal networks, discover live hosts, enumerate open ports and services, and attempt OS fingerprinting.

Scan 1 — Ping sweep to discover live hosts
nmap -sP 172.16.1.*
Result: Two live hosts discovered — 172.16.1.1 (DMZ gateway/pfSense) and 172.16.1.10 (UbuntuSRV/netlab.local).
Scan 2 — Ping sweep with MAC spoofing
nmap -v -sP --spoof-mac 0 172.16.1.*
Result: Same two hosts confirmed. 
Scan 3 — IP protocol scan and port enumeration
sudo nmap -PO 172.16.1.10
Discovered 9 open ports on UbuntuSRV:
Scan 4 — TCP scan against SecOnion (IDS)
nmap -sT 192.168.0.6
nmap -PN 192.168.0.6
Scan 5 — OS fingerprinting against pfSense
sudo nmap -O 192.168.0.1
nmap -PN 192.168.0.1
Scan 6 — OS detection against UbuntuSRV
sudo nmap -O 172.16.1.10
sudo nmap -O --osscan-guess 172.16.1.10


Scan 7 — Port 80 scan across both networks
nmap -p 80 192.168.0.0/24 172.16.1.0/28
Scan 8 — Interface and routing table enumeration
nmap --iflist
Scan 9 — Service version detection
nmap -sV 172.16.1.10


4. Key Findings

Active Directory enumeration summary
Finding	Detail	Risk Level
Domain Admin accounts	Administrator, lab-user	High
Enabled standard users	lab2-user (John Deere) — enabled, SID retrieved	Medium
Domain Controller	WinOS.netlab.local	Informational
Domain SID	S-1-5-21-1222461175-3389185341-2936950729	Informational
lab-user group memberships	Domain Admins, Server Operators, Remote Desktop Users	High

Network scan summary
Host	Open Ports	Notable Finding
172.16.1.10 (UbuntuSRV)	9	Full mail server stack exposed — Postfix + Dovecot + nginx
172.16.1.1 (pfSense DMZ)	Port 80 open	Web management interface potentially accessible
192.168.0.6 (SecOnion)	All filtered	Actively blocking scans — IDS/firewall in place
192.168.0.1 (pfSense)	All filtered	Firewall blocking all internal scan traffic

Most significant finding
The combination of a Domain Admin account (lab-user) that also has Remote Desktop Users membership means an attacker who compromised that account could both control Active Directory and RDP directly into servers. In a real assessment this would be flagged as a critical finding.

