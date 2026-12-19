# Phase 4 — Bastion Setup

Install `kubectl` on the bastion and copy the kubeconfig from master, so the bastion can manage the cluster without ever SSH'ing into the master.

> ⚠️ Before starting, verify `k8s-bastion-sg` has **outbound `All traffic → 0.0.0.0/0`**. If outbound is restricted to SSH 22 only, nothing in this doc will work. See [troubleshooting](troubleshooting.md#bastion-no-internet).

---

## Step 1 — Open Bastion Terminal

EC2 Console → Instances → `k8s-bastion` → **Connect** → **EC2 Instance Connect**.

```bash
sudo su
```

## Step 2 — Verify Internet Connectivity

```bash
ping -c 3 8.8.8.8
```

If packets return in milliseconds, internet works. If it hangs or shows "Network is unreachable", the bastion SG outbound rule is wrong — fix it before continuing (see [troubleshooting](troubleshooting.md#bastion-no-internet)).

## Step 3 — Install kubectl Only

The bastion doesn't need `kubeadm` or `kubelet` — it won't run pods or initialize anything. Only `kubectl` for talking to the API.

```bash
apt update
apt install -y apt-transport-https ca-certificates curl gpg
mkdir -p /etc/apt/keyrings
```

```bash
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

```bash
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /' | tee /etc/apt/sources.list.d/kubernetes.list
```

```bash
apt update
apt install -y kubectl
```

Verify:
```bash
kubectl version --client
```

Should print `Client Version: v1.30.14`.

## Step 4 — Copy kubeconfig from Master

The kubeconfig (`/etc/kubernetes/admin.conf`) lives on the master. The bastion needs a copy to authenticate to the API.

### Method A — nano + copy/paste (simple, works for most)

**On master:**
```bash
cat /etc/kubernetes/admin.conf
```

Select the **entire output** from `apiVersion: v1` down to `-----END RSA PRIVATE KEY-----`. Copy (Ctrl+C).

**On bastion:**
```bash
mkdir -p ~/.kube
nano ~/.kube/config
```

Paste with `Ctrl+Shift+V` or right-click → Paste.

Save: `Ctrl+X` → `Y` → `Enter`.

```bash
chmod 600 ~/.kube/config
```

Verify the file is complete (last line should be `-----END RSA PRIVATE KEY-----`):
```bash
tail -3 ~/.kube/config
```

### Method B — base64 (bulletproof if paste gets truncated)

Multi-line paste in browser terminals can drop characters. If Method A fails, use base64.

**On master:**
```bash
base64 -w 0 /etc/kubernetes/admin.conf
```

This prints the entire file as a **single long line** (no newlines → no paste corruption). Triple-click to select, copy.

**On bastion:**
```bash
mkdir -p ~/.kube
echo 'PASTE_THE_BASE64_STRING_HERE' | base64 -d > ~/.kube/config
chmod 600 ~/.kube/config
```

Replace `PASTE_THE_BASE64_STRING_HERE` with what you copied (keep the quotes).

Verify as before:
```bash
tail -3 ~/.kube/config
```

## Step 5 — Test Cluster Access from Bastion

```bash
kubectl get nodes
```

Expected:
```
NAME            STATUS   ROLES           AGE   VERSION
master-node     Ready    control-plane   45m   v1.30.14
worker-node-1   Ready    <none>          35m   v1.30.14
worker-node-2   Ready    <none>          30m   v1.30.14
```

**🎉 Industrial Standard Setup complete!** The bastion now manages the cluster, and the master's SSH ports are no longer needed for day-to-day admin.

## Common Errors

### `Unable to connect to the server: dial tcp X.X.X.X:6443: i/o timeout`

Master SG doesn't allow bastion to reach port 6443. Check `k8s-master-sg` for a rule:
- Custom TCP, 6443, source `k8s-bastion-sg`

### `error loading config file ...: yaml: ...`

The paste was incomplete or corrupted. Re-copy from master using Method B (base64).

### `x509: certificate signed by unknown authority`

Certificate data in the pasted config was truncated. Re-copy from master using Method B.

### `Command 'kubectl' not found`

Step 3 didn't finish — `apt install -y kubectl` was skipped or failed. Re-run Step 3 one command at a time.

## ✅ Done

You now have:
- A fully working Kubernetes cluster (master + 2 workers)
- `kubectl` access from the bastion host
- Admin access isolated from direct internet exposure
- An architecture that mirrors how real production clusters are accessed

Next: [Phase 5 — Verification](06-verification.md)
