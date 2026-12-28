# Phase 3 – Monitoring, Logging, Security and High Availability Readiness

## Project architecture

This guide continues the existing six-server AWS EC2 project:

| Server group | Quantity | Purpose |
|---|---:|---|
| Kubernetes control-plane | 3 | Kubernetes API, scheduler, controller manager and stacked etcd |
| Kubernetes workers | 2 | Run application and observability workloads |
| Jenkins | 1 | CI/CD automation |

Existing design assumptions:

- Ubuntu 24.04 on EC2.
- Kubernetes cluster created in Phase 2 using kubeadm.
- Flannel CNI.
- Application namespace: `devops-demo`.
- Sample Node.js application listens on port `3000`.
- Jenkins deploys using a restricted Kubernetes ServiceAccount, not `admin.conf`.
- Docker Hub is the image registry.
- An AWS internal Network Load Balancer provides the Kubernetes API endpoint.
- NGINX Ingress is the planned ingress controller.

> **Important:** Complete and verify Phase 2 before starting. The application must deploy successfully through Jenkins. Keep the Kubernetes version, Helm version, chart versions and container image versions pinned rather than using unreviewed `latest` tags.

---

# 1. Phase 3 outcomes

By the end of this phase, you should be able to:

1. Monitor node, pod and application health.
2. View metrics in Grafana dashboards.
3. Receive alerts when important components fail.
4. Collect and search application and Kubernetes logs.
5. Apply practical Kubernetes security controls.
6. Expose the application through Ingress and HTTPS.
7. Back up etcd and important cluster configuration.
8. Run controlled failure tests and document recovery behavior.

This phase adds observability and operational controls. It does not by itself guarantee production readiness. Capacity planning, tested backups, access governance, patching and incident procedures are also required.

---

# 2. Pre-flight checks

Run the following from the machine where `kubectl` is configured as a cluster administrator.

```bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl get deployments -n devops-demo
kubectl get services -n devops-demo
kubectl rollout status deployment/ha-demo-app -n devops-demo
```

If your Deployment has a different name, substitute the actual name.

Check cluster and client versions:

```bash
kubectl version
kubectl get nodes -o custom-columns=NAME:.metadata.name,VERSION:.status.nodeInfo.kubeletVersion
```

Check available worker capacity:

```bash
kubectl top nodes
kubectl top pods -A
```

If `kubectl top` does not work, Metrics Server may not be installed. Install or repair it before proceeding with resource dashboards.

Check that Helm is installed:

```bash
helm version
```

If Helm is missing, install it using the official Helm installation instructions:
https://helm.sh/docs/intro/install/

Record the versions used in your project notes. Do not upgrade Kubernetes or the CNI as part of this phase unless you have a separate tested upgrade plan.

---

# 3. Create an operations namespace

Create a dedicated namespace for monitoring components:

```bash
kubectl create namespace monitoring
kubectl label namespace monitoring pod-security.kubernetes.io/enforce=baseline
kubectl get namespace monitoring --show-labels
```

Some monitoring charts create components that require permissions or settings beyond the Baseline Pod Security Standard. If a chart fails admission, inspect the exact rejected resource and apply the narrowest justified exception. Do not disable admission controls cluster-wide.

---

# 4. Install Prometheus, Grafana and Alertmanager

For this project, use the Prometheus Community `kube-prometheus-stack` Helm chart. It bundles Prometheus Operator, Prometheus, Grafana, Alertmanager and common Kubernetes monitoring rules.

## 4.1 Add the Helm repository

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm search repo prometheus-community/kube-prometheus-stack
```

Review available chart versions:

```bash
helm search repo prometheus-community/kube-prometheus-stack --versions | head -20
```

Choose a chart version compatible with your Kubernetes version and pin it in the install command. Do not blindly copy a chart version from an old tutorial.

## 4.2 Create a values file

On the administrator workstation, create `monitoring-values.yaml`:

```yaml
grafana:
  enabled: true
  persistence:
    enabled: true
    size: 5Gi
  service:
    type: ClusterIP

prometheus:
  prometheusSpec:
    retention: 10d
    retentionSize: "10GB"
    storageSpec:
      volumeClaimTemplate:
        spec:
          accessModes:
            - ReadWriteOnce
          resources:
            requests:
              storage: 20Gi

alertmanager:
  alertmanagerSpec:
    storage:
      volumeClaimTemplate:
        spec:
          accessModes:
            - ReadWriteOnce
          resources:
            requests:
              storage: 5Gi

kubeStateMetrics:
  enabled: true

nodeExporter:
  enabled: true
```

Storage sizes are starting values for a lab, not capacity recommendations. Confirm that your cluster has a working StorageClass and sufficient disk capacity:

```bash
kubectl get storageclass
kubectl get persistentvolumes
kubectl get persistentvolumeclaims -A
```

If no default StorageClass exists, configure an appropriate persistent storage solution for your AWS environment before installing the chart. Do not assume that a PVC will bind automatically.

## 4.3 Install the chart

Replace `<CHART_VERSION>` with the version you selected:

```bash
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --version <CHART_VERSION> \
  --values monitoring-values.yaml \
  --wait
```

Check the release and resources:

```bash
helm list -n monitoring
kubectl get pods -n monitoring -o wide
kubectl get pvc -n monitoring
kubectl get servicemonitors -A
```

Wait until the Prometheus, Grafana and Alertmanager pods are Ready.

If a pod is Pending, inspect storage and scheduling:

```bash
kubectl describe pod <POD_NAME> -n monitoring
kubectl describe pvc <PVC_NAME> -n monitoring
kubectl get events -n monitoring --sort-by=.lastTimestamp
```

## 4.4 Open Grafana safely

For a lab, use port forwarding rather than exposing Grafana publicly:

```bash
kubectl port-forward svc/monitoring-grafana 3000:80 -n monitoring
```

Open this address on the same machine running the port-forward:

```text
http://localhost:3000
```

Retrieve the initial admin password:

```bash
kubectl get secret monitoring-grafana \
  -n monitoring \
  -o jsonpath="{.data.admin-password}" | base64 --decode
echo
```

The default username is commonly `admin`; verify the chart configuration if it differs.

Immediately change the initial password and store it in an approved password manager. Do not put passwords in Git, shell scripts, screenshots or training notes.

## 4.5 Explore dashboards

In Grafana, inspect the dashboards provisioned by the chart. Locate dashboards for:

- Kubernetes / Compute Resources / Cluster
- Kubernetes / Compute Resources / Namespace
- Kubernetes / Compute Resources / Pod
- Node Exporter / Nodes
- Kubernetes control plane components, where metrics are available

Record the following during normal application traffic:

- CPU and memory utilization per node.
- Pod restarts.
- Desired versus available replicas.
- Node Ready status.
- Persistent volume usage.
- API server and etcd health metrics, where exposed.

---

# 5. Configure useful alerts

The `kube-prometheus-stack` chart includes many default alerting rules. First inspect which rules are loaded:

```bash
kubectl get prometheusrules -n monitoring
kubectl get alertmanagers -n monitoring
```

Open Alertmanager through a temporary port-forward:

```bash
kubectl port-forward svc/monitoring-kube-prometheus-alertmanager 9093:9093 -n monitoring
```

Open:

```text
http://localhost:9093
```

## 5.1 Add project-specific alert rules

Create `project-alerts.yaml`:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: project-alerts
  namespace: monitoring
  labels:
    release: monitoring
spec:
  groups:
    - name: project.application
      rules:
        - alert: DemoApplicationUnavailable
          expr: |
            kube_deployment_status_replicas_available{
              namespace="devops-demo",
              deployment="ha-demo-app"
            } < 1
          for: 2m
          labels:
            severity: critical
          annotations:
            summary: "Demo application has no available replicas"
            description: "The ha-demo-app Deployment has had fewer than one available replica for two minutes."

        - alert: DemoApplicationPodRestarts
          expr: |
            increase(
              kube_pod_container_status_restarts_total{
                namespace="devops-demo"
              }[10m]
            ) > 2
          for: 2m
          labels:
            severity: warning
          annotations:
            summary: "Application container restart increase"
            description: "A container in devops-demo has restarted more than twice in ten minutes."
```

Important:
- Confirm your actual Deployment name. If it is not `ha-demo-app`, change the expression.
- The `release: monitoring` label must match the Helm release label selector. If your chart configuration uses a different selector, update the label accordingly.
- These are starter rules. Validate each expression in Prometheus before relying on it.

Apply the rule:

```bash
kubectl apply -f project-alerts.yaml
kubectl get prometheusrule project-alerts -n monitoring
```

## 5.2 Configure alert notifications

Alertmanager needs a receiver to deliver notifications. Choose an approved destination such as an operations email address or a supported messaging integration.

Do not paste SMTP passwords, API tokens or webhook secrets into a values file committed to Git. Store credentials in Kubernetes Secrets or your organization's secret manager and configure the chart to reference them.

Before enabling notifications:
1. Confirm the recipient and escalation policy.
2. Send a test notification.
3. Verify that severity and alert details are readable.
4. Document who acknowledges and resolves alerts.

---

# 6. Centralized logging with Loki and Grafana Alloy

Prometheus stores metrics; it is not a general-purpose log store. Use Loki for logs and Grafana Alloy to collect and forward them.

Promtail has reached end of life. For a new deployment, use Grafana Alloy rather than starting a new Promtail installation.

## 6.1 Review storage requirements

Loki needs persistent storage appropriate to the selected deployment mode. For a small teaching cluster, a single-binary Loki deployment can be used for learning, but it is not a highly available production logging architecture.

Before installation, decide:
- How many days of logs to retain.
- Expected log volume per day.
- Persistent volume size and storage class.
- Whether logs may contain personal, customer or secret data.
- Who is allowed to query logs.

Do not send credentials, access tokens or sensitive personal data to logs.

## 6.2 Install Loki

Add the Grafana Helm repository:

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
helm search repo grafana/loki --versions | head -20
```

Review the current chart documentation and choose a chart version and deployment mode supported by that chart. Loki chart values have changed over time; do not assume values from an older tutorial remain valid.

For a lab, configure Loki in single-binary mode with persistent storage, using the exact values schema for the pinned chart version. Validate the configuration before installation:

```bash
helm show values grafana/loki --version <LOKI_CHART_VERSION> > loki-chart-defaults.yaml
```

Create `loki-values.yaml` based on that version's documented single-binary configuration. Ensure persistence is enabled and set an appropriate PVC size.

Install:

```bash
helm upgrade --install loki grafana/loki \
  --namespace monitoring \
  --version <LOKI_CHART_VERSION> \
  --values loki-values.yaml \
  --wait
```

Check:

```bash
kubectl get pods -n monitoring
kubectl get pvc -n monitoring
kubectl get services -n monitoring
```

If the chart version you selected no longer supports the single-binary mode or requires object storage, follow that version's documented deployment mode instead. Do not apply an old example values file blindly.

## 6.3 Install Grafana Alloy

Review the current Grafana Alloy chart and configuration documentation:

- https://grafana.com/docs/alloy/latest/
- https://grafana.com/docs/alloy/latest/collect/

Install Alloy using the official chart and a version-pinned configuration. Configure it to:
- Discover Kubernetes pods.
- Read container logs from the worker nodes.
- Attach useful labels such as namespace, pod, container and node.
- Forward logs to the internal Loki service.
- Avoid collecting sensitive namespaces or files unnecessarily.

The exact Alloy chart values and River configuration depend on the chart version and Loki service name. Validate them against the official documentation for the pinned release.

After installation:

```bash
kubectl get pods -n monitoring -o wide
kubectl logs daemonset/<ALLOY_DAEMONSET_NAME> -n monitoring --tail=100
```

If Alloy is installed as a Deployment rather than a DaemonSet, inspect the relevant Deployment instead.

## 6.4 Add Loki as a Grafana data source

In Grafana:
1. Open **Connections → Data sources**.
2. Add **Loki**.
3. Use the in-cluster Loki gateway or query service URL shown by:

```bash
kubectl get services -n monitoring
```

4. Save and test the connection.
5. Open **Explore** and query logs by namespace and pod labels.

Use the actual service DNS name and port returned by your cluster. Do not guess the service name.

Example LogQL query after confirming the labels:

```text
{namespace="devops-demo"}
```

---

# 7. Apply Kubernetes security controls

Security changes should be tested in a non-production environment first. Keep a working administrator session available while changing access policies.

## 7.1 Review current RBAC

```bash
kubectl get clusterrolebindings
kubectl get rolebindings -A
kubectl get serviceaccounts -A
```

Check what the Jenkins deployment identity can do:

```bash
kubectl auth can-i --list \
  --as=system:serviceaccount:devops-demo:jenkins-deployer \
  -n devops-demo
```

The ServiceAccount name and namespace must match Phase 2. Do not grant `cluster-admin` to Jenkins.

## 7.2 Verify Jenkins least privilege

The Jenkins deployment identity should only have the permissions required to update the application in `devops-demo`.

Test expected permissions:

```bash
kubectl auth can-i get deployments \
  --as=system:serviceaccount:devops-demo:jenkins-deployer \
  -n devops-demo

kubectl auth can-i patch deployments \
  --as=system:serviceaccount:devops-demo:jenkins-deployer \
  -n devops-demo

kubectl auth can-i create deployments \
  --as=system:serviceaccount:devops-demo:jenkins-deployer \
  -n devops-demo

kubectl auth can-i delete namespaces \
  --as=system:serviceaccount:devops-demo:jenkins-deployer
```

The last check should return `no`. Remove any permissions that are not needed by the pipeline.

## 7.3 Enforce non-root application containers

Review the current application Deployment:

```bash
kubectl get deployment ha-demo-app -n devops-demo -o yaml
```

Update the Pod and container security context to use a non-root user compatible with your image. A starting example is:

```yaml
spec:
  template:
    spec:
      securityContext:
        runAsNonRoot: true
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: ha-demo-app
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL
```

This is a fragment, not a complete Deployment. Merge it into the correct levels of your existing manifest. The application image may need a non-root user and writable temporary directories. Test the application before rolling the change out.

Apply and verify:

```bash
kubectl apply -f k8s/deployment.yaml
kubectl rollout status deployment/ha-demo-app -n devops-demo
kubectl get pods -n devops-demo
```

## 7.4 Apply namespace Pod Security labels

For the application namespace, begin with Baseline:

```bash
kubectl label namespace devops-demo \
  pod-security.kubernetes.io/enforce=baseline \
  pod-security.kubernetes.io/audit=restricted \
  pod-security.kubernetes.io/warn=restricted \
  --overwrite
```

Review warnings and fix the application manifest. Only move enforcement to `restricted` after all workloads in the namespace meet its requirements.

## 7.5 Add a NetworkPolicy

NetworkPolicies only work if the installed CNI enforces them. Verify Flannel's NetworkPolicy support in your cluster; standard Flannel deployments do not enforce Kubernetes NetworkPolicy by themselves. If the CNI does not enforce policies, select and deploy a compatible policy engine as a separately planned change.

Example policy allowing ingress to the application only from pods labelled as ingress controllers:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ingress-controller
  namespace: devops-demo
spec:
  podSelector:
    matchLabels:
      app: ha-demo-app
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingress-nginx
      ports:
        - protocol: TCP
          port: 3000
```

Confirm the actual application pod labels, namespace and container port before applying. This policy restricts ingress but does not define egress access. Add only the egress rules the application requires.

```bash
kubectl apply -f k8s/network-policy.yaml
kubectl get networkpolicy -n devops-demo
```

Test the application route after applying. If traffic fails, inspect the CNI policy enforcement and ingress-controller namespace labels.

## 7.6 Scan container images

Add image scanning to the CI pipeline using a maintained scanner such as Trivy. Pin the scanner version and define a vulnerability policy with your team.

A basic local scan example:

```bash
trivy image DOCKERHUB_USERNAME/ha-demo-app:<IMAGE_TAG>
```

Do not automatically fail builds on every finding without first defining severity thresholds, exception handling and a process for updating base images. Never place registry credentials in the command line or source repository.

---

# 8. Configure Ingress and HTTPS

Only perform this section after NGINX Ingress is installed and healthy.

## 8.1 Verify the ingress controller

```bash
kubectl get pods -n ingress-nginx
kubectl get services -n ingress-nginx
kubectl get ingressclass
```

The AWS network configuration must allow the intended client traffic to reach the ingress controller. Do not expose the Kubernetes API or Grafana publicly just to make the application accessible.

## 8.2 Create an Ingress resource

Create or update `k8s/ingress.yaml`. Replace the hostname with a DNS name you control:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ha-demo-app
  namespace: devops-demo
spec:
  ingressClassName: nginx
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: ha-demo-app
                port:
                  number: 80
```

Confirm the Service name and port:

```bash
kubectl get service -n devops-demo
```

Apply:

```bash
kubectl apply -f k8s/ingress.yaml
kubectl get ingress -n devops-demo
kubectl describe ingress ha-demo-app -n devops-demo
```

Create the appropriate DNS record pointing to the ingress controller's AWS-facing endpoint. Use a private DNS zone for internal-only applications.

## 8.3 Configure TLS

Use cert-manager with a supported ACME issuer or an organization-approved certificate authority. Follow the official cert-manager installation and issuer documentation:

https://cert-manager.io/docs/

For a public ACME certificate, the hostname must be publicly resolvable and the selected challenge method must be reachable. For private/internal hostnames, use an appropriate private CA or organizational certificate process.

After cert-manager is configured, add a TLS section to the Ingress:

```yaml
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - app.example.com
      secretName: ha-demo-app-tls
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: ha-demo-app
                port:
                  number: 80
```

Check certificate status:

```bash
kubectl get certificates -A
kubectl describe certificate ha-demo-app-tls -n devops-demo
kubectl get secret ha-demo-app-tls -n devops-demo
```

Do not claim HTTPS is working until a client verifies the certificate chain and hostname.

---

# 9. Back up etcd

The cluster uses stacked etcd on the three control-plane nodes. Backups are essential because control-plane availability does not replace disaster recovery.

## 9.1 Identify the etcd configuration

On a control-plane node:

```bash
sudo crictl ps | grep etcd
sudo ls -l /etc/kubernetes/manifests/etcd.yaml
```

Inspect the etcd manifest to identify the actual certificate and endpoint paths. Do not assume certificate paths if your kubeadm configuration differs.

## 9.2 Create a snapshot

On a control-plane node, use the etcdctl version compatible with the etcd version in your cluster. The kubeadm-managed etcd certificates are commonly under `/etc/kubernetes/pki/etcd/`, but verify the manifest before running the command.

Example for a typical kubeadm layout:

```bash
sudo ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  snapshot save /var/backups/etcd-snapshot.db
```

Create the backup directory first:

```bash
sudo mkdir -p /var/backups
sudo chmod 700 /var/backups
```

Verify the snapshot:

```bash
sudo ETCDCTL_API=3 etcdctl snapshot status \
  /var/backups/etcd-snapshot.db --write-out=table
```

If the command fails, check the etcd version, endpoint, certificate paths and permissions. Do not copy a snapshot command from a different Kubernetes installation without checking these values.

## 9.3 Store backups off the control-plane node

A snapshot stored only on the node it protects is not a sufficient backup.

Copy the snapshot to a protected location, such as an encrypted S3 bucket with:
- Block Public Access enabled.
- Least-privilege IAM permissions.
- Encryption at rest.
- Versioning or an appropriate retention policy.
- Access logging and restricted deletion permissions.

Use an EC2 instance role where possible instead of long-lived access keys. Do not put AWS credentials in scripts or Git.

Example upload, assuming AWS CLI and an approved bucket are configured:

```bash
aws s3 cp /var/backups/etcd-snapshot.db \
  s3://YOUR-PRIVATE-BUCKET/etcd/etcd-snapshot-$(date +%F-%H%M).db
```

Confirm the uploaded object exists and that the role cannot access unrelated buckets.

## 9.4 Back up configuration

Back up the following securely:
- `/etc/kubernetes/` configuration and certificates, according to your security policy.
- kubeadm configuration.
- CNI configuration and manifests.
- Application manifests and Helm values.
- Jenkins pipeline source and configuration-as-code, if used.
- DNS, load balancer and security group configuration.

Kubernetes certificates and kubeconfig files are sensitive. Encrypt backups, restrict access and define a retention period.

## 9.5 Test recovery in a separate environment

Do not test a restore on the active cluster. Build a separate recovery environment and follow the Kubernetes/etcd documentation for the exact versions in use:

https://etcd.io/docs/

Record:
- Snapshot creation time.
- Snapshot verification result.
- Restore procedure and required files.
- Time taken to restore.
- Application and cluster checks after restoration.

A backup is not proven until a restore has been tested.

---

# 10. High-availability validation

Run controlled tests only when you have permission and a maintenance window. Do not terminate production EC2 instances as an experiment.

## 10.1 Verify control-plane health

```bash
kubectl get nodes -o wide
kubectl get --raw='/readyz?verbose'
kubectl get pods -n kube-system -o wide
```

Confirm all three control-plane nodes are Ready and etcd is healthy using the etcd health checks appropriate for your version.

## 10.2 Test application pod recovery

Delete one application pod:

```bash
kubectl get pods -n devops-demo
kubectl delete pod <ONE_APPLICATION_POD> -n devops-demo
kubectl get pods -n devops-demo -w
```

Expected result: the Deployment controller creates a replacement pod and returns to the desired replica count.

## 10.3 Test worker maintenance

First confirm that the application has enough healthy replicas and that the PodDisruptionBudget is correct:

```bash
kubectl get pdb -n devops-demo
kubectl get pods -o wide -n devops-demo
```

Cordon a worker:

```bash
kubectl cordon <WORKER_NODE>
```

Drain only after reviewing what else runs on the node:

```bash
kubectl drain <WORKER_NODE> --ignore-daemonsets
```

Do not add `--delete-emptydir-data` unless you understand and accept the loss of data stored in `emptyDir` volumes. Drain can be blocked by PodDisruptionBudgets; investigate rather than bypassing protection.

After the test, uncordon:

```bash
kubectl uncordon <WORKER_NODE>
kubectl get nodes
```

Confirm application availability and pod placement.

## 10.4 Test control-plane endpoint resilience

The Kubernetes API endpoint should use the AWS internal Network Load Balancer created in Phase 2.

Verify:
- The API endpoint DNS name resolves.
- The NLB target group contains all intended control-plane targets.
- Target health checks report healthy.
- The Kubernetes API is reachable through the NLB endpoint.
- The kubeadm control-plane endpoint matches the endpoint used by cluster nodes and clients.

Do not stop a control-plane node until the other control-plane nodes and etcd quorum are healthy. With three etcd members, a majority of two is required. A single member failure can be tolerated; two member failures cannot.

Perform any node-failure test in a controlled lab window. After the test, confirm the API endpoint and etcd quorum recover.

## 10.5 Record test results

Use a table in your project report:

| Test | Expected behavior | Actual result | Pass/Fail |
|---|---|---|---|
| Delete one application pod | Replacement pod becomes Ready | Record result | |
| Cordon and drain one worker | Workloads reschedule within capacity | Record result | |
| One control-plane node unavailable | API remains available through surviving quorum and endpoint | Record result | |
| Application container crash | Kubernetes restarts/replaces container | Record result | |
| etcd snapshot verification | Snapshot status reports valid | Record result | |
| Restore in separate environment | Cluster and application recover | Record result | |
| Prometheus alert test | Alert becomes firing and notification is received | Record result | |
| Loki log query | Application logs can be found | Record result | |

---

# 11. Operational runbook

Create a small runbook for common incidents.

## Application is unavailable

```bash
kubectl get pods -n devops-demo -o wide
kubectl get deployment,service,ingress -n devops-demo
kubectl describe deployment ha-demo-app -n devops-demo
kubectl get events -n devops-demo --sort-by=.lastTimestamp
kubectl logs deployment/ha-demo-app -n devops-demo --all-containers=true --tail=100
```

Check:
- Pod readiness and restart count.
- Deployment replica count.
- Service selector and endpoints.
- Ingress controller health.
- Recent Jenkins deployment.

## A node is NotReady

```bash
kubectl describe node <NODE_NAME>
kubectl get pods -A -o wide
```

Connect to the node and inspect:

```bash
sudo systemctl status kubelet
sudo journalctl -u kubelet -n 100 --no-pager
df -h
free -h
```

Check network connectivity, disk pressure, memory pressure, container runtime and kubelet logs.

## Jenkins deployment fails

Check:
- Jenkins build console output.
- Docker registry credentials.
- Image tag and image pull status.
- Kubernetes API endpoint connectivity.
- Jenkins ServiceAccount token validity.
- RBAC permissions in `devops-demo`.

Do not solve a permissions problem by granting `cluster-admin`.

## Monitoring data disappears

Check:
- Prometheus and Loki pod status.
- PVC status and storage capacity.
- Pod restart history.
- Storage backend health.
- Retention configuration.

---

# 12. Completion checklist

Mark each item only after you have tested it.

- [ ] All five Kubernetes nodes are Ready.
- [ ] The application is deployed through Jenkins.
- [ ] Prometheus is collecting node and Kubernetes metrics.
- [ ] Grafana dashboards display cluster and application metrics.
- [ ] Alertmanager is receiving alerts.
- [ ] A test notification reaches the configured destination.
- [ ] Loki is storing logs persistently.
- [ ] Grafana can query application logs.
- [ ] Jenkins uses a restricted ServiceAccount.
- [ ] Application containers run as non-root where supported.
- [ ] Pod Security settings are enabled and tested.
- [ ] NetworkPolicy enforcement has been verified for the installed CNI.
- [ ] Image scanning is included in the CI process.
- [ ] Ingress routes to the application.
- [ ] HTTPS certificate is valid and verified.
- [ ] etcd snapshot is created and verified.
- [ ] Backup is copied to protected off-node storage.
- [ ] Restore has been tested in a separate environment.
- [ ] Pod recovery test passes.
- [ ] Worker maintenance test passes.
- [ ] Control-plane endpoint resilience test passes.
- [ ] Incident runbook and test evidence are documented.

---

# 13. Recommended learning and official references

Use official documentation as the source of truth. Pin versions and read the documentation matching the versions installed in your cluster.

- Kubernetes documentation: https://kubernetes.io/docs/
- kube-prometheus-stack chart: https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack
- Prometheus: https://prometheus.io/docs/
- Grafana: https://grafana.com/docs/grafana/latest/
- Loki: https://grafana.com/docs/loki/latest/
- Grafana Alloy: https://grafana.com/docs/alloy/latest/
- Helm: https://helm.sh/docs/
- Kubernetes Pod Security Standards: https://kubernetes.io/docs/concepts/security/pod-security-standards/
- Kubernetes NetworkPolicies: https://kubernetes.io/docs/concepts/services-networking/network-policies/
- cert-manager: https://cert-manager.io/docs/
- etcd: https://etcd.io/docs/
- Trivy: https://trivy.dev/latest/

---

# 14. What comes after Phase 3?

Once the checklist is complete, the next phase should focus on:

**Phase 4 – Advanced High Availability and Disaster Recovery**
- Controlled control-plane and worker failure simulations.
- etcd restore drills.
- Recovery Time Objective (RTO) and Recovery Point Objective (RPO) measurements.
- Load and stress testing.
- Resource requests, limits, autoscaling and capacity planning.
- Jenkins controller and configuration recovery.
- Documented incident response and rollback procedures.

Do not describe the project as highly available merely because it has three control-plane nodes. Demonstrate quorum behavior, API endpoint resilience, workload rescheduling, persistent storage behavior and a tested recovery process.
