# Experiment 2: Version Control & Collaboration Using GitHub

## Theory

A **remote repository** is a copy of your project hosted online so multiple people can access and update it from different computers. **GitHub** is a web platform that hosts Git repositories and adds collaboration tools like Pull Requests and version tags. Git gives a remote server a short nickname—by default, **`origin`**. To keep your local copy and GitHub in sync, you use `git push` (uploads your commits to GitHub), `git fetch` (downloads remote updates without touching your files yet), `git pull` (downloads and immediately merges updates into your branch), and `git clone` (downloads a complete copy of a remote repo to a new folder).

Team collaboration on GitHub follows a **Branch and Pull Request (PR)** workflow: a developer creates a separate feature branch, pushes it to GitHub, and opens a Pull Request so teammates can review the code before merging it into `main`. For security, GitHub does not accept account passwords in the terminal—you authenticate via browser sign-in, a Personal Access Token (HTTPS), or an SSH key. Git also provides handy day-to-day tools such as `git stash` (temporarily shelve unfinished work), `git restore` (discard uncommitted edits), `git tag` (mark official releases like `v1.0`), and `git revert` (safely undo an older commit by creating a new opposite commit).

---

## Before You Start
Open **Git Bash** and make sure you are signed into your **GitHub account** in a browser. *(This experiment continues using the `portfolio-website` folder from Experiment 1. To paste in Git Bash, right-click → **Paste**.)*

---

## Step-by-Step Instructions

### Step 1: Create an Empty Repository on GitHub
1. Open [github.com](https://github.com) and sign in.
2. Click the **`+`** icon (top-right) → **New repository**.
3. Set **Repository name** to `portfolio-website`.
4. Leave **README** and **.gitignore** **unchecked** (the repo must stay empty) and click **Create repository**.
5. Copy the HTTPS URL shown on screen (example: `https://github.com/YOUR_USERNAME/portfolio-website.git`).

### Step 2: Open Local Repo & Connect It to GitHub
```bash
cd ~/portfolio-website
git status
git log --oneline
git remote add origin https://github.com/YOUR_USERNAME/portfolio-website.git
git remote -v
```
* Replace `YOUR_USERNAME` with your real GitHub username. `git remote -v` confirms GitHub is linked as `origin`.
* *(If `portfolio-website` doesn't exist on your exam PC yet, create it quickly first: `mkdir ~/portfolio-website && cd ~/portfolio-website && echo '<h1>About Me</h1>' > about.html && git init && git branch -M main && git add . && git commit -m "Initial commit"`.)*

### Step 3: Push Your Local `main` Branch to GitHub
```bash
git push -u origin main
```
* If a GitHub login window pops up, click **Sign in with your browser** and approve. *(If asked for a password in the terminal, paste a GitHub Personal Access Token—normal account passwords do not work.)*
* Refresh your GitHub page—your website files and commits will now appear online.

### Step 4: Clone the Repository (Simulate a Teammate)
```bash
cd ..
git clone https://github.com/YOUR_USERNAME/portfolio-website.git portfolio-clone
cd portfolio-clone
git status
git log --oneline
```
* This downloads a fresh second copy of the project into a new folder called `portfolio-clone`.

### Step 5: Edit `about.html` as the Teammate & Push
```bash
echo '<h1>About Me</h1><p>I am learning DevSecOps and GitHub collaboration.</p>' > about.html
git status
git diff
git add about.html
git commit -m "Update about page"
git push origin main
```
* This updates `about.html` inside `portfolio-clone` and sends the change up to GitHub.

### Step 6: Return to Original Repo, Fetch & Pull the Update
```bash
cd ../portfolio-website
git fetch origin
git log --oneline origin/main
git pull origin main
cat about.html
```
* `git fetch origin` downloads the teammate's commit quietly so you can inspect it with `git log --oneline origin/main`.
* `git pull origin main` brings the change into your files (`cat about.html` confirms the new sentence is there).

### Step 7: Create a Feature Branch, Add `contact.html` & Push
```bash
git switch -c feature/contact-page
echo '<h1>Contact Me</h1><p>Email: student@example.com</p>' > contact.html
git add contact.html
git commit -m "Add contact page"
git push -u origin feature/contact-page
```
* *(If `git switch` fails on an old PC, use `git checkout -b feature/contact-page`.)*

### Step 8: Merge via Pull Request on GitHub & Sync Locally
In your browser on GitHub:
1. Click the **Compare & pull request** button (or go to **Pull requests** → **New pull request** from `feature/contact-page` into `main`).
2. Click **Create pull request**.
3. Click **Merge pull request** → **Confirm merge**.
4. Click **Delete branch** to clean up the remote branch.

Now switch back to `main` in Git Bash, pull the merged changes, and delete the local feature branch:
```bash
git switch main
git pull origin main
git branch -d feature/contact-page
```

### Step 9: Practice `git stash` & `git restore`
```bash
echo '<p>Temporary work for stash experiment</p>' >> about.html
git status
git stash
git stash list
git stash pop
git restore about.html
```
* `git stash` hides your unfinished edit, `git stash pop` brings it back, and `git restore about.html` discards that temporary test line cleanly.

### Step 10: Tag a Release & Push the Tag to GitHub
```bash
git tag -a v1.0 -m "First release"
git tag
git push origin v1.0
```
* Refresh GitHub and check **Tags**—`v1.0` will appear there.

### Step 11: Undo a Commit Safely Using `git revert`
First view your recent commit IDs:
```bash
git log --oneline -5
```
Copy the 7-character code next to **`Update about page`** (for example, `10c070a` — pick a normal commit, not the merge commit), then run:
```bash
git revert --no-edit YOUR_COMMIT_ID
git push origin main
```
* Replace `YOUR_COMMIT_ID` with the real 7-character code (do **not** type `<commit-id>` with angle brackets!).
* `--no-edit` saves the revert commit automatically without opening a text editor. *(If an editor ever opens, press `Esc`, type `:wq`, and press Enter.)*
