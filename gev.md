# Git Command Reference

A quick reference for common Git commands, presented in a logical workflow order.

## 1. Initializing a Git Repository

To start tracking a project with Git, you first need to initialize a repository.

```bash
# Navigate to your project directory
cd /path/to/your/project

# Initialize a new Git repository
git init
```

## 2. Configuring Your Local Identity

Set a username and email specific to this repository. This will be used in your commits. If you don't set this, your global Git configuration will be used.

```bash
# Set a username for the current repository
git config user.name "Your Name"

# Set an email for the current repository
git config user.email "youremail@example.com"
```

## 3. Ignoring Files

To prevent certain files (like log files, build artifacts, or dependency folders) from being tracked by Git, create a `.gitignore` file.

```bash
# Create a .gitignore file
touch .gitignore
```

Then, open `.gitignore` in a text editor and add the names of files or directories you want to ignore. For example:
```
node_modules/
*.log
.env
```

## 4. Adding and Committing Files

Stage your files for a commit and then save them to the repository's history.

```bash
# Stage a specific file for the next commit
git add <filename>

# Or, stage all new and modified files
git add .

# Commit the staged files with a descriptive message
git commit -m "Your descriptive commit message"
```

## 5. Pushing Changes to a Remote Repository

To collaborate or back up your code, you need to push your commits to a remote repository (like one on GitHub).

```bash
# Add a remote repository (only needs to be done once)
# Replace <URL> with your remote repository's URL
git remote add origin <URL>

# Push your committed changes to the 'main' branch on the remote
# The -u flag sets the upstream branch for future pushes
git push -u origin main
```

## 6. Working with Branches

Branches allow you to work on different features or fixes in isolation.

```bash
# Create a new branch
git branch <new-branch-name>

# Switch to the new branch to start working on it
git switch <new-branch-name>

# You can also create and switch to a new branch in one command
git checkout -b <another-new-branch>
```

## 7. Removing Files

To remove a file from your project and have Git track the deletion:

```bash
# Remove the file from the project and stage the deletion
git rm <filename>

# Commit the deletion
git commit -m "Remove <filename>"

# Push the change to the remote
git push
```

## 8. Undo Repository Initialization

If you want to stop tracking the project with Git (un-initialize it) without deleting your project files, you can simply remove the hidden `.git` directory.

**Warning:** This will delete the entire commit history of your project. This action is not easily reversible.

```bash
# Navigate to the root of your project directory
cd /path/to/your/project

# Remove the .git directory
rm -rf .git
```

## 9. Switching GitHub Accounts on the Command Line

Git uses a credential helper to store your username and password for HTTPS connections. To "sign out" and use a different account, you need to clear these stored credentials. The method varies by operating system.

**For all OS (using git-credential-manager):**
The most common way is to tell the credential manager to erase the credentials for `github.com`.

```bash
# This command will prompt the credential helper to forget the credentials
git credential-manager-core erase <<'EOF'
protocol=https
host=github.com
EOF
```
*Note: On older systems, you might need `git credential-manager erase`.*

The next time you `git push` or `git pull`, you will be prompted for your new username and password, which will then be cached.

## Bonus Tips

Here are some other useful commands:

```bash
# Check the status of your working directory and staging area
git status

# View the commit history
git log

# Fetch changes from the remote and merge them into your current branch
git pull

# Temporarily save changes that are not ready to be committed
git stash

# Apply the most recently stashed changes and remove them from the stash list
git stash pop

# See the differences between your working directory and the last commit
git diff
```
