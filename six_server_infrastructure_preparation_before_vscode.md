# Six-Server DevOps Infrastructure: Creation and Pre-VS-Code Setup

**Platform:** AWS EC2 | **OS:** Ubuntu Server 24.04 LTS | **Scope:** Create six servers and install/prepare their base software before application development in VS Code.

## 1. Target infrastructure

| Hostname | Role | Starting lab size | Root EBS disk |
|---|---|---:|---:|
| k8s-master-1 | Kubernetes control plane + etcd | 2 vCPU / 4 GiB | 30 GiB gp3 |
| k8s-master-2 | Kubernetes control plane + etcd | 2 vCPU / 4 GiB | 30 GiB gp3 |
| k8s-master-3 | Kubernetes control plane + etcd | 2 vCPU / 4 GiB | 30 GiB gp3 |
| k8s-worker-1 | Kubernetes worker | 2 vCPU / 4 GiB | 40 GiB gp3 |
| k8s-worker-2 | Kubernetes worker | 2 vCPU / 4 GiB | 40 GiB gp3 |
| jenkins-server | Jenkins CI/CD | 2 vCPU / 4 GiB | 40 GiB gp3 |

These are lab starting sizes, not production guarantees. Jenkins builds and monitoring may need more resources. Check regional instance availability and pricing.

```mermaid
flowchart TB
  ADMIN["Admin laptop"] -->|"SSH via trusted path"| AWS
  subgraph AWS["AWS Region / VPC 10.0.0.0/16"]
    subgraph AZA["Availability Zone A"]
      M1["k8s-master-1"]
      M3["k8s-master-3"]
      W1["k8s-worker-1"]
    end
    subgraph AZB["Availability Zone B"]
      M2["k8s-master-2"]
      W2["k8s-worker-2"]
      J["jenkins-server"]
    end
  end
```

This phase creates and prepares the six VMs only. Kubernetes cluster initialization, load balancers, Jenkins pipelines, monitoring, and application code are later phases. For stronger production HA, distribute nodes across three Availability Zones where available, provide spare worker capacity, and test storage, backups, and failure recovery.

## 2. Before starting

You need an AWS account with permission to create VPC, subnet, route table, Internet Gateway, security group, key pair, EC2, and EBS resources; a laptop with PowerShell/Terminal; and a trusted public IP for administration.

**Cost warning:** EC2, EBS, public IPv4 addresses, NAT Gateways, load balancers, snapshots, and data transfer can incur charges. Create an AWS Budget alert first. A budget alert is not a spending cap. Stopping EC2 does not delete EBS volumes. Terminate resources and remove unused volumes, addresses, gateways, and load balancers when finished.

Never expose SSH, etcd, kubelet, Jenkins administration, or Kubernetes management ports to the whole internet. Never commit private keys, tokens, passwords, or kubeconfig files to GitHub.

## Part A — AWS account and Region

### Step 1. Sign in and secure the account
1. Open https://console.aws.amazon.com/.
2. Sign in and enable MFA for the root user.
3. Avoid using root for routine work; use an appropriately permissioned IAM Identity Center identity or IAM role/user.
4. Confirm permissions for the resources in this guide.

### Step 2. Select an AWS Region
1. Use the Region selector in the console.
2. Select a Region close to your users and with suitable EC2 capacity. Example: Mumbai is `ap-south-1`.
3. Keep all six instances and networking resources in that Region.
4. Record the exact Region you selected. Do not blindly copy the example.

### Step 3. Create a cost budget
1. Open Billing and Cost Management → Budgets.
2. Create a monthly cost budget based on your limit.
3. Add alerts at useful thresholds, such as 50%, 80%, and 100%.
4. Estimate costs at https://calculator.aws/.

## Part B — VPC and subnet networking

### Step 4. Create the VPC
1. Open VPC → Your VPCs → Create VPC → VPC only.
2. Name: `devops-ha-vpc`.
3. IPv4 CIDR: `10.0.0.0/16`.
4. IPv6: none for this lab; tenancy: Default.
5. Create the VPC.
6. Confirm DNS resolution and DNS hostnames are enabled.

### Step 5. Create four subnets
Create these in the VPC, selecting two different Availability Zones:

| Name | CIDR | Type | AZ |
|---|---|---|---|
| public-a | 10.0.1.0/24 | Public | AZ-A |
| public-b | 10.0.2.0/24 | Public | AZ-B |
| private-a | 10.0.11.0/24 | Private | AZ-A |
| private-b | 10.0.12.0/24 | Private | AZ-B |

Use AZs actually available in your account. AZ letter suffixes do not necessarily identify the same physical zone across accounts. Do not enable auto-assign public IPv4 on private subnets.

### Step 6. Create and attach an Internet Gateway
1. VPC → Internet Gateways → Create internet gateway.
2. Name it `devops-ha-igw`.
3. Create it, then Actions → Attach to a VPC.
4. Select `devops-ha-vpc`.

### Step 7. Create the public route table
1. VPC → Route Tables → Create route table.
2. Name: `devops-ha-public-rt`; VPC: `devops-ha-vpc`.
3. In Routes, add `0.0.0.0/0` with target `devops-ha-igw`. The local VPC route is created automatically.
4. In Subnet associations, associate `public-a` and `public-b`.

### Step 8. Choose private-server outbound connectivity
Private servers need outbound access for OS updates and package downloads. Choose before launching:

- **NAT Gateway:** Create it in a public subnet, associate an Elastic IP, and route private subnet default traffic through it. This is a conventional private-subnet design but incurs ongoing charges.
- **Temporary low-cost lab option:** Place instances in public subnets with public IPv4 addresses, restrict SSH to your own `/32` address, and do not expose cluster or Jenkins management ports. This is less isolated and is not the production recommendation.
- **VPC endpoints:** Useful for supported AWS services, but do not automatically provide general internet access to Ubuntu package repositories.

Do not place instances in isolated private subnets without an egress path; `apt update` and downloads will fail.

## Part C — SSH and security groups

### Step 9. Create the EC2 key pair
1. EC2 → Network & Security → Key Pairs → Create key pair.
2. Name: `devops-ha-key`; type: RSA; format: `.pem`.
3. Download and securely store it. AWS does not provide another download of the same private key.
4. On macOS/Linux: `chmod 400 ~/.ssh/devops-ha-key.pem`.
5. On Windows, store under your user `.ssh` folder and restrict file permissions if OpenSSH warns that permissions are too open.

### Step 10. Record your trusted public IP
Find the public IPv4 address of the network from which you will administer the lab. Record it as `YOUR_PUBLIC_IP/32`. If your ISP changes your address, update the SSH security-group rule.

### Step 11. Create the admin security group
1. EC2 → Security Groups → Create security group.
2. Name: `sg-devops-admin`; VPC: `devops-ha-vpc`.
3. Inbound: SSH TCP 22 from `YOUR_PUBLIC_IP/32` only.
4. Create the group. Do not use `0.0.0.0/0` for SSH.

### Step 12. Create the Kubernetes-node security group
Create `sg-k8s-nodes` in `devops-ha-vpc`. Plan the following rules, using security-group references and restricted sources wherever possible:

| Protocol/port | Source | Purpose |
|---|---|---|
| TCP 22 | Admin security group / trusted access path | SSH |
| TCP 6443 | Kubernetes nodes and approved API clients | Kubernetes API |
| TCP 2379–2380 | Control-plane nodes only | etcd |
| TCP 10250 | Approved cluster nodes | Kubelet API |
| TCP 10257, 10259 | Control-plane nodes as required | Controller manager / scheduler |
| CNI-specific ports | Kubernetes nodes | Pod networking |

Do not expose etcd or kubelet to public networks. Add exact CNI and load-balancer rules in the relevant later phase; requirements depend on the chosen CNI and design.

### Step 13. Create the Jenkins security group
Create `sg-jenkins` in `devops-ha-vpc`:
- TCP 22 from the admin security group or trusted administration path.
- TCP 8080 from your trusted admin IP or VPN CIDR only, if direct web access is temporarily required.
- Do not expose Jenkins 8080 to the whole internet. Later, configure HTTPS behind a reverse proxy/load balancer.

## Part D — Launch six EC2 instances

### Step 14. Plan subnet placement
Example placement across two AZs:

| Server | Subnet |
|---|---|
| k8s-master-1 | private-a |
| k8s-master-2 | private-b |
| k8s-master-3 | private-a |
| k8s-worker-1 | private-b |
| k8s-worker-2 | private-a |
| jenkins-server | private-b |

For stronger production resilience, distribute three control-plane nodes across three AZs where possible. Two AZs mean two nodes share one AZ. If using the temporary public-subnet option, select public subnets and keep SSH restricted.

### Step 15. Launch `k8s-master-1`
1. EC2 → Instances → Launch instances.
2. Name: `k8s-master-1`.
3. AMI: Ubuntu Server 24.04 LTS, 64-bit x86.
4. Instance type: current-generation general-purpose, at least 2 vCPU and 4 GiB RAM for the lab.
5. Key pair: `devops-ha-key`.
6. Network: `devops-ha-vpc`; subnet: `private-a` (or public subnet for temporary lab).
7. Private subnet: disable auto-assign public IP.
8. Security groups: `sg-k8s-nodes` and the approved admin access path.
9. Root storage: 30 GiB gp3.
10. Launch.

### Step 16. Launch the remaining five instances
Repeat the launch process:

| Instance | Subnet | Root disk | Security group |
|---|---|---:|---|
| k8s-master-2 | private-b | 30 GiB | sg-k8s-nodes + admin path |
| k8s-master-3 | private-a | 30 GiB | sg-k8s-nodes + admin path |
| k8s-worker-1 | private-b | 40 GiB | sg-k8s-nodes + admin path |
| k8s-worker-2 | private-a | 40 GiB | sg-k8s-nodes + admin path |
| jenkins-server | private-b | 40 GiB | sg-jenkins + admin path |

Use Ubuntu 24.04 LTS, the same key pair, and suitable instance sizes for all. Jenkins builds may need more than 4 GiB RAM.

### Step 17. Verify instances and record inventory
In EC2 → Instances, confirm all six are Running and status checks pass. Verify AMI, VPC, subnet, AZ, security groups, key pair, and EBS size.

| Hostname | Private IP | Public IP (if any) | AZ | Instance type |
|---|---|---|---|---|
| k8s-master-1 | | | | |
| k8s-master-2 | | | | |
| k8s-master-3 | | | | |
| k8s-worker-1 | | | | |
| k8s-worker-2 | | | | |
| jenkins-server | | | | |

Keep private IPs stable. Use private DNS or a deliberate address plan for long-lived environments.

## Part E — Connect and prepare Ubuntu

### Step 18. Connect from Windows PowerShell
If the instance has a reachable public IP:

```powershell
cd $HOME\.ssh
ssh -i .\devops-ha-key.pem ubuntu@<PUBLIC_IP>
```

On macOS/Linux:

```bash
ssh -i ~/.ssh/devops-ha-key.pem ubuntu@<PUBLIC_IP>
```

The standard Ubuntu AMI username is `ubuntu`. For private-only servers, use AWS Systems Manager Session Manager, VPN, or a controlled bastion; do not try to SSH directly from the public internet.

### Step 19. Set hostnames
Run only the matching command on the server you are connected to:

```bash
sudo hostnamectl set-hostname k8s-master-1
```

Other hostnames:

```bash
sudo hostnamectl set-hostname k8s-master-2
sudo hostnamectl set-hostname k8s-master-3
sudo hostnamectl set-hostname k8s-worker-1
sudo hostnamectl set-hostname k8s-worker-2
sudo hostnamectl set-hostname jenkins-server
```

Verify with `hostnamectl` and `hostname`.

### Step 20. Update Ubuntu and install base utilities
Run on all six servers:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y ca-certificates curl wget gnupg lsb-release \
  apt-transport-https software-properties-common git vim nano unzip \
  jq net-tools dnsutils iproute2 iputils-ping netcat-openbsd chrony
```

Verify:

```bash
git --version
curl --version
jq --version
```

If package downloads fail, check outbound routing/NAT, DNS, security groups, and network ACLs.

### Step 21. Configure time synchronization
Run on all six:

```bash
sudo timedatectl set-timezone Asia/Kolkata
sudo systemctl enable --now chrony
timedatectl
chronyc tracking
```

### Step 22. Configure private hostname resolution
Collect actual private IPs. On all six servers, edit:

```bash
sudo nano /etc/hosts
```

Add entries using your actual IPs, for example:

```text
10.0.11.10 k8s-master-1
10.0.12.10 k8s-master-2
10.0.11.11 k8s-master-3
10.0.12.11 k8s-worker-1
10.0.11.12 k8s-worker-2
10.0.12.12 jenkins-server
```

Save, then test:

```bash
getent hosts k8s-master-1
getent hosts jenkins-server
```

For a long-lived environment, prefer private DNS over manually maintaining `/etc/hosts`.

### Step 23. Test private connectivity
From a Kubernetes node:

```bash
getent hosts k8s-master-2
getent hosts k8s-worker-1
nc -zv k8s-master-2 22
```

A failed ping does not necessarily indicate a network failure; ICMP may be blocked. Do not open extra ports just to make ping work.

### Step 24. Load Kubernetes kernel modules
Run on the five Kubernetes nodes only:

```bash
sudo modprobe overlay
sudo modprobe br_netfilter
cat <<'EOF' | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
lsmod | grep -E 'overlay|br_netfilter'
```

### Step 25. Apply Kubernetes network parameters
Run on the five Kubernetes nodes only:

```bash
cat <<'EOF' | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF
sudo sysctl --system
sysctl net.ipv4.ip_forward
```

Expected IPv4 forwarding value: `net.ipv4.ip_forward = 1`.

### Step 26. Check swap
On the five Kubernetes nodes:

```bash
swapon --show
free -h
```

For the standard kubeadm setup, disable swap unless you deliberately configure and validate a supported swap design:

```bash
sudo swapoff -a
```

Inspect `/etc/fstab` and comment out only the relevant swap entry if one exists. Do not delete unrelated filesystem entries. Verify with `swapon --show`.

### Step 27. Verify operating-system resources
Run on all six:

```bash
hostname
lsb_release -a
uname -r
nproc
free -h
df -h
ip -br addr
timedatectl
```

Check hostname, Ubuntu release, CPU, RAM, disk, private IP, and time.

## Part F — Install prerequisite software before application coding

### Step 28. Install containerd on five Kubernetes nodes
This installs the container runtime only; it does not create a Kubernetes cluster.

```bash
sudo apt update
sudo apt install -y containerd
sudo systemctl enable --now containerd
containerd --version
sudo systemctl status containerd --no-pager
```

Use a supported, deliberately selected containerd version. If the Ubuntu package does not meet the version requirement for your chosen Kubernetes release, follow the official containerd installation instructions rather than mixing repositories casually.

### Step 29. Configure containerd
Run on the five Kubernetes nodes:

```bash
sudo mkdir -p /etc/containerd
sudo containerd config default | sudo tee /etc/containerd/config.toml >/dev/null
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
grep -n 'SystemdCgroup' /etc/containerd/config.toml
sudo systemctl restart containerd
sudo systemctl enable containerd
sudo systemctl status containerd --no-pager
```

Confirm that the CRI plugin is not disabled:

```bash
grep -n 'disabled_plugins' /etc/containerd/config.toml
```

If `cri` is explicitly disabled, remove it from the disabled list and restart containerd. Do not replace the configuration with an unreviewed snippet.

### Step 30. Install Java on Jenkins server
Check the current Jenkins LTS Java requirements. Java 21 is supported by many current Jenkins LTS releases; verify the exact release requirement before installing.

```bash
sudo apt update
sudo apt install -y fontconfig openjdk-21-jre
java -version
```

Keep Jenkins on the dedicated `jenkins-server`, not on a Kubernetes control-plane node.

### Step 31. Optional: install Docker Engine on Jenkins
If using Docker Engine as the image builder, follow the official Ubuntu installation instructions:

https://docs.docker.com/engine/install/ubuntu/

Verify:

```bash
sudo systemctl status docker --no-pager
sudo docker version
```

Security note: membership in the `docker` group is effectively root-level access. Do not add Jenkins or users to this group without evaluating the risk. Consider isolated builders such as rootless BuildKit or Buildah for a hardened design.

### Step 32. Optional: install AWS CLI
Install on the administration workstation or Jenkins server only if required, using the official guide:

https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

Verify:

```bash
aws --version
```

Prefer IAM roles or short-lived credentials. Do not hard-code long-lived AWS access keys in scripts or source control.

### Step 33. Defer Kubernetes package installation to the next phase
Do not run `kubeadm init` yet. In the next phase:
1. Select and pin a supported Kubernetes minor version.
2. Configure the official Kubernetes package repository for that version.
3. Install `kubelet`, `kubeadm`, and `kubectl` on the five Kubernetes nodes.
4. Configure and test the API endpoint load balancer.
5. Initialize the first control plane, join the other control planes and workers, and install the chosen CNI.

Official guide: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/

## Pre-VS-Code completion checklist

### AWS
- [ ] Region selected and recorded; budget alert configured.
- [ ] VPC and four subnets created.
- [ ] Internet Gateway and public route table configured.
- [ ] Private outbound path selected and tested.
- [ ] SSH key pair secured.
- [ ] SSH restricted to trusted source.
- [ ] Kubernetes and Jenkins security groups created.
- [ ] Six EC2 instances running and status checks passing.
- [ ] Private IPs and AZs recorded.

### Ubuntu preparation
- [ ] Correct hostname on all six.
- [ ] Ubuntu 24.04 verified.
- [ ] Base packages installed.
- [ ] Timezone and chrony configured.
- [ ] Private name resolution tested.
- [ ] Required connectivity tested.
- [ ] Kernel modules and sysctl set on five Kubernetes nodes.
- [ ] Swap checked on five Kubernetes nodes.
- [ ] CPU, RAM, disk, and IP verified.

### Software prerequisites
- [ ] containerd installed and running on five Kubernetes nodes.
- [ ] containerd systemd cgroup setting verified.
- [ ] Java installed on Jenkins server.
- [ ] Docker Engine installed only if selected, with its security implications understood.
- [ ] AWS CLI installed only if needed.
- [ ] Kubernetes version/repository plan documented.

## Troubleshooting quick reference

| Symptom | First checks |
|---|---|
| SSH timeout | Public IP or SSM/VPN route, route table, TCP 22 security-group rule, network ACL |
| SSH permission denied | `ubuntu` username, correct key pair, local key permissions |
| `apt update` fails | NAT/public route, DNS, outbound HTTPS, network ACL |
| Hostname fails to resolve | Actual private IP, `/etc/hosts` or private DNS |
| TCP connectivity fails | Routes, security groups, network ACLs, destination service listening |
| containerd fails | `sudo journalctl -u containerd -n 100 --no-pager`; inspect config |
| Kernel module fails | Check Ubuntu kernel/module availability |

Useful diagnostics:

```bash
ip route
ip -br addr
sudo ss -lntup
sudo systemctl status containerd --no-pager
sudo journalctl -u containerd -n 100 --no-pager
sudo systemctl status chrony --no-pager
chronyc tracking
```

## Official documentation

- AWS VPC: https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html
- AWS subnets: https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html
- AWS Internet Gateway: https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html
- AWS NAT Gateway: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html
- EC2 launch: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/LaunchingAndUsingInstances.html
- EC2 key pairs: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html
- Security groups: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html
- Ubuntu Server: https://ubuntu.com/server/docs
- containerd: https://containerd.io/docs/
- Kubernetes kubeadm: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/
- Jenkins Linux installation: https://www.jenkins.io/doc/book/installing/linux/
- Docker Engine: https://docs.docker.com/engine/install/ubuntu/

**Next phase:** Kubernetes package installation, API load balancer configuration, kubeadm initialization, control-plane joining, worker joining, and CNI installation. Stop here before creating the application in VS Code.
