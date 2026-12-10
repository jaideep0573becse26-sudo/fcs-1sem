# Program 11: Creation and Configuration of Cloud Virtual Machines

## 1. Planning a cloud VM

Use an authorized cloud account. In Google Cloud, select a project, enable Compute Engine if required and open VM instances. Review billing, region, quota and estimated cost. Choose a small machine suitable for a lab.

**Reference: AWS EC2 launch interface**

![AWS EC2 launch interface](images/program11/11-1-reference-ec2-launch.png)

**Output:**

![Output 11.1](images/program11/11-1-output.png)

## 2. Configuring and creating the instance

Select a supported Ubuntu image, disk size, machine type and region. Use least-privilege access. Restrict SSH access and avoid opening unnecessary ports. Review cost and create only with permission.

**Output:**

![Output 11.2](images/program11/11-2-output.png)

## 3. Connecting and executing Linux commands

Use the provider SSH button or an authorized SSH client. Verify host identity and never disclose private keys. Run basic commands in the guest terminal.

**Output:**

![Output 11.3](images/program11/11-3-output.png)

## 4. Stopping and cleaning up

Stop the instance when not needed. Disks and reserved addresses may still incur charges. Delete the instance and unwanted resources only after saving work and confirming permission.

**Output:**

![Output 11.4](images/program11/11-4-output.png)

## VM configuration procedure

Use a small machine suitable for the lab and check pricing. Restrict network access to authorized sources. Record the instance name and region only after creation. Do not expose private keys.

**Command syntax / procedure:**

```text
Select region, machine type, Ubuntu image, disk and SSH access in the provider console.
```

## Guest verification

Run these commands after connecting to the actual cloud VM. Compare guest resources with the selected machine type. Stop or delete unused resources according to the provider billing rules. No deployment is claimed here.

**Command syntax / procedure:**

```bash
hostname; uname -a; cat /etc/os-release; free -h; df -h; ip addr
```

## Cloud resource cleanup

After a cloud exercise, review running instances, attached storage and public IP resources. Stopping an instance may not eliminate all charges. The reference image illustrates the launch interface rather than a completed deployment.
