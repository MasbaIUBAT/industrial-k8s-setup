# Phase 5c — Cluster Upgrade

Upgrade a live cluster from Kubernetes v1.30 to v1.31 with:

- ✅ etcd backup first
- ✅ Zero application downtime (drain + uncordon on workers)
- ⚠️ ~30–60s control plane downtime (single master; HA would eliminate this)

> **Prerequisites:** [etcd snapshot taken and verified](08-etcd-backup.md). All 3 nodes healthy on v1.30.14.

---

## 🎯 Why Upgrades Matter

Kubernetes releases a new minor version roughly every 4 months. Each is supported for ~14 months. Running an unsupported version means:

- No security patches
- No bug fixes
- Compatibility problems with new CNI plugins, Helm charts, operators
- Failed audits for compliance frameworks

**Upgrading is routine ops work**, not a crisis — provided you know how.

---

## 🧭 The Rules

1. **One minor version at a time.** v1.30 → v1.31 is allowed. v1.30 → v1.32 is not. Multi-step upgrades: do them in series.
2. **Control plane first, workers second.** Workers tolerate a newer control plane for one minor version (so v1.30 workers against v1.31 control plane is OK during upgrade). The reverse is not supported.
3. **Patch versions are safe within a minor.** 1.30.14 → 1.30.15 is trivial. Minor upgrades (1.30 → 1.31) are the interesting ones.
4. **Backup etcd first.** Always. See [08-etcd-backup.md](08-etcd-backup.md).

---

## 🗺️ The Full Flow

```
A. Backup          → etcd snapshot
B. Pre-flight      → switch apt repo to new minor, install new kubeadm
C. Master upgrade  → kubeadm upgrade apply + kubelet/kubectl
D. Worker upgrade  → (drain → kubeadm upgrade node → kubelet/kubectl → uncordon) × N
E. Verify          → kubectl get nodes, kubectl get pods -A
F. Post-backup     → fresh etcd snapshot at new version
```

Total time for a 3-node cluster: roughly 1.5 hours end-to-end.

---

## 📍 Phase A — Backup

See [08-etcd-backup.md](08-etcd-backup.md). Do not skip.

Confirm you have a verified snapshot before continuing:

```bash
ls -lh /var/backups/etcd/
ETCDCTL_API=3 etcdctl snapshot status /var/backups/etcd/etcd-snapshot-*.db -w table
```

---

## 📍 Phase B — Pre-Flight

### B1. Check current versions

```bash
kubectl get nodes
```

Expected: all 3 nodes at v1.30.14.

### B2. Switch apt repo from v1.30 to v1.31

The Kubernetes apt repos are per-minor. To upgrade, swap the repo.

On **master**:

```bash
# Add v1.31 keyring and repo
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.31/deb/Release.key | gpg --dearmor --yes -o /etc/apt/keyrings/kubernetes-apt-keyring-1.31.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring-1.31.gpg] https://pkgs.k8s.io/core:/stable:/v1.31/deb/ /' | tee /etc/apt/sources.list.d/kubernetes-1.31.list

# Remove old v1.30 repo
rm /etc/apt/sources.list.d/kubernetes.list

apt update
```

### B3. Find the latest patch in v1.31

```bash
apt-cache madison kubeadm | head -5
```

Output something like:
```
kubeadm | 1.31.14-1.1 | ...
kubeadm | 1.31.13-1.1 | ...
```

Pick the first (latest) — in this guide `1.31.14-1.1`.

### B4. Upgrade kubeadm (tool only; cluster is untouched)

```bash
apt-mark unhold kubeadm
apt install -y kubeadm=1.31.14-1.1
apt-mark hold kubeadm

kubeadm version
```

Expected: `v1.31.14`.

### B5. Preview with `upgrade plan`

```bash
kubeadm upgrade plan
```

This **does not change anything**. It shows what will happen:

```
COMPONENT                 CURRENT     TARGET
kube-apiserver            v1.30.14    v1.31.14
kube-controller-manager   v1.30.14    v1.31.14
kube-scheduler            v1.30.14    v1.31.14
kube-proxy                v1.30.14    v1.31.14

You can now apply the upgrade by executing:
        kubeadm upgrade apply v1.31.14
```

If any warnings appear, read them before continuing.

---

## 📍 Phase C — Master Upgrade

### C1. Apply the control plane upgrade

Still on master:

```bash
kubeadm upgrade apply v1.31.14
```

Confirm with `y`.

What happens (roughly 5 minutes):

1. Pre-flight checks
2. New images pulled for apiserver, controller, scheduler
3. Static pod manifests under `/etc/kubernetes/manifests/` get swapped
4. kubelet detects the new manifests and restarts each component one by one
5. etcd is **not** restarted (same minor usually; kubeadm handles if needed)
6. CoreDNS, kube-proxy upgraded as addons

Expected final line:
```
[upgrade/successful] SUCCESS! Your cluster was upgraded to "v1.31.14". Enjoy!
```

### C2. Downtime window

During the apiserver restart (~30–60s), `kubectl` commands fail. Application pods on workers keep serving traffic. Scheduling of new pods is paused until the apiserver is back.

For true zero control-plane downtime, you need an HA control plane (3 masters behind a load balancer). With 1 master, this brief gap is expected and accepted.

### C3. Drain the master's workloads (optional, for safety)

```bash
kubectl drain master-node --ignore-daemonsets --delete-emptydir-data
```

Master usually has no user workloads (it's tainted), so this often does nothing. It still marks the node unschedulable, preventing any pod from landing during the kubelet restart.

### C4. Upgrade the master's kubelet + kubectl

```bash
apt-mark unhold kubelet kubectl
apt install -y kubelet=1.31.14-1.1 kubectl=1.31.14-1.1
apt-mark hold kubelet kubectl

systemctl daemon-reload
systemctl restart kubelet
```

### C5. Bring master back

```bash
kubectl uncordon master-node
kubectl get nodes
```

Expected:
```
NAME            STATUS   ROLES           VERSION
master-node     Ready    control-plane   v1.31.14   ← upgraded
worker-node-1   Ready    <none>          v1.30.14
worker-node-2   Ready    <none>          v1.30.14
```

Master is now v1.31.14. Workers still v1.30.14 — that's fine for now (workers tolerate one minor version behind).

---

## 📍 Phase D — Worker Upgrade (one at a time)

**Zero application downtime** comes from doing workers one at a time. While one is drained, the other continues serving.

Repeat these steps for **each worker**:

### D1. From master — drain the worker

```bash
kubectl drain worker-node-1 --ignore-daemonsets --delete-emptydir-data
```

This:
- Cordons the node (no new pods scheduled)
- Evicts existing pods gracefully (they reschedule to the other worker)

Expected:
```
node/worker-node-1 cordoned
evicting pod ...
node/worker-node-1 drained
```

### D2. Switch to the worker's terminal

SSH or EC2 Instance Connect to the worker. Verify hostname:

```bash
sudo su
hostname    # must say worker-node-1
```

### D3. Same repo switch as master

```bash
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.31/deb/Release.key | gpg --dearmor --yes -o /etc/apt/keyrings/kubernetes-apt-keyring-1.31.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring-1.31.gpg] https://pkgs.k8s.io/core:/stable:/v1.31/deb/ /' | tee /etc/apt/sources.list.d/kubernetes-1.31.list

rm /etc/apt/sources.list.d/kubernetes.list
apt update
```

### D4. Upgrade kubeadm on the worker

```bash
apt-mark unhold kubeadm
apt install -y kubeadm=1.31.14-1.1
apt-mark hold kubeadm
```

### D5. `kubeadm upgrade node`

On workers (and additional masters in HA), the command is `upgrade node`, not `upgrade apply`.

```bash
kubeadm upgrade node
```

This fetches the new kubelet config from the cluster and writes it locally.

### D6. Upgrade kubelet + kubectl

```bash
apt-mark unhold kubelet kubectl
apt install -y kubelet=1.31.14-1.1 kubectl=1.31.14-1.1
apt-mark hold kubelet kubectl

systemctl daemon-reload
systemctl restart kubelet
```

### D7. From master — uncordon

Back on master:

```bash
kubectl uncordon worker-node-1
kubectl get nodes
```

The worker should flip to `v1.31.14` within a few seconds.

### D8. Repeat for worker-node-2

Same D1–D7, substituting `worker-node-2`.

---

## 📍 Phase E — Verify

```bash
kubectl get nodes
```

Expected:
```
NAME            STATUS   ROLES           VERSION
master-node     Ready    control-plane   v1.31.14
worker-node-1   Ready    <none>          v1.31.14
worker-node-2   Ready    <none>          v1.31.14
```

```bash
kubectl get pods -A
```

Every pod should be `Running`. Short-lived restarts on `kube-flannel-ds-*` and `kube-proxy-*` pods during each node's kubelet restart are expected — their `RESTARTS` column will show 1.

```bash
kubectl version
```

Client and Server both v1.31.14.

```bash
kubectl cluster-info
```

API reachable, healthy.

---

## 📍 Phase F — Post-Upgrade Backup

Take a fresh snapshot at the new version. This is the "golden state" baseline for the next upgrade cycle.

```bash
ETCDCTL_API=3 etcdctl snapshot save /var/backups/etcd/etcd-snapshot-post-upgrade-$(date +%F-%H%M).db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

ETCDCTL_API=3 etcdctl snapshot status /var/backups/etcd/etcd-snapshot-post-upgrade-*.db -w table
```

Ship offsite.

---

## 🧰 Troubleshooting

### `kubeadm upgrade apply` fails: "context deadline exceeded"

Usually resource pressure on the master. Check `top`, `free -h`, and `df -h`. Pull images manually first to rule out slow network:

```bash
kubeadm config images pull --kubernetes-version v1.31.14
```

Then retry.

### `kubectl` fails with "connection refused" during apiserver restart

Expected during the ~30s restart window. Wait and retry.

### A pod gets stuck in `Terminating` during drain

Force it:
```bash
kubectl delete pod <name> --force --grace-period=0
```

Then continue the drain.

### A node stays `NotReady` after kubelet restart

Check kubelet logs:
```bash
journalctl -u kubelet -n 100 --no-pager
```

Common causes: `SystemdCgroup = false` on containerd, kernel modules not loaded, apiserver unreachable from this node.

### After upgrade, some pods show `RESTARTS` > 0

Normal. Static pods on master and DaemonSet pods on workers restarted when kubelet did. `kubectl get pods -A` showing all `Running` is enough — the restart count resets with any manifest change.

### A worker's kubectl error: "connection refused localhost:8080"

Workers don't have a kubeconfig by default. Running `kubectl` from a worker is wrong — it tries `localhost:8080`. Run cluster commands from the master or the bastion.

### Mixed Linux terminal confusion

Always check `hostname` before running commands. Prompts (`root@master-node` vs `root@worker-node-1`) are the fastest tell.

---

## 🎓 Interview Talking Points

- "I upgrade one minor version at a time — Kubernetes doesn't support skipping. v1.30 to v1.31 directly; for v1.33 I'd do three cycles."
- "Backup etcd first, always. The upgrade can fail at any step; without a snapshot, recovery is reinstalling from scratch."
- "Control plane upgrades on a single-master cluster have ~30–60s of apiserver downtime during restart. Application pods keep serving. For zero control plane downtime, you need HA — 3 masters behind a load balancer, upgraded one at a time."
- "Worker upgrades are zero app downtime via drain + uncordon. Pods reschedule to other workers during the window."
- "The key mental model: `kubeadm upgrade apply` on master once, `kubeadm upgrade node` on every other node (workers and additional masters in HA). kubeadm itself must be the new version before you can run either."
- "After upgrade, take a new snapshot. That's the baseline for next cycle's recovery."

---

## ✅ What You Did

```
✅ Pre-upgrade etcd snapshot (safety net)
✅ Repo switched from v1.30 to v1.31
✅ kubeadm upgraded on all nodes
✅ Control plane upgraded (apiserver, controller, scheduler, kube-proxy, CoreDNS)
✅ Worker-1 upgraded with drain + uncordon
✅ Worker-2 upgraded with drain + uncordon
✅ kubelet + kubectl upgraded on every node
✅ Cluster verified: all 3 nodes Ready at v1.31.14
✅ Post-upgrade snapshot (new baseline)
```

**Production downtime:** 30–60s of control plane (apiserver restart). **Application downtime: 0 seconds.**

Next cycle: v1.31 → v1.32. Same playbook.
