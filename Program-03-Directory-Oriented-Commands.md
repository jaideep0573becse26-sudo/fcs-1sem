# Program 3: Directory-Oriented Commands

## 1. Current directory and paths

`pwd` prints the working directory. Absolute paths start at `/`; relative paths start from the current directory. `cd ~` returns home; `cd ..` moves to the parent; `cd -` returns to the previous directory.

**Output:**

![Output 3.1](images/program03/3-1-output.png)

## 2. Creating directories

`mkdir` creates a directory. The `-p` option creates missing parents and avoids an error for existing directories. `-v` reports creation. `-m` sets permissions.

**Output:**

![Output 3.2](images/program03/3-2-output.png)

## 3. Removing directories

`rmdir` removes empty directories. `-p` also removes empty parents. A nonempty directory cannot be removed by `rmdir`. Check contents before deleting anything.

**Output:**

![Output 3.3](images/program03/3-3-output.png)

## 4. Directory practice

Use `ls -R` to list a directory tree. Copy directories using `cp -r`. A directory can be renamed with `mv`. Use `pwd -P` to show the physical path without symbolic links.

**Output:**

![Output 3.4](images/program03/3-4-output.png)

## Absolute and relative paths

An absolute path starts at the root or expands from the home directory. A relative path starts at the current directory. `cd -` returns to the previous working directory.

**Command syntax / procedure:**

```bash
mkdir -p ~/FCS_Practical/tree/child; cd ~/FCS_Practical/tree; pwd; cd child; cd ..; cd -
```

## Directory removal

`rmdir` removes only empty directories. The `-p` option also attempts to remove empty parents. Hidden entries begin with a dot; inspect a directory before removal.

**Command syntax / procedure:**

```bash
cd ~/FCS_Practical/tree; mkdir -p empty/sub; rmdir -p empty/sub; ls -la
```

## Directory safety

Use `ls -a` to check for hidden entries before removing a directory. `rmdir` works only on empty directories. Relative directory names are resolved from the current working directory.
