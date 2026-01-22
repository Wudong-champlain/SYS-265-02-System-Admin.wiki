# DHCP Configuration Lab – Technical Journal

## Lab Objective
The goal of this lab was to configure a DHCP server so that a workstation (WKS01) could automatically receive its IP address, default gateway, and DNS server information. The lab also required verification of the DHCP configuration from the client and the creation of a PowerShell script to display relevant network details in a clean format.

---

## Network Environment
- **Subnet:** `10.0.5.0/24`
- **DHCP Scope Range:** `10.0.5.150 – 10.0.5.175`
- **Firewall / Gateway (pfSense):** `10.0.5.2`
- **DNS Server (Domain Controller):** `10.0.5.5`
- **Client Workstation:** WKS01

---

## Step 1 – DHCP Server Configuration (pfSense)

The DHCP server was configured on the pfSense firewall, which serves as the router for the internal LAN.

### Actions Performed
- Logged into the pfSense web interface.
- Navigated to **Services → DHCP Server → LAN**.
- Enabled the DHCP server on the LAN interface.

### Address Pool Configuration
- **Subnet:** `10.0.5.0/24`
- **Range Start:** `10.0.5.150`
- **Range End:** `10.0.5.175`

This ensured that DHCP only assigned IP addresses within the range required by the lab.

### DHCP Options
- **Gateway:** `10.0.5.2`
- **DNS Server:** `10.0.5.5`
- **Domain Name:** `hermione.local`

All advanced options such as OMAPI, WINS, failover, Static ARP, Dynamic DNS, and MAC address control were left disabled, as they were not required for this lab.

The configuration was saved and applied.

---

## Step 2 – Configure WKS01 to Use DHCP

### Actions Performed
- Logged into WKS01 using the named domain admin account:
wu\wu.dong-adm

- Opened **Network Connections**.
- Edited the Ethernet adapter settings.
- Set IPv4 configuration to:
- Obtain an IP address automatically
- Obtain DNS server address automatically

This allowed the workstation to receive network configuration information directly from the DHCP server.

---

## Step 3 – DHCP Lease Renewal and Verification

To force the workstation to obtain a new DHCP lease, the following commands were run:

```powershell
ipconfig /release
ipconfig /renew
ipconfig /all

Verification Results
The output confirmed:
IPv4 Address: 10.0.5.150
Subnet Mask: 255.255.255.0
Default Gateway: 10.0.5.2
DHCP Server: 10.0.5.2
DNS Server: 10.0.5.5
DHCP Enabled: Yes
This verified that WKS01 was successfully receiving all required network settings from the DHCP server.

Step 4 – PowerShell Script Creation (dhcp_check.ps1)

A PowerShell script was created to display key DHCP and network values in a focused and readable format.

Script Location
C:\Users\wu.dong\Desktop\dhcp_check.ps1

Script Purpose

The script outputs the following:
Named domain user
IPv4 address
DHCP server IP
Default gateway IP
DNS server IP
Step 5 – Running the Script
Initially, the script failed to run because PowerShell was opened in the System32 directory instead of the Desktop.
Corrected Execution Steps

Changed directory to the Desktop:
cd $env:USERPROFILE\Desktop

Executed the script:
.\dhcp_check.ps1
Because script execution was restricted by policy, the script was run using:
powershell -ExecutionPolicy Bypass -File .\dhcp_check.ps1

Script Output

The script successfully displayed:
Named Domain User
IPv4 Address (10.0.5.150)
DHCP Server IP (10.0.5.2)
Gateway IP (10.0.5.2)
DNS IP (10.0.5.5)
This confirmed that the script met all Deliverable 2 requirements.

Troubleshooting
Issue 1 – Script Not Found
Cause: PowerShell was running in C:\Windows\System32 while the script was saved on the Desktop.
Fix: Changed directories to the Desktop or ran the script using the full file path.

Issue 2 – Execution Policy Restriction
Cause: Windows PowerShell blocked unsigned scripts by default.
Fix: Used the -ExecutionPolicy Bypass flag to run the script without permanently changing system security settings.

Issue 3 – Gateway Address Confusion
Cause: Initial assumption that the gateway should be .1.
Resolution: Verified that 10.0.5.2 is the pfSense LAN interface in this environment, making it the correct default gateway.

Final Outcome
DHCP server successfully configured on pfSense.
WKS01 correctly receives IP address, gateway, and DNS automatically.
PowerShell script runs successfully and displays all required values.
All lab deliverables were completed and verified.

The Script:
$namedUser = whoami

$netConfig = Get-NetIPConfiguration |
    Where-Object { $_.NetAdapter.Status -eq "Up" -and $_.IPv4Address } |
    Select-Object -First 1

$ipv4Address = $netConfig.IPv4Address.IPAddress
$gatewayIP = $netConfig.IPv4DefaultGateway.NextHop
$dnsServers = $netConfig.DnsServer.ServerAddresses -join ", "

$dhcpServerLine = ipconfig /all | Select-String "DHCP Server" | Select-Object -First 1
$dhcpServerIP = ($dhcpServerLine -split ":", 2)[1].Trim()

Write-Host "Named Domain User : $namedUser"
Write-Host "IPv4 Address      : $ipv4Address"
Write-Host "DHCP Server IP    : $dhcpServerIP"
Write-Host "Gateway IP        : $gatewayIP"
Write-Host "DNS IP            : $dnsServers"

