# SYS-265 Module 01 - Initial Network, Active Directory, and DNS Setup

> **Lab Goal:** Build a routed lab network using pfSense, deploy an Active Directory domain, configure DNS with forward and reverse lookup zones, and join multiple systems to the domain. The environment includes a firewall, a domain controller, a management server, and a workstation. The lab also required validating connectivity, Kerberos authentication, and documenting troubleshooting steps.

---

## 📋 Table of Contents

- [Environment Configuration](#-environment-configuration)
- [Firewall Configuration (FW01)](#-firewall-configuration-fw01)
- [Active Directory Setup (AD01)](#-active-directory-setup-ad01)
- [Management Server Configuration (MGMT01)](#-management-server-configuration-mgmt01)
- [DNS Configuration](#-dns-configuration)
- [Domain Users](#-domain-users)
- [Workstation Configuration (WKS01)](#-workstation-configuration-wks01)
- [Verification and Deliverables](#-verification-and-deliverables)
- [Troubleshooting Encountered](#-troubleshooting-encountered)
- [Concepts Learned](#-concepts-learned)
- [Conclusion](#-conclusion)

---

## 🌐 Environment Configuration

### Network Overview

| System | Hostname | Role | IP Address | DNS Server | Default Gateway |
|--------|----------|------|------------|------------|-----------------|
| Firewall | fw01-wu | pfSense Firewall | 10.0.5.2 | 8.8.8.8 (WAN) | 10.0.17.2 |
| Domain Controller | ad01-wu | AD DS + DNS | 10.0.5.5 | 127.0.0.1 / 10.0.5.5 | 10.0.5.2 |
| Management Server | mgmt01-wu | AD & DNS Management | 10.0.5.10 | 10.0.5.5 | 10.0.5.2 |
| Workstation | wks01-wu | Domain Client | 10.0.5.100 | 10.0.5.5 | 10.0.5.2 |

**Domain Name:** `wu.local`  
**LAN Network:** `10.0.5.0/24`

---

## 🔥 Firewall Configuration (FW01)

The firewall was configured using pfSense with two interfaces.

- **WAN:** Upstream / external network  
- **LAN:** Internal network (`10.0.5.0/24`)

### Key settings:

- **LAN IP:** `10.0.5.2/24`
- **DHCP:** Disabled on LAN
- **Time server:** `2.pfsense.pool.ntp.org`
- **Timezone:** US/Eastern

### Connectivity Verification
```bash
ping google.com
```

This confirmed outbound routing and DNS resolution.

---

## 🖥️ Active Directory Setup (AD01)

### Network Configuration

The domain controller was configured with a static IP using `sconfig`.

- **IP Address:** `10.0.5.5`
- **Subnet Mask:** `255.255.255.0`
- **Gateway:** `10.0.5.2`
- **DNS:** `10.0.5.5`

### AD DS Installation

Active Directory Domain Services was installed using PowerShell:
```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

The server was promoted to a domain controller and a new forest was created:
```powershell
Install-ADDSForest -DomainName "wu.local"
```

After reboot, the server successfully logged in as a domain controller with DNS installed and integrated.

---

## 🛠️ Management Server Configuration (MGMT01)

MGMT01 was configured as the central management system for Active Directory and DNS.

### Network Configuration

- **IP Address:** `10.0.5.10`
- **DNS Server:** `10.0.5.5`
- **Gateway:** `10.0.5.2`

### Domain Join

MGMT01 was joined to the domain using domain administrator credentials:
```
wu\administrator
```

### Management Tools

RSAT tools were installed to manage:

- Active Directory Users and Computers
- DNS Manager

AD01 was added to Server Manager → All Servers for centralized monitoring.

---

## 🔍 DNS Configuration

### Forward Lookup Zone

The forward lookup zone `wu.local` contains the following A records:

- `ad01-wu` → `10.0.5.5`
- `mgmt01-wu` → `10.0.5.10`
- `wks01-wu` → `10.0.5.100`
- `fw01-wu` → `10.0.5.2`

Active Directory SRV records were automatically created under:

- `_msdcs`
- `_tcp`
- `_udp`

These records allow Kerberos authentication and domain services to function correctly.

---

### Reverse Lookup Zone

A reverse lookup zone was created for the LAN network:
```
10.0.5.0/24
```

This resulted in the zone:
```
5.0.10.in-addr.arpa
```

PTR records were verified for all systems:

- `10.0.5.5` → `ad01-wu`
- `10.0.5.10` → `mgmt01-wu`
- `10.0.5.100` → `wks01-wu`
- `10.0.5.2` → `fw01-wu`

---

## 👥 Domain Users

Two domain users were created in Active Directory.

### Standard User
```
first.last
```

### Administrative User
```
first.last-adm
```

The administrative user was added to the **Domain Admins** group.

**Verification command:**
```powershell
Get-ADUser -Filter * | Select Name
```

---

## 💻 Workstation Configuration (WKS01)

WKS01 was configured with:

- DNS set to `10.0.5.5`
- Joined to the `wu.local` domain

Domain authentication was verified by logging in as:
```
wu\first.last
```

---

## ✅ Verification and Deliverables

### Enumerate Domain Computers
```powershell
Get-ADComputer -Filter * | Select Name
```

---

### Enumerate Domain Users
```powershell
Get-ADUser -Filter * | Select Name
```

---

### Enumerate DNS Records
```powershell
Get-DnsServerResourceRecord -ZoneName "wu.local"
```

---

### Enumerate PTR Records (Deliverable 5)
```powershell
Get-DnsServerResourceRecord -ComputerName AD01-WU -ZoneName "5.0.10.in-addr.arpa" -RRType PTR |
Select HostName, RecordType, Timestamp, TimeToLive, RecordData
```

---

### Routing Verification (WKS01)
```cmd
tracert 8.8.8.8
```

The first hops confirmed traffic routing through:

1. `fw01-wu` (`10.0.5.2`)
2. WAN gateway `10.0.17.2`

---

## 🔧 Troubleshooting Encountered

### Kerberos Authentication Error

**Issue:**

Server Manager displayed a Kerberos authentication error for AD01.

**Cause:**

- Logged into MGMT01 using the local administrator account
- Windows Time service (`w32time`) was not running

**Resolution:**
```cmd
net start w32time
w32tm /resync
```

After logging in as `wu\administrator`, the Kerberos error was resolved and Server Manager refreshed successfully.

---

## 💡 Concepts Learned

### Kerberos Authentication

A secure, time-sensitive authentication protocol used by Active Directory. Proper DNS configuration and synchronized clocks are required.

### DNS A vs PTR Records

- **A records** map hostnames to IP addresses
- **PTR records** map IP addresses back to hostnames

### Active Directory Forest

The top-level security boundary that contains domains, DNS services, and trust relationships.

---

## 📝 Conclusion

This lab successfully implemented a functional Active Directory environment with properly configured DNS, domain authentication, and centralized management. Connectivity, name resolution, and routing were verified using PowerShell and network tools. Troubleshooting Kerberos issues reinforced the importance of correct DNS configuration and time synchronization in Windows domain environments.

---