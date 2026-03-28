# git.md — Git Reference

---

## Setup

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global core.editor "vim"
git config --list                         # view all config
```

---

## Starting a Repo

```bash
git init                          # initialize new repo
git clone <url>                   # clone remote repo
git clone <url> my-folder         # clone into custom folder name
```

---

## Daily Workflow

```bash
git status                        # see what's changed
git add file.txt                  # stage a file
git add .                         # stage everything
git add -p                        # stage interactively (hunk by hunk)
git commit -m "message"           # commit staged changes
git commit --amend                # edit the last commit message
git push origin main              # push to remote
git pull                          # fetch + merge
git fetch                         # fetch without merging
```

---

## Branching

```bash
git branch                        # list local branches
git branch -a                     # list all branches (including remote)
git branch feature/login          # create a new branch
git switch feature/login          # switch to branch
git switch -c feature/login       # create and switch in one step
git merge feature/login           # merge branch into current
git branch -d feature/login       # delete branch (safe — merged only)
git branch -D feature/login       # force delete branch
```

---

## Viewing History

```bash
git log                           # full commit history
git log --oneline                 # compact view
git log --oneline --graph --all   # visual branch graph
git log -p file.txt               # history of changes to a file
git show <commit>                 # details of a specific commit
git diff                          # unstaged changes
git diff --staged                 # staged changes
git diff main..feature/login      # diff between branches
```

---

## Undoing Things

```bash
git restore file.txt              # discard unstaged changes to a file
git restore --staged file.txt     # unstage a file (keep changes)
git revert <commit>               # create a new commit that undoes a commit
git reset --soft HEAD~1           # undo last commit, keep changes staged
git reset --mixed HEAD~1          # undo last commit, keep changes unstaged
git reset --hard HEAD~1           # undo last commit, discard changes (destructive)
```

> `reset --hard` is destructive — lost commits can still be recovered via `git reflog` within ~90 days.

---

## Stashing

```bash
git stash                         # stash current changes
git stash push -m "wip: auth"     # stash with a label
git stash list                    # view all stashes
git stash pop                     # apply most recent stash and remove it
git stash apply stash@{2}         # apply a specific stash (keep it)
git stash drop stash@{0}          # delete a stash
```

---

## Remote Management

```bash
git remote -v                             # list remotes
git remote add origin <url>               # add a remote
git remote set-url origin <new-url>       # change remote URL
git push -u origin feature/login          # push + set upstream
git push --delete origin feature/login    # delete a remote branch
```

---

## History Rewriting

```bash
git rebase main                   # rebase current branch onto main
git rebase -i HEAD~3              # interactive rebase — last 3 commits
```

**Interactive rebase options:**

| Command | Effect |
|---------|--------|
| `pick` | keep the commit |
| `reword` | keep, but edit the message |
| `squash` | merge into previous commit |
| `fixup` | squash, discard this commit's message |
| `drop` | remove the commit entirely |

> Don't rebase commits that have already been pushed to a shared branch.

---

## Recovery

```bash
git reflog                        # log of every HEAD movement
git checkout <reflog-hash>        # recover a "deleted" commit
git bisect start                  # start binary search for a bug
git bisect bad                    # mark current commit as bad
git bisect good <commit>          # mark a known good commit
git bisect reset                  # exit bisect mode
```

---

## Useful Aliases

Add to `~/.gitconfig` under `[alias]`:

```ini
[alias]
    st = status
    co = switch
    lg = log --oneline --graph --all
    undo = reset --soft HEAD~1
    aliases = config --get-regexp alias
```

---

## .gitignore Patterns

```gitignore
*.log           # ignore all .log files
build/          # ignore entire directory
!important.log  # exception — do not ignore this one
**/*.tmp        # ignore .tmp files in any subdirectory
.env            # always ignore secrets
```
