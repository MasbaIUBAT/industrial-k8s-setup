# Phase 3 — Cluster Initialization

Initialize the control plane on master, install Flannel CNI, and join both workers.

> ⚠️ `kubeadm init` runs **once** on the master only. Workers run `kubeadm join` instead. Running `kubeadm init` on a worker will fail with "API server not healthy after 4m" because the advertise-address won't match the node's own IP.

---

## Step 1 — `kubeadm init` on Master

On the **master node** (`root@master-node:`), run:

```bash
kubeadm init \
  --pod-network-cidr=10.244.0.0/16 \
  --apiserver-advertise-address=<master-private-ip>
```

Replace `<master-private-ip>` with the master's actual private IP (from EC2 Console, e.g. `172.31.18.214`).

| Flag | Why |
|------|-----|
| `--pod-network-cidr=10.244.0.0/16` | The pod IP range. `10.244.0.0/16` is Flannel's default. |
| `--apiserver-advertise-address=<master-private-ip>` | The IP the API server binds to and other nodes will connect through. Must be an IP that exists on *this* machine. |

**Takes 2–5 minutes.** Output ends with:

```
Your Kubernetes control-plane has initialized successfully!

...

kubeadm join 172.31.18.214:6443 --token XXX.YYYYYYYY \
    --discovery-token-ca-cert-hash sha256:ZZZZZZZZZZ...
```

**Save the `kubeadm join ...` command in a notepad.** Workers need it.

If the join command is cut off in your terminal, regenerate it any time:

```bash
kubeadm token create --print-join-command
```

Tokens expire after 24 hours — regenerate as needed.

## Step 2 — Configure kubectl on Master

As root:

```bash
export KUBECONFIG=/etc/kubernetes/admin.conf
echo 'export KUBECONFIG=/etc/kubernetes/admin.conf' >> ~/.bashrc
```

Test:
```bash
kubectl get nodes
```

Expected:
```
NAME          STATUS     ROLES           AGE   VERSION
master-node   NotReady   control-plane   1m    v1.30.14
```

**NotReady** is correct for now — Networking (CNI) is not installed yet.

## Step 3 — Install Flannel CNI

```bash
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

Wait 30 seconds, then:
```bash
kubectl get nodes
```

Expected:
```
NAME          STATUS   ROLES           AGE   VERSION
master-node   Ready    control-plane   3m    v1.30.14
```

Also check system pods are healthy:
```bash
kubectl get pods -A
```

All pods should be `Running` or `Completed`:
- `coredns-xxx` × 2
- `etcd-master-node`
- `kube-apiserver-master-node`
- `kube-controller-manager-master-node`
- `kube-scheduler-master-node`
- `kube-proxy-xxx` × 1 (one per node, more after workers join)
- `kube-flannel-ds-xxx` × 1

## Step 4 — Join Worker 1

On **worker-1** (`root@worker-node-1:`), paste the join command from Step 1:

```bash
kubeadm join 172.31.18.214:6443 --token XXX.YYYYYYYY \
    --discovery-token-ca-cert-hash sha256:ZZZZZZZZZZ...
```

Expected output:
```
This node has joined the cluster:
* Certificate signing request was sent to apiserver and a response was received.
* The Kubelet was informed of the new secure connection details.
```

## Step 5 — Join Worker 2

**If worker-2 ever had a failed `kubeadm init` attempt**, clean it first:

```bash
kubeadm reset -f
rm -rf /etc/kubernetes /var/lib/etcd /var/lib/kubelet/* /etc/cni/net.d
systemctl restart kubelet
```

Then paste the same join command:

```bash
kubeadm join 172.31.18.214:6443 --token XXX.YYYYYYYY \
    --discovery-token-ca-cert-hash sha256:ZZZZZZZZZZ...
```

## Step 6 — Verify from Master

Back on master:
```bash
kubectl get nodes
```

Expected:
```
NAME            STATUS   ROLES           AGE   VERSION
master-node     Ready    control-plane   10m   v1.30.14
worker-node-1   Ready    <none>          3m    v1.30.14
worker-node-2   Ready    <none>          2m    v1.30.14
```

If a worker shows `NotReady`, wait 30–60 seconds (Flannel pod needs to deploy on it) and check again:

```bash
kubectl get pods -n kube-flannel -o wide
```

Should show one `kube-flannel-ds-xxx` pod per node, all `Running`.

## Step 7 — Celebration Test

```bash
kubectl run nginx --image=nginx
kubectl get pods -o wide
```

Expected:
```
NAME    READY   STATUS    RESTARTS   AGE   IP           NODE
nginx   1/1     Running   0          8s    10.244.X.X   worker-node-X
```

The pod gets an IP in Flannel's `10.244.0.0/16` range and is auto-scheduled on one of the workers. Clean up:

```bash
kubectl delete pod nginx
```

## ✅ Done

Cluster is live. But accessing it from master directly is not how you'd do it in production.

Next: [Phase 4 — Bastion Setup](05-bastion-setup.md)
