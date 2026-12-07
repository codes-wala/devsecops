# Experiment 2: Version Control & Collaboration Using GitHub

## Theory

A **remote repository** is an online copy of your project that lets multiple people share code and stay synchronized across different computers. **GitHub** is a web platform that hosts Git repositories and adds collaboration features like Pull Requests and release tags. Git refers to the linked remote server by a short nickname—by default **`origin`**. Core sync commands are `git push` (uploads local commits to GitHub), `git fetch` (downloads remote updates without altering your files yet), `git pull` (downloads and merges remote updates), and `git clone` (creates a complete local copy of a remote repo).

Team collaboration on GitHub follows a **Branch and Pull Request (PR)** workflow: a developer builds a feature on a separate branch, pushes it to GitHub, and opens a PR for review before merging into `main`. For security, GitHub uses browser sign-in, Personal Access Tokens, or SSH keys instead of account passwords. Everyday Git utilities include `git stash` (temporarily shelve unfinished edits), `git restore` (discard uncommitted changes), `git tag` (mark releases like `v1.0`), and `git revert` (safely undo an earlier commit by creating a new reverse commit).

---

## Setup from Scratch (Only Needs a PC + Internet)

1. **Install Git:** Go to [git-scm.com/downloads/win](https://git-scm.com/downloads/win), download the Windows installer, run it, keep clicking **Next** (default options) → **Install → Finish**.
2. **Create a GitHub Account:** Go to [github.com](https://github.com) → click **Sign up** → create a free account and verify your email. *(Skip if you already have one.)*
3. **Open Git Bash & Set Your Identity:** Press the **Windows key** → type **Git Bash** → press **Enter** *(right-click → **Paste** to paste commands)*, and run with your own name and email:
   ```bash
   git --version
   git config --global user.name "Your Name"
   git config --global user.email "you@example.com"
   ```

---

## Step-by-Step Instructions

### Step 1: Create a Local Repository from Scratch
```bash
mkdir ~/portfolio-website
cd ~/portfolio-website
echo '<h1>Home</h1>' > index.html
echo '<h1>About Me</h1>' > about.html
git init
git branch -M main
git add .
git commit -m "Initial portfolio website files"
git log --oneline
```
* Creates a fresh local Git repo with two starter files and 1 commit on `main`.

---

### Step 2: Create an Empty Repo on GitHub & Push
1. In your browser on [github.com](https://github.com), click **`+` (top-right) → New repository**.
2. Enter Repository name **`portfolio-website`**, leave **README** and **.gitignore** **unchecked**, and click **Create repository**.
3. Connect your local folder and push (replace `YOUR_USERNAME` with your GitHub username):
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/portfolio-website.git
   git remote -v
   git push -u origin main
   ```
4. When the GitHub login popup appears, click **Sign in with your browser** and authorize. *(Refresh your GitHub page—your files are now online!)*

---

### Step 3: Clone the Repo, Edit & Push (Simulate a Teammate)
```bash
cd ..
git clone https://github.com/YOUR_USERNAME/portfolio-website.git portfolio-clone
cd portfolio-clone
echo '<h1>About Me</h1><p>Learning GitHub collaboration.</p>' > about.html
git add about.html
git commit -m "Update about page"
git push origin main
```
* Downloads a second copy into `portfolio-clone`, edits `about.html`, and pushes the teammate's update to GitHub.

---

### Step 4: Fetch & Pull the Update into Your Original Repo
```bash
cd ../portfolio-website
git fetch origin
git log --oneline origin/main
git pull origin main
cat about.html
```
* `git fetch origin` downloads the change quietly so you can inspect it; `git pull origin main` merges it into your files (`cat about.html` shows the new text).

---

### Step 5: Create a Branch, Push & Merge via Pull Request
```bash
git switch -c feature/contact-page
echo '<h1>Contact Me</h1><p>Email: student@example.com</p>' > contact.html
git add contact.html
git commit -m "Add contact page"
git push -u origin feature/contact-page
```
Now in your browser on GitHub:
1. Click **Compare & pull request** → **Create pull request**.
2. Click **Merge pull request** → **Confirm merge** → **Delete branch**.

Back in Git Bash, sync your local `main` branch and delete the old local branch:
```bash
git switch main
git pull origin main
git branch -d feature/contact-page
```

---

### Step 6: Practice `stash`, `restore`, `tag`, and `revert`
**Stash & Restore** (shelve unfinished work, restore it, then discard it):
```bash
echo '<p>Temporary note</p>' >> about.html
git stash
git stash list
git stash pop
git restore about.html
```

**Tag a Release & Push It to GitHub:**
```bash
git tag -a v1.0 -m "First release"
git tag
git push origin v1.0
```

**Undo a Commit Safely Using `revert`:**
```bash
git log --oneline -5
```
Copy the 7-character code next to **`Update about page`** (replace `COMMIT_ID` below with that real code—no angle brackets):
```bash
git revert --no-edit COMMIT_ID
git push origin main
```
* Refresh GitHub to see **`v1.0`** under **Tags** and the revert commit under **Commits**.
