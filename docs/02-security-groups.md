# Security Group Configuration

Detailed walkthrough of the three security groups used in this cluster, with the reasoning behind each rule.

## Overview

Three security groups:

| SG Name          | Attached To              | Purpose                        |
|------------------|--------------------------|--------------------------------|
| k8s-master-sg    | Master node              | Control plane access           |
| k8s-worker-sg    | Worker 1, Worker 2       | Workload nodes (shared SG)     |
| k8s-bastion-sg   | Bastion host             | Jump host access               |

All three share the same outbound rule: default "allow all" — no changes needed.

---

## Design Principles

1. **Reference by SG ID, not IP.** Rules point at other security groups (`sg-xxx`), not hard-coded IPs. If an instance's IP changes, the rules keep working.
2. **One SG per role, not per instance.** Both workers share `k8s-worker-sg`. Adding a Worker 3 later only needs the same SG attached.
3. **Minimum open ports.** Each SG only opens what that role genuinely needs.
4. **Self-reference for intra-tier traffic.** The worker SG references itself so workers can talk to each other; the master SG references itself for etcd quorum.

---

## `k8s-master-sg` — Master Node

### Inbound Rules

| # | Type         | Port        | Source                | Why                                      |
|---|--------------|-------------|-----------------------|------------------------------------------|
| 1 | SSH          | 22          | My IP (ISP /24)       | Direct emergency SSH from laptop         |
| 2 | SSH          | 22          | k8s-bastion-sg        | Normal SSH via bastion                   |
| 3 | Custom TCP   | 6443        | k8s-bastion-sg        | `kubectl` from bastion reaches API       |
| 4 | Custom TCP   | 6443        | k8s-worker-sg         | kubelet on workers → API server          |
| 5 | Custom TCP   | 2379-2380   | k8s-master-sg (self)  | etcd client + peer                       |
| 6 | Custom TCP   | 10250       | k8s-master-sg (self)  | kubelet on master itself                 |
| 7 | Custom TCP   | 10259       | k8s-master-sg (self)  | kube-scheduler                           |
| 8 | Custom TCP   | 10257       | k8s-master-sg (self)  | kube-controller-manager                  |
| 9 | All traffic  | All         | k8s-worker-sg         | Pod networking from workers (TCP+UDP)    |

### Why "All traffic" instead of "All TCP" for rule 9

Pod networking uses more than TCP:

- Flannel VXLAN uses UDP 8472
- DNS uses UDP 53
- Health checks use ICMP

Restricting to TCP breaks the CNI silently — pods run but can't reach each other.

---

## `k8s-worker-sg` — Workers (shared)

### Inbound Rules

| # | Type         | Port          | Source                | Why                                      |
|---|--------------|---------------|-----------------------|------------------------------------------|
| 1 | SSH          | 22            | My IP (ISP /24)       | Direct emergency SSH from laptop         |
| 2 | SSH          | 22            | k8s-bastion-sg        | Normal SSH via bastion                   |
| 3 | Custom TCP   | 10250         | k8s-master-sg         | Master → kubelet (logs, exec, pod ops)   |
| 4 | Custom TCP   | 30000-32767   | 0.0.0.0/0             | NodePort services (accessible publicly)  |
| 5 | All traffic  | All           | k8s-master-sg         | Pod networking from master               |
| 6 | All traffic  | All           | k8s-worker-sg (self)  | Worker-to-worker pod networking          |

### Why NodePort is open to 0.0.0.0/0

NodePort services are the simplest way to expose a pod to the outside world for testing. In production, this range would be restricted to a load balancer's SG or an office IP range.

### Why rule 6 is critical

Without the self-reference, a pod on Worker 1 cannot talk to a pod on Worker 2. The CNI will appear to work but cross-node traffic silently drops.

---

## `k8s-bastion-sg` — Bastion Host

### Inbound Rules

| # | Type | Port | Source           | Why                   |
|---|------|------|------------------|-----------------------|
| 1 | SSH  | 22   | My IP (ISP /24)  | Admin access only     |

That's it. One rule.

### Why so minimal

The bastion is the only internet-facing node. Every open port on it is an attack surface. It doesn't serve HTTP, it doesn't run pods, it doesn't host a database — it only needs to accept SSH from the admin.

---

## Verification

After saving all rules, verify end-to-end:

```bash
# From laptop
ssh -A -i ~/.ssh/your-key.pem ubuntu@<bastion-public-ip>

# From bastion
ssh ubuntu@<master-private-ip>
ssh ubuntu@<worker-1-private-ip>
ssh ubuntu@<worker-2-private-ip>
```

All four connections should succeed with no password prompts.

---

## Common Mistakes to Avoid

1. **Using "All TCP" instead of "All traffic" for pod networking.** Breaks CNI silently.
2. **Forgetting the self-reference on worker SG.** Pods on different workers can't communicate.
3. **Opening SSH to 0.0.0.0/0 on bastion for convenience.** Defeats the entire point of having a bastion.
4. **Separate SG per worker.** Doesn't scale and breaks the self-reference pattern.
5. **Hard-coding IPs instead of SG references.** Breaks when instances are replaced.
