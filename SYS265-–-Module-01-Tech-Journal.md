# SYS265 – Module 01 Tech Journal  
**Lab: Initial Network, Active Directory, and DNS Setup**

---

## 1. Lab Overview

The purpose of this lab was to build a routed lab network using pfSense, deploy an Active Directory domain, configure DNS with both forward and reverse lookup zones, and join multiple systems to the domain. The environment includes a firewall, a domain controller, a management server, and a workstation. The lab also required validating connectivity, Kerberos authentication, and documenting troubleshooting steps.

---

## 2. Environment Configuration

### Network Overview

| System | Hostname | Role | IP Address | DNS Server | Default Gateway |
|------|--------|------|-----------|-----------|----------------|
| Firewall | fw01-wu | pfSense Firewall | 10.0.5.2 | 8.8.8.8 (WAN) | 10.0.17.2 |
| Domain Controller | ad01-wu | AD DS + DNS | 10.0.5.5 | 127.0.0.1 / 10.0.5.5 | 10.0.5.2 |
| Management Server | mgmt01-wu | AD & DNS Management | 10.0.5.10 | 10.0.5.5 | 10.0.5.2 |
| Workstation | wks01-wu | Domain Client | 10.0.5.100 | 10.0.5.5 | 10.0.5.2 |

**Domain Name:** `wu.local`  
**LAN Network:** `10.0.5.0/24`

---

## 3. Firewall Configuration (FW01)

The firewall was configured using pfSense with two interfaces:

- **WAN:** Public / upstream network  
- **LAN:** Internal network (`10.0.5.0/24`)

Key settings:
- LAN IP: `10.0.5.2/24`
- DHCP disabled on LAN
- Time server: `2.pfsense.pool.ntp.org`
- Timezone: US/Eastern

Connectivity was verified using:
```bash
ping google.com

4. Active Directory Setup (AD01)
Network Configuration

The AD server was configured with a static IP using sconfig.

IP Address: 10.0.5.5
Subnet Mask: 255.255.255.0
Gateway: 10.0.5.2
DNS: 10.0.5.5

AD DS Installation
Active Directory Domain Services was installed using PowerShell:
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

The server was promoted to a domain controller with a new forest:
Install-ADDSForest -DomainName "wu.local"

5. Management Server Configuration (MGMT01)

MGMT01 was configured as the central management system for Active Directory and DNS.
Network Configuration

IP Address: 10.0.5.10
DNS Server: 10.0.5.5
Gateway: 10.0.5.2


Domain Join

MGMT01 was joined to the domain using domain administrator credentials:

wu\administrator

Management Tools

RSAT tools were installed to manage:

Active Directory Users and Computers

DNS Manager

AD01 was added to Server Manager → All Servers for centralized monitoring.

6. DNS Configuration
Forward Lookup Zone

The forward lookup zone wu.local contains the following A records:

ad01-wu → 10.0.5.5

mgmt01-wu → 10.0.5.10

wks01-wu → 10.0.5.100

fw01-wu → 10.0.5.2

Active Directory SRV records were automatically created under:

_msdcs

_tcp

_udp

Reverse Lookup Zone

A reverse lookup zone was created for the LAN network:

10.0.5.0/24


This created the zone:

5.0.10.in-addr.arpa


PTR records were verified for:

10.0.5.5 → ad01-wu

10.0.5.10 → mgmt01-wu

10.0.5.100 → wks01-wu

10.0.5.2 → fw01-wu

7. Domain Users

Two domain users were created:

Standard User

first.last


Administrative User

first.last-adm


The administrative user was added to the Domain Admins group.

Verification command:

Get-ADUser -Filter * | Select Name

8. Workstation Configuration (WKS01)

WKS01 was configured with:

DNS set to 10.0.5.5

Joined to the wu.local domain

Domain login was verified by logging in as:

wu\first.last

9. Verification and Deliverables
Enumerate Computers
Get-ADComputer -Filter * | Select Name

Enumerate Users
Get-ADUser -Filter * | Select Name

Enumerate DNS Records
Get-DnsServerResourceRecord -ZoneName "wu.local"

Enumerate PTR Records
Get-DnsServerResourceRecord -ComputerName AD01-WU -ZoneName "5.0.10.in-addr.arpa" -RRType PTR |
Select HostName, RecordType, Timestamp, TimeToLive, RecordData

Routing Verification (WKS01)
tracert 8.8.8.8


The first hops confirmed traffic routing through:

fw01 (10.0.5.2)

WAN gateway (10.0.17.2)

10. Troubleshooting Encountered
Kerberos Authentication Error

Issue:
Server Manager displayed a Kerberos authentication error for AD01.

Cause:

Logged in as local administrator instead of domain administrator

Windows Time service (w32time) was not running

Resolution:

net start w32time
w32tm /resync


After logging in as wu\administrator, the error was resolved.

11. Concepts Learned

Kerberos Authentication
Time-sensitive authentication protocol used by Active Directory.

DNS A vs PTR Records
A records map hostnames to IP addresses, while PTR records map IP addresses back to hostnames.

Active Directory Forest
The highest-level security boundary containing domains and DNS infrastructure.

12. Conclusion

This lab successfully implemented a functional Active Directory environment with properly configured DNS, domain authentication, and centralized management. Connectivity, name resolution, and routing were verified using PowerShell and network testing tools. Troubleshooting Kerberos issues reinforced the importance of time synchronization and correct DNS configuration in domain environments.