# Experiment 8: Application & Code Security Testing Using Trivy & SonarQube

## Theory

In DevSecOps, security and quality checks are performed early in development ("shift-left security") so defects are caught before deployment. **Trivy** is an open-source vulnerability and configuration scanner that inspects project dependencies (`pom.xml`), exposed secrets (hardcoded tokens/keys), infrastructure files (`Dockerfile`), and built Docker images (`trivy fs` and `trivy image`), reporting known CVEs by severity (`LOW`, `MEDIUM`, `HIGH`, `CRITICAL`).

**SonarQube** is a **Static Application Security Testing (SAST)** and code quality platform that analyzes source code without running it to detect **Bugs** (code that can crash), **Vulnerabilities & Security Hotspots** (like hardcoded passwords), and **Code Smells** (maintainability issues like unused variables). After fixing the reported findings, teams re-run both Trivy and SonarQube to verify a clean scan and a passing **Quality Gate**.

---

## Setup from Scratch (Only Needs a PC + Internet)

1. **Install Docker Desktop:** Go to [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/) → download **Windows (AMD64)** → install (keep **Use WSL 2** checked, restart PC if prompted) → open **Docker Desktop** (skip login) and wait until bottom-left says **Engine running** (green).
2. **Install Trivy:** Open **PowerShell** (Windows key → type **PowerShell** → Enter) and run:
   ```powershell
   winget install AquaSecurity.Trivy
   ```
   *(Fallback: download the Windows 64-bit `.zip` from [github.com/aquasecurity/trivy/releases](https://github.com/aquasecurity/trivy/releases) and copy `trivy.exe` into `C:\Windows\System32`.)*
3. **Verify Tools:** Close and reopen **PowerShell**, then check both work:
   ```powershell
   docker --version
   trivy --version
   ```
   *(No manual Java or Maven install is needed—Docker runs SonarQube and Maven automatically!)*

---

## Step-by-Step Instructions

### Step 1: Create a Sample Java App & Docker Setup (With Intentional Issues)
In **PowerShell**, create folder `sec-demo` containing a vulnerable `pom.xml`, buggy `App.java`, leaked token in `config.properties`, `index.html`, and an insecure `Dockerfile`:

```powershell
mkdir $HOME\sec-demo\src\main\java -Force
cd $HOME\sec-demo

@"
<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.demo</groupId>
  <artifactId>portfolio-java</artifactId>
  <version>1.0</version>
  <properties>
    <maven.compiler.source>17</maven.compiler.source>
    <maven.compiler.target>17</maven.compiler.target>
  </properties>
  <dependencies>
    <dependency>
      <groupId>org.apache.logging.log4j</groupId>
      <artifactId>log4j-core</artifactId>
      <version>2.14.1</version>
    </dependency>
  </dependencies>
</project>
"@ | Set-Content -Encoding ascii -Path pom.xml

@"
public class App {
    public static void main(String[] args) {
        String password = "SuperSecretPassword123";
        int unusedNumber = 42;
        String text = null;
        if (args.length > 0 && args[0].equals("run")) {
            System.out.println(text.length());
        }
        System.out.println("Portfolio app ready: " + password);
    }
}
"@ | Set-Content -Encoding ascii -Path src\main\java\App.java

Set-Content -Encoding ascii -Path config.properties -Value 'GITHUB_TOKEN=ghp_aBcDeFgHiJkLmNoPqRsTuVwXyZ0123456789'
Set-Content -Encoding ascii -Path index.html -Value '<h1>My Portfolio</h1>'

@"
FROM nginx:1.18
COPY index.html /usr/share/nginx/html/
"@ | Set-Content -Encoding ascii -Path Dockerfile
```

---

### Step 2: Scan Files, Secrets, Dockerfile & Docker Image with Trivy
Scan the project folder (dependencies, secrets, and Dockerfile misconfigurations):
```powershell
trivy fs --scanners vuln,secret,misconfig .
```
* Notice Trivy flags **`log4j-core 2.14.1`** (`CRITICAL`), the exposed **`GITHUB_TOKEN`** (`CRITICAL`), and **`Dockerfile` running as root** (`HIGH`).

Build the Docker image and scan it with Trivy:
```powershell
docker build -t portfolio-sec:v1 .
trivy image --severity HIGH,CRITICAL --ignore-unfixed portfolio-sec:v1
```
* Trivy lists multiple `HIGH` and `CRITICAL` vulnerabilities inside the outdated `nginx:1.18` image.

---

### Step 3: Start SonarQube & Run Static Code Analysis
Start SonarQube in Docker:
```powershell
docker run -d --name sonarqube -p 9000:9000 sonarqube:community
```
1. Wait **60–90 seconds**, then open **`http://localhost:9000`** in your browser *(refresh if it still says "Starting")*.
2. Log in with Username **`admin`** and Password **`admin`**, then set a new password (e.g., `Admin@1234`).
3. Create an analysis token: click your profile icon (top-right) → **My Account → Security** → enter name **`exp8-token`**, choose **User Token** (or **Global Analysis Token**), click **Generate**, and **copy the token**.
4. In **PowerShell** (inside `$HOME\sec-demo`), run SonarQube analysis using Maven in Docker (replace `YOUR_TOKEN` with your copied token):
   ```powershell
   docker run --rm -v "${HOME}\sec-demo:/app" -w /app maven:3.9-eclipse-temurin-17 mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar "-Dsonar.projectKey=portfolio-java" "-Dsonar.host.url=http://host.docker.internal:9000" "-Dsonar.token=YOUR_TOKEN"
   ```
5. Refresh **`http://localhost:9000`** and open **`portfolio-java`** — inspect the detected **Bug** (`NullPointerException`), **Security Hotspot** (hardcoded password), and **Code Smells** (unused variable & `System.out`).

---

### Step 4: Fix All Security & Code Quality Issues
Replace the vulnerable dependency (`2.14.1` → `2.24.3`), remove the leaked token, secure the `Dockerfile` (unprivileged Nginx), and clean up `App.java`:

```powershell
(Get-Content pom.xml) -replace '2.14.1', '2.24.3' | Set-Content -Encoding ascii -Path pom.xml
Set-Content -Encoding ascii -Path config.properties -Value 'APP_NAME=Portfolio'

@"
FROM nginxinc/nginx-unprivileged:alpine
USER 101
COPY index.html /usr/share/nginx/html/
"@ | Set-Content -Encoding ascii -Path Dockerfile

@"
import java.util.logging.Logger;

public class App {
    private static final Logger LOGGER = Logger.getLogger(App.class.getName());

    public static void main(String[] args) {
        String appName = System.getenv().getOrDefault("APP_NAME", "Portfolio");
        LOGGER.info(() -> "App ready: " + appName);
    }
}
"@ | Set-Content -Encoding ascii -Path src\main\java\App.java
```

---

### Step 5: Re-Scan to Confirm Everything Is Fixed & Clean Up
Re-run Trivy on the project and rebuilt image:
```powershell
trivy fs --scanners vuln,secret,misconfig .
docker build -t portfolio-sec:v2 .
trivy image --severity HIGH,CRITICAL --ignore-unfixed portfolio-sec:v2
```
* Confirm **0 HIGH/CRITICAL vulnerabilities**, **0 exposed secrets**, and **0 Dockerfile misconfigurations**.

Re-run SonarQube analysis (replace `YOUR_TOKEN`):
```powershell
docker run --rm -v "${HOME}\sec-demo:/app" -w /app maven:3.9-eclipse-temurin-17 mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar "-Dsonar.projectKey=portfolio-java" "-Dsonar.host.url=http://host.docker.internal:9000" "-Dsonar.token=YOUR_TOKEN"
```
* Refresh **`http://localhost:9000`** → open **`portfolio-java`** → confirm **0 Bugs**, **0 Vulnerabilities/Hotspots**, **0 Code Smells**, and **Quality Gate: Passed (Green)**!

Clean up after finishing:
```powershell
docker rm -f sonarqube
docker rmi portfolio-sec:v1 portfolio-sec:v2
```
