# Experiment 3: Jenkins Declarative & Scripted Pipelines

## Theory

**Continuous Integration and Continuous Delivery (CI/CD)** automatically builds, tests, and deploys software whenever code changes. **Jenkins** is an open-source automation server that implements CI/CD using **Pipelines**—automated workflows written as code inside a plain text file called a **`Jenkinsfile`**, stored directly in GitHub alongside your project. Every pipeline has three building blocks: an **agent** (the machine running the job), **stages** (Checkout, Build, Test, Deploy), and **steps** (individual commands inside each stage).

Jenkins supports two pipeline syntaxes. A **Declarative Pipeline** starts with `pipeline { }`, uses a structured, easy-to-read layout (`agent`, `stages`, `steps`, `post`), validates syntax before execution, and handles results cleanly via `post { success / failure }`—making it ideal for standard CI/CD. A **Scripted Pipeline** starts with `node { }`, uses free-form Groovy programming with `try / catch` blocks checked at runtime, and is better suited for complex custom logic.

---

## Setup from Scratch (Only Needs a PC + Internet)

1. **Install Git & Create GitHub Account:** Download Git from [git-scm.com/downloads/win](https://git-scm.com/downloads/win) (click **Next** through defaults → **Install**). Sign up free at [github.com](https://github.com). Open **Git Bash** and set your name/email:
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "you@example.com"
   ```
2. **Install Java (JDK 17 or 21):** Go to [adoptium.net](https://adoptium.net), download the **Windows x64 `.msi`** installer, run it, and click **Next → Install → Finish**.
3. **Install Jenkins LTS:** Go to [jenkins.io/download](https://www.jenkins.io/download/) → under **Long-Term Support (LTS)** click **Windows** (`jenkins.msi`) → run it:
   * **Service Logon Credentials:** Select **Run service as LocalSystem (not recommended)**.
   * **Port:** Keep **`8080`**, click **Test Port** (green check) → **Next**.
   * **Java JDK:** Confirm your JDK 17/21 folder → **Next → Install → Finish**.
4. **Unlock Jenkins:** Open **`http://localhost:8080`** in your browser. Press **`Win + R`**, run:
   ```text
   notepad C:\ProgramData\Jenkins\.jenkins\secrets\initialAdminPassword
   ```
   Copy the password into the browser → click **Continue** → click **Install suggested plugins** *(installs **Git** and **Pipeline** automatically)* → create an admin user (`admin` / `admin`) → **Save and Finish → Start using Jenkins**.

---

## Step-by-Step Instructions

### Step 1: Create & Push a Portfolio Website Repo on GitHub
1. On [github.com](https://github.com), click **`+` → New repository** → name it **`portfolio-website`** → keep it **Public**, leave **README** unchecked → click **Create repository**.
2. In **Git Bash**, create the site and push it (replace `YOUR_USERNAME` with your GitHub username):
   ```bash
   mkdir ~/portfolio-website
   cd ~/portfolio-website
   echo '<h1>My Portfolio</h1>' > index.html
   git init
   git branch -M main
   git add .
   git commit -m "Initial portfolio website"
   git remote add origin https://github.com/YOUR_USERNAME/portfolio-website.git
   git push -u origin main
   ```
   *(When prompted to log in, click **Sign in with your browser** and authorize.)*

---

### Step 2: Create & Run the Declarative Pipeline
1. In Jenkins (`http://localhost:8080`), click **New Item** → name **`portfolio-declarative-pipeline`** → select **Pipeline** → click **OK**.
2. Scroll to **Pipeline** (keep **Pipeline script**), paste this code (replace `YOUR_USERNAME`), and click **Save**:

```groovy
pipeline {
    agent any
    environment {
        APP_NAME = 'portfolio-website'
    }
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/YOUR_USERNAME/portfolio-website.git'
            }
        }
        stage('Build') {
            steps {
                echo "Building ${APP_NAME}"
                bat 'dir'
            }
        }
        stage('Test') {
            steps {
                bat 'if not exist index.html exit 1'
                echo 'index.html found - test passed'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying the website...'
            }
        }
    }
    post {
        success { echo 'Pipeline succeeded' }
        failure { echo 'Pipeline failed' }
    }
}
```
3. Click **Build Now** (left menu). Wait for Build **#1** to turn **green**, then open **#1 → Console Output** to confirm all 4 stages passed and printed `Pipeline succeeded`.

---

### Step 3: Create & Run the Scripted Pipeline
1. Go to **Dashboard → New Item** → name **`portfolio-scripted-pipeline`** → select **Pipeline** → click **OK**.
2. Under **Pipeline → Pipeline script**, paste this Groovy code (replace `YOUR_USERNAME`) and click **Save**:

```groovy
node {
    def appName = 'portfolio-website'
    try {
        stage('Checkout') {
            git branch: 'main',
                url: 'https://github.com/YOUR_USERNAME/portfolio-website.git'
        }
        stage('Build') {
            echo "Building ${appName}"
            bat 'dir'
        }
        stage('Test') {
            bat 'if not exist index.html exit 1'
            echo 'index.html found - test passed'
        }
        stage('Deploy') {
            echo 'Deploying the website...'
        }
        echo 'Pipeline succeeded'
    } catch (err) {
        echo 'Pipeline failed'
        throw err
    }
}
```
3. Click **Build Now**, wait for Build **#1** to turn **green**, and check **#1 → Console Output**.

---

### Step 4: Compare Failure Handling in Both Pipelines
Do this for **both** `portfolio-declarative-pipeline` and `portfolio-scripted-pipeline`:
1. Click **Configure** → in the `Test` stage, change `index.html` to **`missing.html`** (`bat 'if not exist missing.html exit 1'`) → click **Save** → **Build Now**.
2. Build **#2** turns **red (Failed)**. Open **#2 → Console Output** to compare how Declarative prints `Pipeline failed` via `post { failure }` while Scripted prints it via `catch (err)`.
3. Click **Configure**, change `missing.html` back to **`index.html`**, click **Save** → **Build Now** to confirm Build **#3** passes in **green**.

---

### Step 5: Store as a `Jenkinsfile` in GitHub & Run from SCM
1. In **Git Bash** (inside `~/portfolio-website`), create **`Jenkinsfile`** (capital **J**, no `.txt` extension) and push it to GitHub:
   ```bash
   cat << 'EOF' > Jenkinsfile
   pipeline {
       agent any
       environment {
           APP_NAME = 'portfolio-website'
       }
       stages {
           stage('Checkout') {
               steps { checkout scm }
           }
           stage('Build') {
               steps {
                   echo "Building ${APP_NAME}"
                   bat 'dir'
               }
           }
           stage('Test') {
               steps {
                   bat 'if not exist index.html exit 1'
                   echo 'index.html found - test passed'
               }
           }
           stage('Deploy') {
               steps {
                   echo 'Deploying the website...'
               }
           }
       }
       post {
           success { echo 'Pipeline succeeded' }
           failure { echo 'Pipeline failed' }
       }
   }
   EOF
   git add Jenkinsfile
   git commit -m "Add Jenkinsfile for CI/CD pipeline"
   git push origin main
   ```
2. In Jenkins, click **Dashboard → New Item** → name **`portfolio-scm-pipeline`** → select **Pipeline** → click **OK**.
3. Under **Pipeline**:
   * Change **Definition** to **Pipeline script from SCM**.
   * Set **SCM** to **Git** and paste `https://github.com/YOUR_USERNAME/portfolio-website.git`.
   * Change **Branch Specifier** from `*/master` to **`*/main`**.
   * Keep **Script Path** as **`Jenkinsfile`**.
4. Click **Save** → **Build Now**. Open **#1 → Console Output** to verify Jenkins pulled `Jenkinsfile` straight from GitHub and finished with **`Finished: SUCCESS`**.
