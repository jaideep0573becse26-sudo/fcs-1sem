# Program 8: Linux File Management and Command Help

## 1. Creating and editing files

`touch` creates an empty file or updates timestamps. `nano` and `vi` are text editors. In `vi`, press `i` to insert, `Esc` then `:wq` to save and quit. Redirection `>` replaces file content; `>>` appends.

**Output:**

![Output 8.1](images/program08/8-1-output.png)

## 2. Viewing and searching files

`head` displays initial lines, `tail` displays final lines, `grep` searches matching text, and `less` pages through a file. `grep -n` prints line numbers and `-i` ignores case.

**Output:**

![Output 8.2](images/program08/8-2-output-a.png)

![Output 8.2 (continued)](images/program08/8-2-output-b.png)

## 3. Copying, links and permissions

`ln` creates a hard link; `ln -s` creates a symbolic link. `chmod` changes permissions. A symbolic link stores a path and can become broken if its target is removed.

**Output:**

![Output 8.3](images/program08/8-3-output.png)

## 4. Finding files and obtaining help

`find` searches a directory tree. `type` identifies shell commands. `man`, `whatis` and `whereis` provide documentation or locations. Use `rm` only for known practice files.

**Output:**

![Output 8.4](images/program08/8-4-output.png)

## Viewing and searching

`head` and `tail` select lines from the beginning and end. `grep -n` reports matching line numbers. `wc -l` counts newline characters.

**Command syntax / procedure:**

```bash
printf "Linux\nGit\nLinux\n" > practice.txt; head -n 2 practice.txt; tail -n 2 practice.txt; grep -n Linux practice.txt; wc -l practice.txt
```

## Permissions and links

A symbolic link stores a path to its target. `chmod` changes permission bits. The user, group and others have separate permission sets. Use a fresh practice directory to avoid overwriting existing files.

**Command syntax / procedure:**

```bash
chmod u+rw practice.txt; ls -l practice.txt; ln -s practice.txt practice-link; readlink practice-link; man chmod
```

## File viewing and permissions

`cat` is useful for short text files, while `less` allows navigation through longer files. File permissions distinguish read, write and execute access for the owner, group and others.
