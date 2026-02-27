# Network Management Lab - SYS-265

> **Author:** Wu  
> **Domain:** `wu.local`  
> **Objective:** Configure DNS, deploy SNMP monitoring, and demonstrate SNMPv2c security vulnerabilities

---

## 📋 Table of Contents

- [Lab Environment](#-lab-environment)
- [Network Configuration](#-network-configuration)
- [DNS Setup](#-dns-setup)
- [WEB01 Configuration](#-web01-configuration)
- [NMON01 Configuration](#-nmon01-configuration)
- [SNMP on WEB01 (Linux)](#-snmp-on-web01-linux)
- [SNMP on AD01 (Windows)](#-snmp-on-ad01-windows)
- [Packet Capture Demo](#-packet-capture-demo)
- [Troubleshooting](#-troubleshooting)
- [Lessons Learned](#-lessons-learned)

---

## 🖥️ Lab Environment

### Infrastructure

| System | Role | OS | Notes |
|--------|------|-----|-------|
| **FW01** | Firewall/Gateway | - | Default gateway |
| **AD01** | Active Directory/DNS | Windows Server Core | No GUI |
| **MGMT01** | Admin Workstation | Windows | Management host |
| **WKS01** | Client Workstation | Windows | Test client |
| **WEB01** | SNMP Target | Rocky Linux | Web server |
| **NMON01** | Monitoring Host | Rocky Linux | SNMP manager |

---

## 🌐 Network Configuration

### IP Addressing

| Hostname | FQDN | IP Address | Role |
|----------|------|------------|------|
| `fw01` | fw01.wu.local | `10.0.5.2` | Gateway |
| `ad01` | ad01.wu.local | `10.0.5.5` | DNS Server |
| `mgmt01` | mgmt01.wu.local | `10.0.5.10` | Admin |
| `nmon01` | nmon01.wu.local | `10.0.5.11` | Monitor |
| `wks01` | wks01.wu.local | `10.0.5.150` | Client |
| `web01` | web01.wu.local | `10.0.5.200` | Target |

### Standard Settings
```yaml
Network: 10.0.5.0/24
Gateway: 10.0.5.2
DNS: 10.0.5.5
Domain: wu.local
```

---

## 🔍 DNS Setup

### Initial Verification

From **MGMT01**:
```powershell
nslookup fw01
nslookup web01
nslookup ad01
```

### Issue: Missing DNS Records

**Problem:** `web01` lookup failed with `Non-existent domain`

**Solution:**
1. Open DNS Manager on AD01
2. Navigate to `wu.local` forward lookup zone
3. Add new A record:
   - Name: `web01`
   - IP: `10.0.5.200`
4. Verify PTR records in `5.0.10.in-addr.arpa`

✅ **Result:** All hostnames now resolve correctly

---

## 🐧 WEB01 Configuration

### System Preparation

**Set hostname:**
```bash
sudo hostnamectl set-hostname web01
```

**Create admin user:**
```bash
sudo useradd -m -G wheel wuadmin
sudo passwd wuadmin
```

### Static IP Configuration

**Launch NetworkManager TUI:**
```bash
sudo nmtui
```

**Settings:**
```
IPv4 Configuration: Manual
Address: 10.0.5.200/24
Gateway: 10.0.5.2
DNS: 10.0.5.5
Search domain: wu.local
Require IPv4: [X]
```

**Verify configuration:**
```bash
ip a
ip route
```

**Expected output:**
```
inet 10.0.5.200/24 brd 10.0.5.255 scope global ens18
default via 10.0.5.2 dev ens18 proto static metric 100
```

---

## 🐧 NMON01 Configuration

### Issue: Dual IP Addresses

**Problem:** System had both DHCP (`10.0.5.152`) and static (`10.0.5.11`) addresses

**Diagnosis:**
```bash
ip a
# Showed both:
# - 10.0.5.152/24 (DHCP)
# - 10.0.5.11/24 (static)
```

**Solution:**
```bash
# Reconfigure via NetworkManager
sudo nmtui
# Set: 10.0.5.11/24, Gateway: 10.0.5.2, DNS: 10.0.5.5

# Restart connection to flush DHCP
sudo nmcli connection down ens18
sudo nmcli connection up ens18
```

**Verify fix:**
```bash
ip a          # Should show only 10.0.5.11/24
ip route      # Default via 10.0.5.2 src 10.0.5.11
```

✅ **Result:** Clean single IP address

---

## 📊 SNMP on WEB01 (Linux)

### Installation
```bash
sudo dnf install -y net-snmp net-snmp-utils
```

### Configuration

**Edit SNMP daemon config:**
```bash
sudo vi /etc/snmp/snmpd.conf
```

**Add configuration:**
```conf
agentAddress udp:161
rocommunity SYS265 10.0.5.0/24
sysLocation Lab
sysContact Wu
```

> **Configuration explained:**
> - `agentAddress`: Listen on UDP port 161
> - `rocommunity`: Read-only community string "SYS265" for 10.0.5.0/24 subnet
> - `sysLocation` / `sysContact`: SNMP system information

### Service Management
```bash
sudo systemctl enable --now snmpd
sudo systemctl restart snmpd
sudo systemctl status snmpd --no-pager
```

### Firewall Configuration
```bash
sudo firewall-cmd --permanent --add-port=161/udp
sudo firewall-cmd --reload
sudo firewall-cmd --list-ports
```

### Testing (Deliverable 2)

**From NMON01:**
```bash
# Verify DNS
nslookup web01

# Query SNMP
snmpwalk -Os -c SYS265 -v2c web01 system
```

**Expected output:**
```
sysDescr.0 = STRING: Linux web01.wu.local ...
sysObjectID.0 = OID: netSnmpAgentOIDs.10
sysUpTime.0 = Timeticks: (12345) ...
sysContact.0 = STRING: Wu
sysName.0 = STRING: web01.wu.local
sysLocation.0 = STRING: Lab
```

✅ **Result:** SNMP responding correctly from WEB01

---

## 🪟 SNMP on AD01 (Windows)

> ⚠️ **Note:** AD01 runs Windows Server Core (no GUI). Configuration via PowerShell and registry.

### Registry Configuration

**Set community string (read-only = 4):**
```powershell
reg add "HKLM\SYSTEM\CurrentControlSet\Services\SNMP\Parameters\ValidCommunities" `
  /v SYS265 /t REG_DWORD /d 4 /f
```

**Restrict to monitoring host only:**
```powershell
reg add "HKLM\SYSTEM\CurrentControlSet\Services\SNMP\Parameters\PermittedManagers" `
  /v 1 /t REG_SZ /d 10.0.5.11 /f
```

**Set contact and location:**
```powershell
reg add "HKLM\SYSTEM\CurrentControlSet\Services\SNMP\Parameters\RFC1156Agent" `
  /v sysContact /t REG_SZ /d Wu /f

reg add "HKLM\SYSTEM\CurrentControlSet\Services\SNMP\Parameters\RFC1156Agent" `
  /v sysLocation /t REG_SZ /d Lab /f
```

### Service Management
```powershell
net stop snmp
net start snmp
sc query snmp
```

### Firewall Configuration
```powershell
Enable-NetFirewallRule -DisplayGroup "SNMP Service"
```

### Testing (Deliverable 3)

**From NMON01:**
```bash
snmpwalk -Os -c SYS265 -v2c ad01 system
```

**Expected output:**
```
sysDescr.0 = STRING: Hardware: Intel64 Family ... Software: Windows Version 6.3 ...
sysObjectID.0 = OID: enterprises.311.1.1.3.1.2
sysContact.0 = STRING: Wu
sysName.0 = STRING: ad01.wu.local
sysLocation.0 = STRING: Lab
```

✅ **Result:** SNMP responding from AD01

---

## 🔒 Packet Capture Demo

### Objective (Deliverable 4)

> **Goal:** Demonstrate that SNMPv2c transmits community strings in **cleartext**

### Setup

**Install tcpdump on WEB01:**
```bash
sudo dnf install -y tcpdump
```

### Capture Process

**Terminal 1 (WEB01) - Start packet capture:**
```bash
sudo tcpdump -i ens18 port 161 -A
```

**Terminal 2 (NMON01) - Generate SNMP traffic:**
```bash
snmpwalk -Os -c SYS265 -v2c web01 system
```

### Results

**Sample tcpdump output:**
```
10:15:32.123456 IP nmon01.wu.local.47856 > web01.wu.local.snmp: GetRequest(28)
E..H..@.@..............,....A.....0...
..........C="SYS265".....system.1.0
```

🔴 **Security Finding:** Community string `SYS265` visible in plaintext as `C="SYS265"`

### Security Impact

| Risk | Impact |
|------|--------|
| **Credential Exposure** | Anyone with network access can capture community strings |
| **No Encryption** | SNMP v2c provides zero confidentiality |
| **Lateral Movement** | Captured credentials can be reused on other SNMP-enabled devices |

> ⚠️ **Recommendation:** Use SNMPv3 with authentication and encryption in production environments

---

## 🔧 Troubleshooting

### DNS Resolution Failures

**Symptom:**
```powershell
PS> nslookup web01
*** web01.wu.local can't find web01: Non-existent domain
```

**Cause:** Missing A record in DNS zone

**Fix:**
- Open DNS Manager on AD01
- Add A record: `web01` → `10.0.5.200`
- Verify with `nslookup web01`

---

### WEB01 Using DHCP Address

**Symptom:**
```bash
$ ip a
inet 10.0.5.151/24 brd 10.0.5.255 scope global dynamic ens18
```

**Cause:** NetworkManager still configured for DHCP

**Fix:**
```bash
sudo nmtui
# Change to "Manual" and set 10.0.5.200/24
```

---

### NMON01 Dual IP Problem

**Symptom:**
```bash
$ ip a
inet 10.0.5.152/24 scope global dynamic ens18
inet 10.0.5.11/24 scope global ens18
```

**Cause:** Connection not restarted after configuration change

**Fix:**
```bash
sudo nmcli connection down ens18
sudo nmcli connection up ens18
```

---

### SNMP Access Control Not Working

**Symptom:** SNMP queries succeed from unauthorized hosts

**Cause:** Typo in config file: `recommunity` instead of `rocommunity`

**Fix:**
```bash
sudo vi /etc/snmp/snmpd.conf
# Correct: rocommunity SYS265 10.0.5.0/24
sudo systemctl restart snmpd
```

---

## 💡 Lessons Learned

### Key Takeaways

1. **DNS is Critical**
   - Network services depend on proper name resolution
   - Always verify DNS records before configuring dependent services
   - Missing records cause seemingly unrelated failures

2. **IP Configuration Hygiene**
   - Static IPs must be clean—dual addresses cause routing issues
   - Always verify with `ip a` and `ip route`
   - Restart connections properly after configuration changes

3. **SNMPv2c Security Flaw**
   - Community strings transmitted in **cleartext**
   - Vulnerable to packet sniffing on any network segment
   - Packet captures proved credentials are easily intercepted

4. **Production Recommendations**
   - Use **SNMPv3** with authentication (`authPriv`)
   - Implement network segmentation for management traffic
   - Restrict SNMP access with firewall rules and ACLs

### Best Practices
```yaml
Before Configuration:
  - Verify DNS records exist
  - Document current IP assignments
  - Test basic connectivity (ping, nslookup)

During Configuration:
  - Use configuration management tools when possible
  - Document every change
  - Verify each step before proceeding

After Configuration:
  - Test from multiple hosts
  - Capture packets to verify expected behavior
  - Document working configuration for future reference
```

---

## 📚 References

- **Course:** SYS-265 (Network Management)
- **Tools:** net-snmp, tcpdump, NetworkManager, Windows SNMP Service
- **Protocol:** SNMPv2c (RFC 1901)
- **OS:** Rocky Linux 9, Windows Server Core

---