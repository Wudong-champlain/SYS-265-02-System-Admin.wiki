# SYS-265 Docker Lab - docker01

> **Lab Goal:** Set up an Ubuntu Docker VM (**docker01**) on the SYS-265 network, confirm SSH access from **mgmt01** using **hostname**, install Docker, run/test containers, and deploy WordPress with Docker Compose.

---

## 📋 Table of Contents

- [Lab Environment](#-lab-environment)
- [Netplan Network Configuration (docker01)](#-netplan-network-configuration-docker01)
- [Issue Encountered (Main Problem)](#-issue-encountered-main-problem)
- [Deliverable 1 — SSH from mgmt01 using hostname + sudo + ping](#deliverable-1--ssh-from-mgmt01-using-hostname--sudo--ping)
- [Docker Installation (Ubuntu 24.04.2 "noble")](#-docker-installation-ubuntu-24042-noble)
- [Deliverables 2-11](#-deliverables-2-11)
- [Reflection](#-reflection)

---

## 🌐 Lab Environment

### Systems Used

- **fw01**: pfSense firewall  
  - WAN: `10.0.17.119/24`  
  - LAN: `10.0.5.2/24`
- **ad01**: AD DS + DNS server (`10.0.5.5`)
- **mgmt01**: management Windows Server (SSH + browser tests)
- **wks01**: Windows workstation (connectivity tests)
- **docker01**: Ubuntu 24.04.2 LTS Docker host (target)

### Network / DNS

- **Domain**: `wu.local`
- **DNS**: `10.0.5.5` (ad01)
- **Gateway**: `10.0.5.2` (fw01 LAN)
- **docker01 static IP**: `10.0.5.12/24`
- **Hostname/DNS record**: `docker01`

---

## 🔧 Netplan Network Configuration (docker01)

### Goal

Configure docker01 with a static IP on interface `ens18` so it can reach the gateway, DNS, and be reachable by hostname from mgmt01.

### Steps

**1. Identified interface name:**
```bash
ip a
```

Confirmed the primary interface was `ens18`.

**2. Edited the netplan configuration:**
```bash
sudo nano /etc/netplan/00-installer-config.yaml
```

**3. Applied this configuration:**
```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens18:
      dhcp4: no
      addresses: [10.0.5.12/24]
      nameservers:
        addresses: [10.0.5.5]
        search: [wu.local]
      routes:
        - to: default
          via: 10.0.5.2
```

**4. Fixed file permissions (removes "too open" warning):**
```bash
sudo chown root:root /etc/netplan/00-installer-config.yaml
sudo chmod 600 /etc/netplan/00-installer-config.yaml
```

**5. Generated and applied netplan:**
```bash
sudo netplan generate
sudo netplan apply
```

**6. Verified IP, route, and DNS resolver:**
```bash
ip a
ip r
resolvectl status
```

**7. Verified connectivity:**
```bash
ping -c 2 10.0.5.2
ping -c 2 10.0.5.5
ping -c 2 champlain.edu
```

---

## 🔧 Issue Encountered (Main Problem)

### Symptom

Even though docker01 had the correct static IP configuration, it initially could not reach the LAN gateway or DNS:

- `ping 10.0.5.2` failed with `Destination Host Unreachable`
- `ip neigh` showed ARP entries as `INCOMPLETE` for the gateway and DNS (no ARP replies)

**Example command used to confirm:**
```bash
ip neigh
```

### Root Cause

The docker01 VM was originally placed under the wrong SYS-265 section in Proxmox (section mismatch). This caused a Layer 2 isolation issue where docker01 could not ARP the gateway/DNS even though the IP settings looked correct.

### Fix

Cyber Admin moved/placed docker01 into the correct **SYS-265-02** location and on the correct SYS-265-02 LAN bridge (**SYS02044**). After the move:

- ARP resolution began working normally
- docker01 could ping `10.0.5.2` and `10.0.5.5`
- SSH from mgmt01 to `docker01.wu.local` worked normally

---

## 📝 Deliverable 1 — SSH from mgmt01 using hostname + sudo + ping

**Requirement:** SSH into docker01 from mgmt01 using hostname, elevate with sudo, then ping champlain.edu.

### Steps

**1. Created/verified DNS A record on AD01:**
```
docker01 → 10.0.5.12
```

**2. From mgmt01, connected using hostname:**
```bash
ssh wu@docker01.wu.local
```

**3. Elevated privileges:**
```bash
sudo -i
```

**4. Verified outbound connectivity:**
```bash
ping -c 4 champlain.edu
```

---

## 🐳 Docker Installation (Ubuntu 24.04.2 "noble")

### Issue: Docker packages not available (no installation candidate)

When attempting installation at first, APT returned messages like:
```
Package docker-ce has no installation candidate
Missing containerd.io, docker-compose-plugin, etc.
```

### Fix: Add Docker official APT repository for Ubuntu noble

**1. Removed any existing/broken repo entries:**
```bash
sudo rm -f /etc/apt/sources.list.d/docker.list
sudo rm -f /etc/apt/keyrings/docker.gpg
```

**2. Installed prerequisites and created keyrings folder:**
```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
```

**3. Added Docker GPG key:**
```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```

**4. Added the Docker repo for Ubuntu 24.04 (noble):**
```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu noble stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

**5. Updated and installed Docker:**
```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

---

## 📦 Deliverables 2-11

### Deliverable 2 — Confirm Docker service is running
```bash
sudo systemctl status docker --no-pager
```

---

### Deliverable 3 — Confirm sudo user can view Docker version
```bash
docker version
```

---

### Deliverable 4 — Run hello-world + explain what happened

**Command:**
```bash
docker run hello-world
```

**Explanation:**

Docker pulled the `hello-world` image (if it was not already present), created a container from it, ran the container to print the confirmation message, and then the container exited.

---

### Deliverable 5 — docker compose version
```bash
docker compose version
```

---

### Deliverable 6 — Arch hello message + list images
```bash
docker run --rm archlinux:latest /bin/echo "HELLO SYS-265"
docker images
```

---

### Deliverable 7 — Kernel inside vs outside container

**Host:**
```bash
cat /etc/lsb-release
uname -a
```

**Container:**
```bash
docker run -it ubuntu bash
uname -a
exit
```

**Answer:**

Containers share the host kernel, so the kernel version shown inside the container matches the host kernel.

---

### Deliverable 8 — Meaning of -d and -P

- **`-d`** runs the container in detached mode (background).
- **`-P`** publishes all exposed container ports to random high ports on the host.

---

### Deliverable 9 — Browse from mgmt01 to docker01 using PortX

**Started the app:**
```bash
docker run -d -P docker/getting-started
docker ps
```

From the `docker ps` output, noted the host port mapped to container port 80 (PortX).

**From mgmt01, browsed to:**
```
http://docker01.wu.local:PORTX
```

**Stopped the container:**
```bash
docker stop <container_id>
```

---

### Deliverable 10 — WordPress with Docker Compose (port 8080)

**1. Created working directory:**
```bash
mkdir -p ~/wordpress
cd ~/wordpress
```

**2. Created compose file:**
```bash
nano docker-compose.yml
```

**3. Used this docker-compose.yml:**
```yaml
services:
  db:
    image: mysql:8.0
    command: --default-authentication-plugin=mysql_native_password
    restart: always
    environment:
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wpuser
      MYSQL_PASSWORD: wp_pass
      MYSQL_ROOT_PASSWORD: root_pass
    volumes:
      - db_data:/var/lib/mysql

  wordpress:
    image: wordpress:latest
    restart: always
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wpuser
      WORDPRESS_DB_PASSWORD: wp_pass
      WORDPRESS_DB_NAME: wordpress
    depends_on:
      - db

volumes:
  db_data:
```

**4. Started WordPress:**
```bash
docker compose up -d
docker ps
```

**5. From mgmt01, accessed:**
```
http://docker01.wu.local:8080
```

**6. Completed WordPress setup and created a page/post that included:**

- SYS-265
- Wu Dong

**(Optional stop when finished):**
```bash
docker compose down
```

---

### Deliverable 11 — Tech Journal link

**Requirement:** Submit the link to this tech journal in the assignment submission.

---

## 💡 Reflection

This lab showed that Docker setup is straightforward once networking is correct. The main issue I hit was not a Linux command problem but infrastructure placement: docker01 was initially in the wrong SYS-265 section in Proxmox, which caused ARP failures and prevented any LAN connectivity. Once the VM was placed correctly under SYS-265-02 and on the correct LAN bridge, the remaining Docker installation and container tasks completed smoothly.

---