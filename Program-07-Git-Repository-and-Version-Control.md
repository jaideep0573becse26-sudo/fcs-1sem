# Program 7: Git Repository and Version Control

## 1. Creating a local repository

Git records versions of files. A repository contains a working tree, staging area and commit history. Configure an identity locally for this practice repository.

**Output:**

![Output 7.1](images/program07/7-1-output.png)

## 2. Staging and committing

`git add` stages the current contents. `git diff --cached` shows staged changes. `git commit` records a snapshot with a message. A commit does not automatically upload anything.

**Output:**

![Output 7.2](images/program07/7-2-output-a.png)

![Output 7.2 (continued)](images/program07/7-2-output-b.png)

## 3. Viewing commit history

`git log` shows commits and metadata. `--oneline` provides a compact view. `git show` displays a commit and its changes.

**Output:**

![Output 7.3](images/program07/7-3-output.png)

## 4. Checking changes and branches

`git status` reports working tree state. `git diff` compares unstaged changes. A branch is a movable reference to a commit. `git switch` creates or selects a branch.

**Output:**

![Output 7.4](images/program07/7-4-output.png)

## Reviewing changes

Unstaged changes differ from the index; staged changes differ from the last commit. Review both before committing. Run these commands inside the repository created above.

**Command syntax / procedure:**

```bash
git status --short; git diff; git diff --staged; git log --oneline
```

## Tracking files

`git ls-files` lists tracked paths. `git show` displays commit information. A branch points to a commit. A local commit does not automatically publish files to GitHub.

**Command syntax / procedure:**

```bash
git ls-files; git show --stat HEAD; git branch
```

## Git working states

The working tree contains editable files, the staging area records the proposed next snapshot, and a commit records that snapshot in repository history. `git status` identifies changes in each state.
