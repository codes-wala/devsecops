# Experiment 6: Docker Architecture, Container Lifecycle & Custom Image Using Dockerfile

## Theory

**Docker** packages an application together with all its dependencies into a portable **container** so it runs identically on any computer. Unlike virtual machines (which need a full guest operating system), containers share the host OS kernel, making them lightweight and fast. Docker uses a client-server architecture: the **Docker Client** (`docker` command) talks to the **Docker Daemon** (`dockerd`), which downloads read-only layered templates called **Images** from a **Registry** (Docker Hub) and runs them as **Containers** (each adding a thin writable layer).

Every container moves through a **lifecycle**: **Created** → **Started (Running)** → **Paused / Unpaused** → **Stopped (Exited)** → **Restarted** → **Removed**. To package your own website into a reusable custom image, you write a **`Dockerfile`**—a plain text recipe using instructions like `FROM` (base image), `WORKDIR` (working folder), `COPY` (copy your files in), `EXPOSE` (port), and `CMD` (startup command), where each instruction adds a layer to the image.

---

## Setup from Scratch (Only Needs a PC + Internet)

1. **Install Docker Desktop:** Go to [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/) → click **Download Docker Desktop → Windows (AMD64)** → run installer (keep **Use WSL 2 instead of Hyper-V** checked) → click **OK** and restart PC if prompted.
2. **Start Docker:** Open **Docker Desktop** from the Start menu, accept the terms *(click **Skip / Continue without signing in**—no account needed)*, and wait until bottom-left says **Engine running** (green). *(If asked to update WSL, open PowerShell as Administrator, run `wsl --update`, and reopen Docker Desktop.)*
3. **Open PowerShell:** Press the **Windows key** → type **PowerShell** → press **Enter**. Run all commands below in PowerShell.

---

## Step-by-Step Instructions

### Step 1: Verify Docker & Pull Nginx Web Server Image
```powershell
docker --version
docker run hello-world
docker pull nginx:alpine
docker images
```
* `hello-world` confirms Docker works; `docker pull nginx:alpine` downloads the lightweight Nginx web server image.

---

### Step 2: Container Lifecycle — Create, Start, Pause, Stop & Restart
Create container `web1` (maps your PC's port `8080` to container port `80`) and start it:
```powershell
docker create --name web1 -p 8080:80 nginx:alpine
docker ps -a
docker start web1
docker ps
```
* `docker ps -a` first shows **`Created`**, then after `start` it shows **`Up`**. Open **`http://localhost:8080`** in your browser to see **"Welcome to nginx!"**. *(If port `8080` is busy, use `-p 8085:80` and open `http://localhost:8085`.)*

Move `web1` through pause, unpause, stop, and restart (check status after each):
```powershell
docker pause web1
docker ps
docker unpause web1
docker stop web1
docker ps -a
docker restart web1
```
* Observe **`(Paused)`**, **`Exited (0)`**, and **`Up`** states.

---

### Step 3: Inspect Logs, Metadata, Shell & Resource Usage, Then Remove `web1`
```powershell
docker logs web1
docker inspect web1
docker stats --no-stream
```
Open a shell inside the running container to inspect its files:
```powershell
docker exec -it web1 sh
```
* Inside `/ #`, run `pwd` and `ls`, then type **`exit`** to return to PowerShell.

Stop and remove `web1`:
```powershell
docker stop web1
docker rm web1
docker ps -a
```

---

### Step 4: Create a Portfolio Website & `Dockerfile`
```powershell
mkdir $HOME\portfolio-docker
cd $HOME\portfolio-docker
mkdir css

Set-Content -Encoding ascii -Path index.html -Value '<!DOCTYPE html><html><head><title>My Portfolio</title><link rel="stylesheet" href="css/style.css"></head><body><h1>My Portfolio</h1><p>Running inside a custom Docker image!</p><a href="about.html">About Me</a></body></html>'

Set-Content -Encoding ascii -Path about.html -Value '<!DOCTYPE html><html><head><title>About Me</title><link rel="stylesheet" href="css/style.css"></head><body><h1>About Me</h1><p>Built with Dockerfile + Nginx.</p><a href="index.html">Home</a></body></html>'

Set-Content -Encoding ascii -Path css\style.css -Value 'body { font-family: Arial, sans-serif; margin: 40px; background: #f2f6fc; } h1 { color: #0066cc; }'

@"
FROM nginx:alpine
WORKDIR /usr/share/nginx/html
COPY index.html about.html ./
COPY css/ ./css/
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
"@ | Set-Content -Encoding ascii -Path Dockerfile

Get-Content Dockerfile
```

---

### Step 5: Build Custom Image, Run in Browser & Clean Up
Build the image and inspect its layers:
```powershell
docker build -t portfolio-site:1.0 .
docker images
docker history portfolio-site:1.0
```
Run it as container `portfolio` on port `8081`:
```powershell
docker run -d --name portfolio -p 8081:80 portfolio-site:1.0
docker ps
```
* Open **`http://localhost:8081`** in your browser and click **About Me** (`http://localhost:8081/about.html`) to verify your custom website!

Clean up after finishing:
```powershell
docker stop portfolio
docker rm portfolio
docker rmi portfolio-site:1.0
docker images
```
