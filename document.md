# OpenSearch on Kubernetes (kubeadm) - Complete Guide
**Setup:** 1 Master + 2 Worker Nodes | **Instance Type:** t2.medium (2 vCPU, 4GB RAM, 30GB storage)

---

## 📋 Table of Contents
1. [Prerequisites & Planning](#prerequisites)
2. [Kubernetes Cluster Setup](#kubernetes-setup)
3. [OpenSearch Installation](#opensearch-installation)
4. [Hands-on Exploration - All Concepts](#hands-on-exploration)
5. [Troubleshooting](#troubleshooting)

---

## SECTION 1: PREREQUISITES & PLANNING

### Architecture Overview
```
┌──────────────────────────────────────────────────────────────┐
│               Kubernetes Cluster (kubeadm)                   │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  Master Node (t2.medium - 2 vCPU, 4GB RAM, 30GB)            │
│  ├── Kubernetes Control Plane                               │
│  └── Can run workloads (taint removed)                       │
│                                                              │
│  Worker Node 1 (t2.medium)                                   │
│  ├── opensearch-cluster-master-0 (Master-eligible + Data)   │
│  └── PV: 10GB                                                │
│                                                              │
│  Worker Node 2 (t2.medium)                                   │
│  ├── opensearch-cluster-master-1 (Data)                     │
│  ├── opensearch-cluster-master-2 (Data)                     │
│  ├── opensearch-dashboards (UI)                             │
│  └── PVs: 10GB + 10GB                                        │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### Resource Allocation Plan
**Per OpenSearch Pod:**
- Memory Request: 1Gi
- Memory Limit: 2Gi
- CPU Request: 500m
- CPU Limit: 1000m
- Storage: 10Gi per node

**OpenSearch Dashboard:**
- Memory: 512Mi - 1Gi
- CPU: 250m - 500m

### EC2 Instance Requirements
- **AMI:** Ubuntu 22.04 LTS
- **Instance Type:** t2.medium (all 3 nodes)
- **Storage:** 30GB gp3/gp2
- **Network:** Same VPC, same subnet (or configure proper routing)

---

## SECTION 2: KUBERNETES CLUSTER SETUP

### Step 2.1: Launch EC2 Instances

**AWS Console Steps:**
1. Launch 3 EC2 instances
2. Choose Ubuntu 22.04 LTS AMI
3. Instance type: t2.medium
4. Storage: 30GB gp3
5. Tag them:
   - `k8s-master`
   - `k8s-worker1`
   - `k8s-worker2`

### Step 2.2: Security Group Configuration

**Create/Update Security Group:**

```
Inbound Rules:
┌──────────────┬──────────┬─────────────┬─────────────────────────┐
│ Type         │ Protocol │ Port Range  │ Source                  │
├──────────────┼──────────┼─────────────┼─────────────────────────┤
│ SSH          │ TCP      │ 22          │ Your IP                 │
│ Custom TCP   │ TCP      │ 6443        │ 0.0.0.0/0               │
│ Custom TCP   │ TCP      │ 2379-2380   │ Security Group ID       │
│ Custom TCP   │ TCP      │ 10250-10259 │ Security Group ID       │
│ Custom TCP   │ TCP      │ 30000-32767 │ 0.0.0.0/0               │
│ Custom TCP   │ TCP      │ 9200        │ 0.0.0.0/0               │
│ Custom TCP   │ TCP      │ 9300        │ Security Group ID       │
│ Custom TCP   │ TCP      │ 5601        │ 0.0.0.0/0               │
│ All Traffic  │ All      │ All         │ Security Group ID       │
└──────────────┴──────────┴─────────────┴─────────────────────────┘
```

### Step 2.3: Initial Setup (ALL 3 NODES)

**SSH into each node and run:**

```bash
# ============================================
# RUN ON ALL NODES (master, worker1, worker2)
# ============================================

# 1. Update system
sudo apt-get update && sudo apt-get upgrade -y

# 2. Set hostname (run appropriate command on each node)
# On master node:
sudo hostnamectl set-hostname k8s-master
# On worker1:
sudo hostnamectl set-hostname k8s-worker1
# On worker2:
sudo hostnamectl set-hostname k8s-worker2

# 3. Get private IPs
ip addr show eth0 | grep "inet " | awk '{print $2}' | cut -d/ -f1

# 4. Update /etc/hosts on ALL nodes (replace with your actual private IPs)
# Get IPs from each node first, then add to all nodes
cat <<EOF | sudo tee -a /etc/hosts
<MASTER_PRIVATE_IP> k8s-master
<WORKER1_PRIVATE_IP> k8s-worker1
<WORKER2_PRIVATE_IP> k8s-worker2
EOF

# Example:
# 172.31.10.100 k8s-master
# 172.31.10.101 k8s-worker1
# 172.31.10.102 k8s-worker2

# 5. Disable swap (required for Kubernetes)
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab

# Verify swap is off
free -h

# 6. Load kernel modules
cat <<EOF | sudo tee /etc/modules-load.d/containerd.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

# 7. Configure sysctl parameters
cat <<EOF | sudo tee /etc/sysctl.d/99-kubernetes-cri.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
vm.max_map_count                    = 262144
EOF

sudo sysctl --system

# 8. Install containerd
sudo apt-get update
sudo apt-get install -y containerd

# 9. Configure containerd
sudo mkdir -p /etc/containerd
sudo containerd config default | sudo tee /etc/containerd/config.toml

# 10. Enable SystemdCgroup
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/g' /etc/containerd/config.toml

# 11. Restart containerd
sudo systemctl restart containerd
sudo systemctl enable containerd
sudo systemctl status containerd

# Should show "active (running)"
```

### Step 2.4: Install Kubernetes Components (ALL 3 NODES)

```bash
# ============================================
# RUN ON ALL NODES
# ============================================

# 1. Install dependencies
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gpg

# 2. Add Kubernetes repository
sudo mkdir -p -m 755 /etc/apt/keyrings

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.28/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.28/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

# 3. Install kubeadm, kubelet, kubectl
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl

# 4. Enable kubelet
sudo systemctl enable --now kubelet

# 5. Verify installation
kubeadm version
kubectl version --client
kubelet --version
```

### Step 2.5: Initialize Kubernetes Cluster (MASTER NODE ONLY)

```bash
# ============================================
# RUN ON MASTER NODE ONLY
# ============================================

# 1. Get master node's private IP
MASTER_IP=$(hostname -I | awk '{print $1}')
echo $MASTER_IP

# 2. Initialize cluster
sudo kubeadm init \
  --pod-network-cidr=10.244.0.0/16 \
  --apiserver-advertise-address=$MASTER_IP \
  --control-plane-endpoint=$MASTER_IP

# This will take 2-3 minutes
# IMPORTANT: Save the "kubeadm join" command that appears at the end!
# It will look like:
# kubeadm join <master-ip>:6443 --token <token> \
#   --discovery-token-ca-cert-hash sha256:<hash>

# 3. Set up kubectl for ubuntu user
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# 4. Verify master node
kubectl get nodes
# Output: master node in "NotReady" state (normal - we need CNI)

# 5. Check system pods
kubectl get pods -n kube-system
```

### Step 2.6: Install Pod Network (CNI) - MASTER NODE

```bash
# ============================================
# RUN ON MASTER NODE ONLY
# ============================================

# Install Flannel CNI
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml

# Wait for Flannel pods to be ready
kubectl get pods -n kube-flannel

# Wait 1-2 minutes, then check nodes again
kubectl get nodes
# Now master should be "Ready"
```

### Step 2.7: Join Worker Nodes (WORKER NODES)

```bash
# ============================================
# RUN ON WORKER1 AND WORKER2
# ============================================

# Use the "kubeadm join" command from Step 2.5
# Example (use YOUR actual token and hash):
sudo kubeadm join <MASTER_IP>:6443 \
  --token <your-token> \
  --discovery-token-ca-cert-hash sha256:<your-hash>

# If you lost the join command, generate a new one on master:
# kubeadm token create --print-join-command
```

### Step 2.8: Verify Cluster (MASTER NODE)

```bash
# ============================================
# RUN ON MASTER NODE
# ============================================

# 1. Check all nodes
kubectl get nodes
# Should show all 3 nodes as "Ready"

# 2. Check cluster info
kubectl cluster-info

# 3. Check all pods
kubectl get pods -A

# 4. (Optional) Allow master to run workloads
# By default, master has a taint preventing pods from running on it
# For our small cluster, we can remove this:
kubectl taint nodes k8s-master node-role.kubernetes.io/control-plane:NoSchedule-

# 5. Label nodes (optional but helpful)
kubectl label node k8s-worker1 node-role.kubernetes.io/worker=worker
kubectl label node k8s-worker2 node-role.kubernetes.io/worker=worker

# Final check
kubectl get nodes
```

**Expected Output:**
```
NAME          STATUS   ROLES           AGE   VERSION
k8s-master    Ready    control-plane   10m   v1.28.x
k8s-worker1   Ready    worker          5m    v1.28.x
k8s-worker2   Ready    worker          5m    v1.28.x
```

--- 



## SECTION 3: OPENSEARCH INSTALLATION

### Step 3.1: Install Helm (MASTER NODE)

```bash
# ============================================
# RUN ON MASTER NODE
# ============================================

# 1. Download and install Helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# 2. Verify installation
helm version

# 3. Add OpenSearch Helm repository
helm repo add opensearch https://opensearch-project.github.io/helm-charts/
helm repo update

# 4. Check available charts
helm search repo opensearch
```

### Step 3.2: Create Namespace

```bash
# Create dedicated namespace for OpenSearch
kubectl create namespace opensearch

# Set as default for convenience
kubectl config set-context --current --namespace=opensearch

# Verify
kubectl get ns
```


### Step 3.3: Create Storage Class

```bash
# Create storage class for local persistent volumes
cat <<EOF | kubectl apply -f -
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: local-storage
provisioner: kubernetes.io/no-provisioner
volumeBindingMode: WaitForFirstConsumer
EOF

# Verify
kubectl get sc
```
### Step 3.4: Create Persistent Volumes

We need 3 PVs (one for each OpenSearch node).

**On each worker node, create local directories:**

```bash
# ============================================
# RUN ON WORKER1
# ============================================
sudo mkdir -p /mnt/opensearch-data-0
sudo chmod 777 /mnt/opensearch-data-0

# ============================================
# RUN ON WORKER2 
# ============================================
sudo mkdir -p /mnt/opensearch-data-1
sudo mkdir -p /mnt/opensearch-data-2
sudo chmod 777 /mnt/opensearch-data-1
sudo chmod 777 /mnt/opensearch-data-2
```
**On master node, create PV manifests:**

```bash
# ============================================
# RUN ON MASTER NODE
# ============================================

cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: PersistentVolume
metadata:
  name: opensearch-pv-0
spec:
  capacity:
    storage: 10Gi
  volumeMode: Filesystem
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-storage
  local:
    path: /mnt/opensearch-data-0
  nodeAffinity:
    required:
      nodeSelectorTerms:
      - matchExpressions:
        - key: kubernetes.io/hostname
          operator: In
          values:
          - k8s-worker1  # ← Use your exact worker1 hostname
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: opensearch-pv-1
spec:
  capacity:
    storage: 10Gi
  volumeMode: Filesystem
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-storage
  local:
    path: /mnt/opensearch-data-1
  nodeAffinity:
    required:
      nodeSelectorTerms:
      - matchExpressions:
        - key: kubernetes.io/hostname
          operator: In
          values:
          - k8s-worker2 # ← Use your exact worker2 hostname
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: opensearch-pv-2
spec:
  capacity:
    storage: 10Gi
  volumeMode: Filesystem
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-storage
  local:
    path: /mnt/opensearch-data-2
  nodeAffinity:
    required:
      nodeSelectorTerms:
      - matchExpressions:
        - key: kubernetes.io/hostname
          operator: In
          values:
          - k8s-worker2 # ← Use your exact worker2 hostname
EOF

# Verify PVs
kubectl get pv
```

### Step 3.5: Create Helm Values File WITH Security

```bash

cat > opensearch-values.yaml <<'EOF'
clusterName: "opensearch-cluster"
nodeGroup: "master"
replicas: 3

# IMPORTANT: Set admin password
extraEnvs:
  - name: OPENSEARCH_INITIAL_ADMIN_PASSWORD
    value: "MySecure@Pass123"  # Change this to your password!

# Optimized for t2.medium
resources:
  requests:
    cpu: "500m"
    memory: "1Gi"
  limits:
    cpu: "1000m"
    memory: "2Gi"

opensearchJavaOpts: "-Xmx1g -Xms1g"

# Persistence
persistence:
  enabled: true
  storageClass: "local-storage"
  size: 10Gi

# Roles
roles:
  - master
  - ingest
  - data
  - remote_cluster_client

# Service
service:
  type: NodePort
  nodePort: 30920

# Sysctls (for vm.max_map_count)
sysctlInit:
  enabled: true

singleNode: false
EOF

# View the file to verify
cat opensearch-values.yaml

```
### Step 3.6: Install OpenSearch

```bash
# Install using Helm
helm install opensearch opensearch/opensearch \
  -f opensearch-values.yaml \
  -n opensearch

# This should say: "NAME: opensearch ... STATUS: deployed"

# Watch the deployment
kubectl get pods -n opensearch -w
# Press Ctrl+C to exit watch

# Check status
kubectl get pods -n opensearch
kubectl get pvc -n opensearch
kubectl get svc -n opensearch


```
### Step 3.7: Verify OpenSearch Cluster

```bash

# Get service details
kubectl get svc opensearch-cluster-master -n opensearch

# Test with admin credentials (use HTTPS because security is enabled!)
curl -k -u admin:MySecure@Pass123 https://localhost:9200/_cluster/health?pretty

# You should see cluster health with status "green" or "yellow"

```

### Step 3.8: Install OpenSearch Dashboards

```
cat > opensearch-dashboards-values.yaml <<'EOF'
opensearchHosts: "https://opensearch-cluster-master:9200"

replicas: 1

resources:
  requests:
    cpu: "250m"
    memory: "512Mi"
  limits:
    cpu: "500m"
    memory: "1Gi"

service:
  type: NodePort
  nodePort: 30601

config:
  opensearch_dashboards.yml: |
    server.name: opensearch-dashboards
    server.host: "0.0.0.0"
    opensearch.hosts: ["https://opensearch-cluster-master:9200"]
    opensearch.username: "kibanaserver"
    opensearch.password: "kibanaserver"
    opensearch.ssl.verificationMode: none
    opensearch.requestHeadersWhitelist: ["securitytenant","Authorization"]
    opensearch_security.multitenancy.enabled: true
    opensearch_security.readonly_mode.roles: ["kibana_read_only"]
    opensearch_security.cookie.secure: false
EOF

# Install Dashboards
helm install opensearch-dashboards opensearch/opensearch-dashboards \
  -f opensearch-dashboards-values.yaml \
  -n opensearch

# Wait for pod
kubectl get pods -n opensearch -w
```
### Step 3.9: Access OpenSearch Dashboards

```
# Get worker node IP
kubectl get nodes -o wide

# Access in browser:
# http://<WORKER_NODE_PUBLIC_IP>:30601

# Login with:
# Username: admin
# Password: MySecure@Pass123 (whatever you set in Step 4)
```



--- 

### Architecture

```
Kubernetes Pods → Fluent Bit (DaemonSet) → OpenSearch → OpenSearch Dashboards
     ↓                    ↓                      ↓              ↓
  App Logs          Collects Logs          Stores Logs    Visualize Logs
```

STEP 1: Install Fluent Bit for Log Collection
Fluent Bit will run on every node and collect all pod logs. 


```bash
# Add Fluent Bit Helm repo
helm repo add fluent https://fluent.github.io/helm-charts
helm repo update

# Create values file for Fluent Bit
cat > fluent-bit-values.yaml <<'EOF'
# Fluent Bit configuration to send logs to OpenSearch

config:
  service: |
    [SERVICE]
        Daemon Off
        Flush 1
        Log_Level info
        Parsers_File parsers.conf
        Parsers_File custom_parsers.conf
        HTTP_Server On
        HTTP_Listen 0.0.0.0
        HTTP_Port 2020
        Health_Check On

  inputs: |
    [INPUT]
        Name tail
        Path /var/log/containers/*.log
        multiline.parser docker, cri
        Tag kube.*
        Mem_Buf_Limit 5MB
        Skip_Long_Lines On

    [INPUT]
        Name systemd
        Tag host.*
        Systemd_Filter _SYSTEMD_UNIT=kubelet.service
        Read_From_Tail On

  filters: |
    [FILTER]
        Name kubernetes
        Match kube.*
        Kube_URL https://kubernetes.default.svc:443
        Kube_CA_File /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
        Kube_Token_File /var/run/secrets/kubernetes.io/serviceaccount/token
        Kube_Tag_Prefix kube.var.log.containers.
        Merge_Log On
        Keep_Log Off
        K8S-Logging.Parser On
        K8S-Logging.Exclude On

    [FILTER]
        Name modify
        Match kube.*
        Add cluster_name my-k8s-cluster
        Add environment production

  outputs: |
    [OUTPUT]
        Name opensearch
        Match kube.*
        Host opensearch-cluster-master.opensearch.svc.cluster.local
        Port 9200
        Index k8s-logs
        Type _doc
        HTTP_User admin
        HTTP_Passwd MySecure@Pass123
        tls On
        tls.verify Off
        Suppress_Type_Name On
        Retry_Limit 5
        Logstash_Format On
        Logstash_Prefix k8s-logs
        Logstash_DateFormat %Y.%m.%d
        Time_Key @timestamp

    [OUTPUT]
        Name opensearch
        Match host.*
        Host opensearch-cluster-master.opensearch.svc.cluster.local
        Port 9200
        Index k8s-system-logs
        Type _doc
        HTTP_User admin
        HTTP_Passwd MySecure@Pass123
        tls On
        tls.verify Off
        Suppress_Type_Name On
        Logstash_Format On
        Logstash_Prefix k8s-system-logs
        Logstash_DateFormat %Y.%m.%d

# Resource limits for Fluent Bit
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 200m
    memory: 256Mi

# Run on all nodes
tolerations:
  - key: node-role.kubernetes.io/control-plane
    operator: Exists
    effect: NoSchedule
  - key: node-role.kubernetes.io/master
    operator: Exists
    effect: NoSchedule

# Service account permissions
serviceAccount:
  create: true
EOF

# Install Fluent Bit
helm install fluent-bit fluent/fluent-bit \
  -f fluent-bit-values.yaml \
  -n opensearch

# Wait for Fluent Bit pods to start (one per node)
kubectl get pods -n opensearch -l app.kubernetes.io/name=fluent-bit -w

```

### STEP 2: Verify Logs are Being Sent 

```bash
# Check Fluent Bit logs
kubectl logs -l app.kubernetes.io/name=fluent-bit -n opensearch --tail=50

# Should see messages like:
# [2024/02/07 15:30:00] [info] [output:opensearch:opensearch.0] connected to opensearch-cluster-master...

# Port forward to OpenSearch
kubectl port-forward -n opensearch svc/opensearch-cluster-master 9200:9200 &

# Check if indices are being created
curl -k -u admin:MySecure@Pass123 https://localhost:9200/_cat/indices?v

# You should see indices like:
# k8s-logs-2024.02.07
# k8s-system-logs-2024.02.07

# View some sample log data
curl -k -u admin:MySecure@Pass123 https://localhost:9200/k8s-logs-*/_search?pretty | head -50


root@ip-172-31-16-250:/home/ubuntu# curl -k -u admin:MySecure@Pass123 \
https://172.31.16.250:30920/_cat/indices?v
```
### STEP 3: Create Index Pattern in OpenSearch Dashboards 


```
# Check indices
curl -k -u admin:MySecure@Pass123 https://localhost:9200/_cat/indices?v | grep k8s-logs

# Check document count
curl -k -u admin:MySecure@Pass123 https://localhost:9200/k8s-logs-*/_count?pretty
```

If you see indices and documents, great! If not, we need to install Fluent Bit first.

---

### STEP 2: Create Index Pattern

1. Go to **Dashboard Management** → **Index Patterns**
2. Click **Create index pattern**
3. Enter: `k8s-logs-*`
4. Click **Next step**
5. Select **@timestamp** as time field
6. Click **Create index pattern**

---


<img width="1911" height="649" alt="image" src="https://github.com/user-attachments/assets/11d1c564-b442-47e8-a8b5-1fb96556f259" />

### STEP 3: Create Filter Panel (Controls)

#### A. Create the Filters Visualization

1. **Go to Visualize**
   - Click hamburger menu (☰) → **Visualize**
   - Click **Create visualization**

2. **Select "Controls"**
   - Choose **Controls** visualization type

3. **Add Filter Controls**
   
   **Control 1 - Namespace Filter:**
   - Click **Add control**
   - Control type: **Options list**
   - Data source: `k8s-logs-*`
   - Field: `kubernetes.namespace_name.keyword`
   - Label: `Namespace`
   - Click **Update**

   **Control 2 - Pod Name Filter:**
   - Click **Add control**
   - Control type: **Options list**
   - Data source: `k8s-logs-*`
   - Field: `kubernetes.pod_name.keyword`
   - Label: `Pod Name`
   - Click **Update**

   **Control 3 - Container Filter:**
   - Click **Add control**
   - Control type: **Options list**
   - Data source: `k8s-logs-*`
   - Field: `kubernetes.container_name.keyword`
   - Label: `Container Name`
   - Click **Update**

   **Control 4 - Log Level Filter:**
   - Click **Add control**
   - Control type: **Options list**
   - Data source: `k8s-logs-*`
   - Field: `stream.keyword` (stdout/stderr)
   - Label: `Stream`
   - Click **Update**

4. **Configure Options**
   - Check **Update OpenSearch Dashboards filters on each change**
   - Check **Use time filter**

5. **Save**
   - Click **Save**
   - Title: `K8s Log Filters`
   - Click **Save**

---

### STEP 4: Create Metric Counts

#### Metric 1: Total Logs Count

1. **Create visualization** → **Metric**
2. Index pattern: `k8s-logs-*`
3. **Metrics:**
   - Aggregation: **Count**
   - Custom label: `Total Logs`
4. Click **Update** (▶)
5. **Save** as: `Total Logs Count`

#### Metric 2: Error Logs Count

1. **Create visualization** → **Metric**
2. Index pattern: `k8s-logs-*`
3. **Add filter at top:**
```
   log: *ERROR* OR log: *error* OR log: *FAILED* OR log: *failed*
```
4. **Metrics:**
   - Aggregation: **Count**
   - Custom label: `Error Logs`
5. **Options** tab:
   - Set metric color to **RED**
6. Click **Update**
7. **Save** as: `Error Logs Count`

#### Metric 3: Success/Normal Logs Count

1. **Create visualization** → **Metric**
2. Index pattern: `k8s-logs-*`
3. **Add filter:**
```
   NOT (log: *ERROR* OR log: *error* OR log: *FAILED* OR log: *failed* OR log: *WARN*)
```
4. **Metrics:**
   - Aggregation: **Count**
   - Custom label: `Success Logs`
5. **Options** tab:
   - Set metric color to **GREEN**
6. Click **Update**
7. **Save** as: `Success Logs Count`

---

### STEP 5: Create Log Search Table

1. **Go to Discover**
   - Select index pattern: `k8s-logs-*`

2. **Add Columns**
   - Click **+** next to these fields:
     - `@timestamp`
     - `kubernetes.namespace_name`
     - `kubernetes.pod_name`
     - `kubernetes.container_name`
     - `stream`
     - `log`

3. **Save Search**
   - Click **Save** at top
   - Title: `K8s Logs Search`
   - Click **Save**

---

### STEP 6: Build the Dashboard

1. **Create New Dashboard**
   - Go to **Dashboard**
   - Click **Create dashboard**

2. **Add Visualizations**
   - Click **Add** → **Add from library**
   - Select:
     - ✅ K8s Log Filters
     - ✅ Total Logs Count
     - ✅ Error Logs Count
     - ✅ Success Logs Count
     - ✅ K8s Logs Search

3. **Arrange Layout** (like your screenshot):

   **Top Section:**
   - **Left side:** Drag "K8s Log Filters" here (make it narrow, vertical)
   - **Right side:** Arrange the three metrics horizontally:
     - Success Logs Count
     - Error Logs Count  
     - Total Logs Count

   **Bottom Section:**
   - Drag "K8s Logs Search" to span full width

4. **Resize Panels**
   - Click and drag corners to resize
   - Match the layout in your screenshot

5. **Save Dashboard**
   - Click **Save**
   - Title: `Kubernetes Logs Dashboard`
   - Description: `Real-time K8s logs with filters and metrics`
   - Click **Save**

6. **Set Auto-Refresh**
   - Top right → Click time picker
   - Set refresh to **10 seconds** or **1 minute**

---

### STEP 7: Customize Metrics Appearance

To make metrics look like your screenshot (large numbers):

1. **Edit Each Metric Visualization**
   - Click the gear icon on each metric panel
   - Select **Edit visualization**

2. **Options Tab**
   - **Show Labels:** ON
   - **Font size:** Large (or customize)
   - **Color mode:** Background or Labels

3. **Panel Settings**
   - Click panel title → **Edit panel title**
   - Hide title if you want clean look

---

## 🎨 Enhanced Version with More Metrics

### Additional Useful Visualizations

#### Logs Over Time (Line Chart)
```
Visualization: Line
X-axis: Date Histogram (@timestamp)
Y-axis: Count
Split series: kubernetes.namespace_name.keyword
```

#### Top Pods Generating Logs (Bar Chart)
```
Visualization: Horizontal Bar
Y-axis: Count
X-axis: Terms (kubernetes.pod_name.keyword, Size: 10)
```

#### Logs by Namespace (Pie Chart)
```
Visualization: Pie
Slice by: kubernetes.namespace_name.keyword
```

---
```

