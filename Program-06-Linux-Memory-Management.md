# Program 6: Linux Memory Management

## 1. Memory overview and free

RAM stores active data. Virtual memory gives each process an address space. Linux uses unused RAM for cache; available memory estimates what can be used without swapping. Swap is disk-backed memory.

**Output:**

![Output 6.1](images/program06/6-1-output.png)

Swap is disk-backed memory.

## 2. Monitoring memory using vmstat

`vmstat` reports runnable processes, memory, swap, I/O and CPU activity. The first report is generally an average since boot; later reports describe each interval. `si` and `so` indicate swap activity.

**Output:**

![Output 6.2](images/program06/6-2-output.png)

`si` and `so` indicate swap activity.

## 3. Dynamic allocation using malloc()

`malloc` is a C library function that allocates bytes on the heap or through other allocator mechanisms. Check for NULL, initialize the allocated memory and release it with `free`.

**Source code: `malloc.c`**

```c
#include <stdio.h>
#include <stdlib.h>
int main(void) {
    int *p = malloc(5 * sizeof(int));
    if (p == NULL) return 1;
    for (int i=0; i<5; i++) {
        p[i] = (i+1)*10;
        printf("%d ", p[i]);
    }
    puts("");
    free(p);
    return 0;
}
```

**Output:**

![Output 6.3](images/program06/6-3-output.png)

Check for NULL, initialize the allocated memory and release it with `free`.

## 4. Program break using sbrk()

`sbrk` is a legacy interface that adjusts the program break. `sbrk(0)` reads the current break. Modern programs should use `malloc` instead. Avoid mixing manual break changes with `malloc`.

**Source code: `break.c`**

```c
#include <stdio.h>
#include <unistd.h>
int main(void) {
    void *p = sbrk(0);
    if (p == (void *)-1) return 1;
    puts("Program break queried successfully.");
    return 0;
}
```

Avoid mixing manual break changes with `malloc`.

**Output:**

![Output 6.4](images/program06/6-4-output.png)

## Memory observations

Available memory estimates how much can be used without swapping. Cached memory is not necessarily wasted. `vmstat` reports memory, scheduling and CPU statistics; the first report generally summarizes activity since boot.

**Command syntax / procedure:**

```bash
free -m; vmstat 1 3; cat /proc/meminfo | head -n 8
```

## Allocation checks

Use the actual source filename from the preceding procedure. Check `malloc` for NULL before dereferencing. Release allocated storage with `free`. `sbrk` is a legacy interface and is not recommended for ordinary allocation; do not mix manual break changes with `malloc`.

**Command syntax / procedure:**

```bash
gcc -Wall memory.c -o memory; ./memory
```

## Memory allocation checks

Check `malloc` for a NULL return before accessing allocated memory. Release the allocated block using `free`. The `sbrk` interface is historical and is not recommended for new portable applications.
