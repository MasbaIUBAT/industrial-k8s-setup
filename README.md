# Industrial Standard Kubernetes Setup on AWS EC2

A production-oriented Kubernetes cluster setup from scratch on AWS, with a dedicated bastion host for secure cluster access. Built manually first to deeply understand each component, then planned to evolve into Bash scripts, Ansible, and Terraform.

**Author:** Masba Uddin Rumi
**GitHub:** [MasbaIUBAT](https://github.com/MasbaIUBAT)
**Started:** December 2026

---

## 📐 Architecture

```
┌─────────────────────┐
│   Bastion Host      │  ← Only entry point from the internet
│   (t2.medium)       │     Runs kubectl to manage the cluster
│   k8s-bastion-sg    │
└──────────┬──────────┘
           │ SSH (22) + kubectl (6443)
           ↓
┌─────────────────────┐
│   Master Node       │  ← API server, etcd, scheduler, controller
│   (t2.medium)       │     Control plane of the cluster
│   k8s-master-sg     │
└──────────┬──────────┘
           │ Pod networking
      ┌────┴────┐
      ↓         ↓
┌──────────┐ ┌──────────┐
│ Worker 1 │ │ Worker 2 │  ← Actual application pods run here
│t2.medium │ │t2.medium │
│k8s-worker-sg (shared)│
└──────────┘ └──────────┘
```

### Why a Bastion Host?

Directly exposing the Kubernetes master to the internet is a security risk. The bastion acts as a controlled jump host — all administrative access to the cluster goes through it. Benefits:

- Master and workers have no public SSH exposure
- One hardened host to monitor and audit
- IP-based access control enforced only at the bastion
- `kubectl` runs from bastion, never on the master itself

---

## 🖥️ Infrastructure

| Role        | Instance Type | OS            | AZ         | Purpose                    |
|-------------|---------------|---------------|------------|----------------------------|
| Master      | t2.medium     | Ubuntu 22.04  | us-east-1c | Kubernetes control plane   |
| Worker 1    | t2.medium     | Ubuntu 22.04  | us-east-1c | Workload node              |
| Worker 2    | t2.medium     | Ubuntu 22.04  | us-east-1c | Workload node              |
| Bastion     | t2.medium     | Ubuntu 22.04  | us-east-1c | kubectl + SSH jump host    |

**Design decision:** All instances in the same AZ for zero-cost data transfer and minimal pod-to-pod latency. Multi-AZ HA can be added in a later phase.

---

## 🛡️ Security Group Design

Three security groups, cross-referenced by ID so IPs can change without breaking rules.

### `k8s-master-sg` — Master Node

| Type         | Port        | Source                | Purpose                          |
|--------------|-------------|-----------------------|----------------------------------|
| SSH          | 22          | My IP (ISP CIDR)      | Emergency direct SSH             |
| SSH          | 22          | k8s-bastion-sg        | SSH from bastion                 |
| Custom TCP   | 6443        | k8s-bastion-sg        | kubectl → API server             |
| Custom TCP   | 6443        | k8s-worker-sg         | Workers → API server             |
| Custom TCP   | 2379-2380   | k8s-master-sg (self)  | etcd cluster communication       |
| Custom TCP   | 10250       | k8s-master-sg (self)  | kubelet API                      |
| Custom TCP   | 10259       | k8s-master-sg (self)  | kube-scheduler                   |
| Custom TCP   | 10257       | k8s-master-sg (self)  | kube-controller-manager          |
| All traffic  | All         | k8s-worker-sg         | Pod networking from workers      |

### `k8s-worker-sg` — Workers (shared)

| Type         | Port          | Source                | Purpose                          |
|--------------|---------------|-----------------------|----------------------------------|
| SSH          | 22            | My IP (ISP CIDR)      | Emergency direct SSH             |
| SSH          | 22            | k8s-bastion-sg        | SSH from bastion                 |
| Custom TCP   | 10250         | k8s-master-sg         | Master → kubelet                 |
| Custom TCP   | 30000-32767   | 0.0.0.0/0             | NodePort services                |
| All traffic  | All           | k8s-master-sg         | Pod networking from master       |
| All traffic  | All           | k8s-worker-sg (self)  | Worker-to-worker pod networking  |

**Design decision:** Both workers share one SG. Adding more workers later only requires attaching the same SG — all rules apply automatically.

### `k8s-bastion-sg` — Bastion Host

| Type | Port | Source           | Purpose              |
|------|------|------------------|----------------------|
| SSH  | 22   | My IP (ISP CIDR) | Admin SSH access     |

**Design decision:** Minimum attack surface. The bastion is internet-facing, so nothing else is exposed on it. Outbound traffic uses the default "allow all" rule.

### ISP CIDR Note

The author's ISP (Brisk Systems, Dhaka) uses CGNAT and rotates the last octet of the public IP. Instead of `/32` (one specific IP), the SGs allow the `/24` range for the ISP subnet. This keeps SSH working across IP rotations while still blocking the rest of the internet.

---

## 🔑 SSH Access Pattern

Only the bastion is reachable from the outside. All other nodes are reached through it using SSH agent forwarding — the private key never leaves the laptop.

### One-time setup on the laptop

```bash
# Start SSH agent and load the key
eval $(ssh-agent)
ssh-add ~/.ssh/your-key.pem
```

### Optional: `~/.ssh/config` for named hosts

```
Host bastion
    HostName <bastion-public-ip>
    User ubuntu
    IdentityFile ~/.ssh/your-key.pem
    ForwardAgent yes

Host master
    HostName <master-private-ip>
    User ubuntu
    ProxyJump bastion

Host worker1
    HostName <worker-1-private-ip>
    User ubuntu
    ProxyJump bastion

Host worker2
    HostName <worker-2-private-ip>
    User ubuntu
    ProxyJump bastion
```

After this, access is as simple as:

```bash
ssh bastion
ssh master
ssh worker1
ssh worker2
```

---

## 📋 Progress Checklist

### Phase 1 — Infrastructure (in progress)

- [x] 4 EC2 instances launched (Ubuntu 22.04, t2.medium)
- [x] All instances in the same VPC and AZ (us-east-1c)
- [x] Security groups designed and named
- [x] SG rules configured with cross-references
- [x] SG rules documented
- [ ] SSH access verified end-to-end
- [ ] Hostnames set on each node

### Phase 2 — Common node preparation

- [ ] Swap disabled (`swapoff -a`)
- [ ] Kernel modules loaded (`overlay`, `br_netfilter`)
- [ ] Networking sysctls applied (`bridge-nf-call-iptables`, `ip_forward`)
- [ ] containerd installed with `SystemdCgroup = true`
- [ ] kubeadm, kubelet, kubectl installed and pinned

### Phase 3 — Cluster initialization

- [ ] `kubeadm init` on master
- [ ] CNI plugin installed (Flannel)
- [ ] Workers joined to cluster
- [ ] `kubectl get nodes` shows all 3 nodes Ready

### Phase 4 — Bastion configuration

- [ ] kubectl installed on bastion
- [ ] kubeconfig copied from master
- [ ] API server reachable from bastion
- [ ] `kubectl get nodes` works from bastion

### Phase 5 — Verification and hardening

- [ ] Sample pod deployed to confirm networking
- [ ] NodePort service tested from outside
- [ ] RBAC: limited developer user created
- [ ] Separate kubeconfig for developer with namespace scope

---

## 🗺️ Roadmap — Making it "Industrial Standard"

This repo will evolve in phases. Each phase keeps the previous one and adds a new layer.

| Phase | What | Why |
|-------|------|-----|
| 1 | Manual setup (current) | Understand every piece before automating |
| 2 | Bash scripts | Make the manual setup repeatable |
| 3 | Ansible playbooks | Configuration management across nodes |
| 4 | Terraform modules | Infrastructure as code for EC2, SGs, VPC |
| 5 | Observability | Prometheus + Grafana + Loki |
| 6 | GitOps | ArgoCD deploying apps from this repo |
| 7 | Production features | Ingress + cert-manager, HPA, backups (Velero) |

---

## 📂 Repository Structure

```
industrial-k8s-setup/
├── README.md                    ← this file
├── docs/
│   ├── 01-architecture.md
│   ├── 02-security-groups.md
│   ├── 03-common-node-setup.md
│   ├── 04-master-init.md
│   ├── 05-workers-join.md
│   ├── 06-bastion-setup.md
│   └── 07-verification.md
├── scripts/                     ← Phase 2
├── ansible/                     ← Phase 3
├── terraform/                   ← Phase 4
├── manifests/                   ← Kubernetes YAML
└── images/
    └── architecture.png
```

---

## 🧰 Troubleshooting Log

A running log of issues encountered and how they were resolved — the most useful part of this repo for future reference and interviews.

### ISP IP rotation breaking SSH rules

**Issue:** SSH to bastion started failing after a few hours even though the laptop was never rebooted or moved.

**Root cause:** The ISP uses CGNAT and rotates the last octet of the public IP (e.g., `103.209.197.162` → `.163` → `.169`). SG rules scoped to `/32` broke on every rotation.

**Fix:** Changed all "My IP" rules from `/32` to the ISP's `/24` range. SSH now survives rotations.

---

## 📚 References

- [Kubernetes Documentation](https://kubernetes.io/docs/home/)
- [kubeadm Cluster Setup](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)
- [AWS Security Group Best Practices](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)

---

## 📜 License

MIT — use this as a starting point for your own learning, modify freely.
