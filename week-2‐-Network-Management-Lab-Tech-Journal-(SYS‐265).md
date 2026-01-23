# Network Management Lab - SYS-265

[![Lab](https://img.shields.io/badge/Lab-Network_Management-blue)](https://github.com)
[![Protocol](https://img.shields.io/badge/Protocol-SNMPv2c-orange)](https://github.com)
[![OS](https://img.shields.io/badge/OS-Rocky_Linux_%7C_Windows_Server-green)](https://github.com)

> **Author:** Wu  
> **Domain:** `wu.local`  
> **Objective:** Configure DNS name resolution, set up SNMP monitoring from `nmon01`, enable SNMP on `web01` and `ad01`, and prove SNMP v2c sends the community string in clear text using a packet capture.

---

## 📋 Table of Contents

- [Lab Network Summary](#-lab-network-summary)
- [Prerequisites and Initial Verification](#-prerequisites-and-initial-verification)
- [DNS Fix on AD01](#-dns-fix-on-ad01)
- [WEB01 Setup (Rocky Linux)](#-web01-setup-rocky-linux)
- [NMON01 Setup (Rocky Linux Monitoring Host)](#-nmon01-setup-rocky-linux-monitoring-host)
- [SNMP on WEB01](#-snmp-on-web01)
- [SNMP on AD01 (Windows Server Core)](#-snmp-on-ad01-windows-server-core)
- [Deliverable 4: Packet Capture Showing Clear Text Community String](#-deliverable-4-packet-capture-showing-clear-text-community-string)
- [Troubleshooting Notes](#-troubleshooting-notes)
- [Short Reflection](#-short-reflection)

---

## 🖥️ Lab Network Summary

### Systems and Roles

- **FW01** (Firewall and gateway)
- **AD01** (Active Directory and DNS)
- **MGMT01** (Windows admin workstation)
- **WKS01** (Windows workstation)
- **WEB01** (Rocky Linux web server target for SNMP)
- **NMON01** (Rocky Linux monitoring host)

### IP Addressing and DNS

| Hostname | FQDN | IP Address | Notes |
|---|---|---:|---|
| FW01 | `fw01.wu.local` | `10.0.5.2` | Default gateway |
| AD01 | `ad01.wu.local` | `10.0.5.5` | DNS server |
| MGMT01 | `mgmt01.wu.local` | `10.0.5.10` | Admin box |
| NMON01 | `nmon01.wu.local` | `10.0.5.11` | SNMP polling host |
| WKS01 | `wks01.wu.local` | `10.0.5.150` | Client |
| WEB01 | `web01.wu.local` | `10.0.5.200` | SNMP target |

**DNS Settings used on Linux hosts**
- DNS server: `10.0.5.5`
- Search domain: `wu.local`
- Gateway: `10.0.5.2`

---

## 🔍 Prerequisites and Initial Verification

### What I checked first

On **MGMT01**, I verified DNS resolution using `nslookup`. At the start, lookups failed for some hosts because they were missing A records.

**Commands**
```powershell
nslookup fw01
nslookup web01
nslookup ad01
```

**What this step did**
- Confirmed whether AD01 DNS could resolve names like fw01, web01, and ad01.
- Helped identify missing forward records in the DNS zone.

---

## 🛠️ DNS Fix on AD01

### Issue

`nslookup web01` failed with `Non-existent domain` because web01 did not exist in DNS yet.

### Fix

On AD01 in DNS Manager, I added:
- A record for `web01` pointing to `10.0.5.200`
- Confirmed other A records existed (fw01, mgmt01, wks01, ad01)
- Reverse lookup PTR records were present under `5.0.10.in-addr.arpa`

**What this step did**

Made name resolution work for lab commands that use hostnames instead of raw IPs.

---

## 🐧 WEB01 Setup (Rocky Linux)

### Step 1: Set hostname and create an admin-friendly user

I wanted an easier login than root only.

**Commands**
```bash
sudo hostnamectl set-hostname web01
sudo useradd -m -G wheel wuadmin
sudo passwd wuadmin
```

**What this step did**
- Set the system identity to match DNS.
- Added a wheel user so I could sudo without living in root.

### Step 2: Configure static IP on WEB01

At first, `ip a` showed a DHCP address like `10.0.5.151`. That meant the system was still pulling an address dynamically.

**Menu method used**
```bash
sudo nmtui
```

**Values entered**
- IPv4: Manual
- Address: `10.0.5.200/24`
- Gateway: `10.0.5.2`
- DNS: `10.0.5.5`
- Search domain: `wu.local`
- Require IPv4 addressing: enabled

**Verify**
```bash
ip a
ip route
```

**What this step did**

Locked WEB01 to the correct lab IP so SNMP and DNS stayed consistent.

---

## 🐧 NMON01 Setup (Rocky Linux Monitoring Host)

### Step 1: Fix static IP and remove DHCP leftover

At one point, nmon01 had both:
- `10.0.5.152` (DHCP)
- `10.0.5.11` (static)

That broke things because Linux would sometimes use the wrong source IP.

**Menu method used**
```bash
sudo nmtui
```

**Values entered**
- IPv4: Manual
- Address: `10.0.5.11/24`
- Gateway: `10.0.5.2`
- DNS: `10.0.5.5`
- Search domain: `wu.local`

Then I restarted the connection to flush the DHCP address.

**Commands**
```bash
sudo nmcli connection down ens18
sudo nmcli connection up ens18
ip a
ip route
```

**Expected verification**
- Only `10.0.5.11/24` on ens18
- Default route uses `10.0.5.2` with source `10.0.5.11`

**What this step did**

Ensured SNMP requests came from the expected monitoring host IP.

---

## 📊 SNMP on WEB01

### Step 1: Install SNMP packages

**Commands**
```bash
sudo dnf install -y net-snmp net-snmp-utils
```

**What this step did**

Installed the SNMP daemon (snmpd) and the tools needed for local tests.

### Step 2: Configure SNMP daemon

I edited `/etc/snmp/snmpd.conf` using vi (nano was not installed).

**Command**
```bash
sudo vi /etc/snmp/snmpd.conf
```

**Final working config**
```conf
agentAddress udp:161
rocommunity SYS265 10.0.5.0/24
sysLocation Lab
sysContact Wu
```

**Restart and enable**
```bash
sudo systemctl enable --now snmpd
sudo systemctl restart snmpd
sudo systemctl status snmpd --no-pager
```

**What this step did**
- Enabled SNMP v2c read-only access using community string SYS265.
- Limited access to the 10.0.5.0/24 lab network.

### Step 3: Open the firewall for SNMP UDP 161

**Commands**
```bash
sudo firewall-cmd --permanent --add-port=161/udp
sudo firewall-cmd --reload
sudo firewall-cmd --list-ports
```

**What this step did**

Allowed SNMP polling traffic to reach the daemon.

### Step 4: Validate SNMP from NMON01 (Deliverable 2)

On NMON01 I ran:
```bash
nslookup web01
snmpwalk -Os -c SYS265 -v2c web01 system
```

**What this step did**
- Confirmed DNS resolves web01 to 10.0.5.200.
- Confirmed SNMP is responding with system OIDs from WEB01.

---

## 🪟 SNMP on AD01 (Windows Server Core)

### Reason for doing it differently

AD01 was Server Core, so GUI tools like Services.msc were not available. I configured SNMP via registry and restarted the service.

### Step 1: Configure SNMP community and allowed manager

On AD01 PowerShell:

**Community string SYS265, read-only**
```powershell
reg add "HKLM\SYSTEM\CurrentControlSet\Services\SNMP\Parameters\ValidCommunities" /v SYS265 /t REG_DWORD /d 4 /f
```

**Allow only NMON01**
```powershell
reg add "HKLM\SYSTEM\CurrentControlSet\Services\SNMP\Parameters\PermittedManagers" /v 1 /t REG_SZ /d 10.0.5.11 /f
```

**Optional contact and location**
```powershell
reg add "HKLM\SYSTEM\CurrentControlSet\Services\SNMP\Parameters\RFC1156Agent" /v sysContact /t REG_SZ /d Wu /f
reg add "HKLM\SYSTEM\CurrentControlSet\Services\SNMP\Parameters\RFC1156Agent" /v sysLocation /t REG_SZ /d Lab /f
```

**Restart SNMP**
```powershell
net stop snmp
net start snmp
sc query snmp
```

**Enable firewall group**
```powershell
Enable-NetFirewallRule -DisplayGroup "SNMP Service"
```

**What this step did**
- Matched the same SNMP security settings the GUI would set.
- Restricted polling to only the monitoring host.

### Step 2: Validate SNMP from NMON01 (Deliverable 3)

On NMON01:
```bash
snmpwalk -Os -c SYS265 -v2c ad01 system
```

**What this step did**

Confirmed AD01 responds to SNMP queries and the manager restriction is correct.

---

## 🔒 Deliverable 4: Packet Capture Showing Clear Text Community String

### Step 1: Install tcpdump on WEB01

At first, tcpdump was missing.

**Command**
```bash
sudo dnf install -y tcpdump
```

**What this step did**

Installed the packet capture tool needed for the deliverable.

### Step 2: Run capture on WEB01 and generate SNMP traffic from NMON01

**On WEB01:**
```bash
sudo tcpdump -i ens18 port 161 -A
```

**On NMON01 in a separate window:**
```bash
snmpwalk -Os -c SYS265 -v2c web01 system
```

**What I captured**
- tcpdump output showed SNMP traffic on UDP 161.
- The community string appeared in plaintext, for example `C="SYS265"`.

**What this step did**
- Proved SNMP v2c does not encrypt the community string.
- Demonstrated how packet sniffing can expose the community value.

---

## 🔧 Troubleshooting Notes

### DNS lookup failures

**Problem**

`nslookup web01` failed because no forward A record existed.

**Fix**

Added A record `web01` to `wu.local` in DNS Manager on AD01.

---

### WEB01 had DHCP IP instead of static

**Problem**

`ip a` showed `10.0.5.151` from DHCP instead of `10.0.5.200`.

**Fix**

Used `nmtui` to set manual IP and verified with `ip a` and `ip route`.

---

### NMON01 had two IP addresses at once

**Problem**

nmon01 showed both DHCP and static IPs, which caused wrong source IP behavior.

**Fix**

Cleaned the connection via `nmtui` and restarted the interface with `nmcli`.

---

### SNMP config typo

**Problem**

A typo like `recommunity` instead of `rocommunity` caused SNMP access control to not apply.

**Fix**

Corrected `snmpd.conf`, restarted `snmpd`, and verified from NMON01.

---

## 💡 Short Reflection

This lab showed how network management depends on clean DNS, stable IP addressing, and consistent security settings. Once the hostnames resolved and every system had the correct static IP, SNMP setup became straightforward. The packet capture was the biggest takeaway because it made it obvious that SNMP v2c is insecure. The community string was visible in plain text, which means anyone with access to capture traffic on the network could steal it. For real environments, SNMPv3 is better because it supports authentication and encryption.

---

## 📝 Deliverables Completed

- [x] DNS name resolution configured
- [x] SNMP monitoring set up from `nmon01`
- [x] SNMP enabled on `web01` (Deliverable 2)
- [x] SNMP enabled on `ad01` (Deliverable 3)
- [x] Packet capture proving SNMPv2c sends community string in clear text (Deliverable 4)

---

**Lab Date:** [Insert Date]  
**Completion Status:** ✅ All objectives met