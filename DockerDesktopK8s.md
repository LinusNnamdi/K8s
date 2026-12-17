To set up a multi-node Kubernetes cluster with 3 worker nodes in Docker Desktop, enable the containerd image store, switch the Kubernetes provisioner to kind, and set the node count to 4 (1 control-plane + 3 worker nodes).
Follow these exact steps on your Windows 11 PC:

### Step 1: Update Docker Desktop (If Needed)

If you haven't already updated to a recent version (Docker Desktop 4.38+ is required for built-in multi-node kind clusters), click Update version and let Docker Desktop restart.

### Step 2: Enable the containerd Image Store

Docker Desktop requires the containerd image store to run multi-node kind clusters:
1. Click the Settings (gear icon) in the top-right bar of Docker Desktop.
2. In the General tab, scroll down and check Use containerd for pulling and storing images.
3. Click Apply & restart in the bottom-right corner and wait for the engine to turn green (Engine running).

### Step 3: Create the 3-Worker-Node Kubernetes Cluster

1. Open Settings (gear icon) again and click Kubernetes in the left sidebar.
2. Check Enable Kubernetes.
3. Under Cluster provisioning method, select kind (instead of kubeadm).
4. Choose your Kubernetes version from the dropdown (keep the recommended default unless you need a specific version).
5. Set the Number of nodes to 4:
	• kind creates 1 control-plane node + 3 worker nodes = 4 total nodes. (If you set it to 3, you will get 1 control-plane + 2 worker nodes.)
6. Click Apply & restart (or Create).
7. Wait 1–2 minutes while Docker Desktop downloads the node image and provisions all 4 nodes. Watch the bottom-left status bar until the Kubernetes indicator turns green.

### Step 4: Verify the Cluster in PowerShell

Open PowerShell and run the following commands to switch your context and verify your 3 worker nodes:
1. Ensure kubectl is pointing to Docker Desktop:

kubectl config use-context docker-desktop

2. Check all 4 nodes (1 control-plane + 3 workers):

kubectl get nodes

Expected output (all 4 should show Ready):text
NAME                       STATUS   ROLES           AGE   VERSION
desktop-control-plane      Ready    control-plane   1m    v1.32.x
desktop-worker             Ready    <none>          1m    v1.32.x
desktop-worker2            Ready    <none>          1m    v1.32.x
desktop-worker3            Ready    <none>          1m    v1.32.x

3. Check default system namespaces:

kubectl get namespaces

Expected output:text
NAME              STATUS   AGE
default           Active   1m
kube-node-lease   Active   1m
kube-public       Active   1m
kube-system       Active   1m

### Final for further usage
Just Open Doceker desktop and run:

kudectl