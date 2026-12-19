# Troubleshooting Log

Every real problem I hit while building this cluster, with the root cause and fix. If you're following the main docs and something breaks, this is probably where you'll find the answer.

---

## ISP IP rotation breaking SSH rules

**Symptom:** SSH to the bastion worked earlier, then stopped working an hour later. No config was changed.

**Root cause:** My ISP uses CGNAT and rotates the last octet of the public IP every few hours (`103.209.197.162 → .163 → .169 → .162 …`). Any SG rule scoped to `/32` (one exact IP) breaks the moment the IP shifts.

**Fix:** Change all "My IP" rules from `/32` to the ISP's `/24` range. Example:

- Before: `103.209.197.162/32`
- After: `103.209.197.0/24`

This allows the entire ISP subnet while still blocking the rest of the internet. Done in all three SGs' SSH rules.

**Prevention:** Check what your ISP does. If `whatismyipaddress.com` shows different IPs on repeat refresh, it's CGNAT — use `/24`.

---

## Can't connect with EC2 Instance Connect

**Symptom:** AWS Console → Connect → EC2 Instance Connect → "Failed to connect to your instance".

**Root cause:** EC2 Instance Connect opens SSH from AWS's own servers, not from your laptop. The source IP for that connection is in a specific AWS-published CIDR range (`18.206.107.24/29` for us-east-1). My SG only allowed my ISP's IP.

**Fix:** Add this rule to every SG you want to use Instance Connect with:

- Type: SSH
- Source: `18.206.107.24/29` (for us-east-1; other regions in [AWS ip-ranges.json](https://ip-ranges.amazonaws.com/ip-ranges.json))
- Description: `EC2 Instance Connect`

---

## Bastion no internet

**Symptom:** On the bastion, `apt update`, `curl https://...`, even `ping 8.8.8.8` all fail with "Network is unreachable".

**Root cause:** The bastion SG's outbound rule was set to "SSH 22 → 0.0.0.0/0" only. Default AWS SG outbound is "All traffic → 0.0.0.0/0" but someone (me) had edited it. With only SSH 22 outbound allowed, every other port was implicitly denied — no HTTP, no HTTPS, no DNS, no ICMP.

**Fix:** EC2 → Security Groups → `k8s-bastion-sg` → Outbound rules → Edit:

- Delete the SSH-only rule
- Add: Type `All traffic`, Destination `0.0.0.0/0`
- Save

Changes take effect immediately. Re-test with `ping -c 3 8.8.8.8`.

**Lesson:** When a machine has "no internet" from inside, check the SG's outbound rules before blaming VPC routing or NACLs.

---

## containerd SystemdCgroup setting

**Symptom:** Pods start, but then random restarts and OOM kills. In some setups, `kubeadm init` hangs at "API server not healthy".

**Root cause:** containerd's default config uses `SystemdCgroup = false` (cgroupfs driver). Ubuntu uses systemd as the init system and manages cgroups through the systemd cgroup driver. kubelet defaults to the systemd driver too. If containerd uses cgroupfs while kubelet uses systemd, there's a mismatch — resource accounting breaks silently.

**Fix:** After generating `/etc/containerd/config.toml`, replace `SystemdCgroup = false` with `true`:

```bash
sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
systemctl restart containerd
```

Verify:
```bash
grep SystemdCgroup /etc/containerd/config.toml
```

**Lesson:** Required on every node (master + workers). Easiest to do immediately after `containerd config default | tee ...`, in the same block. Otherwise you'll forget.

---

## Multi-line paste breaks

**Symptom:** Pasted a long block of commands into EC2 Instance Connect's browser terminal. Only the last command ran, or commands got mashed together as one command.

**Root cause:** Browser terminals don't always treat `\n` in pasted text as `Enter`. The whole block often lands as a single command string, and only the final `Enter` keypress executes it.

**Fix (two options):**

1. **Paste one command at a time.** Each `Enter` keypress is guaranteed to execute. Slow but reliable.
2. **Paste in 3–5 line chunks.** Wait for each chunk to finish, then paste the next.

For `cat <<EOF ... EOF` blocks, paste the whole block in one go — the heredoc mechanism survives, but don't mix multiple heredocs in one paste.

For something like a kubeconfig that absolutely has to transfer whole, use the base64 trick:

```bash
# on source machine:
base64 -w 0 /path/to/file

# on target machine:
echo 'PASTE_HERE' | base64 -d > /path/to/file
```

One long line — nothing to corrupt.

---

## kubeadm init accidentally run on worker

**Symptom:** `kubeadm init` fails after 4 minutes with "API server is not healthy after 4m0s" and "context deadline exceeded".

**Root cause:** I ran `kubeadm init --apiserver-advertise-address=172.31.18.214 ...` on worker-node-2. But `172.31.18.214` is the master's private IP, not worker-2's. kubeadm couldn't bind the API server to an IP that doesn't exist on the current machine.

**Fix:** Clean up and re-run `kubeadm init` on the correct host:

```bash
# on the worker that was mis-initialized:
kubeadm reset -f
rm -rf /etc/kubernetes /var/lib/etcd /var/lib/kubelet/* /etc/cni/net.d
systemctl restart kubelet

# then the worker is clean — join it with kubeadm join later
```

Then run `kubeadm init` on the actual master.

**Lesson:** Always check the prompt (`root@master-node:` vs `root@worker-node-X:`) before running cluster-level commands. Workers only run `kubeadm join`, never `kubeadm init`.

---

## Worker joined but shows NotReady

**Symptom:** `kubeadm join` succeeded, but `kubectl get nodes` shows the worker as `NotReady`.

**Root cause:** The Flannel pod for that worker hasn't been scheduled and started yet. Usually takes 30–90 seconds after join.

**Fix:** Wait and re-check.

```bash
kubectl get pods -n kube-flannel -o wide
```

You should see a `kube-flannel-ds-xxx` pod running on the new worker. Once it's `Running`, the node will flip to `Ready` within seconds.

If it stays stuck, check the pod's logs:
```bash
kubectl logs -n kube-flannel kube-flannel-ds-xxx
```

Common root causes: SG blocking Flannel's UDP 8472, or `br_netfilter` kernel module not loaded.

---

## kubectl on worker returns "connection refused localhost:8080"

**Symptom:** Ran `kubectl get nodes` on a worker node. Error:
```
The connection to the server localhost:8080 was refused - did you specify the right host or port?
```

**Root cause:** `kubectl` needs a kubeconfig file. Workers don't have one — only the master does. `kubectl` is defaulting to `localhost:8080`, which is nothing on a worker.

**Fix:** This is expected behavior. `kubectl` is meant to run from master or bastion, not workers. Don't try to run cluster commands from worker nodes.

---

## `kubectl: command not found` on bastion

**Symptom:** Ran `kubectl version --client` on bastion, got "command not found".

**Root cause:** Pasted the whole kubectl install block at once in EC2 Instance Connect, and only the last command actually executed. `apt install -y kubectl` was skipped.

**Fix:** Re-run the install steps one at a time:

```bash
apt update
apt install -y apt-transport-https ca-certificates curl gpg
mkdir -p /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | gpg --dearmor --yes -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /' | tee /etc/apt/sources.list.d/kubernetes.list
apt update
apt install -y kubectl
```

---

## `curl: Failed to connect to pkgs.k8s.io port 443`

**Symptom:** `curl` to download the Kubernetes GPG key hangs for 2 minutes, then times out with "Network is unreachable".

**Root cause (common):** Bastion SG outbound was restricted. See [Bastion no internet](#bastion-no-internet).

**Root cause (less common):** DNS resolving to IPv6, but IPv6 routing broken. The curl output shows attempts to IPv6 addresses (`2600:...`) failing.

**Fix for IPv6 issue:** Force IPv4 globally in apt and curl:

```bash
echo 'Acquire::ForceIPv4 "true";' | tee /etc/apt/apt.conf.d/99force-ipv4
curl -4 -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

The `-4` flag forces IPv4 for that curl invocation. The apt config applies it to all future `apt` commands.

---

## `cat /etc/kubernetes/admin.conf: No such file or directory` on bastion

**Symptom:** Ran `cat /etc/kubernetes/admin.conf` on bastion looking for the kubeconfig.

**Root cause:** `admin.conf` only exists on the master (created by `kubeadm init`). The bastion never ran `kubeadm init`, so it doesn't have one.

**Fix:** Copy the file **from master**:

1. On master: `cat /etc/kubernetes/admin.conf` → copy output
2. On bastion: `nano ~/.kube/config` → paste → save

Or use the base64 method in [Phase 4](05-bastion-setup.md#method-b--base64-bulletproof-if-paste-gets-truncated).

---

## `tail: /etc/containerd/config.toml: No such file or directory` after apt install

**Symptom:** `apt install -y containerd` succeeded, but `/etc/containerd/config.toml` doesn't exist.

**Root cause:** containerd ships without a config file. You have to generate one with `containerd config default`.

**Fix:**
```bash
mkdir -p /etc/containerd
containerd config default | tee /etc/containerd/config.toml > /dev/null
```

Then don't forget to set `SystemdCgroup = true` (see above).

---

## Cost gotcha

**Symptom:** AWS bill at end of month was higher than expected.

**Root cause:** 4 × t2.medium running 24/7 is about $120/month. Left them running for the whole learning period.

**Fix:**

- **Stop instances when not learning.** EC2 → Actions → Stop. Compute charges stop; you only pay for EBS storage (~$0.10/GB/month).
- Starting again resumes everything — state, installed software, cluster all intact.
- **Public IPs change on stop/start** (unless you allocate Elastic IPs). Note the new IPs each time.
- Set an AWS budget alert for $10/month to catch surprises early.
