# Phase 2: Kubernetes Cluster, VS Code Application, and Jenkins CI/CD

**Prerequisite:** Six EC2 servers are created and prepared: three control-plane nodes, two workers, and one Jenkins server.  
**Goal:** Build a highly available Kubernetes cluster, create a sample application in VS Code, and automate image build/push/deployment through Jenkins.

> Replace all `<PLACEHOLDERS>` with your real values. Never commit credentials, private keys, kubeconfig files, or tokens to GitHub.

## Architecture

```mermaid
flowchart TB
  DEV["Laptop / VS Code"] --> GH["GitHub"]
  GH -->|"Webhook"| J["Jenkins server"]
  J -->|"Build and push image"| DH["Docker Hub"]
  J -->|"kubectl deploy"| NLB["Internal AWS NLB :6443"]
  NLB --> CP1["k8s-master-1"]
  NLB --> CP2["k8s-master-2"]
  NLB --> CP3["k8s-master-3"]
  CP1 --- CP2
  CP2 --- CP3
  CP1 --- CP3
  CP1 --> W1["k8s-worker-1"]
  CP2 --> W2["k8s-worker-2"]
  W1 --> APP["Application pods + ingress"]
  W2 --> APP
```

## Phase 0 — Record the environment

Record these values in a private notes file:

| Value | Your value |
|---|---|
| AWS Region | |
| `k8s-master-1` private IP | |
| `k8s-master-2` private IP | |
| `k8s-master-3` private IP | |
| `k8s-worker-1` private IP | |
| `k8s-worker-2` private IP | |
| `jenkins-server` private IP | |
| Kubernetes API NLB DNS | |
| GitHub repository URL | |
| Docker Hub username | |
| Application hostname/domain | |

Choose and record a Kubernetes minor version supported by current kubeadm documentation. Install the same minor version on all five Kubernetes nodes. Use a compatible containerd version. Version-specific commands below use `v1.xx` as a placeholder; replace it with your selected minor version and verify against the official documentation.

References:
- https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/
- https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/high-availability/

---

# Phase A — Create the Kubernetes API load balancer

A multi-control-plane kubeadm cluster needs one stable API endpoint. Use an **internal AWS Network Load Balancer** for a private cluster.

## Step 1. Create the API target group

AWS Console → EC2 → Target Groups → Create target group:

- Target type: Instances
- Protocol: TCP
- Port: `6443`
- VPC: `devops-ha-vpc`
- Name: `tg-k8s-api`
- Register only `k8s-master-1`, `k8s-master-2`, `k8s-master-3`

Configure a health check suitable for the Kubernetes API and your chosen NLB design. Targets may not be healthy until the API servers are initialized. Review AWS health-check guidance rather than assuming a TCP check and an HTTP readiness check behave identically.

## Step 2. Create the NLB

EC2 → Load Balancers → Create → Network Load Balancer:

- Name: `nlb-k8s-api`
- Scheme: Internal
- IP address type: IPv4
- VPC: `devops-ha-vpc`
- Select subnets in the Availability Zones used by the control-plane nodes
- Listener: TCP `6443`
- Forward to: `tg-k8s-api`

Create it and record its DNS name. Do not expose the Kubernetes API publicly for convenience.

## Step 3. Configure network access and DNS

- Permit TCP 6443 from the intended cluster nodes and approved clients to the control-plane targets.
- Keep etcd TCP 2379–2380 private to control-plane members.
- Confirm routes, NACLs, and security groups.
- Use a Route 53 private hosted zone record if you have a private domain; otherwise use the NLB DNS name.
- The final endpoint will look like `<NLB_DNS_NAME>:6443`.

Do not continue until the endpoint name resolves from the VPC and the target group/network configuration has been reviewed.

---

# Phase B — Install Kubernetes packages on all five Kubernetes nodes

Run Steps 4–7 on `k8s-master-1`, `k8s-master-2`, `k8s-master-3`, `k8s-worker-1`, and `k8s-worker-2`. Do not run them on Jenkins.

## Step 4. Verify containerd

```bash
sudo systemctl enable --now containerd
sudo systemctl status containerd --no-pager
containerd --version
grep -n 'SystemdCgroup' /etc/containerd/config.toml
```

The containerd configuration should have `SystemdCgroup = true`. If you change it, restart containerd:

```bash
sudo systemctl restart containerd
```

## Step 5. Configure the Kubernetes apt repository

Follow the current official kubeadm instructions for the selected Kubernetes minor release. Example pattern (replace `v1.xx`):

```bash
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gpg
sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.xx/deb/Release.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
sudo chmod 644 /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.xx/deb/ /' \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
```

The `v1.xx` text is not literal. Replace it with the chosen supported minor version.

## Step 6. Install kubelet, kubeadm, kubectl

```bash
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
sudo systemctl enable kubelet
kubeadm version
kubectl version --client
kubelet --version
```

Kubelet may wait for kubeadm configuration before cluster initialization; that is expected.

## Step 7. Verify prerequisites

```bash
sudo systemctl is-active containerd
sudo sysctl net.ipv4.ip_forward
swapon --show
```

For the standard kubeadm configuration, swap should be disabled unless you intentionally configure a supported swap design. If necessary:

```bash
sudo swapoff -a
```

Inspect `/etc/fstab` and comment out only a swap entry if one exists. Do not remove unrelated mount entries.

---

# Phase C — Initialize the Kubernetes cluster

## Step 8. Initialize the first control plane

SSH to `k8s-master-1`. Use the actual NLB DNS/private DNS endpoint:

```bash
sudo kubeadm init \
  --control-plane-endpoint "<API_ENDPOINT_DNS>:6443" \
  --upload-certs \
  --pod-network-cidr=10.244.0.0/16
```

The `10.244.0.0/16` Pod CIDR is commonly used with Flannel's default configuration. Ensure it does not overlap with your VPC, subnet, VPN, or other routed networks. If using another CNI, use that CNI's documented CIDR instead.

**Important:** Save the worker join command, control-plane join command, and certificate key from the output in a secure place. They are credentials. Do not paste them into GitHub or public notes.

## Step 9. Configure kubectl on master 1

As the `ubuntu` user:

```bash
mkdir -p "$HOME/.kube"
sudo cp -i /etc/kubernetes/admin.conf "$HOME/.kube/config"
sudo chown "$(id -u):$(id -g)" "$HOME/.kube/config"
kubectl get nodes
```

The first node may show `NotReady` until the CNI is installed.

## Step 10. Install Flannel CNI

Use a reviewed, pinned Flannel release manifest. The following demonstrates the upstream manifest location, but for repeatable deployments replace `latest` with a specific release URL after reviewing it:

```bash
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

Wait and verify:

```bash
kubectl get pods -n kube-flannel
kubectl get nodes -o wide
```

The control-plane node should become `Ready`.

Flannel docs: https://github.com/flannel-io/flannel

## Step 11. Join master 2 and master 3

On `k8s-master-2`, run the exact control-plane join command printed by `kubeadm init`. It resembles:

```bash
sudo kubeadm join <API_ENDPOINT_DNS>:6443 \
  --token <TOKEN> \
  --discovery-token-ca-cert-hash sha256:<CA_HASH> \
  --control-plane \
  --certificate-key <CERTIFICATE_KEY>
```

Repeat on `k8s-master-3`. Use the actual values from your cluster. If credentials expire, generate fresh join credentials using the official kubeadm procedure.

## Step 12. Join both workers

On `k8s-worker-1` and then `k8s-worker-2`, run the worker join command printed by `kubeadm init`:

```bash
sudo kubeadm join <API_ENDPOINT_DNS>:6443 \
  --token <TOKEN> \
  --discovery-token-ca-cert-hash sha256:<CA_HASH>
```

## Step 13. Verify the cluster

On master 1:

```bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl get --raw='/readyz?verbose'
```

All five nodes should eventually show `Ready`. If not:

```bash
kubectl describe node <NODE_NAME>
kubectl get pods -A -o wide
sudo journalctl -u kubelet -n 100 --no-pager
sudo journalctl -u containerd -n 100 --no-pager
```

Do not continue until the cluster is healthy and all nodes are Ready.

---

# Phase D — Give Jenkins restricted Kubernetes deployment access

Do not copy `/etc/kubernetes/admin.conf` to Jenkins. It grants broad cluster-admin privileges. Use a dedicated namespace and namespace-scoped RBAC.

## Step 14. Test Jenkins-to-API connectivity

From `jenkins-server`:

```bash
getent hosts <API_ENDPOINT_DNS>
nc -zv <API_ENDPOINT_DNS> 6443
```

If this fails, check private routing, NLB, target health, DNS, security groups, and NACLs. Do not open 6443 to the entire internet.

## Step 15. Install kubectl on Jenkins

Install a kubectl client compatible with the cluster minor version, following:
https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/

Verify:

```bash
kubectl version --client
```

## Step 16. Create the deployment namespace and RBAC

On master 1, create `jenkins-rbac.yaml`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: devops-demo
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: jenkins-deployer
  namespace: devops-demo
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: jenkins-deployer
  namespace: devops-demo
rules:
  - apiGroups: [""]
    resources: ["pods", "services", "configmaps"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
  - apiGroups: ["apps"]
    resources: ["deployments", "replicasets"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
  - apiGroups: ["policy"]
    resources: ["poddisruptionbudgets"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
```

Append the RoleBinding:

```yaml
---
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
```

Apply:

```bash
kubectl apply -f jenkins-rbac.yaml
```

This is namespace-scoped. Add ingress permissions only if Jenkins will manage Ingress resources. Keep permissions limited to resources the pipeline actually applies.

## Step 17. Create a Jenkins token

For a lab, request a time-limited token:

```bash
kubectl -n devops-demo create token jenkins-deployer
```

Store the token in Jenkins Credentials as **Secret text**, ID `k8s-deployer-token`. This token expires; define a renewal/rotation process. Never put it in source code.

A more robust environment should use a supported short-lived identity integration or an in-cluster agent with an appropriate workload identity.

---

# Phase E — Create the application in VS Code

## Step 18. Install local tools

On your laptop install:
- VS Code: https://code.visualstudio.com/
- Git: https://git-scm.com/downloads
- Docker Desktop or another supported Docker build environment: https://docs.docker.com/get-started/get-docker/

Verify:

```bash
git --version
docker --version
```

You do not need VS Code installed on the EC2 servers. Develop locally and push to GitHub.

## Step 19. Create the project

```bash
mkdir ha-demo-app
cd ha-demo-app
code .
```

If `code` is not recognized, open VS Code → File → Open Folder and select this folder.

Create:

```text
ha-demo-app/
├── app/
│   └── server.js
├── k8s/
│   ├── namespace.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│   └── pdb.yaml
├── Dockerfile
├── .dockerignore
├── .gitignore
├── package.json
└── Jenkinsfile
```

## Step 20. Create the Node.js application

`package.json`:

```json
{
  "name": "ha-demo-app",
  "version": "1.0.0",
  "private": true,
  "main": "app/server.js",
  "scripts": {
    "start": "node app/server.js"
  },
  "engines": {
    "node": ">=20"
  }
}
```

`app/server.js`:

```javascript
const http = require("http");
const os = require("os");
const port = process.env.PORT || 3000;

const server = http.createServer((req, res) => {
  if (req.url === "/healthz" || req.url === "/readyz") {
    res.writeHead(200, { "Content-Type": "application/json" });
    return res.end(JSON.stringify({ status: "ok" }));
  }

  if (req.url === "/") {
    res.writeHead(200, { "Content-Type": "application/json" });
    return res.end(JSON.stringify({
      application: "ha-demo-app",
      message: "Hello from Kubernetes",
      hostname: os.hostname()
    }));
  }

  res.writeHead(404, { "Content-Type": "application/json" });
  res.end(JSON.stringify({ error: "Not found" }));
});

server.listen(port, "0.0.0.0", () => {
  console.log(`Listening on ${port}`);
});
```

## Step 21. Create the Dockerfile and ignore files

`Dockerfile`:

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package.json ./
COPY app ./app
ENV NODE_ENV=production
ENV PORT=3000
USER node
EXPOSE 3000
CMD ["node", "app/server.js"]
```

`.dockerignore`:

```text
.git
node_modules
npm-debug.log
README.md
```

`.gitignore`:

```text
.env
*.pem
kubeconfig
*.kubeconfig
.DS_Store
```

## Step 22. Build and test locally

```bash
docker build -t ha-demo-app:local .
docker run --rm -d --name ha-demo -p 3000:3000 ha-demo-app:local
curl http://localhost:3000/
curl http://localhost:3000/healthz
docker stop ha-demo
```

Both HTTP endpoints should return status 200 before proceeding.

---

# Phase F — Create Kubernetes manifests

Replace `DOCKERHUB_USERNAME` with your Docker Hub username.

## Step 23. Namespace

`k8s/namespace.yaml`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: devops-demo
```

## Step 24. Deployment

`k8s/deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ha-demo-app
  namespace: devops-demo
spec:
  replicas: 3
  selector:
    matchLabels:
      app: ha-demo-app
  template:
    metadata:
      labels:
        app: ha-demo-app
    spec:
      containers:
        - name: ha-demo-app
          image: DOCKERHUB_USERNAME/ha-demo-app:latest
          imagePullPolicy: Always
          ports:
            - name: http
              containerPort: 3000
          readinessProbe:
            httpGet:
              path: /readyz
              port: http
            initialDelaySeconds: 5
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /healthz
              port: http
            initialDelaySeconds: 10
            periodSeconds: 10
          resources:
            requests:
              cpu: 100m
              memory: 64Mi
            limits:
              cpu: 500m
              memory: 256Mi
```

For a reliable pipeline, use immutable image tags based on the Git commit SHA rather than deploying `latest`.

## Step 25. Service

`k8s/service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: ha-demo-service
  namespace: devops-demo
spec:
  type: ClusterIP
  selector:
    app: ha-demo-app
  ports:
    - name: http
      port: 80
      targetPort: 3000
```

## Step 26. PodDisruptionBudget

`k8s/pdb.yaml`:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: ha-demo-pdb
  namespace: devops-demo
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: ha-demo-app
```

A PDB helps with voluntary disruptions. It cannot prevent sudden infrastructure or Availability Zone failures, and it does not create spare capacity.

## Step 27. Deploy the app manually once

Before automating, use an administrator kubeconfig on your control-plane admin session:

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/pdb.yaml
kubectl get pods -n devops-demo -o wide
kubectl get svc -n devops-demo
```

This manual deployment is a baseline test. Ensure the image has already been pushed to Docker Hub or use an image available to your nodes. Do not give Jenkins cluster-admin to solve deployment problems.

---

# Phase G — Push source to GitHub

## Step 28. Create a GitHub repository

1. Create a repository named `ha-demo-app`.
2. Use Private if it contains internal project information.
3. Do not upload `.pem`, kubeconfig, tokens, passwords, or `.env` files.
4. Copy the repository URL.

## Step 29. Initialize and push

From the project root:

```bash
git init
git add .
git status
git commit -m "Initial HA demo application"
git branch -M main
git remote add origin <YOUR_GITHUB_REPOSITORY_URL>
git push -u origin main
```

Confirm all expected files appear in GitHub.

---

# Phase H — Configure Jenkins

## Step 30. Install Jenkins

On `jenkins-server`, follow the current Jenkins LTS Ubuntu installation instructions and install the Java version required by that Jenkins release:

https://www.jenkins.io/doc/book/installing/linux/

Then:

```bash
sudo systemctl enable --now jenkins
sudo systemctl status jenkins --no-pager
```

Read the initial setup password using the path shown in the official guide (commonly `/var/lib/jenkins/secrets/initialAdminPassword`). Complete the setup wizard from a trusted network only. Do not expose port 8080 to the public internet.

## Step 31. Install Jenkins plugins

Manage Jenkins → Plugins. Install/verify:
- Pipeline
- Git
- GitHub
- Credentials Binding
- Docker Pipeline only if using its Docker workflow

Restart if requested.

## Step 32. Add Jenkins credentials

Manage Jenkins → Credentials → (appropriate store) → Add Credentials:

| ID | Type | Purpose |
|---|---|---|
| `dockerhub-creds` | Username with password/token | Docker Hub push |
| `k8s-deployer-token` | Secret text | Kubernetes deployment token |
| `github-creds` | GitHub token or SSH key, only if needed | Private repository checkout |

Use a scoped Docker Hub access token, not your account password. Never paste credentials into Jenkinsfile.

## Step 33. Prepare the Jenkins execution environment

The Jenkins build environment must have:
- Git
- Docker CLI and a deliberately selected image builder
- kubectl compatible with the cluster
- Private network access to the API endpoint
- A safe way to build images and access credentials

For a small disposable lab you may use the dedicated Jenkins server as the build agent. For better isolation, use a separate/ephemeral Jenkins agent or a rootless builder. Do **not** casually add the Jenkins user to the `docker` group: Docker socket access is effectively root access on that host.

Install Docker Engine only if that is your chosen builder, using:
https://docs.docker.com/engine/install/ubuntu/

Install kubectl using:
https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/

## Step 34. Configure Jenkins environment variables

In Jenkins global/job configuration, set:
- `KUBERNETES_API`: `https://<API_ENDPOINT_DNS>:6443`
- `K8S_CA_DATA`: base64 CA certificate data for the cluster

The CA data is public certificate material, not a private key. Obtain it from the cluster's CA certificate and encode it as one line. Protect the Jenkins configuration and token credentials.

## Step 35. Create a Pipeline job

1. Jenkins → New Item.
2. Name: `ha-demo-app-pipeline`.
3. Select Pipeline.
4. Pipeline Definition: Pipeline script from SCM.
5. SCM: Git.
6. Repository URL: your GitHub URL.
7. Credentials: `github-creds` if private.
8. Branch: `*/main`.
9. Script Path: `Jenkinsfile`.
10. Save.

---

# Phase I — Create the Jenkinsfile

## Step 36. Add this Jenkinsfile

Create `Jenkinsfile` in the repository root. Replace `DOCKERHUB_USERNAME`. Confirm the Jenkins environment variables and credential IDs above exist.

```groovy
pipeline {
    agent any

    environment {
        IMAGE_NAME = "DOCKERHUB_USERNAME/ha-demo-app"
        K8S_NAMESPACE = "devops-demo"
        KUBECONFIG_FILE = "${WORKSPACE}/.kubeconfig"
    }

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validate') {
            steps {
                sh '''
                    test -f Dockerfile
                    test -f app/server.js
                    test -f k8s/deployment.yaml
                    test -f k8s/service.yaml
                '''
            }
        }

        stage('Build image') {
            steps {
                script {
                    env.IMAGE_TAG = sh(
                        script: 'git rev-parse --short=12 HEAD',
                        returnStdout: true
                    ).trim()
                }
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
            }
        }

        stage('Push image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    sh '''
                        set +x
                        echo "$DOCKER_TOKEN" | docker login \
                          --username "$DOCKER_USER" --password-stdin
                        docker push ${IMAGE_NAME}:${IMAGE_TAG}
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([string(
                    credentialsId: 'k8s-deployer-token',
                    variable: 'K8S_TOKEN'
                )]) {
                    sh '''
                        set +x
                        cat > "$KUBECONFIG_FILE" <<EOF
apiVersion: v1
kind: Config
clusters:
- name: lab
  cluster:
    server: ${KUBERNETES_API}
    certificate-authority-data: ${K8S_CA_DATA}
contexts:
- name: deploy
  context:
    cluster: lab
    namespace: ${K8S_NAMESPACE}
    user: jenkins
current-context: deploy
users:
- name: jenkins
  user:
    token: ${K8S_TOKEN}
EOF
                        chmod 600 "$KUBECONFIG_FILE"
                        export KUBECONFIG="$KUBECONFIG_FILE"

                        kubectl apply -f k8s/namespace.yaml
                        kubectl apply -f k8s/deployment.yaml
                        kubectl apply -f k8s/service.yaml
                        kubectl apply -f k8s/pdb.yaml

                        kubectl set image deployment/ha-demo-app \
                          ha-demo-app=${IMAGE_NAME}:${IMAGE_TAG} \
                          -n ${K8S_NAMESPACE}
                        kubectl rollout status deployment/ha-demo-app \
                          -n ${K8S_NAMESPACE} --timeout=180s
                        kubectl get pods -n ${K8S_NAMESPACE} -o wide
                    '''
                }
            }
        }
    }

    post {
        always {
            sh '''
                rm -f "$KUBECONFIG_FILE"
                docker image rm ${IMAGE_NAME}:${IMAGE_TAG} 2>/dev/null || true
            '''
        }
    }
}
```

Notes before first run:
- The `jenkins-deployer` Role must allow every resource and verb applied by the pipeline.
- The deployment manifest image should use your Docker Hub repository. The pipeline overwrites the image with the immutable commit tag.
- `k8s-deployer-token` is time-limited if created with `kubectl create token`; renew it before expiry.
- The sample pipeline assumes the Jenkins agent can safely run Docker. Do not use this design unchanged for a shared or production Jenkins controller.
- Ensure the Jenkins agent trusts the cluster CA and reaches the private API endpoint.

## Step 37. Commit and push Jenkinsfile

```bash
git add Jenkinsfile
git commit -m "Add Jenkins CI CD pipeline"
git push
```

In Jenkins, open the pipeline job and click **Build Now** for the first run.

---

# Phase J — Verify the deployment

## Step 38. Inspect Jenkins stages

Confirm:
1. Checkout succeeds.
2. Source validation succeeds.
3. Image builds.
4. Image pushes to Docker Hub.
5. Jenkins authenticates to Kubernetes.
6. Deployment updates successfully.
7. Rollout completes.

If a stage fails, diagnose that stage before rerunning.

## Step 39. Verify Kubernetes resources

On a control-plane admin session:

```bash
kubectl get deployments -n devops-demo
kubectl get replicasets -n devops-demo
kubectl get pods -n devops-demo -o wide
kubectl get services -n devops-demo
kubectl get pdb -n devops-demo
```

Expect three application replicas to become Running and Ready.

## Step 40. Test using port-forward

```bash
kubectl port-forward service/ha-demo-service 8080:80 -n devops-demo
```

In another terminal:

```bash
curl http://127.0.0.1:8080/
curl http://127.0.0.1:8080/healthz
```

Stop port-forward with Ctrl+C.

## Step 41. Add Ingress only after the controller is installed

Install ingress-nginx using its official documentation and a pinned release:
https://kubernetes.github.io/ingress-nginx/deploy/

Confirm its Service exposure, AWS load-balancer integration, target health checks, and DNS before creating the Ingress resource. Do not assume applying the controller manifest automatically creates the NLB design you want.

Create `k8s/ingress.yaml` after choosing your hostname:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ha-demo-ingress
  namespace: devops-demo
spec:
  ingressClassName: nginx
  rules:
    - host: app.<YOUR_DOMAIN>
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: ha-demo-service
                port:
                  number: 80
```

Replace the hostname with a domain you control and configure DNS. TLS is not included in this basic example; configure HTTPS and certificate management before exposing a real service.

Apply as a cluster administrator after ingress is ready:

```bash
kubectl apply -f k8s/ingress.yaml
kubectl get ingress -n devops-demo
```

The example Jenkins pipeline does not apply Ingress. If you want Jenkins to manage it, add only the required Ingress RBAC permissions and a deliberate pipeline stage.

---

# Phase K — Demonstrate CI/CD and high availability

## Step 42. Trigger an application update

1. Change the message in `app/server.js`.
2. Commit and push to GitHub.
3. Run the Jenkins job (webhook automation is configured in a later step).
4. Confirm a new commit-based image tag is pushed.
5. Confirm Kubernetes completes a rolling update.

```bash
kubectl rollout history deployment/ha-demo-app -n devops-demo
kubectl rollout status deployment/ha-demo-app -n devops-demo
kubectl get pods -n devops-demo -o wide
```

## Step 43. Demonstrate pod self-healing

```bash
kubectl get pods -n devops-demo
kubectl delete pod <POD_NAME> -n devops-demo
kubectl get pods -n devops-demo -w
```

Explain that the Deployment controller creates a replacement to maintain the desired replica count.

## Step 44. Demonstrate worker maintenance

Only do this after confirming the remaining worker has sufficient capacity:

```bash
kubectl drain <WORKER_NODE_NAME> --ignore-daemonsets --delete-emptydir-data
kubectl get pods -n devops-demo -o wide
kubectl uncordon <WORKER_NODE_NAME>
```

A PodDisruptionBudget controls some voluntary disruptions. It does not protect against sudden infrastructure failure or insufficient remaining capacity.

## Step 45. Configure GitHub webhook

Only after Jenkins has a stable, secured HTTPS URL:
1. GitHub repository → Settings → Webhooks → Add webhook.
2. Payload URL: `https://<YOUR_JENKINS_URL>/github-webhook/`.
3. Content type: `application/json`.
4. Select push events.
5. Configure webhook secret verification according to the Jenkins GitHub plugin/setup.
6. Save and inspect recent delivery results.

Do not expose Jenkins without authentication, TLS, and network restrictions.

---

# Troubleshooting

| Symptom | First checks |
|---|---|
| kubeadm init cannot use endpoint | NLB listener, DNS, routes, security groups, target group |
| kubeadm join timeout | API endpoint, token expiry, CA hash, NLB health |
| Node NotReady | CNI pods, Pod CIDR, containerd, kubelet logs |
| Flannel failure | Flannel version, Pod CIDR match, node-to-node traffic |
| Jenkins cannot reach API | Private route, DNS, NLB, TCP 6443, CA trust |
| Kubernetes Forbidden | ServiceAccount, Role, RoleBinding, missing resource/verb |
| ImagePullBackOff | Image path/tag, registry access, image pull secret if private |
| Docker build fails | Builder service, permissions, disk space |
| Rollout stuck | Pod events, probes, image tag, resource limits |
| Webhook does not trigger | Jenkins URL/TLS, GitHub delivery log, plugin, job trigger |

Useful commands:

```bash
kubectl get events -A --sort-by=.lastTimestamp
kubectl describe pod <POD_NAME> -n devops-demo
kubectl logs <POD_NAME> -n devops-demo
kubectl get nodes -o wide
sudo journalctl -u kubelet -n 100 --no-pager
sudo journalctl -u containerd -n 100 --no-pager
```

# Completion checklist

## Kubernetes
- [ ] API NLB and stable endpoint created.
- [ ] kubelet, kubeadm, kubectl installed on five nodes.
- [ ] First control plane initialized.
- [ ] Flannel installed and healthy.
- [ ] Two additional control planes joined.
- [ ] Two workers joined.
- [ ] All five nodes Ready.
- [ ] API readiness check passes.

## Jenkins access
- [ ] Jenkins can reach API privately.
- [ ] kubectl installed on Jenkins agent.
- [ ] Namespace and least-privilege RBAC applied.
- [ ] Token stored in Jenkins Credentials.
- [ ] Token renewal plan documented.

## Application and CI/CD
- [ ] Application runs locally.
- [ ] Docker image builds locally.
- [ ] GitHub repository contains source and manifests.
- [ ] Docker Hub credential stored in Jenkins.
- [ ] Jenkins pipeline checks out, builds, pushes, and deploys.
- [ ] Three replicas Ready.
- [ ] Port-forward test passes.
- [ ] Ingress installed and DNS configured before Ingress apply.
- [ ] Rolling update and pod replacement demonstrated.
- [ ] Worker drain/uncordon tested safely.

# Official documentation

- kubeadm install: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/
- kubeadm HA: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/high-availability/
- kubeadm cluster creation: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/
- Kubernetes RBAC: https://kubernetes.io/docs/reference/access-authn-authz/rbac/
- Service accounts: https://kubernetes.io/docs/concepts/security/service-accounts/
- Flannel: https://github.com/flannel-io/flannel
- ingress-nginx: https://kubernetes.github.io/ingress-nginx/deploy/
- AWS NLB target groups: https://docs.aws.amazon.com/elasticloadbalancing/latest/network/load-balancer-target-groups.html
- Jenkins Pipeline: https://www.jenkins.io/doc/book/pipeline/
- Jenkins credentials: https://www.jenkins.io/doc/book/using/using-credentials/
- Docker build: https://docs.docker.com/build/
- GitHub webhooks: https://docs.github.com/en/webhooks
- VS Code: https://code.visualstudio.com/docs

**Next separate phase:** Prometheus, Grafana, Alertmanager, TLS, backups, image scanning, and production hardening.
