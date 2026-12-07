# Git & GitHub Practice Workbook

## 60 real-world developer scenarios --- from beginner to advanced

**Goal:** Learn Git by solving situations developers actually face while
building a project.\
**Style:** Simple language, one dummy project, commands you can copy,
and practice tasks.

------------------------------------------------------------------------

# 1. Our dummy project

We will build a small project called **Task Tracker**. Imagine a team is
developing it together.

-   Frontend: a simple web page
-   Backend: REST APIs
-   Database: task records
-   Team members: You, Asha, Ravi, and Neha
-   Main branch: `main`
-   Shared integration branch: `develop`
-   Feature branches: `feature/login`, `feature/task-api`, etc.

For Git practice, the files can be simple text files. You do **not**
need to build a real application.

Example project structure:

``` text
task-tracker/
├── README.md
├── frontend/
│   └── index.html
├── backend/
│   └── app.txt
└── docs/
    └── api-notes.md
```

## Safety rules before practising

1.  Practise in a new dummy folder, not in your real company project.
2.  Before switching branches, run `git status`.
3.  Do not use `git reset --hard`, `git clean -fd`, or force-push unless
    you understand exactly what will be deleted or rewritten.
4.  Never commit passwords, API keys, tokens, `.env` files, private
    certificates, or production data.
5.  Commands involving `origin` assume you have created a GitHub
    repository and added it as the remote.
6.  If Git opens an editor, save and close it to complete the operation;
    or use the command-line options shown in the scenario.

------------------------------------------------------------------------

# 2. Set up the practice repository

Create a folder and initialise Git:

``` bash
mkdir task-tracker
cd task-tracker
git init
```

Create starter files:

``` bash
mkdir frontend backend docs
echo "# Task Tracker" > README.md
echo "<h1>Task Tracker</h1>" > frontend/index.html
echo "Task API placeholder" > backend/app.txt
echo "API notes" > docs/api-notes.md
```

Set your identity (use your own name and email):

``` bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Check configuration and repository state:

``` bash
git config --list
git status
```

Make the first commit:

``` bash
git add .
git commit -m "chore: create initial Task Tracker structure"
git branch -M main
```

If you have created a GitHub repository, connect and push it:

``` bash
git remote add origin https://github.com/YOUR-USERNAME/task-tracker.git
git remote -v
git push -u origin main
```

If you are practising offline, skip the remote commands for now.

------------------------------------------------------------------------

# 3. Beginner scenarios (1--15)

## Scenario 1 --- You want to start tracking a project with Git

**Situation:** You have a project folder, but Git is not tracking it
yet.

**Commands:**

``` bash
git init
git status
```

**Meaning:** `git init` creates the local Git repository. `git status`
tells you what Git sees.

**Practice:** Create a new folder named `task-tracker-practice`,
initialise it, and check its status.

## Scenario 2 --- You want to see which files have changed

**Situation:** You edited `README.md` and want to know what changed.

**Commands:**

``` bash
git status
git diff
```

**Meaning:** `status` shows changed files. `diff` shows the actual
line-by-line changes that are not staged.

**Practice:** Add a project description to `README.md`, then inspect the
difference.

## Scenario 3 --- You want Git to prepare one file for commit

**Situation:** You changed three files, but only want to commit
`README.md`.

**Commands:**

``` bash
git add README.md
git status
git diff --staged
```

**Meaning:** `git add` stages a file. Staging means "include this in my
next commit." `diff --staged` shows what is prepared.

**Practice:** Change all three starter files, but stage only
`README.md`.

## Scenario 4 --- You want to stage all current changes

**Situation:** Every change is ready for one commit.

**Command:**

``` bash
git add .
```

**Meaning:** Stages changes under the current folder, including new and
modified files. Check `git status` before committing.

**Practice:** Modify two files and stage both.

## Scenario 5 --- You want to save a snapshot of your work

**Situation:** Your README update is ready.

**Commands:**

``` bash
git commit -m "docs: add project description"
git log --oneline
```

**Meaning:** A commit is a saved snapshot with a message. A good message
explains the change.

**Practice:** Make a small change and commit it with a meaningful
message.

## Scenario 6 --- You want to see the complete commit history

**Situation:** You need to know who changed the project and when.

**Commands:**

``` bash
git log
git log --oneline
git log --oneline --graph --decorate --all
```

**Meaning:** These show detailed history, compact history, and a branch
graph.

**Practice:** Make three commits and compare the outputs.

## Scenario 7 --- You want to know which branch you are on

**Situation:** Before editing code, you want to confirm your branch.

**Commands:**

``` bash
git branch
git status
```

**Meaning:** The `*` marks your current branch.

**Practice:** Create two branches and confirm which one is active.

## Scenario 8 --- You want a separate branch for a feature

**Situation:** You are about to implement login and do not want to work
directly on `main`.

**Commands:**

``` bash
git switch -c feature/login
git branch
```

**Meaning:** Creates a branch and switches to it. A branch is an
independent line of development.

**Practice:** Create `feature/login`, add a login note to
`docs/api-notes.md`, and commit it.

## Scenario 9 --- You want to switch back to main

**Situation:** You finished a small task and need to return to the main
branch.

**Command:**

``` bash
git switch main
```

**Meaning:** Changes your working branch. Git may stop you if
uncommitted changes would be overwritten.

**Practice:** Switch between `main` and `feature/login`.

## Scenario 10 --- You want to create a branch without switching

**Situation:** You want to create a branch now but continue working on
the current branch.

**Command:**

``` bash
git branch feature/task-list
```

Switch later:

``` bash
git switch feature/task-list
```

**Practice:** Create `feature/task-list`, then switch to it.

## Scenario 11 --- You want to compare your branch with main

**Situation:** You want to see what your feature branch changes compared
with `main`.

**Commands:**

``` bash
git diff main
git log --oneline main..HEAD
```

**Meaning:** The first compares file contents. The second lists commits
reachable from your current branch but not from `main`.

**Practice:** Add a file on your feature branch and compare it with
`main`.

## Scenario 12 --- You want to merge a finished feature into main

**Situation:** Your login feature is ready and reviewed.

**Commands:**

``` bash
git switch main
git merge feature/login
```

**Meaning:** Merge brings the changes from the named branch into the
branch you are currently on.

**Practice:** Merge a small feature branch into `main`.

## Scenario 13 --- You want to delete a branch after merging

**Situation:** The feature is merged and the local branch is no longer
needed.

**Command:**

``` bash
git branch -d feature/login
```

**Meaning:** `-d` safely deletes a branch if Git considers it merged.

**Practice:** Merge a practice branch, then delete it.

## Scenario 14 --- You accidentally created a branch with the wrong name

**Situation:** You created `feature-logn` instead of `feature-login`.

**Commands:**

``` bash
git branch -m feature-login
```

**Meaning:** Renames the current branch. To rename another local branch:

``` bash
git branch -m old-name new-name
```

**Practice:** Create a branch with a typo and rename it.

## Scenario 15 --- You want to ignore generated or private files

**Situation:** Your project creates logs and local environment settings
that should not be committed.

Create `.gitignore`:

``` gitignore
.env
*.log
node_modules/
target/
.idea/
.vscode/
```

Then check:

``` bash
git status
```

**Meaning:** `.gitignore` tells Git which untracked files to ignore. It
does not automatically untrack files already committed.

**Practice:** Create `debug.log` and confirm it is ignored.

------------------------------------------------------------------------

# 4. Everyday team scenarios (16--30)

## Scenario 16 --- Your friend created a branch on GitHub

**Situation:** Your teammate pushed `feature/task-api`. Your local clone
does not know about it yet.

**Commands:**

``` bash
git fetch origin
git branch -a
```

**Meaning:** `fetch` downloads remote branch information and commits
without merging them into your current branch.

**Practice:** Ask a teammate to push a branch, or create one on a second
clone, then fetch it.

## Scenario 17 --- You want to start working on your friend's remote branch

**Situation:** You see `origin/feature/task-api` and want a local branch
that tracks it.

**Command:**

``` bash
git switch --track origin/feature/task-api
```

Alternative:

``` bash
git switch -c feature/task-api origin/feature/task-api
```

**Meaning:** Creates a local branch connected to the remote-tracking
branch.

**Practice:** Fetch a remote branch and check it out locally.

## Scenario 18 --- You want to download the latest changes from your branch

**Situation:** Your teammate pushed more commits to the same branch.

**Commands:**

``` bash
git status
git pull
```

If upstream is not configured:

``` bash
git pull origin feature/task-api
```

**Meaning:** `pull` normally fetches and then integrates remote changes
into your current branch. Keep your work committed or safely stashed
first.

**Practice:** Push a change from another clone, then pull it here.

## Scenario 19 --- You want to upload your local branch to GitHub

**Situation:** You created `feature/login` locally and want teammates to
see it.

**Command:**

``` bash
git push -u origin feature/login
```

**Meaning:** Push uploads commits. `-u` sets the upstream so future
`git push` and `git pull` can omit the remote and branch.

**Practice:** Push a new feature branch.

## Scenario 20 --- You want to see remote repository details

**Situation:** You are unsure which GitHub repository your local folder
uses.

**Commands:**

``` bash
git remote -v
git remote show origin
```

**Meaning:** Shows remote URLs and tracking information.

**Practice:** Inspect the remote for your practice repository.

## Scenario 21 --- Your teammate's changes are not appearing

**Situation:** You know a branch exists on GitHub, but `git branch -a`
does not show it.

**Commands:**

``` bash
git fetch --all --prune
git branch -a
```

**Meaning:** Fetch all configured remotes and remove stale
remote-tracking references. `--prune` does not delete your local
branches.

**Practice:** Delete a remote test branch, fetch with prune, and observe
the result.

## Scenario 22 --- You want to update your feature branch with latest main

**Situation:** Other developers merged work into `main` while you were
building login.

**Merge approach:**

``` bash
git switch feature/login
git fetch origin
git merge origin/main
```

**Meaning:** Brings main's changes into your feature branch and may
create a merge commit.

**Practice:** Add a commit to `main`, then merge `main` into your
feature branch.

## Scenario 23 --- You want a cleaner feature history using rebase

**Situation:** You want your feature commits to appear as if they were
made on top of the latest main.

**Commands:**

``` bash
git switch feature/login
git fetch origin
git rebase origin/main
```

**Meaning:** Rebase replays your feature commits on top of another base.
It rewrites commit IDs. Avoid rebasing a branch other people are already
using unless your team agrees.

**Practice:** Rebase a private practice branch onto updated `main`.

## Scenario 24 --- Git reports a merge conflict

**Situation:** You and your teammate edited the same lines in
`README.md`.

**Steps:**

``` bash
git status
```

Open the conflicted file. You may see:

``` text
<<<<<<< HEAD
Your version
=======
Teammate's version
>>>>>>> other-branch
```

Edit the file so it contains the correct final content, remove the
conflict markers, then:

``` bash
git add README.md
git commit
```

**Meaning:** Git cannot decide which conflicting content is correct. A
human must resolve it.

**Practice:** Create the same-line conflict in two branches and merge
them.

## Scenario 25 --- You want to cancel a merge that has conflicts

**Situation:** You started a merge but decide to stop and try later.

**Command:**

``` bash
git merge --abort
```

**Meaning:** Attempts to return to the state before the merge. It may
not restore unrelated pre-existing uncommitted work safely, so start
with a clean working tree.

**Practice:** Start a conflicting merge and abort it.

## Scenario 26 --- You want to stop a rebase with conflicts

**Situation:** A rebase stopped because two commits conflict.

**Commands:**

``` bash
git status
# Resolve files, then:
git add <resolved-file>
git rebase --continue
```

To cancel the rebase:

``` bash
git rebase --abort
```

**Meaning:** Continue after resolving each conflict, or abort to return
to the pre-rebase state.

**Practice:** Create a conflict during rebase and resolve it.

## Scenario 27 --- You staged the wrong file

**Situation:** You ran `git add .`, but one file should not be part of
the next commit.

**Command:**

``` bash
git restore --staged path/to/file
```

**Meaning:** Removes the file from staging but keeps your file edits.

**Practice:** Stage two files and unstage one.

## Scenario 28 --- You want to discard edits to one tracked file

**Situation:** You made unwanted changes to `frontend/index.html` and
want to restore the last committed version.

**Command:**

``` bash
git restore frontend/index.html
```

**Warning:** This discards unstaged edits to that file. If unsure, save
a copy or stash first.

**Practice:** Edit a file, inspect `git diff`, then restore it.

## Scenario 29 --- You committed but forgot to include another file

**Situation:** You made a commit, then realised a related file was left
out.

**Commands:**

``` bash
git add docs/api-notes.md
git commit --amend --no-edit
```

**Meaning:** Replaces the latest commit with an amended commit. It
changes the commit ID. Use only when the commit has not been shared, or
coordinate before rewriting shared history.

**Practice:** Make a commit, add a missed file, and amend it.

## Scenario 30 --- You want to rename or move a tracked file

**Situation:** `docs/api-notes.md` should be called `docs/api-guide.md`.

**Commands:**

``` bash
git mv docs/api-notes.md docs/api-guide.md
git status
git commit -m "docs: rename API notes"
```

**Meaning:** Records the rename as part of the next commit. Git detects
renames from content similarity.

**Practice:** Rename a file and commit the change.

------------------------------------------------------------------------

# 5. Fixing mistakes and recovering work (31--45)

## Scenario 31 --- You want to undo a commit safely on a shared branch

**Situation:** A bad commit has already been pushed and teammates may
have based work on it.

**Commands:**

``` bash
git log --oneline
git revert <commit-id>
git push
```

**Meaning:** `revert` creates a new commit that reverses the selected
commit. This is usually safer for shared branches than rewriting
history.

**Practice:** Create and push a harmless test commit, then revert it.

## Scenario 32 --- You want to undo your latest local commit but keep changes staged

**Situation:** You committed too early, but want to adjust the commit.

**Command:**

``` bash
git reset --soft HEAD~1
```

**Meaning:** Moves the current branch pointer back one commit and keeps
the changes staged.

**Practice:** Make a commit, then soft-reset it.

## Scenario 33 --- You want to undo the latest local commit and keep edits unstaged

**Command:**

``` bash
git reset --mixed HEAD~1
```

**Meaning:** Moves the branch pointer back and keeps file changes in
your working directory, unstaged. This is the default reset mode.

**Practice:** Make a commit and use mixed reset.

## Scenario 34 --- You want to understand hard reset (dangerous)

**Situation:** In a disposable practice repository, you want to make the
working tree and current branch match an earlier commit.

**Commands:**

``` bash
git log --oneline
git reset --hard <commit-id>
```

**Meaning:** Moves the branch and discards tracked working-tree and
index changes beyond the target commit. It can destroy uncommitted work.
Do not use casually, especially on shared branches.

**Practice:** Only in a disposable repository, create a commit, make
another change, and reset to the earlier commit.

## Scenario 35 --- You deleted a file by mistake

**Situation:** You removed `backend/app.txt`, but the deletion is not
committed.

**Command:**

``` bash
git restore backend/app.txt
```

**Meaning:** Restores the tracked file from the index/HEAD by default.

**Practice:** Delete a tracked file and restore it.

## Scenario 36 --- You want to recover a commit after a reset

**Situation:** You moved a branch backwards and cannot see a previous
commit in normal `git log`.

**Commands:**

``` bash
git reflog
git show <commit-id>
```

If you confirm the correct commit, create a recovery branch:

``` bash
git branch recovery/my-work <commit-id>
```

**Meaning:** Reflog records recent movements of local references. It can
help find commits that are no longer on the current branch.

**Practice:** Make commits, reset one away, use reflog, and create a
recovery branch.

## Scenario 37 --- You want to temporarily put unfinished changes aside

**Situation:** You are halfway through login, but must quickly review a
bug on another branch.

**Commands:**

``` bash
git stash push -m "WIP login form"
git status
```

Return to your work:

``` bash
git stash list
git stash pop
```

**Meaning:** Stash stores local modifications temporarily. `pop`
reapplies and removes the stash if successful. Untracked files are not
included unless you use `-u`.

**Practice:** Edit a file, stash it, switch branches, then pop it.

## Scenario 38 --- You want to stash new untracked files too

**Situation:** Your work includes a new file that Git has never tracked.

**Command:**

``` bash
git stash push -u -m "WIP including new files"
```

**Meaning:** `-u` includes untracked files. Ignored files are not
included.

**Practice:** Create a new file and stash with `-u`.

## Scenario 39 --- You want to apply a stash but keep it saved

**Command:**

``` bash
git stash apply
```

For a particular stash:

``` bash
git stash apply stash@{1}
```

**Meaning:** Applies stash changes but does not remove the stash entry.

**Practice:** Create two stashes and apply a selected one.

## Scenario 40 --- You want to remove one stash after checking it

**Commands:**

``` bash
git stash list
git stash drop stash@{0}
```

To remove all stashes:

``` bash
git stash clear
```

**Warning:** `stash clear` removes all stash entries. Make sure you no
longer need them.

**Practice:** Create two disposable stashes and drop one.

## Scenario 41 --- You want to copy one commit from another branch

**Situation:** Your teammate made a useful fix in another branch, but
you do not want to merge the whole branch.

**Commands:**

``` bash
git log --oneline other-branch
git cherry-pick <commit-id>
```

**Meaning:** Applies the changes introduced by one commit to your
current branch, creating a new commit.

**Practice:** Make a small commit on one branch and cherry-pick it onto
another.

## Scenario 42 --- You want to undo a cherry-pick in progress

**Situation:** A cherry-pick caused conflicts and you decide not to
apply it.

**Command:**

``` bash
git cherry-pick --abort
```

**Meaning:** Cancels the current cherry-pick operation.

**Practice:** Cherry-pick a conflicting commit and abort.

## Scenario 43 --- You want to inspect exactly what a commit changed

**Commands:**

``` bash
git show <commit-id>
git show --stat <commit-id>
```

**Meaning:** Shows the patch or a compact summary for a commit.

**Practice:** Inspect your last three commits.

## Scenario 44 --- You want to find who last changed a line

**Situation:** You do not understand a line in `backend/app.txt`.

**Command:**

``` bash
git blame backend/app.txt
```

**Meaning:** Shows the commit and author associated with each line's
last change. It is a clue, not proof of who is responsible for a bug.

**Practice:** Make edits in two commits and inspect blame.

## Scenario 45 --- You want to search commit messages

**Commands:**

``` bash
git log --oneline --grep="login"
git log --author="Your Name" --oneline
```

**Meaning:** Filters history by commit message or author.

**Practice:** Create commits with different messages and search them.

------------------------------------------------------------------------

# 6. Advanced team workflows (46--60)

## Scenario 46 --- You want to work on two branches in two folders at once

**Situation:** You are developing the frontend and need to inspect
backend work without repeatedly switching branches.

**From your existing repository:**

``` bash
git fetch origin
git worktree add ../task-tracker-backend origin/feature/task-api
```

Check:

``` bash
git worktree list
```

**Meaning:** A worktree creates another working directory connected to
the same local Git repository. It shares repository data, saving space.

**Important:** A branch can normally be checked out in only one worktree
at a time. The command above creates a detached worktree if you give it
a remote-tracking ref. To create a local tracking branch instead:

``` bash
git worktree add --track -b feature/task-api ../task-tracker-backend origin/feature/task-api
```

**Practice:** Keep `main` in your original folder and `feature/task-api`
in the second folder.

## Scenario 47 --- You want to remove a worktree safely

**Situation:** Backend work is finished and you no longer need its extra
folder.

From another worktree:

``` bash
git worktree list
git worktree remove ../task-tracker-backend
```

**Meaning:** Removes the linked working directory. Git may refuse if it
contains uncommitted changes.

**Practice:** Add and remove a disposable worktree.

## Scenario 48 --- Your team uses main, develop, and feature branches

**Situation:** Your team wants a shared integration branch.

**Example workflow:**

``` bash
git switch main
git switch -c develop
git push -u origin develop
git switch -c feature/task-list
```

After the feature is ready, merge it into `develop` using your team's
review process.

**Meaning:** `main` can represent production-ready code, `develop`
integration work, and `feature/*` individual changes. This is one
possible branching model, not a universal rule.

**Practice:** Create `develop` and two feature branches.

## Scenario 49 --- You want to create a release tag

**Situation:** Version 1.0 is ready.

**Commands:**

``` bash
git switch main
git tag -a v1.0.0 -m "Task Tracker 1.0.0"
git tag
git push origin v1.0.0
```

**Meaning:** A tag gives a commit a named release marker. Annotated tags
include metadata and a message.

**Practice:** Tag a practice commit.

## Scenario 50 --- You want to push all tags

**Command:**

``` bash
git push origin --tags
```

**Meaning:** Pushes local tags to the remote. Review tags before doing
this in a shared repository.

**Practice:** Create two tags and push them.

## Scenario 51 --- Your push is rejected because the remote has new commits

**Situation:** Someone pushed to your branch after your last pull.

**Safer sequence:**

``` bash
git status
git fetch origin
git log --oneline --graph --decorate --all
git pull --rebase
git push
```

**Meaning:** You first inspect the state, then replay your local commits
on top of the updated upstream. Resolve conflicts if asked. If your team
prefers merge commits, use `git pull` instead of `git pull --rebase`.

**Practice:** Push from a second clone and then try pushing from the
first clone.

## Scenario 52 --- You want to set a default pull strategy

**Situation:** Your team consistently prefers rebase when pulling.

**Command:**

``` bash
git config --global pull.rebase true
```

To prefer merge instead:

``` bash
git config --global pull.rebase false
```

To inspect:

``` bash
git config --global --get pull.rebase
```

**Meaning:** Sets your personal default. Follow your team's repository
policy rather than changing this blindly.

**Practice:** Set a preference and inspect it.

## Scenario 53 --- You want to prevent accidental commits of secrets

**Situation:** A developer nearly committed `.env`.

**Steps:** 1. Add `.env` to `.gitignore`. 2. If it is already tracked,
untrack it without deleting the local file:

``` bash
git rm --cached .env
git add .gitignore
git commit -m "chore: stop tracking local environment file"
```

3.  If a real secret was committed or pushed, rotate/revoke it
    immediately. Removing it from the latest commit does not make an
    exposed secret safe.

**Practice:** Track a dummy `.env` file, then untrack it. Never use a
real secret.

## Scenario 54 --- You want to check whitespace errors before committing

**Commands:**

``` bash
git diff --check
git diff --cached --check
```

**Meaning:** Checks diffs for whitespace problems such as trailing
spaces.

**Practice:** Add trailing spaces to a file and run the checks.

## Scenario 55 --- You want to find the commit that introduced a bug

**Situation:** A bug started sometime in the last 20 commits.

**Command:**

``` bash
git bisect start
git bisect bad
git bisect good <known-good-commit>
```

Git checks out a middle commit. Test whether the bug exists, then tell
Git:

``` bash
git bisect good
# or
git bisect bad
```

Repeat until Git identifies the likely introducing commit:

``` bash
git bisect reset
```

**Meaning:** Binary search through commit history can find a regression
much faster than checking every commit.

**Practice:** Create several commits where one introduces a harmless
text "bug," then bisect.

## Scenario 56 --- You want to run a command automatically at each commit

**Situation:** Your team wants a basic check before a commit is created.

**Concept:** Git hooks are scripts in `.git/hooks`. For example,
`pre-commit` can run formatting or tests. Hook scripts are local by
default and are not automatically shared with every clone.

**Practice:** Inspect `.git/hooks` and read the sample hook files. Set
up a simple hook only after understanding how your team manages hooks.

## Scenario 57 --- You want to use a specific identity for one repository

**Situation:** You use a personal GitHub account and a company account.

Inside the company repository:

``` bash
git config user.name "Your Work Name"
git config user.email "work@example.com"
```

Check:

``` bash
git config --local --list
git config --global --list
```

**Meaning:** Local repository settings override global settings for that
repository.

**Practice:** Set a local identity in the dummy project.

## Scenario 58 --- You want to clone only one branch

**Situation:** The repository is large, and you only need
`feature/task-api`.

**Command:**

``` bash
git clone --branch feature/task-api --single-branch https://github.com/YOUR-USERNAME/task-tracker.git
```

**Meaning:** Clones the selected branch rather than fetching the normal
set of branch histories.

**Practice:** Clone your test repository using a selected branch.

## Scenario 59 --- You want a shallow clone for faster download

**Situation:** You only need the latest snapshot for a quick test.

**Command:**

``` bash
git clone --depth 1 https://github.com/YOUR-USERNAME/task-tracker.git
```

**Meaning:** Downloads limited history. Some history-based operations
may not work until you fetch more history.

**Practice:** Make a shallow clone and inspect `git log`.

## Scenario 60 --- You want to recover and verify the repository after a complicated task

**Situation:** You have merged, rebased, stashed, and switched branches.
You want to inspect everything before continuing.

**Commands:**

``` bash
git status
git branch -vv
git remote -v
git worktree list
git stash list
git log --oneline --graph --decorate --all
git fsck --no-reflogs
```

**Meaning:** These commands help inspect working changes, branch
tracking, remotes, worktrees, stashes, history, and repository object
integrity. `git fsck` is a diagnostic command; it is not a routine
repair command.

**Practice:** Run the checks after completing the earlier exercises.

------------------------------------------------------------------------

# 7. Essential Git command cheat sheet

  Need                           Command
  ------------------------------ ------------------------------------
  Start repository               `git init`
  Copy repository                `git clone <url>`
  Check state                    `git status`
  Stage one file                 `git add <file>`
  Stage all changes              `git add .`
  Commit                         `git commit -m "message"`
  View history                   `git log --oneline --graph`
  List branches                  `git branch -a`
  Create and switch              `git switch -c <branch>`
  Switch branch                  `git switch <branch>`
  Rename current branch          `git branch -m <new-name>`
  Delete merged local branch     `git branch -d <branch>`
  Fetch remote updates           `git fetch origin`
  Pull changes                   `git pull`
  Push branch                    `git push -u origin <branch>`
  Compare changes                `git diff`
  Compare staged changes         `git diff --staged`
  Merge branch                   `git merge <branch>`
  Rebase branch                  `git rebase <base>`
  Resolve merge then commit      `git add <file>` then `git commit`
  Cancel merge                   `git merge --abort`
  Cancel rebase                  `git rebase --abort`
  Temporarily save work          `git stash push -m "message"`
  Reapply stash                  `git stash pop`
  Undo shared commit             `git revert <commit>`
  Show recent branch movements   `git reflog`
  Copy one commit                `git cherry-pick <commit>`
  Create worktree                `git worktree add <path> <branch>`
  List worktrees                 `git worktree list`
  Remove worktree                `git worktree remove <path>`
  Show remote URLs               `git remote -v`
  Create annotated tag           `git tag -a v1.0 -m "release"`

------------------------------------------------------------------------

# 8. A 4-week practice plan

## Week 1 --- Basics

-   Day 1: Scenarios 1--5
-   Day 2: Scenarios 6--10
-   Day 3: Scenarios 11--15
-   Day 4: Repeat without looking at the commands
-   Day 5: Make a small project history with five commits

## Week 2 --- Team collaboration

-   Day 1: Scenarios 16--20
-   Day 2: Scenarios 21--23
-   Day 3: Scenarios 24--26
-   Day 4: Scenarios 27--30
-   Day 5: Practise with two local clones or a teammate

## Week 3 --- Recovery and debugging

-   Day 1: Scenarios 31--36
-   Day 2: Scenarios 37--42
-   Day 3: Scenarios 43--45
-   Day 4: Repeat reset, revert, reflog, and stash in a disposable
    repository
-   Day 5: Explain the difference between reset and revert without notes

## Week 4 --- Advanced workflows

-   Day 1: Scenarios 46--48
-   Day 2: Scenarios 49--52
-   Day 3: Scenarios 53--56
-   Day 4: Scenarios 57--60
-   Day 5: Complete the final challenge below

------------------------------------------------------------------------

# 9. Final practical challenge --- simulate a real team

Use two separate clones of your GitHub practice repository, or work with
a friend.

1.  Create a `develop` branch from `main`.
2.  Developer A creates `feature/login`.
3.  Developer B creates `feature/task-api`.
4.  Both developers make commits and push their branches.
5.  Developer A opens a pull request into `develop`.
6.  Merge the login feature.
7.  Developer B fetches the latest `develop` and updates their feature
    branch.
8.  Create a deliberate conflict in `README.md`.
9.  Resolve the conflict and push the branch.
10. Merge the task API feature.
11. Tag the release as `v1.0.0`.
12. Create a second worktree for a hotfix branch.
13. Make and merge the hotfix.
14. Revert a harmless commit.
15. Use `git log --graph` to explain the final history.

**You have completed the challenge when you can do each step, explain
why you used the command, and recover safely when something goes
wrong.**

------------------------------------------------------------------------

# 10. Self-check questions

Try answering these without looking at the earlier sections:

1.  What is the difference between `git fetch` and `git pull`?
2.  What is the difference between a local branch and
    `origin/branch-name`?
3.  What is the difference between `git merge` and `git rebase`?
4.  What is the difference between `git reset` and `git revert`?
5.  What is the difference between `git restore` and `git reset`?
6.  What does `git stash -u` include?
7.  Why should you avoid force-pushing a shared branch?
8.  What is a merge conflict, and how do you resolve one?
9.  What does `git reflog` help you recover?
10. Why can the same branch not normally be checked out in two
    worktrees?
11. What does `git cherry-pick` do?
12. Why should secrets never be committed?

**Learning tip:** Do not memorise commands only. For every scenario,
ask: *What state is my repository in? What do I want to change? Will
this command preserve or discard my work?* That habit is what makes you
confident with Git.
