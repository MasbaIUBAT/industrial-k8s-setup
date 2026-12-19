# Phase 2 — Common Node Setup

Prepare the 3 cluster nodes (master + 2 workers) so Kubernetes can run on them. This is run **on each node identically**, except for the hostname.

> ⚠️ Run these steps on the master, worker-1, and worker-2. **Do NOT run on the bastion** — the bastion gets a different setup in [Phase 4](05-bastion-setup.md).

> ⚠️ Browser-based EC2 Instance Connect sometimes breaks multi-line pastes. Paste one command at a time, or use small 3–4 line blocks. See [troubleshooting](troubleshooting.md#multi-line-paste-breaks).

---

## Step 1 — Become Root

```bash
sudo su
```

Prompt should become `root@ip-XXX:/home/ubuntu#`.

## Step 2 — Set Hostname

**On the master:**
```bash
hostnamectl set-hostname master-node
```

**On worker-1:**
```bash
hostnamectl set-hostname worker-node-1
```

**On worker-2:**
```bash
hostnamectl set-hostname worker-node-2
```

Verify:
```bash
hostname
```

The prompt will refresh to the new hostname on next login.

## Step 3 — System Update

```bash
apt update -y && apt upgrade -y
```

Takes 2–3 minutes. Accept defaults on any prompts.

## Step 4 — Disable Swap

Kubernetes requires swap to be off for predictable memory accounting.

```bash
swapoff -a
sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
```

Verify (`Swap:` row should show `0B`):
```bash
free -h | grep Swap
```

## Step 5 — Load Kernel Modules

Two modules Kubernetes needs:

- **`overlay`** — for container image layers (filesystem, nothing to do with networking)
- **`br_netfilter`** — lets iptables see traffic that flows through the Linux bridge (needed for kube-proxy's Service rules to work)

```bash
modprobe overlay
modprobe br_netfilter

cat <<EOF | tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
```

Verify (both modules should appear):
```bash
lsmod | grep -E "overlay|br_netfilter"
```

## Step 6 — Network sysctls

Three settings:

- `bridge-nf-call-iptables = 1` — bridge-traffic goes through iptables (needed for Services)
- `bridge-nf-call-ip6tables = 1` — same for IPv6
- `ip_forward = 1` — makes the node act as a router for pod-to-pod traffic across nodes

```bash
cat <<EOF | tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sysctl --system
```

Verify:
```bash
sysctl net.ipv4.ip_forward
sysctl net.bridge.bridge-nf-call-iptables
```

Both must show `= 1`.

## Step 7 — Install containerd

```bash
apt install -y containerd
```

Generate the default config:
```bash
mkdir -p /etc/containerd
containerd config default | tee /etc/containerd/config.toml > /dev/null
```

**Critical:** change `SystemdCgroup = false` to `true`:
```bash
sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
```

Verify:
```bash
grep SystemdCgroup /etc/containerd/config.toml
```

Expected: `SystemdCgroup = true`.

> ⚠️ Default is `false`. Ubuntu uses systemd as the init system and systemd manages cgroups. kubelet defaults to the systemd cgroup driver. If containerd uses cgroupfs (the default), there's a mismatch — kubelet writes resource limits to one cgroup tree, containerd to another, and pods experience random restarts. Setting this to `true` aligns kubelet, containerd, and systemd on the same cgroup driver. **This is the single most common Kubernetes install mistake.**

Restart and enable:
```bash
systemctl restart containerd
systemctl enable containerd
```

## Step 8 — Install kubeadm, kubelet, kubectl

```bash
apt install -y apt-transport-https ca-certificates curl gpg
mkdir -p /etc/apt/keyrings
```

Add the Kubernetes repo (v1.30):
```bash
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /' | tee /etc/apt/sources.list.d/kubernetes.list
```

Install:
```bash
apt update
apt install -y kubelet kubeadm kubectl
```

Lock versions so `apt upgrade` can't accidentally break the cluster:
```bash
apt-mark hold kubelet kubeadm kubectl
```

Enable kubelet:
```bash
systemctl enable --now kubelet
```

> ℹ️ kubelet will keep restarting until `kubeadm init` (on master) or `kubeadm join` (on workers) actually configures it. That's normal.

## Step 9 — Verify

```bash
echo "Hostname:     $(hostname)"
echo "Swap:         $(free -h | grep Swap | awk '{print $2}')"
echo "Containerd:   $(systemctl is-active containerd)"
echo "SystemdCgroup:$(grep SystemdCgroup /etc/containerd/config.toml | tr -d ' ')"
kubeadm version -o short
```

Expected output pattern:
```
Hostname:     master-node (or worker-node-1/2)
Swap:         0B
Containerd:   active
SystemdCgroup:SystemdCgroup=true
v1.30.14
```

## ✅ Done on this node

Repeat Steps 1–9 on each of the 3 cluster nodes, changing only the hostname in Step 2.

Next: [Phase 3 — Cluster Initialization](04-cluster-init.md)
