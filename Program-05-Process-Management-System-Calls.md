# Program 5: Process Management Using System Calls

## 1. Process creation using fork()

A process is a running program with a process ID. `fork` creates a child process. It returns zero in the child, the child PID in the parent and -1 on failure. Parent and child have separate address spaces.

**Source code: `fork.c`**

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>
int main(void) {
    pid_t p = fork();
    if (p < 0) return 1;
    if (p == 0) printf("Child\n");
    else { wait(NULL); printf("Parent\n"); }
    return 0;
}
```

**Output:**

![Output 5.1](images/program05/5-1-output.png)

Parent and child have separate address spaces.

## 2. Executing a new program using exec()

The exec family replaces the current process image. `execlp` searches PATH. On success it does not return. The child can execute a command while the parent continues or waits.

**Source code: `exec.c`**

```c
#include <unistd.h>
#include <stdio.h>
int main(void) {
    execlp("echo", "echo", "Hello from exec", (char *)0);
    perror("exec");
    return 1;
}
```

**Output:**

![Output 5.2](images/program05/5-2-output.png)

The child can execute a command while the parent continues or waits.

## 3. Waiting for a child process

`wait` and `waitpid` collect the termination status of a child. A terminated child whose status has not been collected is called a zombie. `WIFEXITED` and `WEXITSTATUS` inspect normal termination.

**Source code: `wait.c`**

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>
int main(void) {
    int status;
    pid_t p = fork();
    if (p < 0) return 1;
    if (p == 0) _exit(7);
    if (wait(&status) > 0 && WIFEXITED(status))
        printf("Child exit status: %d\n", WEXITSTATUS(status));
    return 0;
}
```

**Output:**

![Output 5.3](images/program05/5-3-output.png)

`WIFEXITED` and `WEXITSTATUS` inspect normal termination.

## 4. Process lifecycle and inspection

Processes can be running, sleeping, stopped or terminated. `ps -ef` lists processes; `ps -o` selects fields. A background job returns control to the shell. `wait` waits for a shell child.

**Output:**

![Output 5.4](images/program05/5-4-output.png)

## Process identifiers

PID identifies a process and PPID identifies its parent. A sleeping process waits for an event. A zombie has terminated but its parent has not collected its status.

**Command syntax / procedure:**

```bash
ps -o pid,ppid,stat,comm; ps -ef
```

## Checking process termination

Use the source filename from the preceding procedure in place of `process.c` if different. `fork` returns zero in the child, a positive child PID in the parent and -1 on failure. A successful `exec` replaces the process image and does not return. `wait` collects a child status.

**Command syntax / procedure:**

```bash
gcc -Wall process.c -o process; ./process; echo $?
```

## Process execution

`fork` returns zero in the child and the child process identifier in the parent; a negative return indicates failure. `exec` replaces the current process image and returns only on failure. `wait` allows a parent to collect a terminated child.
