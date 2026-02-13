# SYS-265 Docker Project - Guestbook Flask Postgres Nginx
> **What this project is and why it matters:**  
> For this Docker project, I built a small multi-container web application using Docker Compose. The app is a simple Guestbook where a user can submit a message in a browser and the message is saved to a database and displayed on the page.

This project is important because it demonstrates a common real-world architecture with separate components. Docker makes this setup easy to deploy and repeat. Instead of installing everything directly on the server, each component runs in its own container. This helps in the real world because it keeps services separated, makes troubleshooting easier, and makes deployments consistent. You can move this same project to another server and run it with the same commands, which is similar to how teams deploy apps in development and production environments.

---

## 📋 Table of Contents

- [Lab Environment and Access](#-lab-environment-and-access)
- [Project Overview](#-project-overview)
- [Folder Setup](#-folder-setup)
- [Configuration Files](#-configuration-files)
- [Build and Run Commands](#-build-and-run-commands)
- [Testing](#-testing)
- [Useful Management Commands](#-useful-management-commands)
- [Issue Encountered and Fix](#-issue-encountered-and-fix)
- [How the project works](#-how-the-project-works)
- [Real-World Use](#-real-world-use)
- [Reflection](#-reflection)

---

## 🌐 Lab Environment and Access

- **Host VM:** `docker01`
- **Domain:** `wu.local`
- **Access URL from mgmt01 or wks01:**  
  `http://docker01.wu.local:8088`

---

## 🏗️ Project Overview

This project has three containers started by Docker Compose.

### 1. db (PostgreSQL)
Stores guestbook messages in a real database. Data is saved using a Docker volume so it can survive restarts.

### 2. web (Flask and Gunicorn)
The Python application that displays the guestbook page, receives messages, saves messages into the database, and queries messages to display them.

### 3. nginx (Reverse proxy front door)
Listens on host port 8088 and forwards requests to the web service. This keeps the web service and database off the LAN and matches a common real-world deployment pattern.

---

## 📁 Folder Setup

All work was done on **docker01**.
```bash
cd ~
mkdir -p docker-guestbook
cd docker-guestbook
pwd
ls -l
```

**Expected files in the folder:**

- `docker-compose.yml`
- `Dockerfile`
- `requirements.txt`
- `app.py`
- `nginx.conf`

---

## ⚙️ Configuration Files

### File: docker-compose.yml

This is the master plan file. It defines which containers to run, how they connect, which ports are exposed, and which data should persist.

**Created or edited with:**
```bash
nano docker-compose.yml
```

**Contents used:**
```yaml
services:
  db:
    image: postgres:16
    restart: always
    environment:
      POSTGRES_DB: guestbook
      POSTGRES_USER: gbuser
      POSTGRES_PASSWORD: gbpass
    volumes:
      - pg_data:/var/lib/postgresql/data

  web:
    build: .
    restart: always
    environment:
      DB_HOST: db
      DB_NAME: guestbook
      DB_USER: gbuser
      DB_PASS: gbpass
    depends_on:
      - db

  nginx:
    image: nginx:alpine
    restart: always
    ports:
      - "8088:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - web

volumes:
  pg_data:
```

**Important parts and what they do:**

- `services` defines each container.
- `ports "8088:80"` opens port 8088 on docker01 and forwards traffic into nginx on port 80.
- `environment` passes settings into containers. The web container uses `DB_HOST db` so it can reach the database by service name.
- `depends_on` starts containers in order.
- `volumes pg_data` stores Postgres data persistently so messages survive restarts.

---

### File: Dockerfile

This tells Docker how to build the custom web service image.

**Created or edited with:**
```bash
nano Dockerfile
```

**Contents used:**
```dockerfile
FROM python:3.12-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 8000
CMD ["gunicorn", "-b", "0.0.0.0:8000", "app:app"]
```

**What this does:**

- Starts from a minimal Python image.
- Copies requirements and installs packages.
- Copies the app code.
- Runs Gunicorn to serve the Flask app on port 8000 inside the container.

---

### File: requirements.txt

This is the dependency list for the web app.

**Created or edited with:**
```bash
nano requirements.txt
```

**Final contents:**
```
flask==3.0.2
psycopg2-binary==2.9.9
gunicorn==21.2.0
```

**Why these are important:**

- `flask` builds the website routes and page.
- `psycopg2-binary` lets Python connect to Postgres.
- `gunicorn` runs the Flask app as a production-style server.

---

### File: app.py

This is the actual guestbook application code.

**Created or edited with:**
```bash
nano app.py
```

**What the code does:**

- Shows the guestbook page at the root path.
- Accepts a new message from a form and saves it to the database.
- Creates the database table if it does not exist.
- Reads the latest messages from the database and displays them.

**Why it matters:**

It proves the project is multi-container and uses a real database. The data is not just stored in memory.

---

### File: nginx.conf

This config makes nginx act as the front door and forward traffic to the web service.

**Created or edited with:**
```bash
nano nginx.conf
```

**Contents used:**
```nginx
events {}

http {
  server {
    listen 80;

    location / {
      proxy_pass http://web:8000;
      proxy_set_header Host $host;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
  }
}
```

**How it works:**

- nginx listens on port 80 inside its container.
- All traffic is forwarded to the web container at `web:8000`.
- `web` works as a hostname because Docker Compose creates internal DNS for service names.

---

## 🚀 Build and Run Commands

From inside the project folder:
```bash
cd ~/docker-guestbook
docker compose up -d --build
```

**Meaning:**

- `up` starts all services in `docker-compose.yml`
- `--build` rebuilds the web image using the Dockerfile
- `-d` runs everything in the background

**Check running containers:**
```bash
docker ps
```

---

## ✅ Testing

### Local test on docker01:
```bash
curl -I http://localhost:8088
```

### Test from mgmt01 or wks01:

Open:
```
http://docker01.wu.local:8088
```

Add a message like:
```
SYS-265 - Wu Dong
```

Refresh to confirm it stays.

---

## 🛠️ Useful Management Commands

**Restart a single service:**
```bash
docker compose restart web
docker compose restart db
```

**View logs:**
```bash
docker compose logs --tail=20 web
```

**Stop everything:**
```bash
docker compose down
```

---

## 🔧 Issue Encountered and Fix

### Issue:

The web container failed to build because the requirements file had a typo.

**Wrong:**
```
psycopg2=binary==2.9.9
```

**Correct:**
```
psycopg2-binary==2.9.9
```

### Fix:
```bash
nano requirements.txt
docker compose up -d --build
docker ps
```

---

## 📊 How the project works

1. A user opens `http://docker01.wu.local:8088`
2. The request goes to the **nginx** container.
3. **nginx** forwards traffic to the **web** container.
4. The **web** container reads and writes messages to the **db** container.
5. The **db** container stores data in a Docker volume so it persists after restarts.

---

## 🌍 Real-World Use

This is similar to how many real applications are deployed:

- **nginx** as a front door reverse proxy
- an **app container** for logic
- a **database container** for storage

Docker Compose helps by making the deployment repeatable. You can run the same project on another system with the same files and commands.

---

## 💡 Reflection

This project helped me understand how Docker Compose can run a complete multi-service application with one command. It also showed how small mistakes in dependency files can break builds. After fixing the typo, the project ran as a three-container stack that I could access from mgmt01 or wks01 using hostname and a mapped port.

---