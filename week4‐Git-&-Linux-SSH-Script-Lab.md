# Git and Linux SSH Script Lab
> **Lab Focus:** Using Git and GitHub for version control and storing useful system configs and scripts, then hardening SSH by creating a passwordless SSH user using RSA keys. I followed the two-part layout from the lab PDF and made sure not to store sensitive info like passwords or any SSH private keys in the repository.

---

## 📋 Table of Contents

- [Pre-lab Git Install](#-pre-lab-git-install)
- [Part 1 - GIT](#-part-1---git)
- [Part 2 - Hardening SSH](#-part-2---hardening-ssh)
- [Reflection](#-reflection)

---

## 🔧 Pre-lab Git Install

### Install Git on docker01 (Ubuntu)
```bash
sudo apt update
sudo apt install -y git
git --version
```

### Install Git on web01 (Rocky)
```bash
sudo dnf install -y git
git --version
```

### Install Git on mgmt01 (Windows)

- Installed Git for Windows 64-bit using defaults
- Used Git CMD for commands

---

## 📦 Part 1 - GIT

### 1. Clone the repo on docker01
```bash
cd ~
git clone https://github.com/wudong-champlain/SYS-265-02-System-Admin.git
cd SYS-265-02-System-Admin
```

---

### 2. Configure Git identity on docker01
```bash
git config --global user.name "Wu Dong"
git config --global user.email "<your champlain email>"
```

---

### 3. Fix GitHub authentication by switching docker01 remote to SSH

I originally hit errors pushing because HTTPS auth was failing and my branch had no upstream. I fixed it by switching the remote to SSH and setting upstream tracking.

**Check remote:**
```bash
git remote -v
```

**Set SSH remote:**
```bash
git remote set-url origin git@github.com:wudong-champlain/SYS-265-02-System-Admin.git
git remote -v
```

**Push and set upstream:**
```bash
git push -u origin main
```

---

### 4. Create directory structure in repo on docker01
```bash
cd ~/SYS-265-02-System-Admin
mkdir -p SYS265/docker01
mkdir -p SYS265/mgmt01
mkdir -p SYS265/linux/public-keys
mkdir -p SYS265/linux/centos7
```

---

### 5. Add docker01 configuration files into repo
```bash
cd ~/SYS-265-02-System-Admin/SYS265/docker01

sudo cp /etc/hostname .
sudo cp /etc/hosts .
sudo cp /etc/netplan/*.yaml . 2>/dev/null || true

ls -l
```

---

### 6. Create docker01 README then add commit push
```bash
cat > README.md << 'EOF'
docker01 configuration files for SYS 265
EOF

cd ~/SYS-265-02-System-Admin
git status
git add SYS265/docker01
git commit -m "add docker01 configuration files"
git push
```

---

### 7. Git checkout recovery test on docker01

**Delete README locally:**
```bash
cd ~/SYS-265-02-System-Admin/SYS265/docker01
rm README.md
ls
```

**Restore it:**
```bash
cd ~/SYS-265-02-System-Admin
git checkout -- SYS265/docker01/README.md
cd SYS265/docker01
ls
cat README.md
```

---

### 8. Git on Windows mgmt01 using Git CMD

**Set identity:**
```cmd
git config --global user.name "Wu Dong"
git config --global user.email "<your champlain email>"
```

**Clone repo:**
```cmd
cd %USERPROFILE%
git clone https://github.com/wudong-champlain/SYS-265-02-System-Admin.git
cd SYS-265-02-System-Admin
```

**Create folder (note: Git CMD does not support mkdir -p, so I used Windows syntax):**
```cmd
mkdir SYS265
mkdir SYS265\mgmt01
```

**Create README with wrong content first (intentional):**
```cmd
echo hostname>> SYS265\mgmt01\README.md
type SYS265\mgmt01\README.md
```

**Commit and push:**
```cmd
git add SYS265\mgmt01\README.md
git commit -m "add mgmt01 readme"
git push
```

**Fix README to show actual hostname and commit message must be "oops":**
```cmd
hostname > SYS265\mgmt01\README.md
type SYS265\mgmt01\README.md

git add SYS265\mgmt01\README.md
git commit -m "oops"
git push
```

---

### 9. Pull updated changes back down on docker01

After mgmt01 pushed changes, docker01 was out of sync, so I pulled updates.
```bash
cd ~/SYS-265-02-System-Admin
git pull
```

**Note:** I accidentally ran `clear` after pulling, so I re-ran `git pull` later to show the repo was up to date when needed.

---

## 🔐 Part 2 - Hardening SSH

### 1. Clone repo to web01 and organize folders

On web01, my repo was missing the expected directory path at first, so I created it.
```bash
cd ~
git clone https://github.com/wudong-champlain/SYS-265-02-System-Admin.git
cd SYS-265-02-System-Admin
```

**Directory fix:**
```bash
mkdir -p SYS265/linux/public-keys
mkdir -p SYS265/linux/centos7
```

---

### 2. Fix web01 GitHub push prompting issue by using GitHub SSH key

I did not want to use passwords or tokens for pushes, so I switched web01 GitHub auth to SSH.

**Generate GitHub SSH key on web01:**
```bash
ssh-keygen -t ed25519 -C "web01-github"
# enter enter enter for no passphrase
```

**Start agent and load key:**
```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
ssh-add -l
```

**Copy the public key and add it to GitHub Settings → SSH and GPG keys:**
```bash
cat ~/.ssh/id_ed25519.pub
```

**Test GitHub SSH auth:**
```bash
ssh -T git@github.com
```

**Switch repo remote to SSH on web01:**
```bash
cd ~/SYS-265-02-System-Admin
git remote -v
git remote set-url origin git@github.com:wudong-champlain/SYS-265-02-System-Admin.git
git remote -v
```

---

### 3. Create RSA keypair on web01 for the lab SSH login

At first, `~/.ssh` only contained `known_hosts`, so I generated the RSA keypair with no passphrase.
```bash
ssh-keygen -t rsa -b 2048 -C "sys265-web01"
# enter enter enter for no passphrase
```

**Confirm keys exist:**
```bash
ls -l ~/.ssh
```

**Copy only the public key into the repo:**
```bash
cp ~/.ssh/id_rsa.pub SYS265/linux/public-keys/
ls -l SYS265/linux/public-keys/
```

**Commit and push public key:**
```bash
git add SYS265/linux/public-keys/id_rsa.pub
git commit -m "add web01 public key"
git push
```

---

### 4. Create secure-ssh.sh and push it to GitHub

**Create the script:**
```bash
nano SYS265/linux/centos7/secure-ssh.sh
```

**Script content I submitted:**
```bash
#!/bin/bash
#secure-ssh.sh
#creates a new ssh user using $1 parameter
#adds a public key from the local repo
#removes roots ability to ssh in

echo "ALL YOUR CODE GOES HERE"
```

**Make executable, commit, push:**
```bash
chmod +x SYS265/linux/centos7/secure-ssh.sh
git add SYS265/linux/centos7/secure-ssh.sh
git commit -m "add secure ssh script"
git push
```

---

### 5. Synchronize docker01 with web01 changes

On docker01:
```bash
cd ~/SYS-265-02-System-Admin
git pull
```

---

### 6. Configure passwordless SSH web01 to docker01

#### Issue 1: ssh-copy-id failed

I tried using `ssh-copy-id` but it kept prompting for the docker01 user password and failed with permission denied.
```bash
ssh-copy-id -i ~/.ssh/id_rsa.pub testuser12@docker01.wu.local
```

#### Fix: Manual authorized_keys method on docker01

On docker01, I manually installed the public key for the user.

**Create the ssh directory and authorized_keys:**
```bash
sudo mkdir -p /home/testuser12/.ssh
sudo nano /home/testuser12/.ssh/authorized_keys
```

I pasted the output from web01:
```bash
cat ~/.ssh/id_rsa.pub
```

**Permissions:**
```bash
sudo chmod 700 /home/testuser12/.ssh
sudo chmod 600 /home/testuser12/.ssh/authorized_keys
```

---

#### Issue 2: chown invalid user

I got:
```
chown: invalid user: 'testuser12:testuser12'
```

That meant the user did not exist yet, so I verified and created it.

**Check user:**
```bash
id testuser12
```

**Create user if missing:**
```bash
sudo useradd -m -s /bin/bash testuser12
```

**Then set ownership correctly:**
```bash
sudo chown -R testuser12:testuser12 /home/testuser12/.ssh
sudo chmod 700 /home/testuser12/.ssh
sudo chmod 600 /home/testuser12/.ssh/authorized_keys
```

**Restart SSH:**
```bash
sudo systemctl restart ssh
```

---

### Test passwordless login from web01
```bash
ssh -i ~/.ssh/id_rsa testuser12@docker01.wu.local
```

---

### 7. Final script path troubleshooting on docker01

At one point my `cat` commands failed because I was typing the wrong folder name in my path. Once I corrected the repo path, it worked.

**Correct command:**
```bash
cat ~/SYS-265-02-System-Admin/SYS265/linux/centos7/secure-ssh.sh
```

---

## 💡 Reflection

This lab made me more comfortable using Git across multiple systems and showed why SSH-based authentication is the cleanest way to avoid username and password prompts. On the SSH hardening side, I learned that passwordless login depends on three things: having a keypair, putting the correct public key into `authorized_keys`, and setting strict file permissions and ownership. The biggest problems I ran into were Windows shell differences like `mkdir -p`, GitHub HTTPS authentication failures, and the SSH setup failing until the user existed and permissions were corrected.

---