# Git & GitHub Learning

This repository is a personal encyclopedia of Git and GitHub concepts, commands, and practices — based on everything learned during an intensive course on version control and software collaboration.

## Purpose

Document, organize and make it easy to search for Git and GitHub information, serving as a quick reference for day-to-day questions and knowledge sharing.

---

## Table of Contents

- [Git Concepts](#git-concepts)
- [Detached HEAD](#detached-head)
- [Git Configs](#git-configs)
- [Git Config User](#git-config-user)
- [Initialize Git and Commit Changes Locally](#initialize-git-and-commit-changes-locally)
- [Check Git History](#check-git-history)
- [Git Reset](#git-reset)
- [Git Branch](#git-branch)
- [Git Stash](#git-stash)
- [Git Merge](#git-merge)
- [Git Rebase](#git-rebase)
- [Resolving Conflicts During Merge](#resolving-conflicts-during-merge)
- [Resolving Conflicts During Rebase](#resolving-conflicts-during-rebase)
- [Git Squash](#git-squash)
- [Git Cherry Pick](#git-cherry-pick)
- [Setup SSH Keys](#setup-ssh-keys)
- [Git Clone](#git-clone)
- [GitHub: Workflow with Branches](#github-workflow-with-branches)
- [GitHub: Challenge](#github-challenge)
- [GitHub: Create Remote Repo](#github-create-remote-repo)
- [GitHub: Create Remote Repo from VS Code](#github-create-remote-repo-from-vs-code)
- [GitHub: Pull Request in Production Project](#github-pull-request-in-production-project)
- [GitHub: Squash Locally](#github-squash-locally)
- [More Git Commands](#more-git-commands)
- [filter-repo](#filter-repo)

---

## Git Concepts

| Concept | Description |
|---------|-------------|
| **Stage on git** | The area between the project directory (where the changes are done) and the repository (where the commits are).<br>- When `git add .`, all changes go to the **STAGE AREA**.<br>- The changes are ready to be committed.<br>- After `git commit -m "message"` the changes go officially to the repository history. |
| **git squash** | Used to combine multiple commits into a single commit — cleaner and to only 1 commit. Avoids repository pollution with multiple commits. Combines all changes/commits in only one commit. |
| **cherry pick** | Cherry pick some specific change instead of merging the entire branch and then dealing with all kinds of extra issues. |
| **Commit messages** | Keep it short and clear, use the imperative mood: `"fix bug"`, NOT `"fixes bug"`. Think as `"this commit will..."` => `"fix bug"`. Use prefixes like: `fix`, `docs`, `refactor`, etc. |
| **origin** | Alias (nickname) defined by convention referring to the remote repository. Instead of using the URL anytime a git remote command is used, git uses `origin` to refer to the remote URL. |
| **git filter-repo** | Tool used to modify/rewrite Git repository history in a more efficient, fast and easy way than `git-filter-branch` (Git default). |

---

## Detached HEAD

By returning to a specific commit and inside that commit, if any changes are made, they are not associated with any branch. In git, if we want to save those commits and access them later, we do need to associate the commits with a specific branch.

**2 options:**
- In the detached HEAD state, create a new branch on the current state/commit. That is, ALL changes from here will be created FROM that specific commit.
- Second option: create a branch to that specific commit using the commit hash_ID:
  - `git checkout -b hash_ID`
  - Use a specific name and the hash ID: `git checkout -b payment hash_ID` — then all files/folders associated with that commit will be available to make the changes needed.

**Summary:**
- Either create the new branch once already in detached HEAD state.
- Or create a branch using the commit hash ID.

---

## Git Configs

| Command | Description |
|---------|-------------|
| `git credentials-cache exit` | Clean and reconfigure git credentials |
| `git config --global credential.helper` | Which helper is globally configured. Result: `store` means Git is configured to store credentials in plain text on disk, instead of only in temporary cache. |
| `git config user.name` | Check current git user name |

---

## Git Config User

| Command | Description |
|---------|-------------|
| `git config --local user.name "userName"` | Add a new git user name locally |
| `git config --local --list` | See the user name created |
| `git log` | See the author (user name) of a commit |
| `git config --local --add user.name "userName"` | Another option to add a user name |
| `git config --local --unset user.name "userName"` | Remove one user name |
| `git config --local --unset-all user.name` | Remove all user names |

---

## Initialize Git and Commit Changes Locally

| Command | Description |
|---------|-------------|
| `git init` | Initialize git |
| `git status` | Check staged changes |
| `git add fileName` | Add only a specific file |
| `git add -A` | Add all files regardless of the directory you are located in |
| `git add .` | Add files from the directory you are located in |
| `git commit -m "type a message here"` | `-m` => message flag |

---

## Check Git History

| Command | Description |
|---------|-------------|
| `git log` | Check git commits history |
| `git log --oneline` | Show the commit hash number in a compact view |
| `git checkout hash_ID` | Return to a specific commit |
| `git reflog` | Show all of the changes made to the HEAD pointer, including commits, checkouts and merges. Useful for when you deleted the branch or commit, or when you want to find the commit hash of a previous state. Shows all movements made to the repo. |

> Terminal output example of `git reflog` — each line shows a movement made to the HEAD, with its hash, action type and description:

![git reflog terminal output](docs/git-reflog.png)

---

## Git Reset

| Command | Description |
|---------|-------------|
| `git reset --hard HEAD~1` | Change the HEAD to the previous commit |
| `git reset --hard hash_ID` | Set the repository back to a specific commit |
| `git reset --soft HEAD~1` | Set the repository back to a specific commit and bring back commit 1 to the staging area (STAGE AREA = changes with `git add .` and ready to be committed) |
| `git reset --soft HEAD~2` | Bring back commit 2 with changes done on commit 2 |
| `git reset` | Unstage changes, return to the working directory (BEFORE `git add .` command) to make the changes needed |
| `git reset .` | Remove from stage area |
| `git clean -dn` | Prepare to remove from the working directory/change area (dry run) |
| `git clean -df` | Remove untracked files using git |
| `git checkout .` | Remove all changes BEFORE staging |
| `git restore --staged fileName` | Unstage a specific file |

---

## Git Branch

> Git branches let you work on different features or fixes without messing up the main code.

| Command | Description |
|---------|-------------|
| `git branch -M newBranch` | Rename the existing branch |
| `git branch` | List all branches |
| `git branch -a` | List all branches **INCLUDING the REMOTE ONES** |
| `git branch branchName` | Create a new branch |
| `git checkout branchName` | Switch to a branch |
| `git switch branchName` | Switch to a branch |
| `git checkout -b branchName` | Create and switch to a new branch |
| `git switch -c branchName` | Create and switch to a new branch |

---

## Git Stash

| Command | Description |
|---------|-------------|
| `git stash` | Temporarily saves your uncommitted changes and reverts your working directory to the last commit. Think of it as a drawer — keeps uncommitted changes and cleans the directory. |
| `git stash list` | Show all created stashes (drawers) numbered as `stash@{0}`, `stash@{1}` |
| `git stash pop` | Return the most recent stashed changes |
| `git stash push -m "message here"` | Save stash with a descriptive message |
| `git stash pop stash@{n}` | Choose a specific stash from the list. The `{n}` number corresponds to the index shown in `git stash list`. |

> Terminal output example of `git stash pop stash@{n}` — shows the stashed changes being restored to the working directory and the stash being dropped from the list:

![git stash pop terminal output](docs/git-stash-pop.png)

---

## Git Merge

> Visual representation of merging a branch — shows how commits from the feature branch are introduced into the master branch history:

![git merge visual representation](docs/git-merge.png)

> Example using branch `feature`

| Command | Description |
|---------|-------------|
| `git branch branchName` | Create a new branch |
| `git checkout -b branchName` | Create a new branch and directly switch to it |
| `mkdir dirName` / `touch fileName` | Create the new directory or file needed to work in the new branch |
| `git commit -m "create newFile and newDir"` | Commit created file and directory |
| `git branch` | Check which is the current branch |
| `git switch feature` | Go to the feature branch (if not already there) |
| `git merge main` | Merge the main branch into the feature branch |
| `git switch main` | Switch to main |
| `git merge feature` | Merge feature into main branch — introduces the feature commits into the main branch commit history |
| `git switch bugfix` | Switch to bugfix |
| `git merge main` | Introduce main changes into bugfix branch |
| `git switch main` | Switch to main |
| `git merge bugfix` | Merge bugfix into main — check the commit history to see all changes |
| `git branch -d branchName` | Delete a branch (generates an error if the branch was not fully merged) |
| `git branch -D branchName` | Force branch deletion |

**Flow:**

```
on feature branch  =>  merge master into feature branch  =>  git merge master
switch to master   =>  merge feature into master branch  =>  git merge feature
```

---

## Git Rebase

**Flow example:**

```
main-01, main-02           -> commits on branch master
create branch feature      -> switch to branch feature
feature-01, feature-02     -> commits on branch feature
create branch bugfix       -> switch to branch bugfix
bugfix-01, bugfix-02       -> commits on branch bugfix
```

| Command | Description |
|---------|-------------|
| `git rebase master` | From branch feature — rebase on top of the main branch. Takes the main commits and replays the feature commits on top of them. |
| `git merge feature` | From master — merge feature branch |
| `git switch bugfix` | Switch to bugfix to rebase on top of main |
| `git rebase master` | Rebase bugfix branch on top of master branch |
| `git rebase --abort` | Abort all changes and return to the latest commit |
| `git rebase main` | Rebase again |
| `git add fileName` | If conflict messages appear on the terminal, stage the resolved file |

> ⚠️ **NEVER REBASE THE MAIN BRANCH ON TOP OF THE FEATURE BRANCH.**

**Flow:**

```
switch to bugfix  =>  rebase bugfix on top of master  =>  git rebase master
switch to master  =>  merge bugfix into master        =>  git merge bugfix
```

---

## Resolving Conflicts During Merge

- **Incoming change** => the change made on `main` which needs to merge into `feature`.
- **Current Change** => the latest change made on `feature`.

| Step | Command / Action | Description |
|------|-----------------|-------------|
| 1 | `git checkout feature` | Switch to feature branch |
| 2 | `git merge main` | From feature, merge branch main into feature |
| 3 | Select `Accept Current Change` | Merge conflicts will appear — click one of 4 options to conclude the merge |
| 4 | `git add fileName` → `git commit -m "merge branch 'main' into feature"` | Add and commit the resolved changes |
| 5 | `git checkout main` | From feature, switch to main |
| 6 | `git merge feature` | From main, merge feature into main |

---

## Resolving Conflicts During Rebase

| Step | Command / Action | Description |
|------|-----------------|-------------|
| 1 | `git rebase main` | From feature, rebase feature onto main branch |
| 2 | `Accept Current Change` | Rebase conflicts will appear |
| 3 | `git add fileName` | Stage to conclude the rebase |
| 4 | GNU NANO opens | Type the squashed commit message and proceed with the rebase |
| 5 | `git rebase --abort` | If merge conflicts appear again, abort the rebase |
| 6 | `git rebase -i HEAD~3` | Rebase interactively the wanted commits — squashing multiple commits into only 1 commit (replace `3` with the number of commits to squash) |
| 7 | Replace `pick` for `s` | In the text editor: `ctrl+o` to save, `Enter`, `ctrl+x` to exit |

---

## Git Squash

| Command | Description |
|---------|-------------|
| `git merge main` | Merge main branch from feature branch |
| `git merge --squash feature` | Merge feature from main branch using squash |

**Interactive squash steps:**

1. `git rebase -i HEAD~4` — the number must be the quantity of commits on that branch
2. Open the editor showing the last commits
3. Replace `pick` for `squash` on the commits you want to combine
4. Write a unique commit message to the squashed commit

---

## Git Cherry Pick

| Command | Description |
|---------|-------------|
| `git cherry-pick hash_ID` | Pick a specific commit by its hash ID and apply it to the current branch. Created feature-test branch from feature, switched to feature-test, created a file, made changes, committed — then cherry-picked this specific commit through the hash ID. |

> The hash ID must be from the specific commit you want to pick.

---

## Setup SSH Keys

| Command / Action | Description |
|-----------------|-------------|
| `ls -al ~/.ssh` | From `/`, list the contents of the `.ssh` directory |
| `ssh-keygen -t ed25519 -C "myemail@gmail.com"` | Generate a public/private ed25519 key pair. If ed25519 already exists in `.ssh` dir, execute this command in another directory. |
| `cat < ~/.ssh/my_key.pub` | Open `my_key.pub` to copy the key. **NEVER COPY the private key** — copy the public one (`.pub`). |
| GitHub Settings > SSH and GPG keys > New SSH key > Name the key > paste the key | Add the public key to GitHub |
| `ssh -T git@github.com` | Test SSH connection to GitHub |
| `ssh -T git@github.com -v` | Test SSH connection with verbose output — confirms which key is being used |
| `touch ~/.ssh/config` | Create SSH config file locally |
| `vi ~/.ssh/config` | Open the SSH config file in the terminal editor |

**SSH config file content:**

```
Host github.com
  AddKeysToAgent yes
  IdentityFile ~/.ssh/your_file
```

> Replace `your_file` with the filename containing your **private** key.

| Command | Description |
|---------|-------------|
| `eval "$(ssh-agent -s)"` | Initialize SSH agent — use when error `Permission denied to remote repo / fatal: Could not read from remote repository` appears |
| `ssh-add ~/.ssh/my_key_private` | Add a private key to the SSH agent |
| `ssh-add -l` | List all keys in the SSH agent |
| `ssh -T git@github.com -v` | Confirm if the correct key is being offered and matches the key added to GitHub |

---

## Git Clone

> Clone from remote repo locally — use when the local repository **was deleted**.

| Command / Action | Description |
|-----------------|-------------|
| Get the `URL_SSH` | Go to the remote repository => Green button `<> Code` => copy the SSH URL |
| `git clone URL_SSH` | Creates a copy of a remote repository locally |

---

## GitHub: Workflow with Branches

> **Context:** After merging a branch into main and committing to the remote repo, the conflict _"This branch has conflicts that must be resolved"_ can appear on the remote repository. The local main is behind the remote one — because the branch was merged on remote, not locally.

| Step | Command / Action | Description |
|------|-----------------|-------------|
| 1 | `git pull` | From main branch, pull the changes introduced to TICKET-11 |
| 2 | `git switch TICKET-22` | Switch to TICKET-22 |
| 3 | `git rebase -i HEAD~2` | Squash all commits on TICKET-22 into ONLY one commit (2 = number of commits on branch) |
| 4 | Replace `pick hash_ID` for `s hash_ID`, `ctrl+o`, `Enter`, `ctrl+x` | GNU NANO opens — replace pick for s |
| 5 | Type squashed commit message, `ctrl+o`, `Enter`, `ctrl+x` | Another GNU NANO opens to type the squashed commit message |
| 6 | `git rebase main` | Rebase TICKET-22 into main branch |
| 7 | Accept `Incoming` on `app.js` → `git add app.js` | Accept incoming changes on app.js |
| 8 | Accept `Incoming` on `hello.js` → `git add hello.js` | Accept incoming changes on hello.js |
| 9 | Accept `Both Changes` on `main-01.txt` → `git add main-01.txt` | Accept both changes on main-01.txt |
| 10 | `git rebase --continue` | Continue rebasing from TICKET-22 branch |
| 11 | Type squashed commit message, `ctrl+o`, `Enter`, `ctrl+x` | GNU NANO opens again |
| 12 | `git push` | Upload the local commit to the remote repository |

**If `git push` fails with non-fast-forward error:**

> This occurs because when rebasing, Git rewrites your branch's commit history, creating new commit hashes. Because your local history no longer matches the remote, a regular `git push` will fail with a "non-fast-forward" error. Use `git push -f` to overwrite the remote branch with the new history. **Do this CAREFULLY, especially on shared branches — it can overwrite others' work.**

```bash
git push -f
```

**After pushing — Pull Request review flow:**

1. Go to `Pull Request` tab on remote repository — should appear "No conflicts with base branch"
2. Go to `Files changed` tab to review the code changes
3. Under each code line press `+` to add a comment
4. A window will open to write a comment
5. Right side green button `Submit review` → options: Comment, Approve, Request changes
6. Leave a comment and click `Submit review`
7. Comments will appear on the `Conversation` tab (first tab)

---

## GitHub: Challenge

| Step | Command / Action | Description |
|------|-----------------|-------------|
| 1 | `git clone URL_SSH` | Clone a remote repo |
| 2 | `git checkout -b branchName` | Create a new branch to make changes |
| 3 | `git add .`, `git commit -m "change messages here"` | Stage and commit changes |
| 4 | `git merge main` | From branchName merge the changes into main branch |
| 5 | `git push -u origin branchName` | Create a Pull Request by uploading the changes to the remote repository |
| 6 | `git switch main` | Switch to main |
| 7 | `git pull` | Pull the latest changes when the remote has multiple changes |
| 8 | `git rebase -i HEAD~num_of_commits` | Squash the commits using the interactive command |
| 9 | Replace `pick` for `s` + `ctrl+o`, `Enter`, `ctrl+x` | Text editor will open in the terminal |
| 10 | `git rebase main` | Rebase after resolving the conflicts |
| 11 | `Accept Current Changes` OR `Accept Incoming Changes` | Accept the changes you want to keep |
| 12 | `git add fileName`, `git commit -m "message"` | Stage and commit the changes |
| 13 | `git rebase --continue` | Continue the rebase |
| 14 | `git push -u origin branchName` | Push the changes to the remote repository |

> **Note:** When accepting merge conflicts from the main branch (changes already on the remote repo), no pull request will be created. To resolve that, create a new file on the working branch before pushing.

| Step | Command | Description |
|------|---------|-------------|
| 1 | `git switch main` | Switch to main |
| 2 | `git pull` | Get the latest changes from remote main branch |
| 3 | `git switch branchName` | Switch to the working branch |
| 4 | `git rebase main` | Rebase the latest changes on branchName into the main branch |
| 5 | `git push` | Upload/push the changes to GitHub on the remote repo |

---

## GitHub: Create Remote Repo

| Step | Command / Action | Description |
|------|-----------------|-------------|
| 1 | Follow the steps on GitHub | Known steps on the GitHub website to create a new repo |
| 2 | Select SSH on Quick Setup section | Once remote repo is created, select SSH (when SSH key is configured locally) |
| 3 | `git remote add origin SSH_URL` | Set up the remote repo locally using the SSH value |
| 4 | `git push -u origin main` | Upload your local commits to the remote repository |
| 5 | `touch anotherFile.txt` | Create another file |
| 6 | `git add .` | Stage the file |
| 7 | `git status` | Check the status of the staged changes |
| 8 | `git commit -m "create anotherFile.txt"` | Commit the changes |
| 9 | `git push` | Upload the local commit to the remote repository |
| — | `git remote remove origin` | Remove remote repo URL |
| — | `git remote -v` | Check the current remote repo |

---

## GitHub: Create Remote Repo from VS Code

1. Create the files
2. Commit the changes
3. Go to Git GUI and click the `Publish Branch` button
4. The search menu will show **Public** or **Private** remote repo options

---

## GitHub: Pull Request in Production Project

| Step | Command / Action | Description |
|------|-----------------|-------------|
| 1 | `git checkout -b branchName` | Create new branch to work on the new changes |
| 2 | `git add .`, `git commit -m "message here"` | Add the changes and commit |
| 3 | `git merge main` | From newBranch merge into main branch |
| 4 | `git push -u origin branchName` | Push the changes to the remote repository |
| 5 | Click green button `Compare a Pull Request` | Opens the pull request comparison page |
| 6 | Click green button `Create Draft Pull Request` | Indicates "I am still working on this and I am still testing this" |
| 7 | Main window => `2 Branches` | Access the branches on the remote repo |
| 8 | `Pull Request` tab on the remote repo | See the task completed through a branch |
| 9 | `git push` | Push another change on the same branch |
| 10 | Click button `Ready for review` | Notify other people the code is **READY TO BE REVIEWED** |
| 11 | Click green button `Squash and merge` | Squash on remote repo — add commit message if needed |
| 12 | Click green button `Confirm Squash and merge` | Introduce the changes from the branch into the remote repo main branch |

---

## GitHub: Squash Locally

> Squash locally changes on `add-scripts` branch into `main` branch (after pull requests remotely to merge `.sh` files)

| Step | Command | Description |
|------|---------|-------------|
| 1 | `git add .` | On add-scripts branch, add `.sh` files |
| 2 | `git status` | Check staged changes |
| 3 | `git commit -m "message here"` | Commit changes |
| 4 | `git merge main` | On add-scripts branch, merge changes from main |
| 5 | `git switch main` | Switch from add-scripts branch to main branch |
| 6 | `git merge --squash add-scripts` | On main branch, squash add-scripts into main branch |
| 7 | `git pull` | Pull the changes from remote repo to the local repo |
| 8 | `git add .` | On main branch, add the squashed changes |
| 9 | `git status` | Check staged changes |
| 10 | `git commit -m "message here"` | Commit changes |
| 11 | `git push -u origin main` | Push the squashed changes from add-scripts to the remote repo |
| 12 | `git branch -D add-scripts` | Force add-scripts branch deletion **LOCALLY** |
| 13 | `git push origin --delete add-scripts` | Delete add-scripts branch **REMOTELY** |

---

## More Git Commands

| Command | Description |
|---------|-------------|
| `git rm --cached -r folderName1 folderName2` | Remove committed files/folders from tracking locally |
| `git log --name-only --oneline` | Show the history with all commits and the files changed |
| `git ls-files` | List all files tracked in the local repository |
| `git push origin --delete branchName` | Delete a remote branch from the remote repo |
| `git pull --rebase origin branchName` | Use when pushing changes to remote repo fails with "error: failed to push some refs" and git suggests using `git pull` |
| `git push -u origin branchName` | After rebasing from the remote repo to local repo, push the local changes to the remote repo |

---

## filter-repo

**Concept:**

When files are committed, they remain in the commit history even if they were deleted later from the branch. When pushing to the remote repo, git sends all files from the branch history, including those that were deleted. `filter-repo` is a tool used to modify/rewrite Git repository history in a more efficient, fast and easy way than `git-filter-branch` (Git default). Besides modifying Git repository history, this tool is used to remove files, rewrite commit messages, change author information and restructure repositories while **preserving commit history**.

**Practical case:**

When folders `dist/` and `build/` from a project were accidentally committed — these files have > 100 MB which is the GitHub limit. Every time a push was made to the remote repo, an error was generated and the push was blocked. With `git filter-repo`, it was possible to rewrite the git history removing the `dist/` and `build/` folders, and then push to the remote repository without them.

| Command | Description |
|---------|-------------|
| `pip install git-filter-repo` | Deactivate `.venv` (in Python) and install globally to use across other projects |
| `git filter-repo --path folderName1/ --path folderName2/ --invert-paths --force` | Remove `folderName1/` and `folderName2/` — `--invert-paths` inverts the logic, removing those folders from the Git history instead of keeping them |
| `git remote add origin https://github.com/user/repo-name` | Since the entire Git history is removed including the origin (remote URL), it is necessary to add the remote repo URL again. **IMPORTANT on Windows:** use the HTTPS link, obtained from the green `<> Code` button > HTTPS |
| `git push origin branchName --force` | Finally push to the remote repository |

---

## Visual Reference

### Git Flow Diagram

> Full visual representation of a Git workflow — from `git init`, through commits on the main branch, creating feature/bugfix branches, rebasing and merging back. Each Git operation is represented as a circle, connected by lines showing the sequence and relationship between commits and branches:

![Git flow diagram — init, branches, rebase and merge](docs/image-merged.png)

---

### git log output

> Terminal output of `git log` — shows each commit's hash, author, date and commit message, giving a full picture of the repository history:

![git log terminal output](docs/git-log-image.png)
