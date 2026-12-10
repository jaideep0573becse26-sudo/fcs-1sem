# Program 13: System Performance Monitoring

## 1. CPU and process monitoring using top

`top` displays processes and system activity. `%CPU` shows CPU use, `%MEM` shows memory share, and load averages describe runnable or uninterruptible tasks. Press `P` to sort by CPU, `M` by memory and `q` to quit.

**Output:**

![Output 13.1](images/program13/13-1-output.png)

Press `P` to sort by CPU, `M` by memory and `q` to quit.

## 2. Interactive monitoring using htop

`htop` provides interactive process and resource views. Install it on Ubuntu if authorized. Use `F6` to choose sorting, arrow keys to navigate and `F10` to quit. Avoid terminating system processes.

**Output:**

![Output 13.2](images/program13/13-2-output.png)

## 3. Memory and CPU activity using vmstat and free

`free -h` shows memory totals and available memory. `vmstat` samples CPU, swap and I/O. `us` is user CPU, `sy` is system CPU, `id` is idle and `wa` is I/O wait.

**Output:**

![Output 13.3](images/program13/13-3-output-a.png)

![Output 13.3 (continued)](images/program13/13-3-output-b.png)

`us` is user CPU, `sy` is system CPU, `id` is idle and `wa` is I/O wait.

## 4. Disk activity using iostat

`iostat` is part of `sysstat`. `-x` gives extended device statistics; `-y` skips the initial since-boot report when sampling. `r/s` and `w/s` are requests per second; `await` is average request time. Interpret utilization with device type and workload.

**Output:**

![Output 13.4](images/program13/13-4-output.png)

## CPU and process monitoring

`top` reports CPU and process activity. `htop` provides interactive navigation if installed; press `F10` to quit. CPU percentages depend on sampling and workload.

**Command syntax / procedure:**

```bash
top -b -n 1 | head -n 18; ps -eo pid,comm,%cpu,%mem --sort=-%cpu | head; htop
```

## Memory and disk monitoring

`iostat` is supplied by `sysstat` on Ubuntu. The extended report shows device activity and latency statistics. Compare repeated samples rather than interpreting one value alone. Record actual measurements when running the lab.

**Command syntax / procedure:**

```bash
free -h; vmstat 1 3; iostat -xz 1 3
```

## Reading performance metrics

Compare several samples rather than relying on a single measurement. High CPU utilization, sustained swapping or high disk wait can indicate different bottlenecks. Interpret metrics together with the workload.
