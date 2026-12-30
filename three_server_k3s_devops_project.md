# Three-Server DevOps Project on AWS EC2 (K3s + Jenkins)

**Platform:** AWS EC2  
**Operating system:** Ubuntu Server 24.04 LTS  
**Architecture:** 1 Jenkins server + 1 K3s server/control-plane + 1 K3s worker  
**Project flow:** VS Code → GitHub → Jenkins → Docker Hub → K3s → application pods

> **Important:** This is a learning/lab architecture, not a highly available production cluster. The single K3s server is a control-plane single point of failure. A reboot is not a clean reset. These instructions first protect existing data, then reset the operating systems on the three selected EC2 instances before installing the new stack.
>
> No guide can guarantee that AWS, package repositories, DNS, credentials, or network conditions will never cause an error. Follow the verification gates in order. Do not continue past a failed gate; diagnose it first.

---

# 0. Final architecture and server mapping

Use **three of your existing EC2 instances**, if they have sufficient resources. A practical mapping from the previous six-server project is:

| New hostname | Existing instance to reuse | New role | Minimum lab resources |
|---|---|---|---|
| `jenkins-server` | Existing Jenkins EC2 | Jenkins, Java, Docker CLI/Engine, Git | 2 vCPU, 4 GiB RAM, 30 GiB root disk |
| `k3s-master` | Existing `k8s-master-1` EC2 | K3s server/control plane | 2 vCPU, 4 GiB RAM, 30 GiB root disk |
| `k3s-worker-1` | Existing `k8s-worker-1` EC2 | K3s agent/worker | 2 vCPU, 4 GiB RAM, 30 GiB root disk |

You may select different existing instances, but record the selected instance IDs and private IPs. Do not accidentally reset the wrong instance.

## Network design

- Keep all three instances in the same VPC.
- Prefer private IP communication between the three instances.
- The administrator connects using SSH from a trusted public IP, AWS Systems Manager Session Manager, or a controlled VPN/bastion.
- Allow outbound HTTPS (TCP 443) for Ubuntu and software downloads.
- Do not expose Kubernetes API, kubelet, etcd, or Jenkins administration ports to the entire internet.

## Required ports (restrict source to the relevant security group)

| Port | Purpose | Allowed source |
|---|---|---|
| TCP 22 | SSH administration | Your trusted public IP or controlled admin path |
| TCP 6443 | K3s Kubernetes API | Jenkins server and K3s worker security group; admin IP only if needed |
| UDP 8472 | Flannel VXLAN overlay used by default K3s networking | K3s server ↔ K3s worker private network |
| TCP 10250 | Kubelet metrics/API communication used within cluster | K3s server/worker private network as required |
| TCP 8080 | Jenkins web UI (default) | Your trusted admin IP only; preferably access through SSH tunnel |
| TCP 30080 | Example application NodePort (optional) | Your trusted test IP, only if using NodePort for the demo |

Do not open UDP 8472 or TCP 6443 to `0.0.0.0/0`. Do not add rules for ports you are not using. Security-group rules are stateful; do not modify network ACLs unless a demonstrated issue requires it.

---

# Phase 1 — Safely reset and prepare the three existing EC2 servers

**Goal:** Preserve anything important, identify the correct three EC2 instances, reset their operating systems to a clean Ubuntu 24.04 state, configure networking/hostnames, and pass all pre-installation checks.

## 1.1 Before touching the instances: protect your data

1. Sign in to the AWS Console.
2. Select the correct AWS account and region.
3. Open **EC2 → Instances**.
4. Identify the three instances you intend to reuse. Record their:
   - Instance ID
   - Name tag
   - Availability Zone
   - Instance type
   - Private IPv4 address
   - Public IPv4 address (if present)
   - Key pair name
   - VPC and subnet
   - Attached security groups
5. Confirm that the three selected instances are the intended ones. Do not rely only on their Name tags.
6. Copy any important project files, Jenkins configuration, credentials that you are legally entitled to retain, application source, and notes to a safe location. Do not copy private keys or secrets into GitHub.
7. Record any existing Elastic IP associations, DNS records, and attached data volumes. The reset procedure below is for the root operating-system disk; do not delete data volumes.
8. Create an EBS snapshot of each selected instance's root volume before resetting it.

### Find and snapshot each root volume

For each selected instance:

1. Open the instance details → **Storage** tab.
2. Identify the device marked as the root device (commonly `/dev/sda1` or `/dev/xvda`; use the console's actual root-device mapping).
3. Open the corresponding EBS volume.
4. Choose **Actions → Create snapshot**.
5. Give it a clear name, for example `before-k3s-reset-jenkins-YYYYMMDD`.
6. Wait until the snapshot status is **Completed** before proceeding.
7. Repeat for the K3s server and worker root volumes.

**Stop here if you cannot identify the root volume or the snapshot has not completed.** Do not delete or detach an unknown volume.

## 1.2 Decide how to reset the operating system

A normal **Reboot instance** only restarts Ubuntu. It does not remove old kubeadm, containerd, Docker, Jenkins, Kubernetes configuration, CNI files, or previous errors.

For a clean lab, use the EC2 **Replace root volume** operation where it is available and supported for the instance. This keeps the EC2 instance identity while replacing the operating-system disk. Choose a clean Ubuntu Server 24.04 LTS image as the replacement source and confirm the correct architecture (for example, x86_64 for x86 instances or arm64 for Graviton instances).

If the console does not offer a supported root-volume replacement for your instance, the safer fallback is to launch a fresh Ubuntu 24.04 EC2 instance using the recorded network/security settings, verify it, and then retire the old instance only after confirming that no data is needed. Do not attempt an improvised in-place Ubuntu reinstall over the running root filesystem.

### Root-volume replacement procedure

Repeat for each of the three selected instances, one at a time:

1. Confirm the pre-reset root EBS snapshot is **Completed**.
2. Open **EC2 → Instances** and select the intended instance.
3. Choose **Instance state → Stop instance**.
4. Wait until the instance state is **Stopped**.
5. Open the instance actions menu and select the supported **Replace root volume** operation (console wording may vary).
6. Select a clean Ubuntu Server 24.04 LTS AMI as the replacement source. Confirm architecture and region compatibility.
7. Keep the existing instance's network identity/settings where the operation permits. Review the operation summary carefully.
8. Do not select or delete any non-root data volume.
9. Start the replacement operation and wait for it to complete.
10. Start the EC2 instance if it is not automatically started.
11. Wait for both EC2 status checks to pass.
12. Confirm the instance is reachable using the expected key pair and the Ubuntu username `ubuntu`.
13. Record the new private/public IP addresses if they changed.
14. Repeat for the remaining two instances.

**Important:** Root-volume replacement can change host keys and may change IP addresses depending on the instance/network configuration. If SSH reports a host-key mismatch after the reset, verify the instance ID and new host key through a trusted channel before removing the old known-host entry. Never bypass host-key verification blindly.

## 1.3 Create or verify EC2 security groups

Use separate security groups where possible:

- `sg-jenkins-lab`
- `sg-k3s-server-lab`
- `sg-k3s-worker-lab`

Suggested inbound rules:

### Jenkins security group
- SSH TCP 22 from your trusted admin IP/CIDR only.
- Jenkins TCP 8080 from your trusted admin IP/CIDR only, or do not expose it publicly and use an SSH tunnel.
- No Kubernetes ports open to the internet.

### K3s server security group
- SSH TCP 22 from your trusted admin IP/CIDR only.
- Kubernetes API TCP 6443 from `sg-jenkins-lab` and `sg-k3s-worker-lab`.
- UDP 8472 from `sg-k3s-worker-lab` and itself (private cluster traffic).
- TCP 10250 only from the cluster nodes as required.

### K3s worker security group
- SSH TCP 22 from your trusted admin IP/CIDR only.
- UDP 8472 to/from `sg-k3s-server-lab` and cluster nodes.
- TCP 10250 only from the K3s server/cluster nodes as required.

For all three groups, retain the default outbound rule only if it matches your organization's policy. The instances need DNS and outbound HTTPS to install packages and pull images. If outbound access is restricted, explicitly allow the necessary destinations through your approved egress path.

## 1.4 Connect from Windows PowerShell

On your Windows laptop, open PowerShell. Change to the directory containing your `.pem` key:

```powershell
cd $HOME\.ssh
```

Connect to each instance using its current public IP or DNS name:

```powershell
ssh -i .\YOUR_KEY.pem ubuntu@JENKINS_PUBLIC_IP
```

```powershell
ssh -i .\YOUR_KEY.pem ubuntu@K3S_MASTER_PUBLIC_IP
```

```powershell
ssh -i .\YOUR_KEY.pem ubuntu@K3S_WORKER_PUBLIC_IP
```

Replace the placeholders with actual values. Do not type the angle brackets. If the instances have no public IP, use Session Manager, VPN, or a controlled bastion instead.

If SSH fails, check the instance state, public/private route, security-group TCP 22 source, correct key pair, username `ubuntu`, and network ACL. Do not open SSH to everyone as a shortcut.

## 1.5 Record the three private IP addresses

From each server, run:

```bash
hostname
hostname -I
ip -br addr
```

Record the **private IPv4** addresses in a private notes file:

| Hostname | Private IP | Public IP (if any) | Instance ID |
|---|---|---|---|
| `jenkins-server` | `JENKINS_PRIVATE_IP` | `JENKINS_PUBLIC_IP` | `i-...` |
| `k3s-master` | `K3S_MASTER_PRIVATE_IP` | `K3S_MASTER_PUBLIC_IP` | `i-...` |
| `k3s-worker-1` | `K3S_WORKER_PRIVATE_IP` | `K3S_WORKER_PUBLIC_IP` | `i-...` |

Use the private IP addresses for communication between EC2 instances. Do not use public IP addresses for node-to-node cluster communication when private networking is available.

## 1.6 Set hostnames

Run the relevant command on each server.

**On the Jenkins server:**

```bash
sudo hostnamectl set-hostname jenkins-server
```

**On the K3s server:**

```bash
sudo hostnamectl set-hostname k3s-master
```

**On the K3s worker:**

```bash
sudo hostnamectl set-hostname k3s-worker-1
```

Apply the hostname to the current shell by reconnecting, or run:

```bash
exec bash
```

Verify:

```bash
hostnamectl
hostname
```

Each machine must show its unique intended hostname.

## 1.7 Configure name resolution on all three servers

On **all three** servers, edit `/etc/hosts`:

```bash
sudo nano /etc/hosts
```

Keep the existing localhost entries. Add these three lines using the real private IP addresses you recorded:

```text
JENKINS_PRIVATE_IP  jenkins-server
K3S_MASTER_PRIVATE_IP  k3s-master
K3S_WORKER_PRIVATE_IP  k3s-worker-1
```

Save in nano: `Ctrl+O`, Enter, `Ctrl+X`.

Verify on all three:

```bash
getent hosts jenkins-server
getent hosts k3s-master
getent hosts k3s-worker-1
```

Each name must resolve to the correct private IP. If it does not, correct `/etc/hosts` before continuing.

## 1.8 Update Ubuntu and install common utilities

Run on **all three servers**:

```bash
sudo apt update
```

Do not continue if this command reports repository, DNS, routing, or signature errors. Check outbound connectivity and system time first.

Then run:

```bash
sudo apt full-upgrade -y
sudo apt install -y curl wget git vim nano unzip jq ca-certificates gnupg lsb-release net-tools chrony
```

Check:

```bash
sudo systemctl enable --now chrony
sudo systemctl status chrony --no-pager
chronyc tracking
```

Check the OS and kernel:

```bash
cat /etc/os-release
uname -r
```

Expected OS: Ubuntu 24.04 LTS (`VERSION_ID="24.04"`). If the machine is not Ubuntu 24.04, stop and correct the image selection.

## 1.9 Set timezone (optional but recommended)

Run on all three servers:

```bash
sudo timedatectl set-timezone Asia/Kolkata
timedatectl
```

Confirm the timezone and synchronized clock.

## 1.10 Verify storage, memory, CPU, network and DNS

Run on each server:

```bash
hostname
lsb_release -a
nproc
free -h
df -h /
ip -br addr
ip route
getent hosts google.com
curl -I --max-time 10 https://www.google.com
```

Expected:
- Correct hostname.
- Ubuntu 24.04.
- At least 2 vCPU and 4 GiB RAM for this lab baseline.
- Sufficient free root-disk space (30 GiB root disk is the starting recommendation).
- A valid default route.
- DNS resolution succeeds.
- HTTPS request returns an HTTP response (a redirect is acceptable).

If DNS fails, inspect `/etc/resolv.conf`, VPC DHCP options, route tables, and outbound security rules. If HTTPS fails, check internet/NAT routing, DNS, outbound TCP 443, and network ACLs.

## 1.11 Test private connectivity between servers

From `jenkins-server`:

```bash
ping -c 3 k3s-master
ping -c 3 k3s-worker-1
```

From `k3s-master`:

```bash
ping -c 3 jenkins-server
ping -c 3 k3s-worker-1
```

From `k3s-worker-1`:

```bash
ping -c 3 jenkins-server
ping -c 3 k3s-master
```

A failed ping alone does not prove TCP connectivity is broken because ICMP may be blocked. Do not open ICMP to the internet just to make ping succeed. Later K3s checks will verify the actual required ports.

## 1.12 Clean-state verification

Because the root volumes were replaced with clean Ubuntu images, old software/configuration should not be present. Run on all three:

```bash
command -v kubeadm || true
command -v kubelet || true
command -v kubectl || true
command -v k3s || true
command -v containerd || true
command -v docker || true
command -v jenkins || true
```

No old Kubernetes/K3s/Jenkins installation should be present on the clean hosts. `containerd` or Docker may exist only if the selected Ubuntu image or a preinstalled image unexpectedly included it; investigate rather than assuming.

Check listening ports:

```bash
sudo ss -lntup
```

There should not be an old Kubernetes API server or Jenkins process listening. If you see unexpected services, inspect them before proceeding.

## 1.13 Phase 1 completion checklist

- [ ] Three correct EC2 instance IDs recorded.
- [ ] Important data backed up.
- [ ] Root EBS snapshot completed for each instance.
- [ ] Three selected instances have clean Ubuntu 24.04 root disks.
- [ ] EC2 status checks pass.
- [ ] SSH works using the correct key and `ubuntu` account.
- [ ] Security groups are restricted; no Kubernetes ports exposed publicly.
- [ ] Hostnames are `jenkins-server`, `k3s-master`, `k3s-worker-1`.
- [ ] `/etc/hosts` resolves all three names to correct private IPs.
- [ ] `apt update` and upgrade complete without errors.
- [ ] Chrony/time synchronization works.
- [ ] CPU, RAM, disk, routes, DNS and HTTPS verified.
- [ ] No old Kubernetes/Jenkins processes or configuration remain.

**Do not start Phase 2 until every applicable item above passes.**

---

# Phase 2 — Install K3s and build the two-node Kubernetes cluster

**Goal:** Install one K3s server and one K3s worker, join the worker securely, and verify Kubernetes networking and scheduling.

## 2.1 Confirm the private IPs and name resolution

On `k3s-master`:

```bash
hostname
hostname -I
getent hosts k3s-worker-1
```

On `k3s-worker-1`:

```bash
hostname
hostname -I
getent hosts k3s-master
```

Confirm the IPs match your private notes. Do not continue if they resolve incorrectly.

## 2.2 Check K3s required network access

K3s server must be reachable by the worker on TCP 6443. K3s default Flannel VXLAN networking uses UDP 8472 between cluster nodes. Ensure security groups permit these flows using private security-group references.

From `k3s-worker-1`, test the API port after the server is installed (not before):

```bash
nc -vz k3s-master 6443
```

If `nc` is missing:

```bash
sudo apt install -y netcat-openbsd
```

## 2.3 Install K3s server on `k3s-master`

Run only on `k3s-master`:

```bash
curl -sfL https://get.k3s.io | sh -
```

This uses the K3s stable channel installer. For a repeatable or production installation, pin and record a specific supported K3s version instead of relying on the moving stable channel. Do not run this command on the worker.

Wait for the service:

```bash
sudo systemctl status k3s --no-pager
```

If it is still starting, inspect logs:

```bash
sudo journalctl -u k3s -n 100 --no-pager
```

Check K3s version:

```bash
sudo k3s --version
```

## 2.4 Configure kubectl for the Ubuntu admin user on the server

Run on `k3s-master`:

```bash
mkdir -p $HOME/.kube
sudo cp /etc/rancher/k3s/k3s.yaml $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
chmod 600 $HOME/.kube/config
```

Verify:

```bash
kubectl get nodes -o wide
kubectl get pods -A
```

At this point, one node (`k3s-master`) should appear. Wait for the system pods to become Running. If a pod is still starting, inspect it:

```bash
kubectl get pods -A -o wide
kubectl describe pod POD_NAME -n NAMESPACE
kubectl logs POD_NAME -n NAMESPACE --all-containers
```

Replace `POD_NAME` and `NAMESPACE` with actual values from `kubectl get pods -A`.

## 2.5 Retrieve the K3s node token

Run on `k3s-master`:

```bash
sudo cat /var/lib/rancher/k3s/server/node-token
```

Copy the full token into a temporary secure location. Treat it as a secret. Do not paste it into GitHub, screenshots, public chats, or a shared document. You will use it on the worker in the next step.

## 2.6 Join `k3s-worker-1` to the cluster

Run on `k3s-worker-1`. Replace the two placeholders with the actual private IP of the K3s server and the token you just retrieved:

```bash
curl -sfL https://get.k3s.io | K3S_URL=https://K3S_MASTER_PRIVATE_IP:6443 K3S_TOKEN='PASTE_NODE_TOKEN_HERE' sh -
```

Important:
- Use the K3s server's **private IP**.
- Keep the token inside single quotes.
- Do not include angle brackets.
- Do not save the token in shell history or a script committed to Git.
- If the token contains a single quote (not expected for a normal K3s token), do not try to work around it by exposing the token; use a secure temporary environment method.

Check the agent service:

```bash
sudo systemctl status k3s-agent --no-pager
sudo journalctl -u k3s-agent -n 100 --no-pager
```

## 2.7 Verify both nodes from `k3s-master`

Run on `k3s-master`:

```bash
kubectl get nodes -o wide
```

Expected: `k3s-master` and `k3s-worker-1` both show `Ready` after the worker finishes joining.

Check system pods:

```bash
kubectl get pods -A -o wide
```

Check K3s services:

```bash
sudo systemctl is-active k3s
```

On the worker:

```bash
sudo systemctl is-active k3s-agent
```

Both should report `active`.

## 2.8 Confirm cluster networking

K3s normally installs Flannel as its default CNI. Do not install another CNI on top of it for this simple project.

Run on `k3s-master`:

```bash
kubectl get pods -n kube-system -o wide
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"  "}{.spec.podCIDR}{"\n"}{end}'
```

Check that system networking pods are healthy. If a node remains `NotReady`, inspect:

```bash
kubectl describe node k3s-worker-1
sudo journalctl -u k3s-agent -n 150 --no-pager
```

Also verify private security-group rules, UDP 8472 between nodes, DNS, time, and that the worker is pointing to the correct server IP.

## 2.9 Create a namespace for the application

On `k3s-master`:

```bash
kubectl create namespace devops-demo
kubectl get namespaces
```

If the namespace already exists, Kubernetes will report that it already exists; verify it with `kubectl get namespace devops-demo` rather than deleting it.

## 2.10 Deploy a small test workload before adding Jenkins

Create a test Deployment:

```bash
kubectl create deployment nginx-test --image=nginx:1.27 --replicas=2 -n devops-demo
```

Wait for rollout:

```bash
kubectl rollout status deployment/nginx-test -n devops-demo --timeout=180s
```

Check pods and node placement:

```bash
kubectl get deployment,pods -n devops-demo -o wide
```

Create a ClusterIP service:

```bash
kubectl expose deployment nginx-test --port=80 --target-port=80 --type=ClusterIP -n devops-demo
```

Verify:

```bash
kubectl get service nginx-test -n devops-demo
kubectl get endpoints nginx-test -n devops-demo
```

Test from a temporary curl pod:

```bash
kubectl run curl-test --image=curlimages/curl:8.10.1 --restart=Never -n devops-demo --command -- sleep 3600
kubectl wait --for=condition=Ready pod/curl-test -n devops-demo --timeout=120s
kubectl exec -n devops-demo curl-test -- curl -I http://nginx-test
```

Expected: an HTTP response from nginx. Clean up the temporary test resources:

```bash
kubectl delete pod curl-test -n devops-demo
kubectl delete deployment nginx-test -n devops-demo
kubectl delete service nginx-test -n devops-demo
```

## 2.11 Optional: allow the K3s server to run workloads

K3s server nodes can normally run workloads unless they are tainted. For this two-node learning cluster, leave the server schedulable unless you have a specific reason to reserve it for control-plane components. The worker will also run workloads. Confirm placement using `kubectl get pods -o wide -n devops-demo` during the test.

## 2.12 Phase 2 completion checklist

- [ ] K3s server service is active.
- [ ] `kubectl` works on `k3s-master`.
- [ ] K3s worker agent service is active.
- [ ] Both nodes show `Ready`.
- [ ] System pods in `kube-system` are healthy.
- [ ] Flannel networking is active; no second CNI installed.
- [ ] `devops-demo` namespace exists.
- [ ] Test Deployment successfully reached Available/Ready.
- [ ] ClusterIP service has endpoints.
- [ ] In-cluster curl test succeeded.
- [ ] Test resources were cleaned up.

**Do not start Phase 3 until both nodes are Ready and the in-cluster service test passes.**

---

# Phase 3 — Install Jenkins, create the application, and build the CI/CD pipeline

**Goal:** Install Jenkins on the first server, create a small application from VS Code, push it to GitHub, build a Docker image, push it to Docker Hub, and deploy it to K3s automatically.

## 3.1 Install Java 21 on `jenkins-server`

Connect to `jenkins-server`. Confirm Ubuntu 24.04 and update package lists:

```bash
cat /etc/os-release
sudo apt update
```

Install Java runtime and required packages:

```bash
sudo apt install -y fontconfig openjdk-21-jre git curl ca-certificates gnupg
java -version
```

Confirm Java 21 is installed before installing Jenkins. If `openjdk-21-jre` is unavailable from configured repositories, stop and check Ubuntu repositories and architecture; do not add random third-party repositories.

## 3.2 Install Jenkins LTS

Use the official Jenkins Debian/Ubuntu repository instructions. The commands below install the Jenkins repository signing key and LTS package repository:

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
sudo chmod 644 /etc/apt/keyrings/jenkins-keyring.asc
sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null <<'EOF'
deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/
EOF
```

Install and start Jenkins:

```bash
sudo apt update
sudo apt install -y jenkins
sudo systemctl enable --now jenkins
sudo systemctl status jenkins --no-pager
```

If Jenkins fails:

```bash
sudo journalctl -u jenkins -n 150 --no-pager
java -version
sudo ss -lntp | grep 8080
```

Do not continue until Jenkins is active.

## 3.3 Open Jenkins securely

Preferred method: use an SSH tunnel from Windows PowerShell:

```powershell
ssh -i $HOME\.ssh\YOUR_KEY.pem -L 8080:127.0.0.1:8080 ubuntu@JENKINS_PUBLIC_IP
```

Keep that window open and browse to `http://localhost:8080`. If the server has no public IP, use your approved VPN, bastion, or Session Manager port-forwarding path. Avoid exposing port 8080 to the entire internet.

Retrieve the initial password on `jenkins-server`:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

1. Paste the password into the Jenkins unlock screen.
2. Choose **Install suggested plugins**.
3. Wait for installation to complete.
4. Create an administrator account with a strong, unique password.
5. Sign in and confirm the dashboard loads.

## 3.4 Install Docker Engine on `jenkins-server`

Docker is used as a straightforward lab image builder. Add Docker's official Ubuntu apt repository:

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

```bash
sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
```

Install and verify:

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo systemctl status docker --no-pager
sudo docker version
```

### Give Jenkins Docker access (lab-only trade-off)

Membership in the Docker group effectively grants root-level control of the host. This is a learning-lab shortcut, not a hardened production design. For this lab only:

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
id jenkins
```

If Jenkins does not pick up the new group, restart Jenkins and verify again. Never solve Docker permission errors with `chmod 666 /var/run/docker.sock`.

## 3.5 Install kubectl on `jenkins-server`

Install `kubectl` using the official Kubernetes binary installation instructions and verify the downloaded checksum. Use a client version compatible with the K3s Kubernetes version. Official instructions: https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/

Verify after installation:

```bash
kubectl version --client
```

On `k3s-master`, record the server version:

```bash
sudo k3s kubectl version
```

## 3.6 Create restricted Jenkins-to-Kubernetes access

Do **not** copy `/etc/rancher/k3s/k3s.yaml` to Jenkins as a permanent credential. It grants cluster-admin access. Create a namespace-scoped ServiceAccount and Role on `k3s-master` instead.

Create the ServiceAccount:

```bash
kubectl create serviceaccount jenkins-deployer -n devops-demo
```

Create the Role:

```bash
cat <<'ROLE_EOF' | kubectl apply -f -
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: jenkins-deployer
  namespace: devops-demo
rules:
- apiGroups: [""]
  resources: ["services", "pods"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
- apiGroups: ["apps"]
  resources: ["deployments", "replicasets"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
ROLE_EOF
```

Bind the Role:

```bash
cat <<'BIND_EOF' | kubectl apply -f -
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: jenkins-deployer
  namespace: devops-demo
subjects:
- kind: ServiceAccount
  name: jenkins-deployer
  namespace: devops-demo
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: jenkins-deployer
BIND_EOF
```

Check permissions:

```bash
kubectl auth can-i create deployments --as=system:serviceaccount:devops-demo:jenkins-deployer -n devops-demo
kubectl auth can-i patch deployments --as=system:serviceaccount:devops-demo:jenkins-deployer -n devops-demo
kubectl auth can-i '*' '*' --as=system:serviceaccount:devops-demo:jenkins-deployer -n devops-demo
```

The first two should return `yes`; the broad final check should not return `yes`.

### Create a short-lived kubeconfig for Jenkins

Run on `k3s-master`. Replace the placeholder with the real private IP. This example creates a 24-hour token; recreate it and update the Jenkins credential when it expires.

```bash
TOKEN=$(kubectl create token jenkins-deployer -n devops-demo --duration=24h)
CA_DATA=$(sudo base64 -w0 /var/lib/rancher/k3s/server/tls/server-ca.crt)
cat > jenkins-deployer.kubeconfig <<KCFG_EOF
apiVersion: v1
kind: Config
clusters:
- name: k3s-lab
  cluster:
    certificate-authority-data: ${CA_DATA}
    server: https://K3S_MASTER_PRIVATE_IP:6443
contexts:
- name: jenkins-deployer@k3s-lab
  context:
    cluster: k3s-lab
    user: jenkins-deployer
    namespace: devops-demo
current-context: jenkins-deployer@k3s-lab
users:
- name: jenkins-deployer
  user:
    token: ${TOKEN}
KCFG_EOF
chmod 600 jenkins-deployer.kubeconfig
unset TOKEN CA_DATA
```

Transfer this file securely to your administrator laptop using SCP or AWS Systems Manager. If both hosts are reachable from Windows, use PowerShell:

```powershell
scp -i $HOME\.ssh\YOUR_KEY.pem ubuntu@K3S_MASTER_PUBLIC_IP:/home/ubuntu/jenkins-deployer.kubeconfig .\jenkins-deployer.kubeconfig
```

In Jenkins, open **Manage Jenkins → Credentials → System → Global credentials → Add Credentials**. Choose **Secret file**, upload `jenkins-deployer.kubeconfig`, and set ID to `kubeconfig-devops-demo`. Then securely remove the temporary file from the master and laptop after verifying the credential upload:

```bash
rm -f ~/jenkins-deployer.kubeconfig
```

Never commit the kubeconfig or token to GitHub, paste it into a Jenkinsfile, or expose it in logs. The token expires after 24 hours; refresh it when needed. The kubeconfig embeds the K3s CA and uses `https://K3S_MASTER_PRIVATE_IP:6443`; do not disable TLS verification. Ensure the Jenkins security group can reach TCP 6443 on the K3s server.

## 3.7 Create a project folder on your Windows laptop

1. Open VS Code.
2. Select **File → Open Folder**.
3. Create/open a folder named `three-server-devops-app`.
4. Open **Terminal → New Terminal**.
5. Confirm Git is installed:

```powershell
git --version
```

If Git is missing, install Git for Windows from its official website and restart VS Code.

## 3.8 Create the sample Node.js application

Create these files in the project folder:

```text
three-server-devops-app/
├── app.js
├── package.json
├── Dockerfile
├── .dockerignore
├── app-deployment.yaml
└── Jenkinsfile
```

### `package.json`

```json
{
  "name": "three-server-devops-app",
  "version": "1.0.0",
  "private": true,
  "description": "Simple Node.js application for a three-server DevOps lab",
  "main": "app.js",
  "scripts": {
    "start": "node app.js"
  }
}
```

### `app.js`

```javascript
const http = require('http');
const port = Number(process.env.PORT || 3000);

const server = http.createServer((req, res) => {
  if (req.url === '/healthz') {
    res.writeHead(200, { 'Content-Type': 'application/json' });
    return res.end(JSON.stringify({ status: 'ok' }));
  }

  res.writeHead(200, { 'Content-Type': 'text/html; charset=utf-8' });
  res.end('<h1>Three-Server DevOps Project</h1><p>Deployed through Jenkins and K3s.</p>');
});

server.listen(port, '0.0.0.0', () => {
  console.log(`Application listening on port ${port}`);
});
```

### `Dockerfile`

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package.json ./
COPY app.js ./
ENV NODE_ENV=production
ENV PORT=3000
EXPOSE 3000
USER node
CMD ["node", "app.js"]
```

### `.dockerignore`

```text
.git
node_modules
npm-debug.log
.env
```

### `Jenkinsfile`

Replace `YOUR_DOCKERHUB_USERNAME` with your Docker Hub username. In Jenkins Credentials, create `dockerhub-creds` as a Username with password credential (Docker Hub username + access token) and `kubeconfig-devops-demo` as a Secret file credential containing the restricted kubeconfig from Step 3.6.

```groovy
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'YOUR_DOCKERHUB_USERNAME/three-server-devops-app'
        NAMESPACE = 'devops-demo'
        DEPLOYMENT = 'three-server-devops-app'
        CONTAINER = 'three-server-devops-app'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Syntax check') {
            steps {
                sh 'docker run --rm -v "$WORKSPACE:/app" -w /app node:22-alpine node --check app.js'
            }
        }

        stage('Build image') {
            steps {
                script {
                    env.IMAGE_TAG = "${env.BUILD_NUMBER}"
                }
                sh 'docker build -t $IMAGE_NAME:$IMAGE_TAG .'
            }
        }

        stage('Push image') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_TOKEN')]) {
                    sh '''
                      set +x
                      echo "$DOCKER_TOKEN" | docker login -u "$DOCKER_USER" --password-stdin
                      docker push "$IMAGE_NAME:$IMAGE_TAG"
                      docker logout
                    '''
                }
            }
        }

        stage('Deploy to K3s') {
            steps {
                withCredentials([file(credentialsId: 'kubeconfig-devops-demo', variable: 'KUBECONFIG_FILE')]) {
                    sh '''
                      export KUBECONFIG="$KUBECONFIG_FILE"
                      kubectl -n "$NAMESPACE" apply -f app-deployment.yaml
                      kubectl -n "$NAMESPACE" set image deployment/$DEPLOYMENT $CONTAINER=$IMAGE_NAME:$IMAGE_TAG
                      kubectl -n "$NAMESPACE" rollout status deployment/$DEPLOYMENT --timeout=180s
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker image prune -f || true'
        }
    }
}
```

The pipeline first applies `app-deployment.yaml`, then updates the Deployment to the image tag built in the current run. The Jenkins agent needs Docker access and the `kubectl` client installed on `jenkins-server`.

## 3.9 Test the application locally

If Node.js is not installed on your Windows laptop, install a supported Node.js LTS release from the official Node.js website, restart VS Code, and verify:

```powershell
node --version
```

Start the app:

```powershell
node app.js
```

Open a second terminal and test:

```powershell
curl http://localhost:3000/healthz
```

Expected response:

```json
{"status":"ok"}
```

Stop the application with `Ctrl+C` in the first terminal.

## 3.10 Initialize Git and push to GitHub

In the project directory:

```powershell
git init
git add .
git commit -m "Initial three-server DevOps application"
```

Create an empty GitHub repository named `three-server-devops-app`. Do not initialize it with a README if you want to use these commands without reconciling histories.

Connect and push (replace the URL):

```powershell
git branch -M main
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/three-server-devops-app.git
git push -u origin main
```

Never commit `.pem` keys, kubeconfig files, access tokens, passwords, or `.env` files. Check the repository contents on GitHub after pushing.

## 3.11 Create the initial Kubernetes Deployment and Service

Create `app-deployment.yaml` in your VS Code project folder and commit it to GitHub. The Jenkins pipeline applies this manifest and then sets the image to the build-number tag created in that run. Replace the Docker Hub username with your own. The image tag in the manifest is a temporary initial value; the pipeline immediately updates it to the current build tag.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: three-server-devops-app
  namespace: devops-demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: three-server-devops-app
  template:
    metadata:
      labels:
        app: three-server-devops-app
    spec:
      containers:
      - name: three-server-devops-app
        image: YOUR_DOCKERHUB_USERNAME/three-server-devops-app:1
        ports:
        - containerPort: 3000
        readinessProbe:
          httpGet:
            path: /healthz
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 10
        livenessProbe:
          httpGet:
            path: /healthz
            port: 3000
          initialDelaySeconds: 15
          periodSeconds: 20
        resources:
          requests:
            cpu: 100m
            memory: 64Mi
          limits:
            cpu: 500m
            memory: 256Mi
---
apiVersion: v1
kind: Service
metadata:
  name: three-server-devops-app
  namespace: devops-demo
spec:
  type: NodePort
  selector:
    app: three-server-devops-app
  ports:
  - name: http
    port: 3000
    targetPort: 3000
    nodePort: 30080
```

Commit `app-deployment.yaml` to GitHub with the application files. The pipeline applies it after building and pushing the image, then updates the Deployment to the current image tag. For a private Docker Hub repository, create an imagePullSecret in `devops-demo` and reference it through `spec.imagePullSecrets`; do not put registry credentials in the YAML file.

## 3.12 Configure Jenkins plugins and credentials

In Jenkins:

1. Open **Manage Jenkins → Plugins**.
2. Confirm Pipeline, Git, Credentials Binding and GitHub integration plugins are installed. Install missing official plugins and restart Jenkins if requested.
3. Open **Manage Jenkins → Credentials → System → Global credentials**.
4. Add `dockerhub-creds` as **Username with password**:
   - Username: Docker Hub username.
   - Password: Docker Hub access token.
   - ID: `dockerhub-creds`.
5. Add `kubeconfig-devops-demo` as **Secret file**:
   - Upload the kubeconfig generated in Step 3.6.
   - ID: `kubeconfig-devops-demo`.
6. Confirm the IDs match the Jenkinsfile exactly.

## 3.13 Create the Jenkins Pipeline job

1. Jenkins dashboard → **New Item**.
2. Enter `three-server-devops-pipeline`.
3. Select **Pipeline** → OK.
4. Under **Build Triggers**, enable **GitHub hook trigger for GITScm polling** if using a GitHub webhook.
5. Under **Pipeline**, select **Pipeline script from SCM**.
6. SCM: **Git**.
7. Repository URL: `https://github.com/YOUR_GITHUB_USERNAME/three-server-devops-app.git`.
8. Branch: `*/main`.
9. Script Path: `Jenkinsfile`.
10. Save.

If the repository is private, add a GitHub read credential in Jenkins and select it in the SCM configuration.

## 3.14 Configure GitHub webhook

GitHub must be able to reach a webhook endpoint on Jenkins. Do not expose Jenkins administration broadly. Use a controlled HTTPS reverse proxy or approved secure tunnel with a stable URL. A temporary tunnel URL is not a durable production endpoint.

In GitHub:

1. Open the repository → **Settings → Webhooks → Add webhook**.
2. Payload URL: `https://YOUR_SECURE_JENKINS_URL/github-webhook/`.
3. Content type: `application/json`.
4. Select **Just the push event**.
5. Save.
6. Open **Recent Deliveries** and inspect the delivery result.

If Jenkins is accessible only through an SSH tunnel on localhost, GitHub cannot call that localhost endpoint. Use the Jenkins **Build Now** button for the first test, or configure a properly secured publicly reachable webhook endpoint.

## 3.15 Run the first pipeline

1. Open the Jenkins job.
2. Click **Build Now**.
3. Open **Console Output**.
4. Confirm Checkout, Syntax check, Build image, Push image, and Deploy to K3s all pass.
5. If a stage fails, diagnose the first failing stage before rerunning.

## 3.16 Verify deployment on Kubernetes

On `k3s-master`:

```bash
kubectl get deployments -n devops-demo
kubectl get pods -n devops-demo -o wide
kubectl get services -n devops-demo
kubectl rollout status deployment/three-server-devops-app -n devops-demo
kubectl logs deployment/three-server-devops-app -n devops-demo --tail=100
```

Test the NodePort from a host permitted by the security group:

```bash
curl http://K3S_MASTER_PRIVATE_IP:30080/healthz
```

Do not expose TCP 30080 publicly unless this is an intentional, restricted lab test. The NodePort is reachable on the node IPs only where security-group/network rules allow it.

## 3.17 Test an automatic update

1. In VS Code, edit the HTML text in `app.js`.
2. Save the file.
3. Commit and push:

```powershell
git add app.js
git commit -m "Update application response"
git push
```

4. Confirm GitHub delivered the webhook, or click **Build Now** if using manual triggering.
5. Confirm Jenkins builds and pushes a new build-number image.
6. Confirm Kubernetes rollout completes:

```bash
kubectl rollout status deployment/three-server-devops-app -n devops-demo
kubectl get pods -n devops-demo -o wide
kubectl describe deployment three-server-devops-app -n devops-demo
```

## 3.18 Test scaling and rollback

Scale to three replicas:

```bash
kubectl scale deployment/three-server-devops-app --replicas=3 -n devops-demo
kubectl get pods -n devops-demo -o wide
```

Return to two replicas:

```bash
kubectl scale deployment/three-server-devops-app --replicas=2 -n devops-demo
```

View rollout history and roll back if required:

```bash
kubectl rollout history deployment/three-server-devops-app -n devops-demo
kubectl rollout undo deployment/three-server-devops-app -n devops-demo
kubectl rollout status deployment/three-server-devops-app -n devops-demo
```

## 3.19 Troubleshooting quick reference

| Problem | First checks |
|---|---|
| SSH timeout | Instance state, route, security-group TCP 22, network ACL |
| SSH host-key warning after reset | Verify instance ID and new host key before updating `known_hosts` |
| `apt update` fails | DNS, outbound HTTPS, route/NAT/Internet Gateway, time, repository configuration |
| K3s server not active | `sudo journalctl -u k3s -n 150 --no-pager`; check disk, memory, DNS and port conflicts |
| Worker will not join | Correct private server IP, token, TCP 6443, security groups, time synchronization |
| Node remains NotReady | `kubectl describe node`; inspect K3s logs and UDP 8472 private traffic |
| Pods stuck Pending | `kubectl describe pod`; check node Ready state and CPU/RAM/disk capacity |
| `ImagePullBackOff` | Image name/tag, Docker Hub visibility, imagePullSecret for private repo |
| Jenkins service fails | `sudo journalctl -u jenkins -n 150 --no-pager`; verify Java and free memory |
| Jenkins cannot run Docker | `id jenkins`, Docker service, restart Jenkins; never use `chmod 666` on Docker socket |
| Jenkins cannot reach K3s | Private IP, TCP 6443 security-group rule, kubeconfig endpoint and CA, RBAC |
| `kubectl` unauthorized | ServiceAccount token expiry, Role/RoleBinding, Jenkins credential ID |
| Deployment not found | Create initial Deployment first; verify namespace and exact resource name |
| NodePort unreachable | Service/Endpoints, node private IP, security-group TCP 30080, pod readiness |

Useful diagnostics:

```bash
sudo systemctl status k3s --no-pager
sudo journalctl -u k3s -n 150 --no-pager
sudo systemctl status k3s-agent --no-pager
sudo journalctl -u k3s-agent -n 150 --no-pager
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl get events -A --sort-by=.lastTimestamp
sudo ss -lntup
free -h
df -h
```

## 3.20 Final project completion checklist

- [ ] Jenkins is active and accessible through a secure admin path.
- [ ] Java version meets the installed Jenkins LTS requirements.
- [ ] Docker Engine is active on Jenkins server.
- [ ] Jenkins has Pipeline, Git and Credentials Binding plugins.
- [ ] Docker Hub credential is stored in Jenkins Credentials.
- [ ] Jenkins has restricted Kubernetes deployment credentials.
- [ ] Application runs locally from VS Code.
- [ ] Source code is pushed to GitHub without secrets.
- [ ] Docker image is built and pushed to Docker Hub.
- [ ] Jenkins pipeline completes all stages.
- [ ] Kubernetes Deployment has two Ready replicas.
- [ ] Kubernetes Service exposes the application.
- [ ] `/healthz` responds successfully.
- [ ] A GitHub push or manual build triggers a new pipeline run.
- [ ] A new image is deployed by Jenkins.
- [ ] Scaling test succeeds.
- [ ] Rollback test succeeds.

---

# Project limits and next improvements

This three-server setup is designed for teaching and practice. It is not highly available:

- If `k3s-master` fails, the Kubernetes API and cluster management become unavailable.
- If `jenkins-server` fails, automated CI/CD stops, although already-running workloads may continue.
- One worker provides limited workload capacity.
- A single NodePort is a lab exposure method, not a complete production ingress/TLS design.

After the basic pipeline works, add improvements one at a time: HTTPS ingress, monitoring with Prometheus/Grafana, log collection, image scanning, resource autoscaling, backups, and a tested restore procedure. Do not add these until the basic three-server deployment is stable.

## Official documentation

- AWS EC2: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html
- AWS EBS snapshots: https://docs.aws.amazon.com/ebs/latest/userguide/ebs-creating-snapshot.html
- Ubuntu Server: https://ubuntu.com/server/docs
- K3s installation: https://docs.k3s.io/installation
- K3s networking: https://docs.k3s.io/networking/basic-network-options
- Kubernetes concepts: https://kubernetes.io/docs/concepts/
- Kubernetes RBAC: https://kubernetes.io/docs/reference/access-authn-authz/rbac/
- Jenkins installation: https://www.jenkins.io/doc/book/installing/linux/
- Jenkins Pipeline: https://www.jenkins.io/doc/book/pipeline/
- Docker Engine on Ubuntu: https://docs.docker.com/engine/install/ubuntu/
- GitHub webhooks: https://docs.github.com/en/webhooks
- Docker Hub: https://docs.docker.com/docker-hub/
