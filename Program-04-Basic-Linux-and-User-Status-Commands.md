# Program 4: Basic Linux and User Status Commands

## 1. User identity and permissions

`who` shows logged-in sessions; `whoami` prints effective username; `id` shows user and group IDs. `su` switches user, while `sudo` runs a permitted command with elevated privileges. Do not share passwords.

**Output:**

![Output 4.1](images/program04/4-1-output.png)

### User Access Control

Linux uses user accounts and group permissions to control access to system resources. This mechanism improves system security, protects sensitive information and prevents unauthorized modifications. Each user is assigned a unique user ID (UID), while groups are identified by a group ID (GID). These identifiers help Linux manage file ownership and access permissions. This approach ensures secure and organized operation in a multi-user environment.

![User access control](images/program04/4-1-access-control.png)

## 2. Help and command history

`man` opens manual pages, `help` explains Bash built-ins, and `history` lists previous commands in an interactive shell. Use `/` to search a manual and `q` to exit.

Command history improves productivity by allowing previously executed instructions to be recalled and modified without typing them again. It also helps identify incorrect commands and trace previous activities performed in the terminal.

**Advantages:**

- Reduces errors during command execution.
- Improves efficiency while working in the terminal.
- Supports independent learning and troubleshooting.
- Helps users understand advanced command options.
- Reduces dependency on external documentation.

**Output:**

![Output 4.2](images/program04/4-2-output.png)

## 3. System information

`uname -a` displays kernel information; `uptime` shows running time and load averages. `free -h` reports memory. `tty` identifies the terminal. `cal` displays a calendar and `date` prints the current time.

**Output:**

![Output 4.3](images/program04/4-3-output.png)

## 4. Session and system control

`clear` clears the visible terminal. `hostname` prints the system name. `reboot` restarts the machine and should only be used after saving work and obtaining permission. `echo` prints text; `ps` lists processes.

**Output:**

![Output 4.4](images/program04/4-4-output.png)

## Identity and system information

`who` lists login sessions, whereas `whoami` identifies the effective user. `id` includes numeric user and group identifiers. `tty` identifies the terminal device. `cal` may require installation of a calendar utility.

**Command syntax / procedure:**

```bash
who; whoami; id; uname -a; uptime; hostname; tty; date; cal; free -h
```

## Shell help and administration

`help` describes Bash built-ins. `man` opens manual pages. `sudo -l` lists permitted commands. `su -` starts a login shell for another user if authorized. `reboot` requires authorization and interrupts the session; do not run it during other work.

**Command syntax / procedure:**

```bash
help cd; man ls; history; sudo -l; su -; exit; clear
```

## Interpreting system information

`whoami` identifies the effective user, `id` displays user and group identifiers, and `uptime` reports the elapsed running time and load averages. Consult `man` for the exact options supported by the installed command.
