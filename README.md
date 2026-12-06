# Git Lab Programs

All 12 programs from the Git lab, with a short write-up, the commands to run and sample output for each one.

| # | Topic | Program |
|---|-------|---------|
| 1 | Setting up and basic commands | [Init, add, commit](#program-1) |
| 2 | Creating and managing branches | [Create and merge a branch](#program-2) |
| 3 | Creating and managing branches | [Stash, switch, apply](#program-3) |
| 4 | Collaboration and remote repositories | [Clone](#program-4) |
| 5 | Collaboration and remote repositories | [Fetch and rebase](#program-5) |
| 6 | Collaboration and remote repositories | [Merge with a custom message](#program-6) |
| 7 | Git tags and releases | [Lightweight tag v1.0](#program-7) |
| 8 | Advanced Git operations | [Cherry-pick a range](#program-8) |
| 9 | Analysing and changing Git history | [View one commit](#program-9) |
| 10 | Analysing and changing Git history | [Commits by author and date](#program-10) |
| 11 | Analysing and changing Git history | [Last five commits](#program-11) |
| 12 | Analysing and changing Git history | [Revert a commit](#program-12) |

Also: [Setup](#setup), [Using a shared lab PC](#using-a-shared-lab-pc), [After the test: remove your account](#after-the-test-remove-your-account), [Git concepts for the viva](#git-concepts-for-the-viva), [Common problems](#common-problems)

## Setup

Set your name and email once before the first commit. These setup commands work in Command Prompt and in Git Bash.

```bash
git config --global user.name "PiyushCL"
git config --global user.email "burningdragons645@gmail.com"
git config --global init.defaultBranch master
```

### Using a shared lab PC

A previous student can leave their name, email and GitHub login on the PC. Check and replace them before you start.

**1. See who is set up now**

```bash
git config --global --list
```

If it shows someone else's `user.name` or `user.email`, step 2 replaces them. If it says "unable to read config file", nobody set anything, which is fine.

**2. Set your account (this overwrites theirs)**

```bash
git config --global user.name "PiyushCL"
git config --global user.email "burningdragons645@gmail.com"
git config --global --list
```

If you get "cannot overwrite multiple values", use `--replace-all`:

```bash
git config --global --replace-all user.name "PiyushCL"
git config --global --replace-all user.email "burningdragons645@gmail.com"
```

**3. Remove their GitHub login (only matters if you push)**

Cloning a public repo needs no login, so this is only for pushing. In Command Prompt:

```bash
cmdkey /list | findstr github
cmdkey /delete:LegacyGeneric:target=git:https://github.com
```

Use the second line with whatever target the first line shows. Or open Credential Manager from the Start menu, go to Windows Credentials, and remove anything starting with `git:https://github.com`.

**4. Double-check inside your repo**

After `git init`, these print what your commits will use:

```bash
git config user.name
git config user.email
```

### After the test: remove your account

Do this before you leave, so the next student does not commit or push as you.

**1. Remove your name and email**

```bash
git config --global --unset user.name
git config --global --unset user.email
```

**2. Check that they are gone**

```bash
git config --global --list
```

`user.name` and `user.email` should no longer be listed.

**3. Remove your GitHub login (only if you signed in or pushed)**

```bash
cmdkey /list | findstr github
cmdkey /delete:LegacyGeneric:target=git:https://github.com
```

Or open Credential Manager from the Start menu, go to Windows Credentials, and remove anything starting with `git:https://github.com`.

**4. Sign out in the browser**

If you logged in to GitHub or Google in the browser, sign out of both.

**5. Delete your work folder (after the examiner has checked it)**

```bash
cd %USERPROFILE%\Desktop
rmdir /s /q test
```

---

## Program 1

**Setting Up and Basic Commands:** Initialize a new Git repository in a directory. Create a new file and add it to the staging area and commit the changes with an appropriate commit message.

**Solution:** To create a repository, add a file and commit it:

```bash
git init
touch my_file.txt
git add my_file.txt
git commit -m "Add my_file.txt"
```

`git init` creates an empty repository, `git add` puts the file in the staging area, and `git commit` saves it with a message.

**Run it**

```bash
mkdir p1
cd p1
git init
touch a.txt
git add a.txt
git commit -m "first"
git log
```

**Output**

```
Initialized empty Git repository in .../p1/.git/
[master (root-commit) d049041] first
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 a.txt
commit d0490416e8b06d21b66c96e48ec553d4c50f3e68
Author: PiyushCL <burningdragons645@gmail.com>
Date:   Sun Dec 6 20:20:05 2026 +0530

    first
```

---

## Program 2

**Creating and Managing Branches:** Create a new branch named "feature-branch." Switch to the "master" branch. Merge the "feature-branch" into "master."

**Solution:** To create feature-branch, switch to master and merge it:

```bash
git checkout -b feature-branch
git add .
git commit -m "Changes in feature-branch"
git checkout master
git merge feature-branch
```

`checkout -b` creates the branch and switches to it. `merge` brings feature-branch's commits into master.

**Run it**

```bash
git checkout -b feature-branch
echo hi > b.txt
git add b.txt
git commit -m "feature"
git checkout master
git merge feature-branch
```

**Output**

```
Switched to a new branch 'feature-branch'
[feature-branch 9f11095] feature
 1 file changed, 1 insertion(+)
Switched to branch 'master'
Updating d049041..9f11095
Fast-forward
 b.txt | 1 +
 1 file changed, 1 insertion(+)
```

---

## Program 3

**Creating and Managing Branches:** Write the commands to stash your changes, switch branches, and then apply the stashed changes.

**Solution:** To stash changes, switch branches and apply them:

```bash
git stash
git checkout target-branch
git stash apply
```

`git stash` saves unfinished changes for later. `git stash apply` puts them back on the current branch. `git stash pop` does the same and also deletes the stash.

**Run it**

```bash
touch c.txt
git add c.txt
git stash
git checkout feature-branch
git stash apply
```

**Output**

```
Saved working directory and index state WIP on master: 9f11095 feature
Switched to branch 'feature-branch'
On branch feature-branch
Changes to be committed:
	new file:   c.txt
```

---

## Program 4

**Collaboration and Remote Repositories:** Clone a remote Git repository to your local machine.

**Solution:** To copy a remote repository to your machine:

```bash
git clone <repository_url>
```

Example: `git clone https://github.com/PiyushCL/git-lab.git`. It downloads all the files, branches and history into a new folder.

**Run it**

```bash
git clone https://github.com/PiyushCL/git-lab.git
cd git-lab
git branch -a
```

**Output**

```
Cloning into 'git-lab'...
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/feature-branch
  remotes/origin/master
```

---

## Program 5

**Collaboration and Remote Repositories:** Fetch the latest changes from a remote repository and rebase your local branch onto the updated remote branch.

**Solution:** To fetch remote changes and rebase your branch onto them:

```bash
git checkout master
git fetch origin
git rebase origin/master
```

`fetch` downloads new commits without merging them. `rebase` replays your local commits on top of `origin/master`. If there is a conflict, fix the file, run `git add`, then `git rebase --continue`. To push afterwards: `git push origin master --force`.

**Run it.** First edit any file on GitHub and commit it there, so the remote has a new commit. Then:

```bash
echo hi > d.txt
git add d.txt
git commit -m "local"
git fetch origin
git rebase origin/master
git log --oneline -3
```

**Output**

```
[master cf8398e] local
From https://github.com/PiyushCL/git-lab
   09d05b0..60f6cb8  master     -> origin/master
Successfully rebased and updated refs/heads/master.
538c43b local
60f6cb8 Update pgm_1.txt
09d05b0 Edit title line locally
```

---

## Program 6

**Collaboration and Remote Repositories:** Write the command to merge "feature-branch" into "master" while providing a custom commit message for the merge.

**Solution:** To merge feature-branch into master with your own message:

```bash
git checkout master
git merge feature-branch -m "Merge feature-branch into master"
```

`-m` sets the message of the merge commit.

**Run it**

```bash
git checkout feature-branch
git checkout master
git merge feature-branch -m "merged"
```

**Output**

```
Merge made by the 'ort' strategy.
 data.txt | 0
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 data.txt
```

---

## Program 7

**Git Tags and Releases:** Write the command to create a lightweight Git tag named "v1.0" for a commit in your local repository.

**Solution:** To create a lightweight tag on the latest commit:

```bash
git tag v1.0
```

For a specific commit, add its ID: `git tag v1.0 <commit-ID>`. To list tags: `git tag`.

**Run it**

```bash
git tag v1.0
git tag
git show v1.0 --oneline --no-patch
```

**Output**

```
v1.0
9c80964 (HEAD -> master, tag: v1.0) merged
```

---

## Program 8

**Advanced Git Operations:** Write the command to cherry-pick a range of commits from "source-branch" to the current branch.

**Solution:** To copy a range of commits from source-branch to the current branch:

```bash
git cherry-pick <start-commit>^..<end-commit>
```

It applies every commit from start to end, in order. The `^` makes the range include the start commit.

**Run it**

```bash
git checkout -b source-branch
echo 1 > e.txt
git add e.txt
git commit -m "one"
echo 2 >> e.txt
git commit -am "two"
git checkout master
git log --oneline source-branch -2
git cherry-pick 2c10804^..b446c99
```

**Output**

```
b446c99 two
2c10804 one
[master 7b24353] one
 1 file changed, 1 insertion(+)
 create mode 100644 e.txt
[master 838fc43] two
 1 file changed, 1 insertion(+)
```

---

## Program 9

**Analysing and Changing Git History:** Given a commit ID, how would you use Git to view the details of that specific commit, including the author, date, and commit message?

**Solution:** To see the author, date and message of a commit:

```bash
git show <commit-ID>
```

It also shows the changes made. For the details only: `git log -n 1 <commit-ID>`.

**Run it**

```bash
git log -n 1 09d05b0
```

**Output**

```
commit 09d05b0f4aa8760b8770ff1a942c7e8250dad04a
Author: PiyushCL <340656017+PiyushCL@users.noreply.github.com>
Date:   Sat Oct 10 21:44:03 2026 +0530

    Edit title line locally
```

---

## Program 10

**Analysing and Changing Git History:** Write the command to list all commits made by the author "JohnDoe" between "2025-01-01" and "2025-12-31."

**Solution:** To list JohnDoe's commits in 2025:

```bash
git log --author="JohnDoe" --since="2025-01-01" --until="2025-12-31"
```

`--author` picks the author, and `--since` and `--until` set the date range.

**Run it.** First make a commit by JohnDoe dated 2025, so there is something to find. Both dates are set because `--since` and `--until` check the commit date.

```bash
echo x > f.txt
git add f.txt
GIT_COMMITTER_DATE=2025-05-05T10:00 git commit -m "john" --author="JohnDoe <j@x.com>" --date=2025-05-05T10:00
git log --author=JohnDoe --since=2025-01-01 --until=2025-12-31
```

**Output**

```
commit 3246491aaa62a9ddc0a66b5d0253a1ec8f054df9
Author: JohnDoe <j@x.com>
Date:   Mon May 5 10:00:00 2025 +0530

    john
```

---

## Program 11

**Analysing and Changing Git History:** Write the command to display the last five commits in the repository's history.

**Solution:** To show the last five commits:

```bash
git log -n 5
```

Newest first, with ID, author, date and message. Short form: `git log --oneline -n 5`.

**Output** (short form)

```
3246491 john
838fc43 two
7b24353 one
9c80964 merged
538c43b local
```

---

## Program 12

**Analysing and Changing Git History:** Write the command to undo the changes introduced by the commit with the ID "abc123".

**Solution:** To undo the changes of commit abc123:

```bash
git revert abc123
```

It makes a new commit that reverses abc123 without deleting any history, so it is safe on shared branches.

**Run it**

```bash
git log --oneline -3
git revert 838fc43
```

If an editor opens, save and close it. In vim, press Esc, type `:wq` and press Enter. To skip the editor: `git revert --no-edit <commit-ID>`.

**Output**

```
[master 1267e7f] Revert "two"
 1 file changed, 1 deletion(-)
```

---

## Git concepts for the viva

| Term | Meaning |
|------|---------|
| Repository | A project folder whose full history Git tracks, stored in `.git` |
| Working directory | The files you edit |
| Staging area | Changes picked for the next commit, with `git add` |
| Commit | A saved snapshot with an ID, author, date and message |
| HEAD | The commit you are on now |
| Branch | A separate line of work; `master` is the default |
| Merge | Joins one branch's commits into another |
| Fast-forward | A merge that just moves the branch ahead, no merge commit |
| Stash | A shelf for unfinished changes |
| Remote / origin | The copy on GitHub; `origin` is its default name |
| Clone | Copies a remote repository to your machine |
| Fetch | Downloads new commits but does not change your files |
| Pull | Fetch plus merge in one step |
| Rebase | Replays your commits on top of another branch for a straight history |
| Tag | A fixed name for one commit, like `v1.0` |
| Cherry-pick | Copies chosen commits from another branch |
| Revert | Undoes a commit by adding a new one |
| Reset | Moves the branch back and can delete history; avoid on shared branches |

## Common problems

| You see | Do this |
|---------|---------|
| Please tell me who you are | Run the setup commands |
| `:` or `(END)` at the bottom | Press `q` |
| LF will be replaced by CRLF | Harmless on Windows |
| fatal: not a git repository | You are in the wrong folder; `cd` into the repo |
| A screen of text with `~` lines | That is vim: Esc, `:wq`, Enter |
| tag 'v1.0' already exists | Run `git tag -d v1.0` first |
| invalid date format | Write the date as `2025-05-05T10:00` |
