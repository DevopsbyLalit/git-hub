

Download for Linux and Unix
It is easiest to install Git on Linux using the preferred package manager of your Linux distribution. If you prefer to build from source, you can find tarballs on kernel.org. The latest version is 2.51.0

Debian/Ubuntu
For the latest stable version for your release of Debian/Ubuntu

# apt-get install git
For Ubuntu, this PPA provides the latest stable upstream Git version

# add-apt-repository ppa:git-core/ppa
# apt update; apt install git
Fedora
# yum install git (up to Fedora 21)
# dnf install git (Fedora 22 and later)
Gentoo
# emerge --ask --verbose dev-vcs/git
Arch Linux
# pacman -S git
openSUSE
# zypper install git
Mageia
# urpmi git
Nix/NixOS
# nix-env -i git
FreeBSD
# pkg install git
Solaris 9/10/11 (OpenCSW)
# pkgutil -i git
Solaris 11 Express, OpenIndiana
# pkg install developer/versioning/git
OpenBSD
# pkg_add git
Alpine
$ apk add git
Red Hat Enterprise Linux, Oracle Linux, CentOS, Scientific Linux, et al.
RHEL and derivatives typically ship older versions of git. You can download a tarball and build from source, or use a 3rd-party repository such as the IUS Community Project to obtain a more recent version of git.

Slitaz
$ tazpkg get-install git







# git-hub
how to push repository

1 => cd ~/<-file-name->

2 => git init

GitHub me ek new repo banao

Ja https://github.com/new

Repo name: <-repo-name-> (ya jo tu chahe)

Public rakho ✅

Abhi kuch bhi tick mat kar (README, .gitignore, etc.) — khali repo bana.

4. Remote set karo

GitHub repo create karne ke baad URL milega (jaise):

3 => git remote add origin https://github.com/DevopsbyLalit/docker-<--repo-name->

4 => git add .

5 => git commit -m "First commit - Dockerized Flask App"

6 => git branch -M main

7 => git push -u origin main



structured, detailed code guide with explanations, step-by-step commands, and a simulated practice scenario. You’ll be able to follow this on your system like a mini-lab.

📑 Git Advanced Commands — Complete Practice Guide
📦 Setup: Create a Practice Repository
# Create a practice directory and initialize Git
mkdir git-advanced-practice
cd git-advanced-practice
git init

# Create initial file
echo "Line 1" > file.txt

# Stage and commit
git add file.txt
git commit -m "Initial commit"
📌 1️⃣ Git Stash — Temporarily Save Uncommitted Changes
# Modify file without committing
echo "Temporary work" >> file.txt

# Save changes in a stash
git stash

# List stashes
git stash list

# Apply the most recent stash and remove it from the stack
git stash pop

# Or apply without removing
git stash apply

# Drop the stash if no longer needed
git stash drop
nano temp.txt 
git status
git stash save
ls
cat temp.txt 
git stash list
git stash show
git stash show -p stash@{0}
git stash apply stash@{0}
git stash drop stash@{0}
git stash pop
git stash branch feature-from-stash stash@{0}
git stash -u
git stash -a
git stash clear
📌 2️⃣ Git Rebase — Reapply Commits on Top of Another Base
# Create a new branch and make a commit
git checkout -b feature
echo "Feature line" >> file.txt
git add file.txt
git commit -m "Feature commit"

# Switch to main branch and make another commit
git checkout main
echo "Main line" >> file.txt
git add file.txt
git commit -m "Main commit"

# Rebase feature branch on top of main
git checkout feature
git rebase main
🔍 Check history

git log --oneline --graph --all
📌 3️⃣ Git Cherry-Pick — Apply Specific Commit to Current Branch
# Find the commit hash you want to cherry-pick
git log --oneline

# Apply a specific commit
git cherry-pick <commit-hash>
📌 4️⃣ Git Reset and Reflog — Rollback Changes
# Make a test commit
echo "Test line" >> file.txt
git add file.txt
git commit -m "Test commit"

# View log
git log --oneline

# Reset to previous commit (destructive)
git reset --hard HEAD~1

# View reflog to recover lost commits
git reflog

# Checkout a lost commit
git checkout <commit-hash-from-reflog>
📌 5️⃣ Git Tag — Create and Manage Release Tags
# Create a lightweight tag
git tag v1.0

# Create an annotated tag
git tag -a v1.0 -m "Version 1.0 Release"

# List tags
git tag

# Push tags to remote
git push origin --tags
📌 6️⃣ Git Clean — Remove Untracked Files
# Create an untracked file
touch temp.log

# See what would be removed
git clean -nd

# Remove untracked files
git clean -fd
📌 7️⃣ Git Blame — Find Who Modified Each Line
git blame file.txt
📌 8️⃣ Git Diff Between Branches
# View differences between main and feature branch
git diff main..feature
📌 9️⃣ Git Bisect — Locate the Commit That Introduced a Bug
# Start bisect
git bisect start

# Mark current commit as bad
git bisect bad

# Mark a known good commit
git bisect good <commit-hash>

# Git will automatically checkout midpoint commits; test each one and mark as good or bad
# Continue with:
git bisect good
# or
git bisect bad

# When done, reset bisect
git bisect reset
📌 🔟 Git Merge — Squash Commits
# Merge all feature branch commits into one when merging to main
git checkout main
git merge --squash feature
git commit -m "Merged feature branch as one commit"
📌 📊 View History Graphically
git log --oneline --graph --all
📁 Directory Structure after Full Practice
git-advanced-practice/
├── file.txt
└── (Git repo initialized)
📑 Bonus: Save Practice as a Script
git-practice.sh
#!/bin/bash

mkdir git-advanced-practice
cd git-advanced-practice
git init

echo "Line 1" > file.txt
git add file.txt
git commit -m "Initial commit"

echo "Temporary work" >> file.txt
git stash

git stash pop

git checkout -b feature
echo "Feature line" >> file.txt
git add file.txt
git commit -m "Feature commit"

git checkout main
echo "Main line" >> file.txt
git add file.txt
git commit -m "Main commit"

git checkout feature
git rebase main

git log --oneline --graph --all

