# Git Cheat Sheet

## Configuration

Set your name and email:

- `git config --global user.name "Your Name"`
- `git config --global user.email "youremail@example.com"`

## Repository Initialization

Create a new Git repository:

- `git init`

Clone an existing repository:

- `git clone <repository_url>`

## Basic Commands

Check the status of your working directory:

- `git status`

Add changes to the staging area:

- `git add <file>`
- `git add .`

Commit changes to the repository:

- `git commit -m "Commit message"`

## Branches

Create a new branch:

- `git branch <branch_name>`

Switch to a branch:

- `git switch <branch_name>`

Create and switch to a new branch:

- `git switch -c <branch_name>`

List all local branches:

- `git branch`

List all branches:

- `git branch -r`

Delete a branch (locally):

- `git branch -d <branch_name>`

## Remote Repositories

Add a remote repository:

- `git remote add <remote_name> <remote_url>`

Fetch changes from a remote repository:

- `git fetch <remote_name>`

Pull changes from a remote repository:

- `git pull <remote_name> <branch_name>`

Push changes to a remote repository:

- `git push <remote_name> <branch_name>`

## Merging

Merge changes from one branch into another:

- `git merge <branch_name>`

## Undoing Changes

Discard changes in the working directory:

- `git checkout -- <file>`

Undo the last commit (careful with this):

- `git reset HEAD~1`

## History

View commit history:

- `git log`

View a specific commit:

- `git show <commit_hash>`
