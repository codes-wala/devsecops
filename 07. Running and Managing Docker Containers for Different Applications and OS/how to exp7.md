# Experiment 7: Running Multiple Applications & Operating Systems Using Docker

## Theory

**Containerization** lets a single computer run many completely isolated environments at the same time—without installing each web server, database, programming language, or Linux distribution directly on your PC. Because every Docker container bundles its own binaries and libraries while sharing the host OS kernel, you can run **Nginx**, **Apache**, **Redis**, multiple **Python versions**, and different Linux operating systems (**Ubuntu**, **Debian**, **Alpine**) side by side with zero version conflicts or clutter.

To make containers flexible and stateful, Docker provides **environment variables** and **volumes**. Passing `-e KEY=VALUE` injects configuration settings into a container at runtime without rebuilding its image. Mounting a **volume** (`-v host_folder:container_folder`) links a folder on your PC to a folder inside the container, allowing files to be shared live and keeping data safe even after a container is stopped or deleted.

---

## Setup from Scratch (Only Needs a PC + Internet)

1. **Install Docker Desktop:** Go to [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/) → click **Download Docker Desktop → Windows (AMD64)** → run installer (keep **Use WSL 2 instead of Hyper-V** checked) → click **OK** and restart PC if prompted.
2. **Start Docker:** Open **Docker Desktop** from the Start menu, accept the terms *(click **Skip / Continue without signing in**—no account needed)*, and wait until bottom-left says **Engine running** (green). *(If asked to update WSL, open PowerShell as Administrator, run `wsl --update`, and reopen Docker Desktop.)*
3. **Open PowerShell:** Press the **Windows key** → type **PowerShell** → press **Enter**. Run all commands below in PowerShell.

---

## Step-by-Step Instructions

### Step 1: Run Different Applications (Nginx, Apache & Redis)
Launch two different web servers and a Redis database simultaneously:
```powershell
docker run -d --name nginx-web -p 8081:80 nginx:alpine
docker run -d --name apache-web -p 8082:80 httpd:alpine
docker run -d --name redis-db -p 6379:6379 redis:alpine
docker ps
```
Verify all three are working:
* Open **`http://localhost:8081`** in your browser → shows **"Welcome to nginx!"**
* Open **`http://localhost:8082`** in your browser → shows **"It works!"** (Apache)
* Test Redis right from PowerShell:
  ```powershell
  docker exec redis-db redis-cli SET subject "DevSecOps"
  docker exec redis-db redis-cli GET subject
  ```
  *(Prints `"DevSecOps"` stored inside the Redis container!)*

---

### Step 2: Run Different Language Runtime Versions Without Installing Them
Run Python **3.9** and Python **3.12** side by side without installing Python on Windows:
```powershell
docker run --rm python:3.9-slim python -c "import sys; print('Running:', sys.version)"
docker run --rm python:3.12-slim python -c "import sys; print('Running:', sys.version)"
```
* Each command downloads its runtime, prints its exact Python version, and automatically removes the temporary container (`--rm`).

---

### Step 3: Run Different Operating Systems (Ubuntu, Debian & Alpine)
Launch containers from three different Linux distributions and check each OS name:
```powershell
docker run --rm ubuntu:22.04 grep PRETTY_NAME /etc/os-release
docker run --rm debian:12 grep PRETTY_NAME /etc/os-release
docker run --rm alpine:latest grep PRETTY_NAME /etc/os-release
```
* Prints **`Ubuntu 22.04 LTS`**, **`Debian GNU/Linux 12 (bookworm)`**, and **`Alpine Linux`**—all running on the same Windows PC!
* *(Optional: To open an interactive shell inside Ubuntu, run `docker run -it --rm ubuntu:22.04 bash`, type `uname -a`, then type `exit`.)*

---

### Step 4: Pass Environment Variables (`-e`) & Share Files Using a Volume (`-v`)
**Pass environment variables** into a container and print them:
```powershell
docker run --rm -e APP_ENV=production -e COURSE=DevSecOps alpine:latest printenv APP_ENV COURSE
```
* Prints `production` and `DevSecOps` directly from inside the container.

**Share a folder from your PC into Nginx using a volume:**
```powershell
mkdir $HOME\docker-shared -Force
Set-Content -Encoding ascii -Path $HOME\docker-shared\index.html -Value '<h1>Version 1 from Windows Host Volume</h1>'
docker run -d --name nginx-vol -p 8083:80 -v "${HOME}\docker-shared:/usr/share/nginx/html" nginx:alpine
```
1. Open **`http://localhost:8083`** in your browser → shows **"Version 1 from Windows Host Volume"**.
2. Now edit the file on your PC without restarting the container:
   ```powershell
   Set-Content -Encoding ascii -Path $HOME\docker-shared\index.html -Value '<h1>Version 2 - Updated Live via Docker Volume!</h1>'
   ```
3. Refresh **`http://localhost:8083`** — it updates immediately!

---

### Step 5: Monitor Running Containers & Clean Up
View all running containers and their CPU/RAM usage:
```powershell
docker ps
docker stats --no-stream
```

Stop and remove all running containers when finished:
```powershell
docker rm -f nginx-web apache-web redis-db nginx-vol
docker ps -a
```
* Confirms all containers have been cleaned up.
