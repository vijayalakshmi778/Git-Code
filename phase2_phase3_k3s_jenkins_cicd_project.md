# Phase 2 and Phase 3 — K3s Cluster, Jenkins CI/CD and Application Deployment

This guide continues directly from **Phase 1 — Create Three New AWS EC2 Servers**. It uses the exact server names, key pair and security group from Phase 1. Do not create new EC2 instances.

## Project architecture

| EC2 name | Hostname | Role |
|---|---|---|
| Jenkins server | `jenkins-server` | Jenkins, Docker and kubectl |
| Kubernetes server | `k3s-server` | K3s control plane |
| Kubernetes worker | `k3s-worker` | Runs application pods |

Use the private IP addresses recorded in Phase 1 for server-to-server communication.

Keep these values ready:

- `<K3S_SERVER_PRIVATE_IP>` — private IP of `k3s-server`
- `<K3S_SERVER_PUBLIC_IP>` — public IP of `k3s-server`
- `<K3S_WORKER_PUBLIC_IP>` — public IP of `k3s-worker`
- `<JENKINS_PUBLIC_IP>` — public IP of `jenkins-server`
- `<DOCKERHUB_USERNAME>` — your Docker Hub username
- `<GITHUB_REPOSITORY_URL>` — your GitHub repository URL

**Run each command on the server specified in its step.** This guide does not install monitoring yet. Prometheus and Grafana come after the cluster and pipeline work.

---

# Phase 2 — Install and configure K3s

## Step 1. Connect to k3s-server

On Windows PowerShell:

```powershell
cd $HOME\.ssh
ssh -i .\devops-project-key.pem ubuntu@<K3S_SERVER_PUBLIC_IP>
```

Verify:

```bash
hostname
```

Expected: `k3s-server`.

## Step 2. Install K3s server

Run on **k3s-server only**:

```bash
curl -sfL https://get.k3s.io | sh -
```

K3s includes its own container runtime and default networking. Do not separately install Docker, containerd or Flannel on the Kubernetes nodes.

## Step 3. Verify K3s server

```bash
sudo systemctl status k3s
```

Press `q` to exit the status screen.

```bash
sudo k3s kubectl get nodes
```

The server node should become `Ready`. If it is still starting, wait briefly and check again.

## Step 4. Copy the worker join token

Run on **k3s-server**:

```bash
sudo cat /var/lib/rancher/k3s/server/node-token
```

Copy the complete token and keep it private. You need it in Step 7. Never put it in GitHub.

## Step 5. Connect to k3s-worker

Open another PowerShell window:

```powershell
ssh -i .\devops-project-key.pem ubuntu@<K3S_WORKER_PUBLIC_IP>
```

Verify:

```bash
hostname
```

Expected: `k3s-worker`.

## Step 6. Join the worker to the cluster

Run on **k3s-worker**. Replace the private IP and token placeholders:

```bash
curl -sfL https://get.k3s.io | K3S_URL=https://<K3S_SERVER_PRIVATE_IP>:6443 K3S_TOKEN='<PASTE_NODE_TOKEN_HERE>' sh -
```

Use the full token from Step 4. Keep the single quotes around it.

## Step 7. Verify both nodes

Return to the **k3s-server** terminal:

```bash
sudo k3s kubectl get nodes -o wide
```

You should see two nodes, both `Ready`: the K3s server and worker. The exact node names are based on the hostnames.

If the worker does not join, use the troubleshooting section before continuing.

## Step 8. Create the project namespace

On **k3s-server**:

```bash
sudo k3s kubectl create namespace devops-demo
sudo k3s kubectl get namespaces
```

## Step 9. Check the cluster

```bash
sudo k3s kubectl get nodes
sudo k3s kubectl get pods -A
```

Wait for the system pods to start. Phase 2 is complete when both nodes are Ready and the `devops-demo` namespace exists.

---

# Phase 3 — Jenkins CI/CD and application deployment

## Part A — Install Jenkins, Docker and kubectl

### Step 10. Connect to jenkins-server

From Windows PowerShell:

```powershell
ssh -i .\devops-project-key.pem ubuntu@<JENKINS_PUBLIC_IP>
```

Verify:

```bash
hostname
```

Expected: `jenkins-server`.

### Step 11. Install Java

Run on **jenkins-server**:

```bash
sudo apt update
sudo apt install -y fontconfig openjdk-21-jre
java -version
```

### Step 12. Install Jenkins

```bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
```

```bash
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo mkdir -p /etc/apt/keyrings

sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key

```

```bash
sudo apt update
sudo apt install -y jenkins
sudo systemctl enable --now jenkins
sudo systemctl status jenkins
```

Press `q` to exit the status screen.

### Step 13. Open Jenkins in your browser

In AWS EC2:

1. Open **Security Groups**.
2. Select `devops-project-sg`.
3. Edit inbound rules and add Custom TCP port `8080`, source **My IP**.
4. Save.

Open:

```text
http://<JENKINS_PUBLIC_IP>:8080
```

Do not expose port 8080 to `0.0.0.0/0`.

### Step 14. Unlock Jenkins

On **jenkins-server**:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Copy the password into the browser. Select **Install suggested plugins**, create your administrator account and finish setup.

### Step 15. Install Docker

On **jenkins-server**:

```bash
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
sudo docker --version
```

Docker group membership gives powerful host privileges. Use this only on your dedicated learning server and restrict Jenkins access.

### Step 16. Install kubectl

On **jenkins-server**:

```bash
KUBECTL_VERSION="$(curl -L -s https://dl.k8s.io/release/stable.txt)"
curl -LO "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl
kubectl version --client
```

---

## Part B — Give Jenkins access to K3s

### Step 17. Prepare kubeconfig on k3s-server

Connect to **k3s-server**. Run:

```bash
sudo cp /etc/rancher/k3s/k3s.yaml /home/ubuntu/k3s.yaml
sudo chown ubuntu:ubuntu /home/ubuntu/k3s.yaml
chmod 600 /home/ubuntu/k3s.yaml
```

Exit the server:

```bash
exit
```

### Step 18. Copy kubeconfig to Windows

In Windows PowerShell, from the folder containing your key:

```powershell
scp -i .\devops-project-key.pem ubuntu@<K3S_SERVER_PUBLIC_IP>:/home/ubuntu/k3s.yaml .\k3s.yaml
```

### Step 19. Edit the kubeconfig server address

Open `k3s.yaml` in VS Code or Notepad. Find:

```yaml
server: https://127.0.0.1:6443
```

Change it to the K3s server's **private IP**:

```yaml
server: https://<K3S_SERVER_PRIVATE_IP>:6443
```

Save the file. Do not share it; it contains cluster administrator credentials.

### Step 20. Add kubeconfig as a Jenkins credential

In Jenkins:

1. Open **Manage Jenkins → Credentials**.
2. Open the global credentials store.
3. Select **Add Credentials**.
4. Kind: **Secret file**.
5. Upload the edited `k3s.yaml`.
6. ID: `k3s-kubeconfig`.
7. Save.

After confirming it is saved, delete the local copy from Windows if it is no longer needed:

```powershell
Remove-Item .\k3s.yaml
```

### Step 21. Confirm the AWS API rule

In `devops-project-sg`, confirm TCP port `6443` has the same security group as its source. This allows Jenkins to contact the K3s API over the private network. Never expose port 6443 publicly.

---

## Part C — Create the application and GitHub repository

### Step 22. Create a Docker Hub repository

1. Open https://hub.docker.com/
2. Sign in.
3. Create a repository named `devops-demo`.
4. For this exercise, set it to Public.

Your image name will be:

```text
<DOCKERHUB_USERNAME>/devops-demo
```

Create a Docker Hub access token with read/write permission. Keep it private; you will add it to Jenkins in Step 28.

### Step 23. Create a GitHub repository

Create a GitHub repository named `devops-demo`.

On your Windows computer, open PowerShell:

```powershell
mkdir devops-demo
cd devops-demo
code .
```

Create the following files in VS Code.

### Step 24. Create package.json

```json
{
  "name": "devops-demo",
  "version": "1.0.0",
  "description": "Sample app for Jenkins and K3s",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "test": "node --test"
  }
}
```

### Step 25. Create server.js

```javascript
const http = require("http");

const port = process.env.PORT || 3000;

const server = http.createServer((req, res) => {
  if (req.url === "/healthz") {
    res.writeHead(200, { "Content-Type": "text/plain" });
    return res.end("OK");
  }

  res.writeHead(200, { "Content-Type": "text/html" });
  res.end("<h1>Successfully deployed using Jenkins and K3s!</h1>");
});

server.listen(port, "0.0.0.0", () => {
  console.log(`Server running on port ${port}`);
});
```

### Step 26. Create server.test.js

```javascript
const test = require("node:test");
const assert = require("node:assert");

test("basic application test", () => {
  assert.strictEqual(1 + 1, 2);
});
```

### Step 27. Create Dockerfile

```dockerfile
FROM node:24-alpine

WORKDIR /app

COPY package.json ./
COPY server.js ./

EXPOSE 3000

CMD ["npm", "start"]
```

Create `.dockerignore`:

```text
.git
node_modules
npm-debug.log
```

### Step 28. Create Kubernetes deployment file

Create a folder named `k8s`. Inside it, create `deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: devops-demo
  namespace: devops-demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: devops-demo
  template:
    metadata:
      labels:
        app: devops-demo
    spec:
      containers:
        - name: devops-demo
          image: DOCKERHUB_USERNAME/devops-demo:latest
          ports:
            - containerPort: 3000
          readinessProbe:
            httpGet:
              path: /healthz
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: devops-demo-service
  namespace: devops-demo
spec:
  type: NodePort
  selector:
    app: devops-demo
  ports:
    - port: 3000
      targetPort: 3000
      nodePort: 30080
```

Replace `DOCKERHUB_USERNAME` with your actual Docker Hub username and save.

### Step 29. Create Jenkinsfile

Create a file named exactly `Jenkinsfile` in the project root:

```groovy
pipeline {
    agent any

    environment {
        IMAGE_NAME = '<DOCKERHUB_USERNAME>/devops-demo'
        KUBE_NAMESPACE = 'devops-demo'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test') {
            steps {
                sh 'node --test'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$BUILD_NUMBER .'
                sh 'docker tag $IMAGE_NAME:$BUILD_NUMBER $IMAGE_NAME:latest'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-login',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    sh '''
                        echo "$DOCKER_TOKEN" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push "$IMAGE_NAME:$BUILD_NUMBER"
                        docker push "$IMAGE_NAME:latest"
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to K3s') {
            steps {
                withCredentials([file(
                    credentialsId: 'k3s-kubeconfig',
                    variable: 'KUBECONFIG_FILE'
                )]) {
                    sh '''
                        export KUBECONFIG="$KUBECONFIG_FILE"
                        kubectl apply -f k8s/deployment.yaml
                        kubectl -n "$KUBE_NAMESPACE" set image deployment/devops-demo devops-demo="$IMAGE_NAME:$BUILD_NUMBER"
                        kubectl -n "$KUBE_NAMESPACE" rollout status deployment/devops-demo --timeout=180s
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
    }
}
```

Replace `<DOCKERHUB_USERNAME>` with your real Docker Hub username.

### Step 30. Push project to GitHub

In the VS Code terminal, from the project folder:

```powershell
git init
git add .
git commit -m "Initial DevOps demo application"
git branch -M main
git remote add origin <GITHUB_REPOSITORY_URL>
git push -u origin main
```

Replace the repository URL. Authenticate with GitHub if prompted.

Your repository should look like:

```text
devops-demo/
├── Dockerfile
├── .dockerignore
├── Jenkinsfile
├── package.json
├── server.js
├── server.test.js
└── k8s/
    └── deployment.yaml
```

---

## Part D — Configure Jenkins and run the pipeline

### Step 31. Add Docker Hub credentials

In Jenkins, open **Manage Jenkins → Credentials → global → Add Credentials**.

- Kind: **Username with password**
- Username: Docker Hub username
- Password: Docker Hub access token
- ID: `dockerhub-login`
- Description: `Docker Hub access token`

Save. Do not put the token in the Jenkinsfile or GitHub.

### Step 32. Create a Pipeline job

1. In Jenkins, select **New Item**.
2. Name: `devops-demo-pipeline`.
3. Select **Pipeline**, then **OK**.
4. Under Pipeline, choose **Pipeline script from SCM**.
5. SCM: **Git**.
6. Repository URL: your GitHub repository URL.
7. If private, select the GitHub credential; public repositories may not need one.
8. Branch: `*/main`.
9. Script Path: `Jenkinsfile`.
10. Save.

### Step 33. Run the pipeline

1. Open `devops-demo-pipeline`.
2. Select **Build Now**.
3. Open the build and select **Console Output**.

Expected stages:

1. Checkout
2. Test
3. Build Docker Image
4. Push to Docker Hub
5. Deploy to K3s

The first run may take several minutes while Docker downloads the base image. If a stage fails, inspect Console Output and fix that error before rerunning.

---

## Part E — Verify the application

### Step 34. Check pods and service

Connect to **k3s-server** and run:

```bash
sudo k3s kubectl get pods -n devops-demo -o wide
sudo k3s kubectl get deployment -n devops-demo
sudo k3s kubectl get service -n devops-demo
```

You should see two application pods in `Running` and `Ready` status. The service should use NodePort `30080`.

### Step 35. Allow NodePort access from your IP

In AWS, edit `devops-project-sg` and add:

- Type: Custom TCP
- Port: `30080`
- Source: My IP

Save. Do not expose this port to the whole internet.

### Step 36. Open the website

In your browser, open:

```text
http://<K3S_WORKER_PUBLIC_IP>:30080
```

Expected message:

```text
Successfully deployed using Jenkins and K3s!
```

### Step 37. Test another deployment

1. Change the message in `server.js`.
2. Save.
3. In the VS Code terminal, run:

```powershell
git add .
git commit -m "Update website message"
git push
```

4. In Jenkins, open `devops-demo-pipeline` and select **Build Now**.
5. After a successful pipeline, refresh the website.

The new message should appear. This confirms the basic CI/CD workflow:

```text
VS Code → GitHub → Jenkins → Docker image → Docker Hub → K3s → Application
```

---

# Troubleshooting

## Worker does not join

On `k3s-worker`:

```bash
sudo systemctl status k3s-agent
sudo journalctl -u k3s-agent -n 100 --no-pager
```

Check the K3s server private IP, token and TCP 6443 rule. On `k3s-server`:

```bash
sudo systemctl status k3s
sudo k3s kubectl get nodes
```

## Jenkins cannot reach Kubernetes

Check that:
- The kubeconfig uses the K3s server private IP, not `127.0.0.1`.
- TCP 6443 is allowed from the same security group.
- The Jenkins credential ID is exactly `k3s-kubeconfig`.
- The kubeconfig file was uploaded without being truncated.

## Docker permission denied

On `jenkins-server`:

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
sudo systemctl status docker
```

If it still fails, check:

```bash
sudo -u jenkins -H docker version
```

## Docker Hub push fails

Check the `dockerhub-login` credential, username, access token permissions, repository name and image name.

## Pods show ImagePullBackOff

On `k3s-server`:

```bash
sudo k3s kubectl describe pods -n devops-demo
```

Check that the image name in `deployment.yaml` is your real Docker Hub username and repository. Confirm the image was pushed successfully.

## Website does not open

On `k3s-server`:

```bash
sudo k3s kubectl get pods -n devops-demo -o wide
sudo k3s kubectl get svc -n devops-demo
```

Check pod readiness, NodePort `30080`, the worker public IP and the AWS inbound rule for TCP 30080 from your IP.

---

# Completion checklist

## Phase 2 — K3s

- [ ] K3s installed on `k3s-server`.
- [ ] Worker joined from `k3s-worker`.
- [ ] Both nodes show `Ready`.
- [ ] `devops-demo` namespace created.

## Phase 3 — Jenkins and CI/CD

- [ ] Jenkins installed on `jenkins-server`.
- [ ] Jenkins dashboard opens on port 8080 from your IP.
- [ ] Docker and kubectl installed on `jenkins-server`.
- [ ] Jenkins credential `k3s-kubeconfig` added.
- [ ] Docker Hub repository and `dockerhub-login` credential created.
- [ ] Application files pushed to GitHub.
- [ ] Jenkins Pipeline job created.
- [ ] Pipeline tests the app, builds and pushes the image, and deploys to K3s.
- [ ] Two application pods are Running and Ready.
- [ ] Website opens on the worker NodePort.
- [ ] A second code change deploys successfully.

## Monitoring — Next extension

Monitoring is not part of these two phases. After the cluster and CI/CD pipeline work, add Prometheus, Grafana and Node Exporter.

## Important notes

- Keep the `.pem` file, K3s token, kubeconfig and Docker Hub token private.
- Restrict SSH, Jenkins port 8080 and NodePort 30080 to your own IP for this learning project.
- Never expose Kubernetes API port 6443 publicly.
- Stop or terminate EC2 instances when you do not need them. EBS and other resources may still incur charges.
- This is a learning environment, not production. The single K3s server is a control-plane single point of failure; Jenkins and the sample application are not configured for production high availability.
