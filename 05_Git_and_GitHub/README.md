# Git & Version Control

## 1. What is Version Control?

Version control is a system that tracks changes to files in a project
over time. It helps developers understand what changed, who made the
change, and when it happened.

## 2. What is Git?

Git is a **distributed version control system (DVCS)** used to track and
manage changes in files, especially source code.

It helps developers:

-   Track project changes over time.
-   Maintain a history of changes.
-   Work on separate features using branches.
-   Collaborate with other developers.
-   Restore earlier versions when necessary.

In simple terms, Git helps answer:

-   **What** changed?
-   **Who** changed it?
-   **When** was it changed?

## 3. Core Concepts of Git

  -----------------------------------------------------------------------
  Concept                             Explanation
  ----------------------------------- -----------------------------------
  Tracks changes                      Changes can be recorded as commits,
                                      creating a history of the project.

  Distributed system                  Each clone contains the
                                      repository's history and can
                                      support many Git operations without
                                      a network connection.

  Branches                            Developers can work on features or
                                      fixes independently of other
                                      branches.

  Merging                             Changes from different branches can
                                      be integrated.

  Collaboration                       Git works with hosting platforms
                                      such as GitHub, GitLab, and
                                      Bitbucket.

  Rollback                            Git provides ways to inspect, undo,
                                      or restore earlier changes. The
                                      appropriate command depends on
                                      whether changes are committed,
                                      staged, or uncommitted.
  -----------------------------------------------------------------------

## 4. What is a Git Repository?

A **Git repository (repo)** is a project directory whose history and
changes are managed by Git.

A repository contains or tracks:

-   Project files and folders.
-   Commit history.
-   Branches and tags.
-   Git configuration and metadata.

### Repository types

1.  **Local repository:** The repository on your computer.
2.  **Remote repository:** A repository hosted elsewhere, commonly on a
    Git hosting platform.

### Git hosting platforms

These platforms host Git repositories and provide collaboration
features:

-   **GitHub:** Git hosting, collaboration, code review, and GitHub
    Actions.
-   **GitLab:** Git hosting with integrated CI/CD and DevOps
    capabilities.
-   **Bitbucket:** Git hosting that integrates with Atlassian products
    such as Jira.

> Git is the version control tool. GitHub, GitLab, and Bitbucket are
> platforms that host Git repositories; they are not Git itself.

## 5. What Problems Did Git Help Address?

Before Git, teams used version control systems such as:

-   CVS (Concurrent Versions System)
-   Subversion (SVN)
-   Perforce

These tools are commonly associated with centralized version control. In
a centralized system, a central server stores the main repository, and
developers connect to it to share changes and access central history.

### How centralized version control works

1.  A central server stores the repository.
2.  Developers check out working copies to their computers.
3.  Developers make changes locally.
4.  They connect to the central server to commit or update changes.

Centralized systems do provide version history, rollback capabilities,
and local working copies. The limitations are more specific:

  -----------------------------------------------------------------------
  Challenge                           Explanation
  ----------------------------------- -----------------------------------
  Server dependency                   If the central server is
                                      unavailable, developers may be
                                      unable to commit or access central
                                      repository operations.

  Network dependency                  Many central operations require a
                                      connection to the server.

  Central point of failure            A server failure can interrupt team
                                      collaboration until service is
                                      restored.

  Branching and merging workflow      Some centralized systems have less
                                      flexible or more operationally
                                      expensive branching workflows than
                                      Git.
  -----------------------------------------------------------------------

Git addresses these challenges through its distributed design. Each
clone contains the repository's commit history, so developers can commit
locally and perform many operations while offline. They can share
changes with a remote repository when connectivity is available.

## 6. How Git Works: The Four Main Areas

A typical Git workflow has four areas:

``` text
         +---------------------------+
         |    Remote Repository     |
         |  (GitHub / GitLab etc.)  |
         +-------------+-------------+
                       ^
                       | git push
                       | git fetch / git pull
                       |
         +-------------+-------------+
         |     Local Repository      |
         |   Commits, branches, tags |
         +-------------+-------------+
                       ^
                       | git commit
                       |
         +-------------+-------------+
         |       Staging Area        |
         |          (Index)          |
         +-------------+-------------+
                       ^
                       | git add
                       |
         +-------------+-------------+
         |      Working Directory   |
         |       Project files      |
         +---------------------------+
```

### 1. Working Directory

The working directory is where you create, edit, and delete project
files.

### 2. Staging Area (Index)

The staging area contains the changes selected for the next commit. Use
`git add` to stage changes.

### 3. Local Repository

The local repository stores commits and project history. Use
`git commit` to create a commit from the staged changes.

### 4. Remote Repository

A remote repository is another copy of the repository, usually hosted on
a platform such as GitHub, GitLab, or Bitbucket. Use `git push` to
publish local commits and `git fetch` or `git pull` to retrieve remote
changes.

> **Important:** `git pull` is not simply another name for `git fetch`.
> `git fetch` downloads remote updates without integrating them into
> your current branch. `git pull` fetches and then integrates the
> updates, usually by merge or rebase depending on configuration and
> options.

## 7. Basic Git Workflow: Create and Push a Repository

### Step 1: Configure Git

Configure your identity (usually once per machine):

``` bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Verify the configuration:

``` bash
git config --global --list
```

### Step 2: Initialize a repository

Move into your project directory and initialize Git:

``` bash
cd /path/to/Project_folder
git init
```

Create a file:

``` bash
touch devops.txt
```

On Windows, you can create the file using your editor or PowerShell.

### Step 3: Check the repository status

``` bash
git status
```

This shows untracked, modified, and staged files.

### Step 4: Stage the file

``` bash
git add devops.txt
```

To stage all eligible changes in the current directory:

``` bash
git add .
```

### Step 5: Commit the changes

``` bash
git commit -m "Add devops.txt file"
```

A commit records the staged changes in the local repository.

### Step 6: Set the branch name (if required)

For a new repository where you want the primary branch to be named
`main`:

``` bash
git branch -M main
```

### Step 7: Add a remote repository

Create an empty repository on GitHub, GitLab, or Bitbucket, then connect
it:

``` bash
git remote add origin <remote-repository-URL>
```

`origin` is a conventional name for a remote. It is not a special Git
keyword; it is simply the default name commonly used for the primary
remote.

Check the configured remote:

``` bash
git remote -v
```

### Step 8: Push the branch

``` bash
git push -u origin main
```

The `-u` option sets the upstream tracking relationship. For subsequent
pushes from that branch, you can usually run:

``` bash
git push
```

## 8. Branch Management

A **branch** is a movable reference to a commit. It provides an
independent line of development, allowing developers to work on
features, bug fixes, or experiments without immediately changing another
branch.

For example, a team may use:

-   `main` for the stable branch.
-   `develop` for ongoing integration.
-   `feature/login` for a login feature.
-   `bugfix/payment-error` for a bug fix.

### Key benefits

-   **Isolation:** Work can be developed separately.
-   **Safe experimentation:** Try changes without immediately affecting
    another branch.
-   **Integration:** Merge completed work into the target branch when it
    is ready.

### Branch commands

  -----------------------------------------------------------------------
  Command                             Purpose
  ----------------------------------- -----------------------------------
  `git branch`                        List local branches.

  `git branch -r`                     List remote-tracking branches.

  `git branch -a`                     List local and remote-tracking
                                      branches.

  `git branch <branch_name>`          Create a branch without switching
                                      to it.

  `git switch <branch_name>`          Switch to an existing branch.

  `git switch -c <branch_name>`       Create and switch to a new branch.

  `git merge <branch_name>`           Merge the specified branch into the
                                      current branch.

  `git branch -d <branch_name>`       Delete a branch that Git considers
                                      safely merged.

  `git branch -D <branch_name>`       Force-delete a local branch. Use
                                      carefully.
  -----------------------------------------------------------------------

### How a new branch starts

A new branch points to the commit you are currently on. It initially
shares that commit and its history with the branch from which it was
created.

``` text
A---B---C  main
         \
          feature
```

At this point, both branch names point to commit `C`. As new commits are
made on either branch, their histories can diverge.

## 9. Create and Push a Branch to a Remote Repository

### Step 1: Create and switch to a local branch

``` bash
git switch -c feature
```

### Step 2: Make changes and commit them

``` bash
git add .
git commit -m "Add feature"
```

### Step 3: Push the branch to the remote repository

``` bash
git push -u origin feature
```

This publishes the branch and sets its upstream tracking branch.

### Step 4: List remote-tracking branches

``` bash
git branch -r
```

Remote-tracking branch names, such as `origin/feature`, are local
references that show the last fetched state of branches on the remote.
Fetch updates to refresh them:

``` bash
git fetch origin
```

## 10. Merging and Rebasing

Both **merge** and **rebase** integrate work from one branch with
another, but they produce different history structures.

### 10.1 Git Merge

Merging combines the histories of two branches. When the branches have
diverged, Git commonly creates a **merge commit** with two parents. If
the target branch can simply move forward, Git may perform a
fast-forward merge instead, which does not create a merge commit.

Example: merge `feature` into `main`.

Before merging:

``` text
      C---D  feature
     /
A---B        main
```

After a typical three-way merge:

``` text
      C---D
     /     \
A---B-------M  main
```

`M` is the merge commit.

Commands:

``` bash
git switch main
git merge feature
```

If conflicts occur:

1.  Open the conflicted files.
2.  Decide which content should remain and edit the files.
3.  Stage the resolved files.
4.  Complete the merge.

``` bash
git add <file>
git merge --continue
```

You can also complete the merge with `git commit` after staging the
resolved files. To cancel a merge that is still in progress:

``` bash
git merge --abort
```

### Merge conflicts

A merge conflict occurs when Git cannot automatically reconcile changes
from different histories.

Common examples:

1.  Two developers change the same line differently.
2.  One branch deletes a file while another modifies it.
3.  Changes overlap in a way Git cannot safely resolve.

Conflicts require a developer to inspect the affected content and decide
the correct result.

### Pull Requests (PRs) / Merge Requests (MRs)

Platforms such as GitHub, GitLab, and Bitbucket provide code-review
workflows:

1.  A developer pushes a feature branch.
2.  The developer opens a Pull Request or Merge Request.
3.  Team members review the changes and automated checks run.
4.  After approval, the changes are merged into the target branch.

This supports code review, quality checks, and controlled integration.

### 10.2 Git Rebase

Rebase takes the commits from your branch and replays them on top of
another base commit. The replayed commits receive new commit IDs because
their parent history changes.

Example: rebase `feature` onto `main`.

Before rebase:

``` text
      C---D  feature
     /
A---B---E    main
```

After running `git switch feature` and `git rebase main`:

``` text
A---B---E    main
         \
          C'---D'  feature
```

`C'` and `D'` represent new commits replayed on top of `E`.

Commands:

``` bash
git switch feature
git rebase main
```

If conflicts occur:

1.  Resolve the conflicts in the affected files.
2.  Stage the resolved files.
3.  Continue the rebase.

``` bash
git add <file>
git rebase --continue
```

To cancel the rebase and return to the state before it started:

``` bash
git rebase --abort
```

### Merge vs. Rebase

  -----------------------------------------------------------------------
  Merge                               Rebase
  ----------------------------------- -----------------------------------
  Combines branch histories.          Replays commits onto a new base.

  A divergent merge commonly creates  Usually produces a linear history
  a merge commit.                     without a merge commit.

  Preserves the original commits and  Creates new commit IDs for replayed
  their ancestry.                     commits.

  Useful for recording how work was   Useful for updating a private
  integrated.                         feature branch and keeping history
                                      linear.
  -----------------------------------------------------------------------

> **Important:** Avoid rebasing commits that other people have already
> based work on, unless the team has explicitly coordinated it. Rebase
> rewrites commit history.

## 11. Git Diff

`git diff` shows differences between files, commits, and branches. It
does not modify your files.

  -----------------------------------------------------------------------
  Command                             Purpose
  ----------------------------------- -----------------------------------
  `git diff`                          Show unstaged changes in the
                                      working directory compared with the
                                      index.

  `git diff --staged`                 Show staged changes compared with
                                      the current `HEAD` commit.

  `git diff HEAD`                     Show all changes in the working
                                      directory and index compared with
                                      `HEAD`.

  `git diff main feature`             Show the differences between the
                                      tips of the two branches.

  `git diff <commit1> <commit2>`      Show the changes between two
                                      commits.
  -----------------------------------------------------------------------

It helps you review added, removed, and modified lines before committing
or integrating changes.

## 12. Cherry-Picking

**Cherry-picking** applies the changes introduced by a specific commit
onto the current branch. It is useful when you need one particular fix
from another branch without merging that entire branch.

Example:

A bug-fix commit exists on the `feature` branch, and you want that
change on `main`.

``` bash
git switch main
git cherry-pick <commit_id>
```

Cherry-pick multiple commits:

``` bash
git cherry-pick <commit1> <commit2> <commit3>
```

Cherry-pick a commit range:

``` bash
git cherry-pick <oldest_commit>^..<newest_commit>
```

The range includes the oldest commit and the newest commit.

### Handling cherry-pick conflicts

After resolving conflicts and staging the resolved files:

``` bash
git cherry-pick --continue
```

Other useful options:

``` bash
git cherry-pick --skip
git cherry-pick --abort
git cherry-pick --quit
```

-   `--continue`: Continue after resolving conflicts.
-   `--skip`: Skip the current commit and continue the sequence.
-   `--abort`: Cancel the cherry-pick operation and restore the
    pre-operation state.
-   `--quit`: Stop the sequencer but do not reset the working tree or
    index.

## 13. Git Tags

A **Git tag** is a reference to a specific commit. Tags are commonly
used to mark releases, such as `v1.0`, `v2.0`, or `v2.1.0`.

### Types of tags

#### 1. Lightweight tag

A lightweight tag is a simple reference to a commit.

``` bash
git tag v1.0
```

#### 2. Annotated tag

An annotated tag stores additional metadata, such as the tagger, date,
and message.

``` bash
git tag -a v1.0 -m "Release version 1.0"
```

### Tag commands

List tags:

``` bash
git tag
```

Show tag details:

``` bash
git show v1.0
```

Push a specific tag:

``` bash
git push origin v1.0
```

Push all local tags:

``` bash
git push origin --tags
```

Delete a local tag:

``` bash
git tag -d v1.0
```

Delete a remote tag:

``` bash
git push origin --delete v1.0
```

## 14. Git Reset

`git reset` moves the current branch reference (`HEAD`) to another
commit. Depending on the option, it can also change the staging area and
working directory.

### Three main reset modes

  ------------------------------------------------------------------------------------
  Command                        HEAD / branch     Staging area      Working directory
  ------------------------------ ----------------- ----------------- -----------------
  `git reset --soft <commit>`    Moves to target   Keeps changes     Keeps file
                                 commit.           staged.           changes.

  `git reset --mixed <commit>`   Moves to target   Resets to target  Keeps file
                                 commit.           commit.           changes unstaged.

  `git reset --hard <commit>`    Moves to target   Resets to target  Resets tracked
                                 commit.           commit.           files to target
                                                                     commit.
  ------------------------------------------------------------------------------------

`--mixed` is the default mode, so `git reset <commit>` behaves like
`git reset --mixed <commit>`.

### Examples

Keep changes staged while moving `HEAD`:

``` bash
git reset --soft HEAD~1
```

Keep changes in the working directory but unstage them:

``` bash
git reset --mixed HEAD~1
```

Discard tracked changes and move the branch to the target commit:

``` bash
git reset --hard <commit_id>
```

> **Warning:** `git reset --hard` can permanently discard uncommitted
> changes to tracked files. Check `git status` and make a backup before
> using it. It does not automatically remove untracked files and
> directories.

### Force-pushing after a reset

Suppose the remote `main` branch contains:

``` text
A---B---C---D  origin/main
```

You reset your local `main` branch to commit `B`:

``` bash
git reset --hard B
```

Your local branch now points to:

``` text
A---B  main
```

The remote still points to `D`. A normal push will generally be rejected
because it is not a fast-forward update.

If rewriting the remote history is intentional and coordinated with the
team, use:

``` bash
git push --force-with-lease origin main
```

`--force-with-lease` is generally safer than `--force` because it checks
that the remote branch has not moved unexpectedly since your last
observation.

``` bash
git push --force origin main
```

The `--force` option can overwrite remote history and remove commits
from the branch's visible history. Avoid it on shared branches unless
you understand and have coordinated the consequences.

## 15. .gitignore

A `.gitignore` file tells Git which **untracked** files and directories
to ignore. It is commonly used for generated files, logs, local
configuration, dependencies, and secrets.

Example `.gitignore`:

``` gitignore
# Log files
*.log

# Environment variables and secrets
.env
.env.*

# Dependencies
node_modules/

# Build output
dist/
build/

# IDE settings
.vscode/
```

Important points:

-   Git ignores matching untracked files.
-   `.gitignore` does not stop Git from tracking a file that is already
    tracked.
-   To stop tracking a file but keep it locally, use
    `git rm --cached <file>` and commit the change.
-   `git add -f <file>` can force-add a file that is otherwise ignored.

## 16. Git Squashing

**Squashing** combines multiple commits into a single commit. It is
often used to clean up a feature branch's history before merging it.

For example, a feature branch may contain several small commits:

``` text
A---B---C---D---E  feature
```

After squashing commits `C`, `D`, and `E` into one commit:

``` text
A---B---F  feature
```

Here, `F` represents the combined changes.

One common way to squash commits is interactive rebase:

``` bash
git rebase -i HEAD~3
```

In the editor:

1.  Keep the first commit as `pick`.
2.  Change the following commits from `pick` to `squash` (or `s`).
3.  Save and close the editor.
4.  Edit the combined commit message when prompted.

Squashing rewrites commit history. Avoid doing it to commits that other
developers are already using unless the team coordinates the change.

## 17. Useful Everyday Git Commands

  -----------------------------------------------------------------------
  Command                             Purpose
  ----------------------------------- -----------------------------------
  `git status`                        Show the current branch and
                                      working-tree status.

  `git log --oneline`                 Show a compact commit history.

  `git log --oneline --graph --all`   Show a graph of branches and
                                      commits.

  `git show <commit_id>`              Show details of a commit.

  `git remote -v`                     List configured remotes and their
                                      URLs.

  `git fetch origin`                  Download remote updates without
                                      integrating them into the current
                                      branch.

  `git pull`                          Fetch and integrate updates into
                                      the current branch.

  `git push`                          Publish local commits to the
                                      upstream remote branch.

  `git restore <file>`                Discard unstaged changes in a file
                                      (use carefully).

  `git restore --staged <file>`       Unstage a file while keeping its
                                      working-directory changes.
  -----------------------------------------------------------------------

## 18. Recommended Practice Workflow

A common feature-branch workflow looks like this:

``` bash
# 1. Get the latest remote information
git fetch origin

# 2. Switch to the main branch
git switch main

# 3. Update the local main branch
git pull

# 4. Create a feature branch
git switch -c feature/my-feature

# 5. Make changes, then inspect them
git status
git diff

# 6. Stage and review the staged changes
git add .
git diff --staged

# 7. Commit
git commit -m "Add my feature"

# 8. Push the feature branch
git push -u origin feature/my-feature

# 9. Open a Pull Request on the hosting platform
# 10. After review and approval, merge according to team policy
```

The exact workflow may differ by team. Some teams use `develop`, release
branches, squash merges, or rebasing policies.

------------------------------------------------------------------------

## Key Takeaways

-   Git is a distributed version control system.
-   A repository stores project history and Git metadata.
-   The working directory is where files are edited.
-   The staging area selects changes for the next commit.
-   A commit records staged changes in the local repository.
-   A remote repository lets developers share commits.
-   Branches support separate lines of development.
-   Merge combines histories; rebase replays commits onto a new base.
-   `git diff` helps review changes.
-   Cherry-pick applies selected commits.
-   Tags mark important commits, often releases.
-   Reset moves a branch and can also change the index and working
    directory.
-   `.gitignore` applies to untracked files; it does not untrack files
    already committed.
-   Squashing combines commits and rewrites history.

## Further Reading

-   [Git official documentation](https://git-scm.com/doc)
-   [Pro Git book](https://git-scm.com/book/en/v2)
-   [GitHub: About
    Git](https://docs.github.com/en/get-started/using-git/about-git)
