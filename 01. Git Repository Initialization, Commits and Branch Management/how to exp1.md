# Experiment 1: Version Control Using Git

## Theory

**Version control** tracks changes to project files over time so teams can collaborate safely and restore earlier working versions whenever needed. **Git** is a free, distributed version control system where every developer holds a complete copy of the project and its full history locally. Git manages files across three areas: the **Working Directory** (your project folder where you edit files), the **Staging Area** (where you prepare selected files with `git add`), and the **Local Repository** (the hidden `.git` folder where permanent snapshots called commits are saved with `git commit`).

A **branch** is an independent workspace that lets you build a new feature without breaking stable code on `main`, while **`HEAD`** points to whichever branch you are currently on. When work is ready, `git merge` combines branches back together. If both branches edited the exact same lines of the same file, Git pauses with a **merge conflict** and marks the clashing lines with `<<<<<<<`, `=======`, and `>>>>>>>`. You resolve it by keeping the desired combined content, removing the marker lines, staging the file, and committing the merge.

---

## Setup from Scratch (Only Needs a PC + Internet)

1. **Install Git:** Go to [git-scm.com/downloads/win](https://git-scm.com/downloads/win), download the Windows installer, run it, and keep clicking **Next** (default options) → **Install → Finish**. *(Skip if already installed.)*
2. **Open Git Bash & Set Your Identity:** Press the **Windows key** → type **Git Bash** → press **Enter** *(right-click → **Paste** to paste commands)*, and run with your own name and email:
   ```bash
   git --version
   git config --global user.name "Your Name"
   git config --global user.email "you@example.com"
   git config --global --list
   ```

---

## Step-by-Step Instructions

### Step 1: Create the Project Folder & Starter Files
```bash
mkdir ~/portfolio-website
cd ~/portfolio-website
mkdir css images
echo '<nav><a href="index.html">Home</a></nav>' > index.html
echo '<h1>About Me</h1>' > about.html
echo 'body { font-family: Arial; }' > css/style.css
```
* Creates your project folder, subfolders (`css`, `images`), and 3 starter website files automatically.

---

### Step 2: Initialize Git, Stage & Commit Initial Files
```bash
git init
git branch -M main
git status
git add index.html about.html css/style.css
git status
git commit -m "Add initial portfolio website files"
git log --oneline
```
* Your prompt now shows `(main)`. *(Ignore any `LF will be replaced by CRLF` warning on Windows and note that empty `images/` is ignored by Git—both are normal.)*

---

### Step 3: Create a Feature Branch & Add the Projects Section
```bash
git switch -c feature/projects
git branch
echo '<h1>My Projects</h1>' > projects.html
echo '<nav><a href="index.html">Home</a> <a href="projects.html">Projects</a></nav>' > index.html
git status
git diff
git add .
git commit -m "Add Projects section"
```
* `git branch` puts `*` next to `feature/projects`, `git diff` shows the exact line changed in `index.html`, and `git add .` stages both files.

---

### Step 4: Switch to `main` & Make a Conflicting Edit
```bash
git switch main
echo '<nav><a href="index.html">Home</a> <a href="contact.html">Contact</a></nav>' > index.html
git add index.html
git commit -m "Add Contact link to navigation"
git log --oneline --graph --all
```
* Simulates a teammate editing the exact same line in `index.html` on `main`. The graph now shows two branches splitting out.

---

### Step 5: Merge `feature/projects` Into `main` (Triggers Conflict)
```bash
git merge feature/projects
git status
cat index.html
```
* Git prints `CONFLICT (content): Merge conflict in index.html` and your prompt changes to `(main|MERGING)`—**this is expected!**
* `cat index.html` shows the conflict markers (`<<<<<<< HEAD`, `=======`, `>>>>>>> feature/projects`).

---

### Step 6: Resolve the Conflict & Finish the Merge
Open `index.html` in Notepad:
```bash
notepad index.html
```
1. **Delete everything** in `index.html` (including `<<<<<<<`, `=======`, and `>>>>>>>`).
2. Paste this single combined line:
   ```html
   <nav><a href="index.html">Home</a> <a href="projects.html">Projects</a> <a href="contact.html">Contact</a></nav>
   ```
3. Press **Ctrl + S** to save, then close Notepad.

Stage the fixed file and commit the merge:
```bash
git add index.html
git commit -m "Merge feature/projects and resolve conflict in navigation"
```
* Your prompt returns from `(main|MERGING)` to `(main)`.

---

### Step 7: View Final Commit Graph & Delete the Merged Branch
```bash
git log --oneline --graph --all
git branch -d feature/projects
```
* The graph now shows both branches splitting and merging back cleanly, and `feature/projects` is deleted. *(If any `git log` screen pauses at `:` or `(END)`, press **`q`** to exit.)*
