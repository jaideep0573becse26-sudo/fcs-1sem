# Program 2: Execution of Program, Time Stamping and Makefile

## 1. Execution of a C program

Create `hello.c` using nano. Save with Ctrl+O, Enter, then Ctrl+X. The default executable is `a.out`; `-o` selects a name. `-Wall` enables common warnings.

**Source code: `hello.c`**

```c
#include <stdio.h>
int main(void) {
    printf("Hello, FCS\n");
    return 0;
}
```

**Output:**

![Output 2.1](images/program02/2-1-output.png)

`-Wall` enables common warnings.

## 2. Time stamping

Access time records reading, modification time records content changes, and change time records inode metadata changes. Access time may be updated lazily. `stat` displays these values. `touch` can set access and modification times, but not directly set change time.

**Output:**

![Output 2.2](images/program02/2-2-output.png)

## 3. Automating compilation using Makefile

Make compares target and prerequisite timestamps. A recipe begins with a literal tab. The target `hello` depends on `hello.c`. A changed source causes recompilation.

**Makefile (recipe lines begin with a tab):**

```make
hello: hello.c
	gcc -Wall hello.c -o hello
.PHONY: run clean
run: hello
	./hello
clean:
	rm -f hello
```

**Output:**

![Output 2.3](images/program02/2-3-output.png)

A changed source causes recompilation.

## 4. Compilation stages and verification

Preprocessing expands headers, compilation produces assembly, assembly produces object code, and linking creates the executable. Separate stages help identify errors.

**Output:**

![Output 2.4](images/program02/2-4-output.png)

## Compiler diagnostics

A zero exit status indicates successful execution. A compiler warning is not necessarily a compilation failure. Fix warnings before running the program.

**Command syntax / procedure:**

```bash
gcc -Wall -Wextra -std=c11 hello.c -o hello; ./hello; echo $?
```

## Timestamp and build checks

The `-a` option changes access time and `-m` changes modification time. Make uses modification times to decide whether rebuilding is necessary. The `-n` option previews recipes without executing them.

**Command syntax / procedure:**

```bash
stat hello.c; touch -a -t 202612011200 hello.c; touch -m -t 202612011201 hello.c; make; make -n run; make run
```

## Build verification

A successful compilation normally produces no diagnostic message. Check the executable with `ls -l` and run it using `./filename`. A Makefile recipe must begin with a tab, and make rebuilds targets when their prerequisites are newer.
