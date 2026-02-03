# SYS-265 Project 1 - Pandora FMS (Steps 3-5)

> **Lab environment (what we used)**
> - **Pandora server VM:** `nmon01` (Rocky Linux)  
>   - IP: `10.0.5.11`
> - **Linux client VM:** `web01` (Rocky Linux 9.5)  
>   - IP: `10.0.5.200`
> - **Windows client VM:** `mgmt01` (Windows Server)  
>   - IP: `10.0.5.10`
> - **Pandora web console (working):** `http://10.0.5.11:8080/pandora_console/`
> - **Tentacle / Agent port:** `41121`

---

## 📋 Table of Contents

- [Step 3 — Access Pandora Console + Create Agents (Problems + Fixes)](#step-3--access-pandora-console--create-agents-problems--fixes)
- [Step 4 — Monitoring + Alerts (Ping troubleshooting included)](#step-4--monitoring--alerts-ping-troubleshooting-included)
- [Step 5 — Install Pandora Agent on web01 + Explain Auto Modules + Trigger Disk Event](#step-5--install-pandora-agent-on-web01--explain-auto-modules--trigger-disk-event)
- [Pros and Cons - Would You Recommend It?](#-pros-and-cons---would-you-recommend-it)

---

## 🌐 Step 3 — Access Pandora Console + Create Agents (Problems + Fixes)

### 3.1 Problem: Wrong URL / Port at first

**What happened**

- We tried this first and it did **not** work:
  - `http://10.0.5.11/pandora_console/`
- We also tried:
  - `http://10.0.5.11:8080/pandora_console/install.php`
  - Result: **File not found**
- At one point Pandora showed **DATABASE ERROR** (DB not ready yet during startup).

**Why**

- Pandora was exposed on **8080**, not plain **80**.
- `install.php` wasn't used for this deployment build.
- The database error was during container warm-up.

### 3.2 – Troubleshooting: Fix Broken Pandora Stack

### Problem

The initial Pandora deployment failed because:
- The Docker image wouldn't pull (incorrect image name)
- The web UI was not accessible on the expected port

### Fix: Remove the broken stack and replace it with the official working Pandora stack

We shut down and removed the broken deployment, then updated the compose to use a working official image.

### Stop/remove old Pandora stack
```bash
cd /opt/pandora
docker compose down
docker ps
```

### Check what image was being used (wrong one)
```bash
grep -n "image:" /opt/pandora/docker-compose.yml
```

### Updated compose file (working)

We changed the image to a working one that pulled successfully:

**Uses** `pandorafms/pandorafms-open-stack-el8:latest`

**Also exposes the web UI using** `8080:80`
```yaml
services:
  pandora:
    image: pandorafms/pandorafms-open-stack-el8:latest
    container_name: pandora_fms
    restart: unless-stopped
    ports:
      - "8080:80"
      - "41121:41121"
    volumes:
      - pandora_data:/var/lib/mysql
      - pandora_conf:/etc/pandora
      - pandora_console:/var/www/html/pandora_console

volumes:
  pandora_data:
  pandora_conf:
  pandora_console:
```

### Why we think the old one broke (best guess):

- The first image wouldn't pull, so the container never built right.
- Also, the final working web access required using port **8080**, which we did not originally use. After switching to the official stack and mapping **8080:80**, Pandora's web UI became reachable.

### Pull and start the new stack:
```bash
docker compose pull
docker compose up -d
```


### 3.3 – Confirm Pandora is running

### Check containers:
```bash
docker ps
```

### Check logs:
```bash
docker compose logs --tail=120
```

### Check listening ports (important for debugging):
```bash
ss -lntp | egrep ':80|:8080|:41121'
```

### Result:

Pandora web UI worked at:

- `http://10.0.5.11:8080/pandora_console/`

---
### 3.4 Confirm OS + IPs before creating agents

**web01**
```bash
cat /etc/os-release
ip -4 addr
```

**Result:** Rocky Linux 9.5, IP `10.0.5.200`

**mgmt01**
```cmd
ipconfig
```

**Result:** IPv4 `10.0.5.10`, gateway `10.0.5.2`

### 3.5 Create agents in Pandora (UI)

**UI path**

**Resources → Manage agents → Create agent**

**Agents created**

1. **web01-wu.dong**
   - IP: `10.0.5.200`
   - OS: Linux

2. **mgmt01-wu.dong**
   - IP: `10.0.5.10`
   - OS: Windows

**Result**

Agents appeared in **Resources → View agents**

---

## 📊 Step 4 — Monitoring + Alerts (Ping troubleshooting included)

### 4.1 Create Ping module for web01

**UI path**

**Resources → Manage agents → web01-wu.dong → Modules → Create module**

**Select module type:** Create a new network server module

**Type:** Remote ICMP network agent (boolean data)

**Values**

- **Name:** `Ping - web01`
- **Target IP:** `10.0.5.200`
- **Interval:** 5 minutes

### 4.2 Create Ping module for mgmt01

**Values**

- **Name:** `Ping - mgmt01`
- **Target IP:** `10.0.5.10`
- **Interval:** 5 minutes

### 4.3 Problem: Ping to 10.0.5.10 failed at first

**What we saw**

- Pandora Ping module showed **CRITICAL**
- Ping from Pandora server failed initially:
```bash
# on nmon01
ping -c 4 10.0.5.10
```

**Result**
```
100% packet loss
```

**Why**

Windows Firewall blocked inbound ICMP echo requests.

### 4.4 Fix: Allow ICMP on Windows (mgmt01)

**Command used (mgmt01 PowerShell)**
```powershell
netsh advfirewall firewall add rule name="Allow ICMPv4 - In" protocol=icmpv4:8,any dir=in action=allow
```

**Why:** allow inbound ICMPv4 ping

**Verify from nmon01**
```bash
ping -c 4 10.0.5.10
ping -c 4 10.0.5.200
```

**Result:** both pings succeeded (0% loss after fix)

### 4.5 Create Alerts for Ping modules + verify events

**Issue we hit**

On the general "create alert" screen, the Module dropdown didn't populate.

**Fix**

We used the agent-specific alert view where module selection worked:

**Resources → Manage agents → (agent) → Alerts**

**Alert setup (example)**

- **Agent:** `mgmt01-wu.dong`
- **Module:** `Ping - mgmt01`
- **Template:** Critical condition
- **Add alert**

**Result**

After reboot / connectivity change, Pandora created events:
- **fired** (critical)
- **recovered** (back to normal)

**Where we checked events**

**Events → Events list**

✅ We confirmed events like:
- `Module 'Ping - web01' is going to CRITICAL (0)`
- `Module 'Ping - web01' is going to NORMAL (1)`
- same idea for mgmt01

---

## 🔧 Step 5 — Install Pandora Agent on web01 + Explain Auto Modules + Trigger Disk Event

### 5.1 What "agent install" did for web01 (important explanation)

**Before the agent install**, Pandora could only do agentless checks, like Ping (ICMP) from the server.

**After installing and starting the Pandora agent on web01**, this is what changed:

1. The agent runs on `web01` and collects local system data (CPU, disk, network, processes, etc.).

2. It sends that data to the Pandora server at:
   - `10.0.5.11` on port `41121` using `transfer_mode tentacle`.

3. Once Pandora receives the agent data, Pandora automatically shows a bunch of modules under that agent because:
   - the agent is sending pre-defined "module results" (built-in/default checks),
   - and Pandora creates/updates modules based on what the agent reports.

**In simple terms**

We created the `web01` agent entry in the Pandora UI first, but it had no real metrics yet. When we installed and started the Pandora agent daemon on `web01`, it began pushing system metrics to the Pandora server. Pandora automatically populated `web01` with many monitoring modules because the agent reports built-in checks (CPU, disk, network, etc.) during each contact interval.

### 5.2 Configure web01 agent to talk to Pandora server

We edited the agent config and pointed it at the Pandora server.

**Key values we used:**
```
server_ip 10.0.5.11
server_port 41121
transfer_mode tentacle
```

**Note**

- We used `vi` because `nano` was not installed.
- We first got a write error (E212) when not using `sudo`.
- **Fix:** open the file with `sudo` when editing.

### 5.3 Start the agent and verify it is running

**Check the service exists:**
```bash
systemctl list-unit-files | grep -i pandora
```

**Start + confirm status:**
```bash
sudo systemctl start pandora_agent_daemon.service
sudo systemctl status pandora_agent_daemon.service --no-pager
```

**Confirm the process:**
```bash
ps aux | grep -i pandora_agent | grep -v grep
```

**Check logs:**
```bash
sudo tail -n 30 /var/log/pandora/pandora_agent.log
```

**What we saw**

- The agent was running and logging configuration lines.
- Some log messages (remote config / FIM) appeared, but they did not stop the agent from working.

### 5.4 Confirm web01 can reach Pandora Tentacle port
```bash
curl -v telnet://10.0.5.11:41121
```

**Result**

Connected successfully, meaning the network path to the Pandora server port was open.

### 5.5 Where did the web01 modules come from and how do we know they are tracking data?

After the agent started contacting the server, we went to:

- **Resources → View agents → web01**

and also:

- **Resources → Manage agents → web01 → Modules**

**What happened**

- Many modules appeared (CPU load, disk usage, network usage, etc.).
- These modules weren't manually created one-by-one.
- They were created because the Pandora agent provides built-in checks and Pandora displays them under the agent.

**Important note about Disk module**

- The `DiskUsed_/` (DataUsed_/ style disk usage module) was already present after the agent began reporting.
- We did not build that module from scratch.
- We proved it was tracking real data by comparing:
  - the Linux command output from `df -h /`
  - to the disk module percentage shown in Pandora.
- As we filled disk space, the module value changed and eventually triggered CRITICAL, proving it was actively tracking.

**Verify disk % from Linux:**
```bash
df -h /
```

### 5.6 Trigger a disk threshold event (prove monitoring + alerts)

We filled disk space using temporary files in `/tmp`:
```bash
fallocate -l 5G /tmp/diskfill1.img || dd if=/dev/zero of=/tmp/diskfill1.img bs=1M count=5120
```

We repeated with additional files (diskfill2, diskfill3, etc.) while checking usage:
```bash
df -h /
```

**Result**

- Disk usage increased until it reached high usage and eventually:
  - `No space left on device`
- Pandora's disk module (`DiskUsed_/`) updated and went CRITICAL.
- Pandora generated an event:
  - **fired** (Critical condition) assigned to (DiskUsed_/)
  - module changed to CRITICAL (red)

✅ **This confirmed:**
- `web01` agent is sending real system metrics
- disk module is tracking live data
- thresholds and events are functioning correctly

---

## 💭 Pros and Cons - Would You Recommend It?

### Pros

- **All-in-one monitoring:** can watch servers, services, network devices, and apps from one dashboard.
- **Lots of monitoring methods:** supports agents, SNMP, WMI, ICMP/ping checks, and custom checks.
- **Good alerting + event tracking:** clear "fired/recovered" events and templates, which is helpful for troubleshooting.
- **Flexible dashboards/reports:** you can build views for what your team actually cares about.
- **Works well in labs:** the Docker setup makes it quick to deploy and reset.

### Cons

- **Setup can be confusing at first:** containers, ports, and initial configuration can cause issues (we hit DB/port problems).
- **UI has a learning curve:** lots of menus and options, easy to get lost when you're new.
- **Agent deployment takes extra work:** you need to install/configure agents on each host (and fix config/ports/firewall).
- **Some advanced features are limited in the free/open version** compared to enterprise features.

### Would we recommend it?

**Yes**, I would recommend it for a **small/medium environment or a lab**. I would recommend Pandora FMS because it's powerful, flexible, and supports multiple monitoring styles with the agent + SNMP + ping in one place. For a **large enterprise**, I'd still recommend it if the team is okay with the learning curve and wants a highly customizable platform, but they may also compare it against tools with simpler setup/UX.

---