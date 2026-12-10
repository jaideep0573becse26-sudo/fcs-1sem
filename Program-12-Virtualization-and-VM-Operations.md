# Program 12: Virtualization and Virtual Machine Operations

## 1. Virtualization concepts

A hypervisor allows multiple guest operating systems to run on a host. Type 1 runs directly on hardware; type 2 runs on a host operating system. Each VM receives virtual CPU, memory, storage and network devices.

**Output:**

![Output 12.1](images/program12/12-1-output.png)

## 2. Creating a virtual machine

Install an approved hypervisor such as VirtualBox. Create a VM named `FCS-Ubuntu`, select Linux and Ubuntu, allocate suitable RAM and CPU, create a virtual disk and attach the official Ubuntu ISO.

**Output:**

![Output 12.2](images/program12/12-2-output.png)

## 3. Installing and using the guest

Start the VM, boot the ISO, select the virtual disk for installation and create a user. Restart after installation and remove the ISO if needed. NAT provides basic outbound connectivity.

**Output:**

![Output 12.3](images/program12/12-3-output.png)

## 4. Snapshots and lifecycle operations

A snapshot records VM state and disk changes. Shut down or use a supported live snapshot. Test a small change and restore only after understanding that later changes may be lost. A snapshot is not a separate backup.

**Output:**

![Output 12.4](images/program12/12-4-output.png)

## Virtual machine setup

A hypervisor provides virtual hardware to a guest OS. Keep sufficient RAM for the host. NAT networking is suitable for basic outbound access. Install Ubuntu in the virtual disk, not the host disk.

**Command syntax / procedure:**

```text
Create a VM, select Ubuntu ISO, allocate RAM and virtual disk, then boot the installer.
```

## Guest and snapshot operations

These commands inspect guest resources and virtualization detection. Shut down cleanly before changing hardware settings. A snapshot records VM state for rollback but is not a substitute for an independent backup.

**Command syntax / procedure:**

```bash
uname -a; lscpu; free -h; lsblk; systemd-detect-virt
```

## Virtual machine resources

The host supplies CPU, memory and storage to the guest. Allocate enough resources for the guest while preserving capacity for the host. A snapshot records a VM state and is not a substitute for an independent backup.
