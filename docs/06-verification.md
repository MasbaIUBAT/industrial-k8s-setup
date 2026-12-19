# Phase 5 — Verification

Prove the cluster works end-to-end before moving on to production hardening.

Run everything from the **bastion** (the proper production pattern).

## Check 1 — All Nodes Ready

```bash
kubectl get nodes -o wide
```

Expected: 3 nodes, all `Ready`, with internal IPs matching their EC2 private IPs.

## Check 2 — All System Pods Running

```bash
kubectl get pods -A
```

All pods should be `Running`:

| Namespace | Pods | What they do |
|-----------|------|--------------|
| `kube-system` | `coredns-xxx` × 2 | Cluster DNS |
| `kube-system` | `etcd-master-node` | Cluster state storage |
| `kube-system` | `kube-apiserver-master-node` | Control plane API |
| `kube-system` | `kube-controller-manager-master-node` | Controllers (deployments, replicasets, …) |
| `kube-system` | `kube-scheduler-master-node` | Schedules pods onto nodes |
| `kube-system` | `kube-proxy-xxx` × 3 | Service iptables rules (one per node) |
| `kube-flannel` | `kube-flannel-ds-xxx` × 3 | CNI networking (one per node) |

If any are not Running, inspect:
```bash
kubectl describe pod -n <namespace> <pod-name>
kubectl logs -n <namespace> <pod-name>
```

## Check 3 — Scheduler + Networking

Deploy a small app that will land on one of the workers:

```bash
kubectl create deployment nginx-demo --image=nginx --replicas=3
kubectl get pods -o wide
```

Expected: 3 nginx pods spread across worker-node-1 and worker-node-2 (master has a taint that prevents regular pods from landing there).

Each pod gets a `10.244.X.X` IP from Flannel's range — proof CNI is working.

## Check 4 — Service DNS

```bash
kubectl expose deployment nginx-demo --port=80 --type=ClusterIP
kubectl get svc
```

From any pod, try resolving the service:

```bash
kubectl run tmp --rm -it --image=busybox --restart=Never -- nslookup nginx-demo
```

Expected: the service name resolves to a `ClusterIP`. CoreDNS working, iptables rules from kube-proxy working, `br_netfilter` setting proven.

## Check 5 — NodePort

Make the nginx deployment reachable from the public internet:

```bash
kubectl expose deployment nginx-demo --port=80 --type=NodePort --name=nginx-np
kubectl get svc nginx-np
```

Note the NodePort (something like `30080` in the `PORT(S)` column).

Open in a browser:
```
http://<any-worker-public-ip>:30080
```

Expected: Nginx welcome page. This proves:
- Pod reachable from outside
- `ip_forward` kernel setting is working
- Worker SG allows NodePort range (30000–32767)

## Check 6 — Cleanup

```bash
kubectl delete svc nginx-np nginx-demo
kubectl delete deployment nginx-demo
```

## Save Screenshots for the Repo

Take and commit screenshots of:

- `kubectl get nodes` output (all 3 Ready)
- `kubectl get pods -A` (all system pods Running)
- `kubectl get pods -o wide` after creating nginx-demo (pods spread across workers)
- Nginx welcome page in browser via NodePort

Put them under `images/` in the repo.

## ✅ Phase 1–5 Complete

You now have a verified, working Kubernetes cluster accessed via a bastion host — the same pattern production clusters use.

Next: Phase 6 — Security hardening (RBAC, Network Policies, Secrets encryption).
