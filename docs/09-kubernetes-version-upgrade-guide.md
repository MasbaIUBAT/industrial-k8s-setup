# Kubernetes Version Upgrade Guide
### Beginner-Friendly Explanation to Hands-on Technical Steps

> A practical guide for understanding and upgrading a kubeadm-based Kubernetes cluster.
>
> **Important:** This guide is for clusters installed and managed with **kubeadm on Ubuntu/Debian using APT**. It is not an EKS, AKS, GKE, or k3s upgrade guide. Managed Kubernetes services have their own upgrade procedures.

---

## 1. What does a Kubernetes version mean?

A Kubernetes version looks like this:

```text
v1.29.2
```

It has three parts:

| Part | Example | Meaning |
|---|---:|---|
| Major | `1` | Major version |
| Minor | `29` | Minor release |
| Patch | `2` | Patch release |

In `v1.29.2`:

- `1` is the major version.
- `29` is the minor version.
- `2` is the patch version.

### What is the difference?

**Patch release:** Usually contains bug fixes and security fixes. For example, `v1.29.2` to `v1.29.3`.

**Minor release:** Introduces new features, improvements, and sometimes changes that may affect compatibility. For example, `v1.29.10` to a selected `v1.30.x` release.

Kubernetes minor releases are numbered `1.29`, `1.30`, `1.31`, and so on.

---

## 2. Understand the upgrade rule

The important rule for a kubeadm cluster is:

**Upgrade one minor version at a time. Do not skip a minor version.**

For example:

```text
v1.29.x  →  v1.30.x  →  v1.31.x
```

Do not plan this:

```text
v1.29.x  →  v1.31.x
```

You do not need to install every patch release one by one.

For example, if the current version is `v1.29.4` and the selected target is `v1.30.8`, you do not need to upgrade through `v1.29.5`, `v1.29.6`, and so on first. You can move to the selected patch release in the next minor version, provided that the target is available and supported by the official upgrade procedure.

A patch upgrade within the same minor version looks like this:

```text
v1.29.2 → v1.29.3
```

A minor upgrade looks like this:

```text
v1.29.10 → v1.30.8
```

The patch number does **not** automatically increase to the same number when the minor version changes. You select an actual target version, such as `v1.30.8`.

> **Best practice:** Choose an appropriate, supported patch release for the target minor version. Check the official release information and `kubeadm upgrade plan` before upgrading.

### Why is the Control Plane upgraded first?

Kubernetes allows a small version difference between components. This is called the **version skew policy**.

| Component | Allowed compared with `kube-apiserver` | If the API server is `1.30` |
|---|---|---|
| `kubelet` | Same version or up to 3 minor versions older, never newer | `1.27` to `1.30` |
| `kubectl` | One minor version older or newer | `1.29` to `1.31` |

Because `kubelet` must never be newer than the API server, the Control Plane goes first and the Worker Nodes follow.

---

## 3. Kubernetes upgrade explained in a simple way

Imagine an office has a computer system that manages employees, attendance, and daily work.

Before updating that system, the IT team should:

1. Check the current software version.
2. Make a backup.
3. Check whether the new version is compatible.
4. Update the main management system.
5. Update the computers connected to it.
6. Check that everything works after the update.

A Kubernetes cluster works in a similar way.

- The **Control Plane** manages the cluster.
- The **Worker Nodes** run application workloads.
- **etcd** stores Kubernetes cluster data and state.
- **kubeadm** helps install and upgrade a kubeadm cluster.
- **kubelet** is the agent running on each node.
- **kubectl** is the command-line client used to communicate with the Kubernetes API.

The upgrade is done carefully so that the Control Plane and Worker Nodes remain compatible.

---

## 4. What are the important components?

| Component | Easy explanation | Why it matters during an upgrade |
|---|---|---|
| `etcd` | The database that stores Kubernetes cluster state | Take a snapshot first. Local etcd is upgraded by `kubeadm upgrade apply`; external etcd is upgraded separately |
| `kubeadm` | The tool used to manage cluster setup and upgrades | Upgrade it before using it to upgrade the cluster |
| `kube-apiserver` | The main API entry point for Kubernetes | It is upgraded as part of the Control Plane |
| `kubelet` | The agent on each node | Upgrade it on Control Plane and Worker Nodes |
| `kubectl` | The command-line client | Keep it within the supported version-skew range |
| `kube-proxy` | Helps implement Kubernetes Service networking | Check its version and cluster add-on status |
| CoreDNS | Provides DNS service inside the cluster | Verify it after the upgrade |

### What does etcd store?

etcd stores Kubernetes cluster state and data such as information about:

- Namespaces
- Deployments
- Services
- ConfigMaps and Secrets
- Other Kubernetes API resources

It does **not** normally store the actual application database files used by your applications. For example, data inside an external MySQL or PostgreSQL database needs its own backup process.

An etcd snapshot is therefore important, but it is not a complete backup of every application in the cluster.

---

## 5. Why should we take an etcd backup first?

Imagine you are updating the operating system on an important server. If something goes wrong, you want a safe copy of the important data.

The same idea applies to Kubernetes.

Before upgrading, take an etcd snapshot so that you have a recovery point for the Kubernetes cluster state.

Remember:

- A snapshot is a backup, not an automatic rollback.
- Restoring etcd is a separate recovery procedure.
- Keep a copy of the snapshot somewhere safe, outside the node being upgraded.
- Back up application databases and persistent application data separately.
- Follow the etcd backup and restore documentation for your exact topology.

### Example: Take an etcd snapshot

The following is an example for a kubeadm cluster using local etcd and the standard certificate paths. Confirm the actual endpoint and certificate paths in your cluster before running it.

`etcdctl` and `etcdutl` are not installed by kubeadm. Check that both exist first:

```bash
etcdctl version
etcdutl version
```

If they are missing, install them from the [official etcd releases](https://github.com/etcd-io/etcd/releases), using a version that matches your cluster's etcd.

```bash
sudo ETCDCTL_API=3 etcdctl snapshot save snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
```

Check the snapshot:

```bash
sudo etcdutl snapshot status snapshot.db -w table
```

Copy the snapshot to secure external storage. Do not rely only on a file stored on the same Control Plane node.

> **Security:** The snapshot contains all cluster state, including Secrets. Encrypt it, restrict access to it, and never commit it to Git.

> If you use an external etcd cluster, a different certificate layout, or a managed Kubernetes service, the backup method will be different.

---

## 6. Before upgrading: the checklist

Do not start an upgrade until you understand the cluster and have checked the following.

- [ ] Confirm that this is a kubeadm-managed cluster.
- [ ] Check the current Kubernetes version on every node.
- [ ] Check the current `kubeadm`, `kubelet`, and `kubectl` versions.
- [ ] Check that all nodes are healthy and Ready.
- [ ] Check that system Pods are healthy.
- [ ] Check application health and availability.
- [ ] Check PodDisruptionBudgets and workload replica counts.
- [ ] Check whether workloads can move to other nodes.
- [ ] Check available CPU, memory, and disk space.
- [ ] Check CNI, CSI, Ingress, and other add-on compatibility with the target Kubernetes version.
- [ ] Read the release notes and upgrade notes for the target version.
- [ ] Take and verify an etcd snapshot.
- [ ] Copy the snapshot to secure storage outside the node.
- [ ] Plan a maintenance window and a recovery procedure.

Useful inspection commands:

```bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl get deployments -A
kubectl get pdb -A
kubectl version
kubeadm version
kubelet --version
```

Check the current cluster version and node versions. Do not assume every node is already on the same version.

---

## 7. Understand `drain` and `uncordon`

These two commands are important when upgrading nodes.

### `kubectl drain`

Example:

```bash
kubectl drain worker-1 --ignore-daemonsets
```

This marks the node unschedulable and attempts to evict eligible Pods so that workloads can run elsewhere.

In simple words:

**Drain means: prepare this node for maintenance and move eligible workloads away.**

Important points:

- DaemonSet-managed Pods are not removed by this command when `--ignore-daemonsets` is used.
- Pods using local storage may need special handling.
- PodDisruptionBudgets can prevent eviction.
- Workloads need enough capacity on the remaining nodes.
- Do not add `--delete-emptydir-data` or force options without understanding the impact.

### `kubectl uncordon`

Example:

```bash
kubectl uncordon worker-1
```

This makes the node schedulable again.

In simple words:

**Uncordon means: maintenance is finished; allow new Pods to be scheduled on this node again.**

---

## 8. Technical upgrade workflow: kubeadm cluster

This section describes the general upgrade order for a kubeadm cluster using Ubuntu/Debian and APT.

Example scenario:

```text
Current cluster: v1.29.x
Target cluster:  v1.30.x
Nodes:           1 Control Plane + 2 Worker Nodes
```

The exact patch number must be selected from the releases available for the target minor version. The commands below use `1.30.8` as an example. Replace it everywhere with your own target version.

> **Version note (January 2027):** `1.29`, `1.30`, and `1.31` are end of life and no longer receive security fixes. They are used here only as learning examples. For a real cluster, check the [supported releases](https://kubernetes.io/releases/).

### Step 1: Check the current cluster

Run from a machine with working `kubectl` access:

```bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl version
```

On each node, check:

```bash
kubeadm version
kubelet --version
kubectl version --client
```

Confirm that the cluster is healthy before changing anything.

### Step 2: Back up etcd

Follow the etcd snapshot example in Section 5.

Verify the snapshot and copy it to secure external storage.

Do not continue if the backup has not been verified.

### Step 3: Configure the repository for the target minor version

Kubernetes packages are published in a minor-version-specific repository.

For example, when moving to the `v1.30` minor release, configure the `v1.30` repository. When later moving to `v1.31`, configure the `v1.31` repository.

Official package repository information:

https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/

Do not assume the old minor-version repository will provide packages for the new minor version.

Open the repository file (the file name may differ on your system):

```bash
sudo nano /etc/apt/sources.list.d/kubernetes.list
```

Change only the minor version in the URL.

Before:

```text
deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /
```

After:

```text
deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /
```

Do this on **every node**, when you reach that node. It is not needed for a patch upgrade within the same minor version.

Then refresh package metadata:

```bash
sudo apt-get update
```

### Step 4: Upgrade kubeadm on the first Control Plane node

First, check the available package versions:

```bash
apt-cache madison kubeadm
```

Select the exact target package version from the output.

For example, the package version may look similar to `1.30.8-1.1`. The exact package revision depends on the repository.

Unhold, install the selected version, and hold it again:

```bash
sudo apt-mark unhold kubeadm
sudo apt-get install -y kubeadm='1.30.8-*'
sudo apt-mark hold kubeadm
```

The version string above is an example. Confirm the exact version shown by `apt-cache madison kubeadm` before using it.

Check the installed version:

```bash
kubeadm version
```

### Step 5: Check the upgrade plan

Now that the target-version `kubeadm` is installed, run:

```bash
sudo kubeadm upgrade plan
```

Review the output.

It helps you understand:

- Which Kubernetes versions are available for the upgrade.
- Whether the cluster is ready for the upgrade.
- Which Control Plane components and configuration changes are involved.

Do not blindly continue if the command reports a problem. Investigate and resolve it first.

### Step 6: Upgrade the Control Plane

Apply the selected target version:

```bash
sudo kubeadm upgrade apply v1.30.8
```

Replace `v1.30.8` with your actual target version.

This upgrades `kube-apiserver`, `kube-controller-manager`, `kube-scheduler`, and local `etcd` if a newer version is required. It also handles the CoreDNS and `kube-proxy` add-ons.

kubeadm does **not** upgrade your CNI plugin (Calico, Cilium, Flannel, and so on). Check your CNI provider's documentation and upgrade it manually if needed.

For a highly available cluster, run `kubeadm upgrade apply` only on the **first** Control Plane node. On each remaining Control Plane node, one at a time, upgrade the kubeadm package and then run:

```bash
sudo kubeadm upgrade node
```

Then follow Steps 7 and 8 on that node too.

### Step 7: Drain the Control Plane node

Before upgrading the Control Plane node's kubelet, drain the node:

```bash
kubectl drain <control-plane-node-name> --ignore-daemonsets
```

Replace `<control-plane-node-name>` with the actual node name from:

```bash
kubectl get nodes
```

Check that the drain completed. Resolve any PodDisruptionBudget, local-storage, or workload availability issue safely.

### Step 8: Upgrade kubelet and kubectl on the Control Plane node

Check the available versions:

```bash
apt-cache madison kubelet
apt-cache madison kubectl
```

Install the selected target versions. Example:

```bash
sudo apt-mark unhold kubelet kubectl
sudo apt-get install -y kubelet='1.30.8-*' kubectl='1.30.8-*'
sudo apt-mark hold kubelet kubectl
```

Again, use package versions actually available in your configured repository.

Reload systemd and restart kubelet:

```bash
sudo systemctl daemon-reload
sudo systemctl restart kubelet
```

Then make the node schedulable again:

```bash
kubectl uncordon <control-plane-node-name>
```

### Step 9: Upgrade Worker Nodes one at a time

Do not upgrade all Worker Nodes at once.

For each Worker Node, follow this general sequence.

#### A. Configure the target minor repository

On the Worker Node, make sure the correct target-minor Kubernetes package repository is configured.

Then:

```bash
sudo apt-get update
```

#### B. Upgrade kubeadm

Check the available package version:

```bash
apt-cache madison kubeadm
```

Then install the selected version:

```bash
sudo apt-mark unhold kubeadm
sudo apt-get install -y kubeadm='1.30.8-*'
sudo apt-mark hold kubeadm
```

#### C. Run the node upgrade command

```bash
sudo kubeadm upgrade node
```

On a Worker Node, this updates the local kubelet configuration.

#### D. Drain the Worker Node

Run from a machine with `kubectl` access:

```bash
kubectl drain worker-1 --ignore-daemonsets
```

Check that workloads have moved safely and that the remaining cluster has enough capacity.

#### E. Upgrade kubelet

Check the available version:

```bash
apt-cache madison kubelet
```

Install the selected version:

```bash
sudo apt-mark unhold kubelet
sudo apt-get install -y kubelet='1.30.8-*'
sudo apt-mark hold kubelet
```

Restart kubelet:

```bash
sudo systemctl daemon-reload
sudo systemctl restart kubelet
```

#### F. Uncordon the Worker Node

From a machine with `kubectl` access:

```bash
kubectl uncordon worker-1
```

Check that the node becomes Ready:

```bash
kubectl get nodes
```

Repeat the same process for `worker-2`.

> Upgrade one Worker Node at a time. Wait for it to become healthy before moving to the next node.

---

## 9. Verify the cluster after the upgrade

After upgrading all nodes, check:

```bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl get deployments -A
kubectl get events -A --sort-by=.lastTimestamp
```

Check the Kubernetes versions:

```bash
kubectl version
kubeadm version
kubelet --version
```

Also verify:

- All expected nodes are `Ready`.
- System Pods are healthy.
- CoreDNS works.
- The CNI networking plugin works.
- Services and Ingress routes work.
- Persistent volumes can mount.
- Application endpoints respond.
- Monitoring and logging are working.
- No unexpected restarts or errors appear in events and logs.

A successful package installation does not automatically mean the whole application is healthy.

---

## 10. What if the upgrade fails?

Do not assume that you can simply downgrade Kubernetes packages to return to the previous version.

Kubernetes upgrades are not generally reversed by installing older packages.

If etcd recovery is required:

1. Stop and assess the affected cluster.
2. Follow the official etcd snapshot restore procedure.
3. Confirm the correct etcd topology and recovery method.
4. Restore the snapshot using the documented procedure.
5. Bring the Control Plane back carefully.
6. Verify the API server, nodes, and workloads.
7. Recover application data separately if needed.

Official etcd documentation:

https://etcd.io/docs/

**Important:** Restoring etcd is a cluster recovery operation. Do not run restore commands as an experiment on a production cluster.

---

## 11. Common mistakes to avoid

1. **Skipping a minor version:** Do not upgrade a kubeadm cluster from `1.29` directly to `1.31`. Upgrade through `1.30`.
2. **Assuming the patch number is automatic:** Choose a real target patch release, such as `v1.30.8`.
3. **Upgrading kubelet before kubeadm:** Follow the documented order. Upgrade kubeadm first.
4. **Forgetting the package repository:** Configure the repository for the target minor release.
5. **Skipping etcd backup:** Take and verify a snapshot before upgrading.
6. **Upgrading every Worker Node together:** Upgrade nodes one at a time.
7. **Forgetting to uncordon:** A drained node remains unschedulable until you uncordon it.
8. **Ignoring PodDisruptionBudgets:** They can prevent safe Pod eviction.
9. **Ignoring add-on compatibility:** Check CNI, CSI, Ingress, and other add-ons.
10. **Assuming etcd backup includes application data:** Back up application databases and persistent data separately.
11. **Using kubeadm instructions for managed Kubernetes:** EKS, AKS, and GKE have provider-specific procedures.

---

## 12. Quick revision: remember the order

For a kubeadm cluster, remember this high-level sequence:

```text
1. Check the current cluster
2. Check compatibility and plan maintenance
3. Take and verify an etcd backup
4. Configure the target minor-version repository
5. Upgrade kubeadm on the first Control Plane node
6. Run kubeadm upgrade plan
7. Run kubeadm upgrade apply (then upgrade the CNI plugin if needed)
8. Drain the Control Plane node
9. Upgrade Control Plane kubelet and kubectl
10. Restart kubelet
11. Uncordon the Control Plane node
12. Upgrade additional Control Plane nodes if present
13. Configure the repository and upgrade kubeadm on one Worker Node
14. Run kubeadm upgrade node
15. Drain that Worker Node
16. Upgrade kubelet
17. Restart kubelet
18. Uncordon the Worker Node
19. Repeat for each remaining Worker Node
20. Verify the entire cluster and applications
```

---

## 13. Test your understanding

Try to answer these questions without looking at the guide.

1. In `v1.29.2`, which number is the minor version?
2. What is the difference between a patch upgrade and a minor upgrade?
3. Can a kubeadm cluster jump from `v1.29` directly to `v1.31`?
4. If you upgrade from `v1.29.4` to `v1.30.8`, must you install every patch between them?
5. What kind of information does etcd store?
6. Does an etcd snapshot automatically back up an application's MySQL database?
7. Why do we upgrade kubeadm before running `kubeadm upgrade plan`?
8. What does `kubectl drain` do?
9. What does `kubectl uncordon` do?
10. Why should Worker Nodes be upgraded one at a time?

### Short answers

1. `29`.
2. Patch fixes an existing minor release; minor moves to the next minor release.
3. No. Upgrade through `v1.30`.
4. No. You can select a supported target patch in the next minor release.
5. Kubernetes cluster state and API resource data.
6. No. Application databases need separate backups.
7. The target-version kubeadm provides the upgrade logic and plan for that release.
8. Marks a node unschedulable and attempts to evict eligible Pods.
9. Makes the node schedulable again.
10. To preserve workload availability and allow checks between nodes.

---

## 14. Official references

Always check the official documentation before performing an actual upgrade. The exact commands, package versions, supported upgrade path, and add-on compatibility depend on the Kubernetes release and cluster configuration.

- [Upgrading kubeadm clusters](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/)
- [Installing kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)
- [Kubernetes version and release information](https://kubernetes.io/releases/)
- [Kubernetes version-skew policy](https://kubernetes.io/releases/version-skew-policy/)
- [Changing the Kubernetes package repository](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/change-package-repository/)
- [Upgrading Linux worker nodes](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/upgrading-linux-nodes/)
- [Kubernetes etcd administration](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/)
- [etcd documentation](https://etcd.io/docs/)

---

## Final reminder

This document is a learning guide, not a substitute for the official upgrade instructions for your exact Kubernetes release.

Practice first in a disposable lab. Confirm the target release, package versions, repository configuration, backup, workload disruption plan, and recovery procedure before upgrading a production cluster.
