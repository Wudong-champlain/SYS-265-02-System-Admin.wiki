# SYS-265 Automation with Ansible
> **Lab Goal:** Build an Ansible automation environment with a Linux controller running Ansible, two Linux targets (ansible1, ansible2), two Windows targets (mgmt01, wks01) automated over OpenSSH + PowerShell. Deploy Webmin on ansible2, Galaxy role Nginx on ansible1, and Windows apps (Firefox, 7zip, Notepad++) via Chocolatey using Ansible.

This tech journal is written so a brand-new student can complete the entire lab by following it exactly. It includes **all important commands**, **where to run them**, **what they do**, **what you should see**, and the **problems + fixes** that actually happened during my run.

---

## 📋 Table of Contents

- [Lab Environment Reference](#-lab-environment-reference)
- [Quick Notes](#-quick-notes)
- [STEP 1 — Build 3 Linux VMs and get DNS working](#step-1--build-3-linux-vms-and-get-dns-working)
- [DELIVERABLE 1 — DNS + reachability checks](#deliverable-1--dns--reachability-checks)
- [DELIVERABLE 2 — Switch to deployer](#deliverable-2--switch-to-deployer)
- [DELIVERABLE 3 — Install Ansible on controller](#deliverable-3--install-ansible-on-controller)
- [STEP 2 — SSH key automation for Linux targets](#step-2--ssh-key-automation-for-linux-targets)
- [DELIVERABLE 4 — Prove SSH key login works](#deliverable-4--prove-ssh-key-login-works)
- [STEP 3 — Inventory + Ad-hoc test](#step-3--inventory--ad-hoc-test)
- [DELIVERABLE 5 — Run an ad-hoc Ansible command](#deliverable-5--run-an-ad-hoc-ansible-command)
- [DELIVERABLE 6 — Install Webmin on ansible2](#deliverable-6--install-webmin-on-ansible2)
- [DELIVERABLE 7 — Install Galaxy role (Nginx) to ansible1](#deliverable-7--install-galaxy-role-nginx-to-ansible1)
- [DELIVERABLE 8 — Prove nginx works from a client view](#deliverable-8--prove-nginx-works-from-a-client-view)
- [STEP 4 — Windows automation over SSH](#step-4--windows-automation-over-ssh)
- [DELIVERABLE 9 — SSH into MGMT01 from controller](#deliverable-9--ssh-into-mgmt01-from-controller)
- [DELIVERABLE 10 — win_ping to MGMT01](#deliverable-10--win_ping-to-mgmt01)
- [DELIVERABLE 11 — win_ping to BOTH MGMT01 and WKS01](#deliverable-11--win_ping-to-both-mgmt01-and-wks01)
- [DELIVERABLE 12 — Install apps using Chocolatey](#deliverable-12--install-apps-using-chocolatey)
- [DELIVERABLE 13 — Verify Notepad++ installed on MGMT01](#deliverable-13--verify-notepad-installed-on-mgmt01)
- [Reflection](#-reflection)

---

## 🌐 Lab Environment Reference

### Network Settings

- **Subnet:** `10.0.5.0/24`
- **Gateway:** `10.0.5.2`
- **DNS:** `10.0.5.5`
- **Search domain:** `wu.local`

### Hosts + IPs

| Host | OS | IP | Notes |
|---|---|---:|---|
| controller.wu.local | Ubuntu 24.04 | 10.0.5.90 |
| ansible1.wu.local | Rocky/RHEL | 10.0.5.91 |
| ansible2.wu.local | Rocky/RHEL | 10.0.5.92 |
| mgmt01.wu.local | Windows | 10.0.5.10 |
| wks01.wu.local | Windows | 10.0.5.150 |

---

## 💡 Quick Notes

### Why do I see `$` vs `#` on Linux?

- `$` = regular user
- `#` = root

**Check current user:**
```bash
whoami
```

**Get a root shell (if needed):**
```bash
sudo -i
```

### SSH key note

`ssh-copy-id` is a Linux command. It will not work in Windows PowerShell.

Do not paste your full public key manually if `ssh-copy-id` works.

---

## 🔧 STEP 1 — Build 3 Linux VMs and get DNS working

### STEP 1.1 — Controller static network Ubuntu 24.04 netplan

**Run on: controller**

**1) Confirm interface name + OS**
```bash
ip -br link
cat /etc/os-release
```

**Expected:** interface `ens18` is UP.

**2) Check netplan file**
```bash
ls -l /etc/netplan/
```

**Expected:** `50-cloud-init.yaml`

**3) Backup + edit netplan**
```bash
sudo cp /etc/netplan/50-cloud-init.yaml /etc/netplan/50-cloud-init.yaml.bak
sudo nano /etc/netplan/50-cloud-init.yaml
```

**Paste:**
```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens18:
      dhcp4: no
      addresses:
        - 10.0.5.90/24
      routes:
        - to: default
          via: 10.0.5.2
      nameservers:
        addresses:
          - 10.0.5.5
        search:
          - wu.local
```

**4) Apply netplan safely**
```bash
sudo netplan try
sudo netplan apply
```

**5) Prevent cloud-init from overwriting network on reboot**
```bash
sudo nano /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
```

**Put exactly:**
```yaml
network: {config: disabled}
```

**6) Verify controller IP + route + DNS**
```bash
ip -br a
ip r
resolvectl status | head -n 30
```

**Expected:**
- `ens18` has `10.0.5.90/24`
- default route via `10.0.5.2`
- DNS includes `10.0.5.5`

---

### STEP 1.2 — ansible1 + ansible2 static network (Rocky/RHEL with nmtui)

**Run on: ansible1 AND ansible2**

**1) Install nmtui (NetworkManager TUI)**
```bash
sudo dnf install -y NetworkManager-tui
sudo systemctl enable --now NetworkManager
```

**2) Configure static networking with nmtui**
```bash
sudo nmtui
```

**Inside nmtui:**

- Edit a connection
- Select the connection (ens18)
- IPv4 Configuration: Manual

**Fill in:**

**ansible1:**
- Address: `10.0.5.91/24`
- Gateway: `10.0.5.2`
- DNS servers: `10.0.5.5`
- Search domains: `wu.local`

**ansible2:**
- Address: `10.0.5.92/24`
- Gateway: `10.0.5.2`
- DNS servers: `10.0.5.5`
- Search domains: `wu.local`

**3) The ONLY 4 nmtui checkboxes I enabled (per my screenshot)**

- Ignore automatically obtained DNS parameters
- Require IPv4 addressing for this connection
- Automatically connect
- Available to all users

**4) Verify on each host**
```bash
ip -br a
ip r
cat /etc/resolv.conf
```

---

### STEP 1.3 — DNS A records (AD01)

**Run on: AD01 DNS Manager GUI**

Create A records:

- `controller` → `10.0.5.90`
- `ansible1` → `10.0.5.91`
- `ansible2` → `10.0.5.92`

---

## ✅ DELIVERABLE 1 — DNS + reachability checks

**Run on: controller**
```bash
ping -c 2 ansible1.wu.local
ping -c 2 ansible2.wu.local
ping -c 2 champlain.edu
```

**What this proves:** routing + DNS + hostname resolution + internet.

---

## 👤 DELIVERABLE 2 — Switch to deployer

**Run on: controller**
```bash
sudo su - deployer
```

**What this proves:** you can switch into the automation account.

**Note:**

In my run, I used `wu` later, but follow the lab requirement if it demands `deployer`.

---

## 📦 DELIVERABLE 3 — Install Ansible on controller

**Run on: controller**
```bash
sudo apt update
sudo apt install -y ansible
ansible --version
```

**What this proves:** controller is ready to run Ansible.

---

## 🔐 STEP 2 — SSH key automation for Linux targets

### STEP 2.1 — Make sure ansible folder exists

**Run on: controller**
```bash
mkdir -p ~/ansible/roles
cd ~/ansible
pwd
```

**Expected:** `/home/wu/ansible` (or your user home)

---

### STEP 2.2 — SSH key setup as wu (Linux to Linux)

**Run on: controller**

**If wu home is missing (only if needed):**
```bash
sudo mkdir -p /home/wu
sudo chown wu:wu /home/wu
sudo chmod 700 /home/wu
getent passwd wu
```

**Switch to wu:**
```bash
sudo su - wu
```

**Generate key:**
```bash
ssh-keygen -t rsa -b 4096
```

**Start agent + add key:**
```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_rsa
ssh-add -l
```

**Copy key to targets:**
```bash
ssh-copy-id wu@ansible1.wu.local
ssh-copy-id wu@ansible2.wu.local
```

---

## ✅ DELIVERABLE 4 — Prove SSH key login works

**Run on: controller**
```bash
ssh wu@ansible1.wu.local
exit
ssh wu@ansible2.wu.local
exit
```

**What this proves:** passwordless SSH from controller to both Linux targets.

---

## 📝 STEP 3 — Inventory + Ad-hoc test

### STEP 3.1 — Create inventory.txt

**Run on: controller**
```bash
nano ~/ansible/inventory.txt
```

**Paste:**
```ini
[linux]
ansible1.wu.local
ansible2.wu.local

[webmin]
ansible2.wu.local
```

---

## ✅ DELIVERABLE 5 — Run an ad-hoc Ansible command

**Run on: controller**
```bash
cd ~/ansible
ansible all -i inventory.txt -a "uptime"
```

**What this proves:** Ansible can connect and run commands on Linux targets.

---

## 🌐 DELIVERABLE 6 — Install Webmin on ansible2

### Step 6.1 — Create roles/webmin.yml

**Run on: controller**
```bash
cd ~/ansible
cat > roles/webmin.yml <<'YAML'
- name: Install and enable Webmin
  hosts: webmin
  become: true
  tasks:
    - name: Install dependencies
      dnf:
        name:
          - curl
          - perl
          - firewalld
        state: present

    - name: Import Webmin GPG key
      rpm_key:
        state: present
        key: https://download.webmin.com/jcameron-key.asc

    - name: Create Webmin repo file
      copy:
        dest: /etc/yum.repos.d/webmin.repo
        mode: '0644'
        content: |
          [Webmin]
          name=Webmin Distribution Neutral
          mirrorlist=https://download.webmin.com/download/yum/mirrorlist
          enabled=1
          gpgcheck=1
          gpgkey=https://download.webmin.com/jcameron-key.asc

    - name: Install Webmin
      dnf:
        name: webmin
        state: present
        update_cache: true

    - name: Enable and start firewalld
      systemd:
        name: firewalld
        enabled: true
        state: started

    - name: Enable and start Webmin
      systemd:
        name: webmin
        enabled: true
        state: started

    - name: Open firewall port 10000/tcp
      firewalld:
        port: 10000/tcp
        permanent: true
        state: enabled
        immediate: true
YAML
```

### Step 6.2 — Run it
```bash
ansible-playbook -i inventory.txt roles/webmin.yml
```

### Step 6.3 — Verify
```bash
curl -k https://ansible2.wu.local:10000 | head
```

**Browser:**
```
https://ansible2.wu.local:10000
```

**What this proves:** Webmin installed and reachable.

---

## 🔧 DELIVERABLE 7 — Install Galaxy role (Nginx) to ansible1

### Step 7.1 — Install role
```bash
cd ~/ansible
ansible-galaxy role install geerlingguy.nginx -p roles
```

### Step 7.2 — Create playbook
```bash
cat > ~/ansible/roles/nginx_ansible1.yml <<'YAML'
- name: Install Nginx on ansible1 using Galaxy role
  hosts: ansible1.wu.local
  become: true
  roles:
    - geerlingguy.nginx
YAML
```

### Step 7.3 — Run playbook
```bash
ansible-playbook -i ~/ansible/inventory.txt ~/ansible/roles/nginx_ansible1.yml
```

### What happened to me (real issue) + what I ran

Nginx initially failed to start (service timeout). Troubleshoot on ansible1:
```bash
ssh wu@ansible1.wu.local
sudo systemctl status nginx --no-pager -l
sudo journalctl -xeu nginx --no-pager | tail -n 80
sudo ss -tulpn | grep ':80' || true
sudo nginx -t
exit
```

Re-run the playbook after fixing until recap shows `failed=0`.

**What this proves:** Galaxy role ran successfully and nginx is configured.

---

## ✅ DELIVERABLE 8 — Prove nginx works from a client view

**Open HTTP firewall + test:**
```bash
ssh wu@ansible1.wu.local "sudo firewall-cmd --add-service=http --permanent && sudo firewall-cmd --reload"
curl -I http://ansible1.wu.local | head
```

**What this proves:** service is reachable.

---

## 🪟 STEP 4 — Windows automation over SSH

### STEP 4.1 — Inventory setup BEFORE Deliverable 9

This is the inventory layout we used before Dev 9 where:
- MGMT01 uses `wu.dong-adm`
- WKS01 uses `wu.dong`

**Run on controller:**
```bash
nano ~/ansible/inventory.txt
```

**Use this Windows section and replace `<your_passwd>`:**
```ini
[windows_mgmt]
mgmt01.wu.local

[windows_wks]
wks01.wu.local

[windows:children]
windows_mgmt
windows_wks

[windows_mgmt:vars]
ansible_connection=ssh
ansible_shell_type=powershell
ansible_user=wu.dong-adm
ansible_password=<your_passwd>

[windows_wks:vars]
ansible_connection=ssh
ansible_shell_type=powershell
ansible_user=wu.dong
ansible_password=<your_passwd>
```

**Confirm file:**
```bash
cat ~/ansible/inventory.txt
```

---

## ✅ DELIVERABLE 9 — SSH into MGMT01 from controller

### 9.1 Allow ping on MGMT01 (if needed)

**Run on MGMT01 Admin PowerShell:**
```powershell
New-NetFirewallRule -DisplayName "Allow ICMPv4 Echo" -Protocol ICMPv4 -IcmpType 8 -Direction Inbound -Action Allow
```

### 9.2 Install OpenSSH Server on MGMT01
```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
```

### 9.3 Force SSH to launch PowerShell (important for Ansible)
```powershell
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
Restart-Service sshd
```

### 9.4 SSH from controller

**Run on controller:**
```bash
ssh <windows_admin_user>@mgmt01.wu.local
exit
```

---

## ✅ DELIVERABLE 10 — win_ping to MGMT01

### Fix: Add MGMT01 fingerprint to known_hosts

**Run on controller:**
```bash
cd ~/ansible
ssh-keyscan -H mgmt01.wu.local >> ~/.ssh/known_hosts
ssh-keyscan -H 10.0.5.10 >> ~/.ssh/known_hosts
```

**Run win_ping:**
```bash
ansible windows_mgmt -i inventory.txt -m win_ping
```

---

## ✅ DELIVERABLE 11 — win_ping to BOTH MGMT01 and WKS01

### 11.1 Confirm WKS01 network config

**Run on WKS01:**
```cmd
ipconfig /all
```

Confirm WKS01 shows `10.0.5.150`, GW `10.0.5.2`, DNS `10.0.5.5`, domain `wu.local`.

### 11.2 Allow ping to WKS01

**Run on WKS01 Admin PowerShell:**
```powershell
New-NetFirewallRule -DisplayName "Allow ICMPv4 Echo" -Protocol ICMPv4 -IcmpType 8 -Direction Inbound -Action Allow
```

### 11.3 Install OpenSSH Server on WKS01 and fix BITS

**Check OpenSSH state:**
```powershell
Get-WindowsCapability -Online | Where-Object Name -like "OpenSSH.Server*" | Select Name, State
```

**Expected:**
- before install: `NotPresent`
- after install: `Installed`

**Confirm internet:**
```powershell
Test-NetConnection download.windowsupdate.com -Port 443
Test-NetConnection www.microsoft.com -Port 443
```

**Expected:** `TcpTestSucceeded : True`

**Check services:**
```powershell
sc.exe query bits
sc.exe query wuauserv
```

In my run, BITS was STOPPED, which caused install hangs.

**Fix and start BITS:**
```powershell
sc.exe config bits start= delayed-auto
sc.exe start bits
sc.exe query bits
```

**Expected after fix:** `STATE : 4 RUNNING`

**Why DISM:**

`Add-WindowsCapability` can hang. DISM installs the capability more reliably.

**Install OpenSSH using DISM:**
```powershell
dism /online /Add-Capability /CapabilityName:OpenSSH.Server~~~~0.0.1.0
```

**Start sshd + enable:**
```powershell
Start-Service sshd
Set-Service sshd -StartupType Automatic
Get-Service sshd
```

**Allow inbound TCP 22:**
```powershell
New-NetFirewallRule -Name "OpenSSH-Server-In-TCP" -DisplayName "OpenSSH Server (sshd)" -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
```

**Verify listening:**
```powershell
netstat -ano | findstr ":22"
```

**Verify from controller:**
```bash
nc -vz 10.0.5.150 22
```

### 11.4 Add WKS01 fingerprint to controller known_hosts
```bash
ssh-keyscan -H wks01.wu.local >> ~/.ssh/known_hosts
ssh-keyscan -H 10.0.5.150 >> ~/.ssh/known_hosts
```

### 11.5 Fix "Parameter format not correct - ;" (CMD vs PowerShell)

**Force PowerShell as the SSH default shell:**
```powershell
New-Item -Path HKLM:\SOFTWARE\OpenSSH -Force | Out-Null
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
Restart-Service sshd
```

**Final Dev 11 command:**
```bash
ansible windows -i inventory.txt -m win_ping
```

**Expected:** both pong

---

## 📦 DELIVERABLE 12 — Install apps using Chocolatey

### IMPORTANT: The admin-user problem happened BEFORE the Chocolatey fix

At first, WKS01 used `wu.dong` (non-admin), and Chocolatey installs failed.

**Fix was:**
- Ensure `wu.dong-adm` exists on WKS01 and is an Administrator
- Temporarily update inventory so WKS01 uses `wu.dong-adm` during installs

### 12.1 Make sure wu.dong-adm is an Administrator on WKS01

**Run on WKS01 Admin PowerShell:**
```powershell
net localgroup administrators
net localgroup administrators "WU\wu.dong-adm" /add
```

### 12.2 NEW inventory for Deliverable 12 installs

**Run on controller:**
```bash
nano ~/ansible/inventory.txt
```

**Update the user to admin for install time:**
```ini
[windows]
mgmt01.wu.local
wks01.wu.local

[windows_wks:vars]
ansible_connection=ssh
ansible_shell_type=powershell
ansible_user=wu.dong-adm
ansible_password=<your_passwd>
```

### 12.3 Create windows software playbook

**Run on controller:**
```bash
nano ~/ansible/roles/windows_software.yml
```

**Paste:**
```yaml
- name: Install Windows applications with Chocolatey
  hosts: windows
  tasks:
    - name: Install Firefox, 7zip, and Notepad++
      win_chocolatey:
        name:
          - firefox
          - 7zip
          - notepadplusplus
        state: present
```

### 12.4 Run playbook
```bash
cd ~/ansible
ansible-playbook -i inventory.txt roles/windows_software.yml
```

### 12.5 Chocolatey BROKE on WKS01 (what happened + fix)

**Problem:** Ansible bootstrap said `choco.exe` missing.

**Check file:**
```bash
ansible wks01.wu.local -i inventory.txt -m win_shell -a "dir C:\ProgramData\chocolatey\bin\choco.exe"
```

Manual install script said "existing chocolatey detected" (broken partial install).

**Fix: remove broken Chocolatey and reinstall.**

**Run on WKS01 Admin PowerShell:**
```powershell
Remove-Item -Recurse -Force C:\ProgramData\chocolatey -ErrorAction SilentlyContinue
Remove-Item -Recurse -Force "$env:ALLUSERSPROFILE\chocolatey" -ErrorAction SilentlyContinue
Remove-Item -Recurse -Force "$env:TEMP\chocolatey" -ErrorAction SilentlyContinue
shutdown /r /t 0
```

**After reboot reinstall:**
```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force;
[System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072;
iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

**Verify from controller:**
```bash
ansible wks01.wu.local -i inventory.txt -m win_shell -a "dir C:\ProgramData\chocolatey\bin\choco.exe"
```

**Re-run playbook:**
```bash
ansible-playbook -i inventory.txt roles/windows_software.yml
```

---

## ✅ DELIVERABLE 13 — Verify Notepad++ installed on MGMT01

Chocolatey v2.6 removed `--local-only`. Use:

**Run on MGMT01 PowerShell:**
```powershell
choco list
```

**Expected:** `notepadplusplus` appears in the installed packages list.

---

## 💡 Reflection

This lab showed that automation only works smoothly when DNS, static IPs, and SSH are stable. Linux automation became easy after SSH keys and inventory were correct. Windows automation needed extra troubleshooting because OpenSSH, BITS, firewall rules, known_hosts trust, and forcing PowerShell as the SSH shell all had to be correct. Once fixed, Ansible worked reliably for win_ping and Chocolatey installs.

---