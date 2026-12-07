# Experiment 1: Version Control Using Git

## Theory

Version control is a system that tracks changes made to project files over time so teams can collaborate safely and go back to an earlier working version whenever needed. Git is a free, distributed version control system where every developer has a full copy of the project and its complete history on their computer. Git manages files across three areas: the **Working Directory** (your project folder where you edit files), the **Staging Area** (where you prepare selected files using `git add`), and the **Local Repository** (the hidden `.git` folder where permanent snapshots called commits are saved using `git commit`).

A **branch** is an independent workspace that lets you build a new feature without disturbing the stable code on the `main` branch, while **HEAD** points to whichever branch you are currently on. When a feature is ready, you combine it back into `main` using `git merge`. If both branches edited the exact same lines of the same file, Git pauses and reports a **merge conflict**, marking the clashing lines with `<<<<<<<`, `=======`, and `>>>>>>>`. You resolve it by editing the file to keep the right content, deleting the markers, staging the file, and committing the merge.

---

## Before You Start
Open **Git Bash** (press the Windows key → type **Git Bash** → press Enter). Type each command below and press **Enter** after every line. *(To paste in Git Bash, right-click → **Paste**.)*

---

## Step-by-Step Instructions

### Step 1: Check Git & Set Your Name and Email
```bash
git --version
git config --global user.name "Atharva Ghag"
git config --global user.email "atharva@example.com"
git config --global --list
```
* Replace the name and email with your own. The last command confirms they are saved.

### Step 2: Create the Website Folder & Starting Files
```bash
mkdir portfolio-website
cd portfolio-website
mkdir css images
echo '<nav><a href="index.html">Home</a></nav>' > index.html
echo '<h1>About Me</h1>' > about.html
echo 'body { font-family: Arial; }' > css/style.css
```
* This creates your project folder, subfolders (`css`, `images`), and 3 starter website files automatically.

### Step 3: Initialize Git & Rename Branch to `main`
```bash
git init
git branch -M main
git status
```
* Your prompt now shows `(main)`, and `git status` lists `about.html`, `css/`, and `index.html` in red. *(Empty `images/` is ignored by Git — this is normal.)*

### Step 4: Stage & Commit the Initial Files
```bash
git add index.html about.html css/style.css
git status
git commit -m "Add initial portfolio website files"
git log --oneline
```
* Ignore any `LF will be replaced by CRLF` warning on Windows — it is normal.
* `git log --oneline` shows your first saved snapshot on `main`.

### Step 5: Create & Switch to the Feature Branch
```bash
git switch -c feature/projects
git branch
```
* Your prompt now shows `(feature/projects)` and `git branch` puts a `*` next to it. *(If `git switch` fails on an old PC, use `git checkout -b feature/projects`.)*

### Step 6: Add the Projects Section on the Feature Branch
```bash
echo '<h1>My Projects</h1>' > projects.html
echo '<nav><a href="index.html">Home</a> <a href="projects.html">Projects</a></nav>' > index.html
git status
git diff
git add .
git commit -m "Add Projects section"
```
* `git diff` shows the exact line changed in `index.html`, and `git add .` stages all new and modified files before committing.

### Step 7: Switch to `main` & Make a Conflicting Edit
```bash
git switch main
echo '<nav><a href="index.html">Home</a> <a href="contact.html">Contact</a></nav>' > index.html
git add index.html
git commit -m "Add Contact link to navigation"
git log --oneline --graph --all
```
* This simulates a teammate editing the exact same line in `index.html` on `main`. The graph now shows two separate branches splitting out.

### Step 8: Merge `feature/projects` Into `main` (Creates Conflict)
```bash
git merge feature/projects
git status
```
* Git prints `CONFLICT (content): Merge conflict in index.html` and your prompt changes to `(main|MERGING)`. **This is expected!**
* `git status` shows `both modified: index.html` in red.

### Step 9: Resolve the Conflict & Complete the Merge
First view the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`):
```bash
cat index.html
```
Now open `index.html` in Notepad (or VS Code using `code index.html`):
```bash
notepad index.html
```
1. **Delete everything** inside `index.html` (including `<<<<<<<`, `=======`, and `>>>>>>>`).
2. Paste this single combined line:
   ```html
   <nav><a href="index.html">Home</a> <a href="projects.html">Projects</a> <a href="contact.html">Contact</a></nav>
   ```
3. Press **Ctrl + S** to save, then close Notepad.

Stage the fixed file and finish the merge commit:
```bash
git add index.html
git commit -m "Merge feature/projects and resolve conflict in navigation"
```
* Your prompt returns to `(main)`.

### Step 10: View Final History & Delete the Merged Branch
```bash
git log --oneline --graph --all
git branch -d feature/projects
```
* The graph now shows both branches splitting and merging back together cleanly, and `feature/projects` is deleted. *(If a log screen pauses at `:` or `(END)`, press `q` to exit.)*
