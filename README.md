# Git & GitHub Setup Guide

This repository documents my Git and GitHub setup on a Windows machine, including connecting a local project to an existing private GitHub repository and managing code changes.

## 1. Prerequisites

- Git installed on Windows
- GitHub account
- Git Credential Manager (for authentication)

Check Git installation:

```powershell
git --version
```

Check Git Credential Manager:

```powershell
git credential-manager --version
```

## 2. Configure Git Identity

Configure your name and email globally:

```powershell
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Verify configuration:

```powershell
git config --global user.name
git config --global user.email
```

These details identify the author of your commits. They do not authenticate you with GitHub.

## 3. Clone an Existing GitHub Repository

Navigate to your preferred projects directory:

```powershell
cd C:\Users\HP\Documents\code
```

Clone the repository:

```powershell
git clone https://github.com/USERNAME/REPOSITORY.git
```

Cloning automatically:
- Downloads the repository files.
- Creates a local Git repository.
- Configures the remote repository as `origin`.
- Sets up the local branch.

## 4. Navigate to the Project

```powershell
cd REPOSITORY
```

Check repository status:

```powershell
git status
```

## 5. Verify GitHub Remote Connection

```powershell
git remote -v
```

Expected output:

```text
origin  https://github.com/USERNAME/REPOSITORY.git (fetch)
origin  https://github.com/USERNAME/REPOSITORY.git (push)
```

`origin` is the conventional name for the remote GitHub repository.

## 6. Basic Git Commands

| Command | Purpose |
|---|---|
| `git status` | Check repository status |
| `git branch` | List local branches |
| `git remote -v` | View remote connections |
| `git add .` | Stage changes |
| `git commit -m "message"` | Commit changes locally |
| `git push` | Upload commits to GitHub |
| `git pull` | Download and integrate remote changes |
| `git fetch` | Download remote updates without merging |
| `git log` | View commit history |
| `git diff` | View unstaged changes |
| `git clone URL` | Clone a repository |

## 7. Everyday Git Workflow

Follow this workflow when working on the project.

### Step 1: Get the Latest Changes

```powershell
git pull
```

### Step 2: Modify Your Code

Make changes to project files using VS Code or your preferred editor.

### Step 3: Stage Changes

```powershell
git add .
```

### Step 4: Commit Changes

```powershell
git commit -m "Describe your changes"
```

### Step 5: Push Changes to GitHub

```powershell
git push
```

## 8. Understanding the Git Workflow

Git has three important local stages:

1. **Working Directory:** Where files are created and modified.
2. **Staging Area:** Where changes are selected using `git add`.
3. **Local Repository:** Where changes are saved permanently through `git commit`.

Finally, `git push` uploads committed changes to the remote GitHub repository.

### Important Terminology

- **Repository:** A project tracked by Git.
- **Commit:** A saved snapshot of changes.
- **Branch:** An independent line of development.
- **Remote:** A repository hosted elsewhere, such as GitHub.
- **Origin:** The default name commonly assigned to the remote repository.
- **Main:** The default branch name in many GitHub repositories.
- **Pull:** Fetches and integrates remote changes.
- **Push:** Uploads local commits to the remote repository.

## 9. Important Notes

- Run Git commands from inside the intended project directory.
- Always check `git status` before committing.
- Pull remote changes before starting work when collaborating or using multiple computers.
- Write meaningful commit messages.
- Never commit passwords, API keys, access tokens, or other secrets.
- Use `.gitignore` to exclude unnecessary files and sensitive local configuration.

---

**My Git Setup:** Windows + PowerShell + Git + Git Credential Manager + GitHub

**Purpose:** Maintain and synchronize project code between my local machine and GitHub.

## Connecting an Existing Local Repository to GitHub

If you already have a local Git repository and want to connect it to an existing GitHub repository, use `git remote add`.

### Step 1: Initialize Git (only if the local folder is not already a Git repository)

```powershell
git init
```

### Step 2: Add the GitHub repository as a remote

```powershell
git remote add origin https://github.com/USERNAME/REPOSITORY.git
```

Here:
- `git remote add` adds a remote repository.
- `origin` is the conventional name assigned to the remote.
- The URL is the address of your GitHub repository.

### Step 3: Verify the remote connection

```powershell
git remote -v
```

### Step 4: Stage and commit local files

```powershell
git add .
git commit -m "Initial commit"
```

### Step 5: Push the local branch to GitHub

```powershell
git branch -M main
git push -u origin main
```

The `-u` option establishes upstream tracking, allowing future pushes and pulls to use `git push` and `git pull` without specifying the remote and branch.

### Important: Clone vs. Remote Add

| Scenario | Command |
|---|---|
| Download an existing GitHub repository | `git clone URL` |
| Connect an existing local Git repository to GitHub | `git remote add origin URL` |
| Check remote connection | `git remote -v` |
| Change an existing remote URL | `git remote set-url origin URL` |
| Remove a remote connection | `git remote remove origin` |

**Remember:** `git clone` automatically creates the local repository and configures `origin`. Therefore, you generally do not need to run `git remote add` after cloning.