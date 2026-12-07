# Experiment 4: Automated Web Testing Using Selenium, pytest & Jenkins

## Theory

**Selenium** is an open-source framework for automating web browsers. **Selenium WebDriver** controls a real browser like Google Chrome to simulate user actions—opening URLs, checking page titles, and reading page text—automatically. **pytest** is a Python testing framework where test functions start with `test_`, checks use `assert`, and setup/cleanup (like opening and closing Chrome) is managed with `@pytest.fixture`. pytest can export test outcomes to a standard JUnit XML file (`results.xml`) for reporting tools.

**Jenkins** runs these automated tests on every build using a **Freestyle job** that fetches the test code from GitHub, installs dependencies, runs pytest, and publishes pass/fail reports via the **JUnit** plugin. Because Jenkins runs in the background without a screen, Chrome runs in **headless mode** (invisible). **Build Parameters** (`APP_URL` and `EXPECTED_TITLE`) let you test any website URL or expected title directly from Jenkins without changing the test code.

---

## Setup from Scratch (Only Needs a PC + Internet)

1. **Install Python (3.10+):** Go to [python.org/downloads](https://www.python.org/downloads/), download Python for Windows, run it, **tick "Add python.exe to PATH"** at the bottom, and click **Install Now**.
2. **Install Google Chrome:** Download and install from [google.com/chrome](https://www.google.com/chrome/). *(Selenium 4.20+ downloads ChromeDriver automatically.)*
3. **Install Git & Create GitHub Account:** Download Git from [git-scm.com/downloads/win](https://git-scm.com/downloads/win) (click **Next** through defaults → **Install**). Sign up free at [github.com](https://github.com). Open **Git Bash** and run:
   ```bash
   python --version
   git config --global user.name "Your Name"
   git config --global user.email "you@example.com"
   ```
4. **Install Java & Jenkins LTS:**
   * Install **JDK 17 or 21** (Windows x64 `.msi`) from [adoptium.net](https://adoptium.net).
   * Download Windows **`jenkins.msi`** from [jenkins.io/download](https://www.jenkins.io/download/) → run → choose **Run service as LocalSystem** → keep port **`8080`** (**Test Port**) → confirm JDK → **Install**.
   * Open **`http://localhost:8080`** in your browser → press **`Win + R`**, run `notepad C:\ProgramData\Jenkins\.jenkins\secrets\initialAdminPassword`, paste the password → click **Install suggested plugins** *(installs **Git** and **JUnit** automatically)* → create admin user (`admin` / `admin`) → **Start using Jenkins**.
   * *(If Python was installed after Jenkins, press `Win + R` → type `services.msc` → right-click **Jenkins** → **Restart**.)*

---

## Step-by-Step Instructions

### Step 1: Create the Selenium Test Project Files
In **Git Bash**, create the folder and files (`requirements.txt`, `test_web_app.py`, and `.gitignore`):

```bash
mkdir ~/selenium-tests
cd ~/selenium-tests

cat << 'EOF' > requirements.txt
selenium>=4.20
pytest>=8.0
EOF

cat << 'EOF' > test_web_app.py
import os
import pytest
from selenium import webdriver
from selenium.webdriver.chrome.options import Options
from selenium.webdriver.common.by import By

APP_URL = os.environ.get("APP_URL", "https://example.com")
EXPECTED_TITLE = os.environ.get("EXPECTED_TITLE", "")


@pytest.fixture
def driver():
    options = Options()
    options.add_argument("--headless=new")
    options.add_argument("--no-sandbox")
    options.add_argument("--disable-dev-shm-usage")
    browser = webdriver.Chrome(options=options)
    browser.implicitly_wait(5)
    yield browser
    browser.quit()


def test_page_has_title(driver):
    driver.get(APP_URL)
    assert driver.title.strip() != ""


def test_page_title_matches_expected(driver):
    driver.get(APP_URL)
    assert EXPECTED_TITLE in driver.title


def test_page_has_content(driver):
    driver.get(APP_URL)
    body = driver.find_element(By.TAG_NAME, "body")
    assert len(body.text.strip()) > 0
EOF

cat << 'EOF' > .gitignore
venv/
__pycache__/
results.xml
EOF
```

---

### Step 2: Run the Tests Locally First
```bash
python -m venv venv
source venv/Scripts/activate
pip install -r requirements.txt
export APP_URL=https://example.com
pytest -v
```
* Confirm all 3 tests print green **`PASSED`** and **`3 passed`** at the bottom. *(You can replace `https://example.com` with any web app URL you own.)*

---

### Step 3: Push the Project to GitHub
1. On [github.com](https://github.com), click **`+` → New repository** → name it **`selenium-tests`** → keep it **Public**, leave **README** unchecked → click **Create repository**.
2. In **Git Bash** (inside `~/selenium-tests`), push your files (replace `YOUR_USERNAME`):
   ```bash
   git init
   git add .
   git commit -m "Add Selenium tests"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/selenium-tests.git
   git push -u origin main
   ```
   *(Click **Sign in with your browser** if prompted.)*

---

### Step 4: Create & Configure the Jenkins Freestyle Job
1. Open **`http://localhost:8080`** → click **New Item** → name **`selenium-tests-job`** → select **Freestyle project** → click **OK**.
2. **General:** Tick **This project is parameterized** → click **Add Parameter → String Parameter** twice:
   * Name: **`APP_URL`** | Default Value: **`https://example.com`**
   * Name: **`EXPECTED_TITLE`** | Default Value: *(leave blank)*
3. **Source Code Management:** Select **Git** → paste `https://github.com/YOUR_USERNAME/selenium-tests.git` → change **Branch Specifier** from `*/master` to **`*/main`**.
4. **Build Steps:** Click **Add build step → Execute Windows batch command** and paste:
   ```bat
   python -m venv venv
   call venv\Scripts\activate
   pip install -r requirements.txt
   pytest --junitxml=results.xml
   ```
   *(Keep `call` before `venv\Scripts\activate`—without it, Windows exits the script early.)*
5. **Post-build Actions:** Click **Add post-build action → Publish JUnit test result report** → enter **`results.xml`** in **Test report XMLs** → click **Save**.

---

### Step 5: Run Passing, Failing & Restored Builds
1. Click **Build with Parameters** (left menu) → keep defaults → click **Build**.
2. Wait for Build **#1** to turn **green**. Open **#1 → Console Output** (`3 passed`, `Finished: SUCCESS`) and **Test Result** (3 passing tests).
3. **Observe a failing build:** Click **Build with Parameters** again → type **`Wrong Title`** in **`EXPECTED_TITLE`** → click **Build**.
4. Build **#2** turns **red (Failed)**. Open **#2 → Test Result** to see **`test_page_title_matches_expected`** marked failed (`1 failed, 2 passed`).
5. Click **Build with Parameters** one last time → enter **`Example Domain`** in **`EXPECTED_TITLE`** → click **Build** and verify Build **#3** turns **green** again.
