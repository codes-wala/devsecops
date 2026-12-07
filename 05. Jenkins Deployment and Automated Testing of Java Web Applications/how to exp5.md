# Experiment 5: Automated Web App Deployment & Security Scanning with Jenkins, Docker & Trivy

## Theory

In a **DevSecOps CI/CD pipeline**, automated security scans run on every code change before an app reaches users. A scan that blocks deployment when serious issues appear is called a **quality gate**—if a scan stage fails, Jenkins immediately stops and skips deployment so vulnerable software is never released. **Trivy** is an open-source security scanner that inspects source files (`trivy fs`) and Docker images (`trivy image`) for known vulnerabilities (CVEs), exposed secrets, and misconfigurations, rating them `LOW`, `MEDIUM`, `HIGH`, or `CRITICAL`.

Passing `--exit-code 1` makes Trivy fail the Jenkins stage whenever `HIGH` or `CRITICAL` vulnerabilities are found, while `--ignore-unfixed` ignores issues without an available fix so the pipeline only blocks on fixable problems. In this experiment, Jenkins fetches a web app from GitHub, scans the source files, builds a **Docker image**, scans the image, deploys it as a running **Docker container** on port `8081`, runs a `curl` **smoke test**, and archives the JSON Trivy report (`trivy-deployed.json`) as a downloadable Jenkins artifact.

---

## Setup from Scratch (Only Needs a PC + Internet)

1. **Install Git & Create GitHub Account:** Download Git from [git-scm.com/downloads/win](https://git-scm.com/downloads/win) (click **Next** through defaults → **Install**). Sign up free at [github.com](https://github.com). Open **Git Bash** and run:
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "you@example.com"
   ```
2. **Install Docker Desktop:** Download from [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/), install (keep **Use WSL 2** checked, restart PC if prompted), then **open Docker Desktop** (skip login) and wait until bottom-left says **Engine running** (green).
3. **Install Trivy:** Open **PowerShell** and run:
   ```powershell
   winget install AquaSecurity.Trivy
   ```
   *(Fallback: download the Windows 64-bit `.zip` from [github.com/aquasecurity/trivy/releases](https://github.com/aquasecurity/trivy/releases) and copy `trivy.exe` to `C:\Windows\System32`.)*
4. **Install Java & Jenkins LTS:**
   * Install **JDK 17 or 21** (Windows x64 `.msi`) from [adoptium.net](https://adoptium.net).
   * Download Windows **`jenkins.msi`** from [jenkins.io/download](https://www.jenkins.io/download/) → run → choose **Run service as LocalSystem** → keep port **`8080`** (**Test Port**) → confirm JDK → **Install**.
   * Open **`http://localhost:8080`** → press **`Win + R`**, run `notepad C:\ProgramData\Jenkins\.jenkins\secrets\initialAdminPassword`, paste password → click **Install suggested plugins** *(installs **Git** and **Pipeline**)* → create admin user (`admin` / `admin`) → **Start using Jenkins**.
   * *(If Docker/Trivy were installed after Jenkins, press `Win + R` → `services.msc` → right-click **Jenkins** → **Restart**.)*
5. **Verify Tools:** Open a fresh **Git Bash** and confirm all three print versions:
   ```bash
   docker --version
   trivy --version
   git --version
   ```

---

## Step-by-Step Instructions

### Step 1: Create the Web App, `Dockerfile` & `Jenkinsfile`, and Push to GitHub
1. On [github.com](https://github.com), click **`+` → New repository** → name it **`web-app-devsecops`** → keep **Public**, leave **README** unchecked → click **Create repository**.
2. In **Git Bash**, create the project files and push (replace `YOUR_USERNAME` with your GitHub username):

```bash
mkdir ~/web-app-devsecops
cd ~/web-app-devsecops

echo '<h1>My DevSecOps Web App</h1><p>Deployed automatically by Jenkins & Docker!</p>' > index.html

cat << 'EOF' > Dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
EOF

cat << 'EOF' > Jenkinsfile
pipeline {
    agent any
    environment {
        IMAGE = "web-app:${BUILD_NUMBER}"
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Source Scan (Trivy)') {
            steps {
                bat 'trivy fs --scanners vuln,secret --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 .'
            }
        }
        stage('Build Image') {
            steps {
                bat 'docker build -t %IMAGE% .'
            }
        }
        stage('Image Scan (Trivy)') {
            steps {
                bat 'trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 %IMAGE%'
            }
        }
        stage('Deploy') {
            steps {
                bat 'docker rm -f web-app 2>nul || exit /b 0'
                bat 'docker run -d --name web-app -p 8081:80 %IMAGE%'
                bat 'ping -n 6 127.0.0.1 >nul'
            }
        }
        stage('Smoke Test') {
            steps {
                bat 'curl -f http://localhost:8081'
            }
        }
        stage('Scan Report') {
            steps {
                bat 'trivy image --format json --output trivy-deployed.json %IMAGE%'
                archiveArtifacts artifacts: 'trivy-deployed.json'
            }
        }
    }
}
EOF

git init
git branch -M main
git add .
git commit -m "Add web app, Dockerfile, and DevSecOps Jenkinsfile"
git remote add origin https://github.com/YOUR_USERNAME/web-app-devsecops.git
git push -u origin main
```
*(When prompted to sign in, click **Sign in with your browser** and authorize.)*

---

### Step 2: Create & Run the Jenkins Pipeline Job
1. Open **`http://localhost:8080`** → click **New Item** → name **`web-app-pipeline`** → select **Pipeline** → click **OK**.
2. Under **Pipeline**:
   * Set **Definition** to **Pipeline script from SCM**.
   * Set **SCM** to **Git** and paste `https://github.com/YOUR_USERNAME/web-app-devsecops.git`.
   * Change **Branch Specifier** from `*/master` to **`*/main`**.
   * Keep **Script Path** as **`Jenkinsfile`**.
3. Click **Save** → **Build Now**.
4. Wait 1–2 minutes (Trivy downloads its vulnerability DB on the first run) until all 7 stages turn **green**.

---

### Step 3: Verify the Deployed App & Trivy Report
1. Open **`http://localhost:8081`** in your browser — your web app loads from the Docker container!
2. In **Git Bash**, check the running container:
   ```bash
   docker ps
   ```
3. In Jenkins Build **#1**, open **Console Output** to view the Trivy scan logs, and click **`trivy-deployed.json`** under **Build Artifacts** to view/download the saved security report.

---

### Step 4: Test the Security Gate (Fail on Purpose & Restore)
Switch the base image to an outdated vulnerable version (`nginx:1.18`) and push:
```bash
cat << 'EOF' > Dockerfile
FROM nginx:1.18
COPY index.html /usr/share/nginx/html/
EOF
git add Dockerfile
git commit -m "Test failing security scan"
git push origin main
```
1. Click **Build Now** in Jenkins. **Image Scan (Trivy)** turns **red (Failed)** and **Deploy**, **Smoke Test**, and **Scan Report** are automatically **skipped**!

Restore the secure base image and push again:
```bash
cat << 'EOF' > Dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
EOF
git add Dockerfile
git commit -m "Restore secure nginx:alpine image"
git push origin main
```
Click **Build Now** to confirm all 7 stages pass in **green** again.

---

### Step 5: Clean Up
Remove the running container after finishing:
```bash
docker rm -f web-app
```
