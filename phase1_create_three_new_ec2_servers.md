# Phase 1 — Create Three New AWS EC2 Servers

## Project architecture

Create three **new Ubuntu EC2 instances** in the same AWS Region, VPC, and subnet.

| Server name | Hostname | Purpose | Recommended instance type |
|---|---|---|---|
| Jenkins server | `jenkins-server` | Jenkins CI/CD | `t3.large` (2 vCPU, 8 GiB RAM) |
| Kubernetes server | `k3s-server` | K3s control plane | `t3.medium` (2 vCPU, 4 GiB RAM) |
| Kubernetes worker | `k3s-worker` | Runs application workloads | `t3.medium` (2 vCPU, 4 GiB RAM) |

**Operating system:** Ubuntu Server 24.04 LTS (64-bit x86)

**Storage:** 30 GiB gp3 EBS root volume per server.

> These are learning-project recommendations, not production sizing guarantees. EC2 instance availability and pricing vary by Region. Check the current price before launching. You can use smaller instances for a low-cost test, but Jenkins builds may run slowly or run out of memory.

## Phase 1 outcome

At the end of this phase, you will have:

- Three newly created EC2 instances.
- One SSH key pair that can connect to all three instances.
- A security group with restricted SSH access and required private cluster communication.
- Ubuntu 24.04 installed and updated on each server.
- Hostnames configured and verified.
- Private IP addresses recorded for the next phase.

**Do not install Jenkins, Docker, K3s, Kubernetes, Prometheus, or Grafana in Phase 1.** Those belong to later phases.

---

# Part A — Prepare AWS

## Step 1. Sign in to AWS

1. Open the AWS Management Console: https://console.aws.amazon.com/
2. Sign in to your AWS account.
3. Open the **EC2** service.
4. Select the AWS Region you intend to use from the Region selector in the top-right corner.
5. Keep all three servers in this same Region.

Record the Region. You will need it when working with the instances later.

## Step 2. Check the VPC and subnet

1. In the EC2 console, open **Network & Security → VPCs**, or open the VPC service.
2. Identify the VPC in which you will create the project servers.
3. Open **Subnets** and choose one subnet in that VPC.
4. Use the same VPC and preferably the same subnet for all three instances.
5. For this beginner setup, choose a subnet that has internet access and can assign public IPv4 addresses.

The instances need internet access to download operating-system updates and, in later phases, software and container images.

**Important:** A public IPv4 address alone does not guarantee internet connectivity. The subnet route table, internet gateway, network ACLs, and security group must also permit the required traffic.

If you already have a suitable VPC and subnet, reuse them. Do not create a new VPC unnecessarily.

## Step 3. Create one EC2 key pair

1. In EC2, open **Network & Security → Key Pairs**.
2. Select **Create key pair**.
3. Enter the name:

   `devops-project-key`

4. Key pair type: **RSA**.
5. Private key file format: **.pem**.
6. Select **Create key pair**.
7. Save the downloaded `.pem` file in a safe folder on your computer.

Example Windows location:

`C:\Users\<YOUR_WINDOWS_USERNAME>\.ssh\devops-project-key.pem`

Do not upload this private key to GitHub, share it, or place it inside your application project.

You can use this same key pair for all three EC2 instances.

## Step 4. Create one security group

1. In EC2, open **Network & Security → Security Groups**.
2. Select **Create security group**.
3. Security group name:

   `devops-project-sg`

4. Description:

   `Security group for Jenkins and K3s learning project`

5. Select the VPC chosen in Step 2.

### Configure inbound rules

Add these rules:

| Type | Protocol / port | Source | Purpose |
|---|---|---|---|
| SSH | TCP 22 | My IP | SSH access from your computer |
| Custom TCP | TCP 6443 | This security group | K3s API communication between project servers |
| Custom UDP | UDP 8472 | This security group | K3s Flannel VXLAN node-to-node traffic |

For the SSH rule, choose **My IP**. Do not use `0.0.0.0/0` for SSH.

For the 6443 and 8472 rules, select the security group itself as the source. This allows instances associated with this security group to communicate with one another on those ports.

### Jenkins web access

Do not open port 8080 yet. Jenkins is not being installed in Phase 1.

In a later phase, add TCP 8080 with your IP as the source when Jenkins is installed. Do not expose the Jenkins dashboard to the whole internet.

### Outbound rules

For this learning setup, retain the default outbound rule allowing all traffic. This permits operating-system updates and downloads.

6. Select **Create security group**.

**Security note:** Do not add broad inbound rules such as All traffic from `0.0.0.0/0`. Do not expose the K3s API or Flannel port to the public internet.

---

# Part B — Launch the three EC2 instances

Launch each server separately. Use the same Region, VPC, subnet, key pair, and security group.

## Step 5. Launch the Jenkins server

1. In EC2, select **Instances → Launch instances**.
2. Name:

   `jenkins-server`

3. Under **Application and OS Images (AMI)**:
   - Select **Ubuntu**.
   - Choose **Ubuntu Server 24.04 LTS**.
   - Choose the 64-bit x86 architecture.

4. Under **Instance type**, choose:

   `t3.large`

5. Under **Key pair**, select:

   `devops-project-key`

6. Under **Network settings**, select **Edit**:
   - VPC: the VPC selected in Step 2.
   - Subnet: the selected subnet.
   - Auto-assign public IP: **Enable**, if you are using direct SSH from your computer.
   - Firewall: **Select existing security group**.
   - Select `devops-project-sg`.

7. Under **Configure storage**:
   - Root volume: 30 GiB.
   - Volume type: General Purpose SSD (`gp3`).
   - Keep the root volume encrypted if the option is available.

8. Review the settings.
9. Select **Launch instance**.

Wait until the instance state is **Running** and the status checks pass.

## Step 6. Launch the K3s server

Repeat Step 5 with these changes:

- Name: `k3s-server`
- Instance type: `t3.medium`

Keep the following unchanged:

- Ubuntu Server 24.04 LTS, 64-bit x86.
- Key pair: `devops-project-key`.
- Same VPC and subnet.
- Same security group: `devops-project-sg`.
- Root volume: 30 GiB gp3.

Select **Launch instance** and wait for the instance to become healthy.

## Step 7. Launch the K3s worker

Repeat Step 5 with these changes:

- Name: `k3s-worker`
- Instance type: `t3.medium`

Keep the same operating system, key pair, VPC, subnet, security group, and storage configuration.

Select **Launch instance** and wait for the instance to become healthy.

## Step 8. Verify all three instances

Open **EC2 → Instances**.

Confirm that you can see:

| Name | State | Status checks |
|---|---|---|
| jenkins-server | Running | 2/2 checks passed |
| k3s-server | Running | 2/2 checks passed |
| k3s-worker | Running | 2/2 checks passed |

If an instance is still initializing, wait. Do not continue until its status checks pass.

## Step 9. Record the IP addresses

For each instance, record:

- Instance ID
- Public IPv4 address
- Private IPv4 address
- Availability Zone

Use the private IP addresses for server-to-server communication in later phases.

Create a record like this:

| Server | Public IPv4 | Private IPv4 |
|---|---|---|
| jenkins-server | `<JENKINS_PUBLIC_IP>` | `<JENKINS_PRIVATE_IP>` |
| k3s-server | `<K3S_SERVER_PUBLIC_IP>` | `<K3S_SERVER_PRIVATE_IP>` |
| k3s-worker | `<K3S_WORKER_PUBLIC_IP>` | `<K3S_WORKER_PRIVATE_IP>` |

Do not publish your public IPs or private infrastructure details unnecessarily.

---

# Part C — Connect from Windows

The following commands assume you are using Windows PowerShell and saved the key in your `.ssh` folder.

## Step 10. Open PowerShell

Open **Windows PowerShell**.

Move to your SSH key folder:

```powershell
cd $HOME\.ssh
```

If your key is stored elsewhere, move to that folder instead.

## Step 11. Set private-key permissions

Run:

```powershell
icacls .\devops-project-key.pem /inheritance:r
icacls .\devops-project-key.pem /grant:r "$($env:USERNAME):(R)"
```

These commands restrict access to the private key for your Windows user.

## Step 12. Connect to the Jenkins server

Replace the placeholder with the Jenkins server's public IPv4 address:

```powershell
ssh -i .\devops-project-key.pem ubuntu@<JENKINS_PUBLIC_IP>
```

At the first connection, SSH may ask whether you trust the host. Verify that the IP address is correct, then enter:

```text
yes
```

You should reach the Ubuntu terminal.

## Step 13. Verify the Jenkins server

Run:

```bash
whoami
hostname
lsb_release -a
ip -4 addr
free -h
df -h /
```

Expected checks:

- `whoami` displays `ubuntu`.
- The operating system reports Ubuntu 24.04 LTS.
- The root filesystem has approximately 30 GiB allocated, with some space used by the OS.
- Memory is visible and available.

Exit:

```bash
exit
```

## Step 14. Connect to the K3s server

```powershell
ssh -i .\devops-project-key.pem ubuntu@<K3S_SERVER_PUBLIC_IP>
```

Run:

```bash
whoami
hostname
lsb_release -a
ip -4 addr
free -h
df -h /
```

Exit:

```bash
exit
```

## Step 15. Connect to the K3s worker

```powershell
ssh -i .\devops-project-key.pem ubuntu@<K3S_WORKER_PUBLIC_IP>
```

Run:

```bash
whoami
hostname
lsb_release -a
ip -4 addr
free -h
df -h /
```

Exit:

```bash
exit
```

If SSH fails, do not change several settings randomly. Use the troubleshooting section at the end of this document.

---

# Part D — Configure the Ubuntu servers

Perform the following steps on **each of the three servers**.

## Step 16. Connect to one server

For example, connect to the Jenkins server:

```powershell
ssh -i .\devops-project-key.pem ubuntu@<JENKINS_PUBLIC_IP>
```

Repeat the same configuration on the K3s server and worker.

## Step 17. Update Ubuntu

Run:

```bash
sudo apt update
sudo apt upgrade -y
```

Wait for the commands to finish.

If Ubuntu asks a question during an upgrade, read the prompt before choosing an option. Do not interrupt an active package upgrade.

## Step 18. Install basic utilities

Run:

```bash
sudo apt install -y curl wget git vim nano unzip ca-certificates gnupg lsb-release
```

These are basic administration utilities. This step does not install Jenkins, Docker, or K3s.

## Step 19. Set the correct hostname

Run the matching command on each server.

**On the Jenkins server:**

```bash
sudo hostnamectl set-hostname jenkins-server
```

**On the K3s server:**

```bash
sudo hostnamectl set-hostname k3s-server
```

**On the K3s worker:**

```bash
sudo hostnamectl set-hostname k3s-worker
```

Do not run all three hostname commands on the same machine. Each command must be run only on its corresponding server.

## Step 20. Verify the hostname

Run:

```bash
hostname
hostnamectl
```

Expected hostname:

| Server | Expected hostname |
|---|---|
| Jenkins server | `jenkins-server` |
| K3s server | `k3s-server` |
| K3s worker | `k3s-worker` |

## Step 21. Check time synchronization

Run:

```bash
timedatectl
```

Check that the system clock is synchronized. If time synchronization is not active, run:

```bash
sudo timedatectl set-ntp true
```

Then check again:

```bash
timedatectl
```

## Step 22. Check disk and memory

Run on every server:

```bash
free -h
df -h
lsblk
```

Confirm that:
- Memory is detected.
- The root filesystem is mounted.
- The EBS root disk is visible.
- There is sufficient free disk space.

## Step 23. Reboot each server

After the Ubuntu updates and hostname changes, reboot each server:

```bash
sudo reboot
```

The SSH connection will close. Wait for the instance to return to **Running** and pass its status checks.

Reconnect using its public IP:

```powershell
ssh -i .\devops-project-key.pem ubuntu@<SERVER_PUBLIC_IP>
```

Check the hostname:

```bash
hostname
```

Repeat for all three servers.

---

# Part E — Final Phase 1 verification

## Step 24. Verify server-to-server private connectivity

First, note the private IPv4 addresses from Step 9.

From the Jenkins server, test whether the K3s server's private IP is reachable:

```bash
ping -c 4 <K3S_SERVER_PRIVATE_IP>
```

Test the worker:

```bash
ping -c 4 <K3S_WORKER_PRIVATE_IP>
```

You can also test from the K3s server to the worker:

```bash
ping -c 4 <K3S_WORKER_PRIVATE_IP>
```

A failed ping does not automatically mean the servers cannot communicate: ICMP may be blocked by network rules. Do not open all traffic to the internet to fix a ping failure. Verify the VPC, subnet, route table, network ACL, and security-group rules.

## Step 25. Confirm the security group

Return to the AWS EC2 console.

1. Select each instance.
2. Open the **Security** tab.
3. Confirm all three use `devops-project-sg`.
4. Confirm SSH TCP 22 is restricted to your IP.
5. Confirm TCP 6443 and UDP 8472 allow traffic from the same security group.
6. Confirm no unnecessary public inbound rules were added.

## Step 26. Complete the final checklist

Use this checklist before moving to Phase 2.

- [ ] Three new EC2 instances are created.
- [ ] All three instances are in the same AWS Region.
- [ ] All three instances are in the same VPC.
- [ ] All three instances are in the selected subnet.
- [ ] All three instances use Ubuntu Server 24.04 LTS.
- [ ] All three instances use the `devops-project-key` key pair.
- [ ] All three instances use `devops-project-sg`.
- [ ] All three instances show Running and passed status checks.
- [ ] SSH access works for all three servers.
- [ ] Jenkins hostname is `jenkins-server`.
- [ ] K3s server hostname is `k3s-server`.
- [ ] K3s worker hostname is `k3s-worker`.
- [ ] Ubuntu packages are updated on all three servers.
- [ ] Root disk and memory checks completed on all three servers.
- [ ] Private IP addresses are recorded.
- [ ] The private key is stored securely and is not in GitHub.

---

# Troubleshooting

## Problem 1 — SSH connection timed out

Check:

1. The instance is Running and its status checks passed.
2. You are using the correct public IPv4 address.
3. The subnet has a route to an internet gateway.
4. The instance has a public IPv4 address.
5. The security group allows TCP 22 from your current public IP.
6. Your current public IP has not changed since you created the SSH rule.

If your IP changed, edit the SSH inbound rule and select **My IP** again.

## Problem 2 — Permission denied (publickey)

Check:

1. You selected `devops-project-key` when launching the instance.
2. You are using the correct `.pem` file.
3. The SSH username for the Ubuntu AMI is `ubuntu`.
4. The key file permissions were restricted as shown in Step 11.

Use this command format:

```powershell
ssh -i .\devops-project-key.pem ubuntu@<PUBLIC_IP>
```

Do not use the EC2 instance ID in place of the IP address.

## Problem 3 — Instance status checks failed

1. Wait a few minutes and refresh the EC2 console.
2. Check the instance state and system status checks.
3. Review the EC2 system log or screenshot if the checks continue to fail.
4. Do not repeatedly reboot an instance without identifying the issue.

## Problem 4 — Cannot install Ubuntu updates

Check outbound connectivity, DNS resolution, subnet routing, and network ACLs.

Run:

```bash
getent hosts archive.ubuntu.com
```

Then:

```bash
sudo apt update
```

If DNS lookup fails, investigate the VPC DNS settings and network configuration.

## Problem 5 — Disk space is low

Run:

```bash
df -h
sudo du -sh /var/cache/apt
```

Do not delete system directories or files manually. First identify what is consuming the space.

---

# Phase 1 completion

Your three-server infrastructure is now prepared for the next phase.

| Phase | Work |
|---|---|
| Phase 1 — Current document | Create three EC2 instances and prepare Ubuntu |
| Phase 2 — Next | Install and configure K3s server and worker |
| Phase 3 — Later | Configure Jenkins CI/CD and deploy an application to K3s |
| Monitoring — Later | Add Prometheus, Grafana, and related monitoring components |

**Stop here.** Do not install Kubernetes, Jenkins, Docker, or monitoring tools until you begin the relevant phase.

## Important architecture note

This project uses one K3s server and one K3s worker. It is a learning setup, not a highly available Kubernetes control plane. If the K3s server becomes unavailable, the cluster control plane becomes unavailable. A production HA design requires a different architecture and additional planning.
