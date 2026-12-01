# Git Cheat Sheet

## Setup & Repo
- `git init` - initialize a new repo
- `git clone <url>` - clone a remote repo
- `git config --global user.name "<name>"` - set global username
- `git config --global user.email "<email>"` - set global email

## Status & Diff
- `git status` - check modified, staged, and untracked files
- `git diff` - view unstaged changes
- `git diff --staged` - view staged changes

## Stage & Commit
- `git add <file>` - stage a specific file
- `git add .` - stage all changes
- `git commit -m "<message>"` - commit staged changes
- `git commit --amend -m "<message>"` - update the last commit message

## Branching
- `git branch` - list local branches
- `git branch -a` - list local and remote branches
- `git switch <branch>` - switch to an existing branch
- `git switch -c <branch>` - create and switch to a new branch
- `git branch -d <branch>` - delete a merged branch
- `git branch -D <branch>` - force delete a branch
- `git merge <branch>` - merge `<branch>` into current branch

## Sync & Remotes
- `git remote -v` - view remote URLs
- `git remote set-url origin <url>` - change remote URL (e.g. HTTPS to SSH)
- `git fetch origin` - download remote changes without merging
- `git pull origin <branch>` - fetch and merge remote branch
- `git push origin <branch>` - push local branch to remote
- `git push -u origin <branch>` - push and set upstream tracking

## Stash
- `git stash` - save uncommitted changes temporarily
- `git stash -u` - stash including untracked files
- `git stash list` - list saved stashes
- `git stash pop` - apply latest stash and remove it
- `git stash apply` - apply latest stash without removing it
- `git stash drop` - delete latest stash

## Undo & Reset
- `git restore <file>` - discard unstaged changes in a file
- `git restore --staged <file>` - unstage a file (keep changes)
- `git reset --soft HEAD~1` - undo last commit, keep changes staged
- `git reset --hard HEAD~1` - undo last commit and discard all changes
- `git revert <commit>` - create a new commit that undoes `<commit>`

## Log
- `git log --oneline` - compact commit history
- `git log --oneline -n 10` - last 10 commits
