# Program 1: Basic Linux Commands

## 1. Installation and configuration of Linux

Ubuntu is a Linux distribution. Download the official ISO, back up existing files, and boot the installer in a virtual machine or from a USB drive. Select language, keyboard and time zone. Choose a safe installation disk, create a user account and restart. Use Settings to adjust display, wallpaper and terminal preferences.

**Output:**

![Output 1.1](images/program01/1-1-output.png)

## 2. Installation of GCC on Linux

GCC translates C source code into executable machine code. On Ubuntu, update the package list and install the build tools. Administrative commands require permission. The version option checks the installation.

**Output:**

![Output 1.2](images/program01/1-2-output.png)

## 3. Navigation and viewing

The shell interprets commands. Linux paths and command names are case-sensitive. `ls` lists files; `-l` shows permissions, size and modification time; `-a` includes hidden entries. `cd` changes directory. `cat` prints a file; `less` allows scrolling and `q` exits.

**Output:**

![Output 1.3](images/program01/1-3-output.png)

## 4. File manipulation and locating commands

`cp` copies, `mv` renames or moves, and `rm` deletes. Use `-i` to request confirmation before overwriting or deleting. `whereis` locates binary, source and manual files; `whatis` displays a short manual description.

**Output:**

![Output 1.4](images/program01/1-4-output.png)

## Linux installation checks

Check the distribution, kernel and available storage before installing software. `lsblk` lists block devices; it does not modify them. Compare the disk size with the virtual disk selected in the installer.

**Command syntax / procedure:**

```bash
cat /etc/os-release; uname -r; df -h; lsblk
```

## Command options

The long listing includes permissions and modification time. Human-readable sizes are enabled by `-h`. The interactive options ask before overwriting or deleting. Use `less notes.txt` and press `q` to exit.

**Command syntax / procedure:**

```bash
ls -lah; whereis gcc; whatis ls; cp -iv notes.txt copy.txt; mv -i copy.txt renamed.txt; rm -i renamed.txt
```

## Working with Linux paths

An absolute path begins with `/`, whereas a relative path is interpreted from the current working directory. The home directory is represented by `~`. Use `pwd` before performing file operations to verify the current location.
