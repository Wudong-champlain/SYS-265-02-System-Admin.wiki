# Pandora FMS Server Install and Verification (NMON01)

> **Student:** Wu Dong  
> **VM Name:** `nmon01-wu.dong`  
> **Role:** Network Monitoring Server (Pandora FMS)  
> **OS:** Rocky Linux 9.5 (Blue Onyx)  
> **IP Address:** `10.0.5.11/24` on `ens18`  
> **Goal:** Install Pandora FMS (Community) in Docker so it can be used to monitor the SYS-265 lab environment.

---

## 📋 Table of Contents

- [Step 1. Verify OS, hostname, and IP](#step-1-verify-os-hostname-and-ip)
- [Step 2. Initial issue: apt and sudo commands failed](#step-2-initial-issue-apt-and-sudo-commands-failed)
- [Step 3. Install Docker and Docker Compose plugin](#step-3-install-docker-and-docker-compose-plugin)
- [Step 4. Create the Pandora deployment directory](#step-4-create-the-pandora-deployment-directory)
- [Step 5. Create the Docker Compose file](#step-5-create-the-docker-compose-file)
- [Step 6. First attempt to start Pandora failed (bad image name)](#step-6-first-attempt-to-start-pandora-failed-bad-image-name)
- [Step 7. Fix the image name and pull the correct Pandora image](#step-7-fix-the-image-name-and-pull-the-correct-pandora-image)
- [Step 8. Start Pandora after the successful pull](#step-8-start-pandora-after-the-successful-pull)
- [Step 9. Verification commands (these confirmed it worked)](#step-9-verification-commands-these-confirmed-it-worked)
- [Step 10. Confirm web access to Pandora](#step-10-confirm-web-access-to-pandora)
- [Troubleshooting notes (what I learned)](#-troubleshooting-notes-what-i-learned)

---

## Step 1. Verify OS, hostname, and IP

**Why:** Needed to confirm I was on the correct monitoring VM and document the server IP that clients will use to connect to Pandora.

**Commands used:**
```bash
cat /etc/os-release
hostname
ip -4 addr
```

**Result:**
- **OS:** Rocky Linux 9.5
- **Hostname:** nmon01
- **IP:** 10.0.5.11/24

---

## Step 2. Initial issue: apt and sudo commands failed

**What happened:** I tried Ubuntu-style commands first and got errors.

**Commands attempted:**
```bash
apt update
sudo apt update
```

**Problem:** Rocky Linux uses `dnf` instead of `apt`. Also, I was logged in as root, so `sudo` is not needed.

**Fix:** Switched to Rocky's package manager and ran commands as root.

---

## Step 3. Install Docker and Docker Compose plugin

**Why:** Pandora FMS is easiest to deploy in a repeatable way using Docker Compose.

**Commands used:**
```bash
dnf -y install dnf-utils

dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

dnf -y install docker-ce docker-ce-cli containerd.io docker-compose-plugin

systemctl enable --now docker

docker --version
docker compose version
```

**Result:** Docker service started successfully and Docker Compose was available.

---

## Step 4. Create the Pandora deployment directory

**Why:** Keep Pandora install files in one place for easier management.

**Commands used:**
```bash
mkdir -p /opt/pandora
cd /opt/pandora
ls -l /opt/pandora
```

---

## Step 5. Create the Docker Compose file

**Why:** Define the Pandora container, ports, and persistent volumes.

**update:** Change form ports: "80:80" to ports: 8080:80

**Why we think the old one broke:** 

The first image wouldn’t pull, so the container never built right.
Also, the final working web access required using port 8080, which we did not originally use. After switching to the official stack and mapping 8080:80, Pandora’s web UI became reachable.


**Command used:**
```bash
cat > /opt/pandora/docker-compose.yml <<'EOF'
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
EOF
```

**Verified file contents:**
```bash
cat /opt/pandora/docker-compose.yml
```

---

## Step 6. First attempt to start Pandora failed (bad image name)

**What happened:** Starting the container failed because the Docker image in the compose file did not exist.

**Command used:**
```bash
cd /opt/pandora
docker compose up -d
```

**Error:** `pull access denied ... repository does not exist`

---

## Step 7. Fix the image name and pull the correct Pandora image

**Why:** The compose file was pointing at a non-existent repo. I corrected the image to the Pandora "open stack" container.

**Commands used:**
```bash
grep -n "image:" /opt/pandora/docker-compose.yml
```

**Pulled the correct image:**
```bash
docker compose pull
```

**Result:** The image pulled successfully (`Pulled`).

---

## Step 8. Start Pandora after the successful pull

**Why:** After the image was available locally, I started the container again.

**Commands used:**
```bash
cd /opt/pandora
docker compose up -d
```

---

## Step 9. Verification commands (these confirmed it worked)

**Why:** I confirmed the container was running, reviewed logs for install instructions, and verified the ports were listening.

**Commands used (these were the most helpful):**
```bash
docker ps
docker compose logs --tail=120
ss -lntp | egrep ':80|:41121'
```

**Result:**
- `docker ps` showed `pandora_fms` running
- `docker compose logs` showed Pandora console messages and pointed to the web installer
- `ss -lntp` confirmed ports:
  - **80/tcp** (Pandora web console)
  - **41121/tcp** (Tentacle / agent communication)

---

## Step 10. Confirm web access to Pandora

**Why:** Needed to confirm the Pandora console is reachable from the network.

**Browser tested:**
```
http://10.0.5.11/pandora_console/
```

**Result:** Pandora FMS page loaded.

---

## 🔧 Troubleshooting notes (what I learned)

- Rocky Linux uses `dnf`, not `apt`.
- If you are logged in as root, `sudo` may not exist and isn't required.
- A Docker error like "pull access denied" often means the image name is wrong.
- **Best proof commands for Docker deployments:**
  - `docker ps`
  - `docker compose logs --tail=120`
  - `ss -lntp | egrep ':80|:41121'`
