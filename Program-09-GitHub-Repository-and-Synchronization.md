# Program 9: GitHub Repository and Synchronization

## 1. Creating a GitHub repository

Sign in to GitHub, select New repository, enter a name such as `fcs-lab`, choose visibility and create an empty repository. Do not initialize a README if pushing an existing unrelated local history.

**Output:**

![Output 9.1](images/program09/9-1-output.png)

## 2. Connecting a remote

Copy the actual repository HTTPS URL from GitHub. `origin` is a conventional remote name. Replace `USER` with the real account name. Authentication may use a credential manager or token; never include credentials in a report.

**Output:**

![Output 9.2](images/program09/9-2-output.png)

## 3. Cloning and pulling

`git clone` copies a remote repository. `git fetch` downloads remote references without merging. `git pull` integrates remote changes. `--ff-only` prevents an unexpected merge commit.

**Output:**

![Output 9.3](images/program09/9-3-output.png)

## 4. Updating and resolving differences

Edit a file, stage and commit, then push. If a push is rejected because remote history changed, fetch and inspect the differences before integrating. Do not force push shared work.

**Output:**

![Output 9.4](images/program09/9-4-output.png)

## Remote configuration

Check the remote URL and current branch before synchronizing. Create the repository in GitHub first. Use an authorized account and do not include passwords or tokens in screenshots.

**Command syntax / procedure:**

```bash
git remote -v; git branch --show-current; git status
```

## Synchronization procedure

These commands require an existing authorized remote and a `main` branch. Fetch downloads references without merging. A fast-forward-only pull refuses divergent history. Resolve conflicts before pushing; do not force push shared work.

**Command syntax / procedure:**

```bash
git fetch origin; git log --oneline --all; git pull --ff-only origin main; git push -u origin main
```

## Remote synchronization

`git remote -v` lists configured remote addresses. Fetch retrieves remote history without changing the working tree; pull integrates remote changes. Push transfers local commits when authentication and permissions permit.
