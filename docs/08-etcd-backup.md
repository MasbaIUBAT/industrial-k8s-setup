# Phase 5b — etcd Backup

How to back up the cluster's brain — **etcd** — and why you must have one before any upgrade, change, or recovery operation.

> **Prerequisites:** cluster live, root access to master.

---

## 🧠 What Is etcd?

**etcd is the cluster's database.** Every piece of Kubernetes state lives in it:

- Every Namespace, Pod, Deployment, Service, Secret, ConfigMap
- Every RBAC rule (ClusterRoles, RoleBindings)
- Every node's registration
- Every CRD (Custom Resource Definition)

**Everything else is derivable.** Lose etcd → lose the cluster. kube-apiserver, scheduler, controller-manager all read from etcd; if etcd data is gone, they have nothing to serve.

**etcd runs as a static pod on the master** (in a `kubeadm` setup):

```bash
kubectl get pods -n kube-system -l component=etcd
# etcd-master-node   1/1   Running
```

The data lives on disk at `/var/lib/etcd/`.

### Analogy

etcd is the office **safe deposit box**:

- API server = the front desk, where you ask things
- Pods, deployments = daily records
- etcd = the safe where every record is actually stored

The front desk clerks can be replaced. The safe can't — if the safe burns, the whole bank is gone.

A **snapshot** is a photocopy of everything in the safe, taken at one moment. Keep photocopies offsite; if the safe burns, you still have the records.

---

## 🎯 When to Take a Snapshot

| Trigger | Why |
|---------|-----|
| **Before any upgrade** | If upgrade breaks, restore from snapshot |
| **Before major changes** | New RBAC, Network Policies, CRDs — anything cluster-wide |
| **Scheduled daily** (production) | Disaster recovery baseline |
| **Before `kubeadm reset`** | reset wipes etcd |
| **Before taking the master down** | For hardware moves, maintenance |

For this learning cluster: at minimum, before every upgrade.

---

## 🛠️ Step 1 — Install etcdctl

The `etcdctl` command isn't installed by default.

On master, as root:

```bash
sudo su
apt install -y etcd-client
etcdctl version
```

Expected:
```
etcdctl version: 3.5.x
API version: 3.5
```

---

## 📍 Step 2 — Find the etcd Credentials

etcd runs with TLS. To talk to it you need the CA, client cert, and client key. They live under `/etc/kubernetes/pki/etcd/`:

```bash
ls /etc/kubernetes/pki/etcd/
```

Expected files:
```
ca.crt  ca.key  healthcheck-client.crt  healthcheck-client.key
peer.crt  peer.key  server.crt  server.key
```

You'll use:

| File | Role |
|------|------|
| `ca.crt` | Verify etcd's own certificate |
| `server.crt` + `server.key` | Authenticate as the etcd server itself |

(For strict separation, production setups use a dedicated client cert. For snapshot/restore, server certs work fine.)

---

## 💾 Step 3 — Create the Snapshot

```bash
mkdir -p /var/backups/etcd

ETCDCTL_API=3 etcdctl snapshot save /var/backups/etcd/etcd-snapshot-$(date +%F-%H%M).db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
```

### What each flag does

| Flag | Meaning |
|------|---------|
| `ETCDCTL_API=3` | Use the v3 API (v2 is deprecated) |
| `snapshot save <path>` | Take the snapshot and write to this path |
| `--endpoints=https://127.0.0.1:2379` | Where etcd is listening (local, port 2379) |
| `--cacert` | CA to verify etcd's cert |
| `--cert` + `--key` | Client cert + key to authenticate |

Expected output:
```
{"level":"info","msg":"created temporary db file","path":"/var/backups/etcd/etcd-snapshot-2026-12-19-1542.db.part"}
{"level":"info","msg":"fetching snapshot","endpoint":"https://127.0.0.1:2379"}
{"level":"info","msg":"fetched snapshot","endpoint":"https://127.0.0.1:2379","size":"2.4 MB"}
{"level":"info","msg":"saved","path":"/var/backups/etcd/etcd-snapshot-2026-12-19-1542.db"}
Snapshot saved at /var/backups/etcd/etcd-snapshot-2026-12-19-1542.db
```

---

## ✅ Step 4 — Verify the Snapshot

A snapshot is worthless if you don't know it's healthy. Always verify.

```bash
ls -lh /var/backups/etcd/
```

Expected: file exists, 2–10 MB for a small cluster.

```bash
ETCDCTL_API=3 etcdctl snapshot status /var/backups/etcd/etcd-snapshot-*.db -w table
```

Expected:
```
+----------+----------+------------+------------+
|   HASH   | REVISION | TOTAL KEYS | TOTAL SIZE |
+----------+----------+------------+------------+
| a5e9da20 |    41975 |       1187 |     2.4 MB |
+----------+----------+------------+------------+
```

Non-zero `TOTAL KEYS` and matching size confirms the snapshot is a real, readable etcd database.

> ℹ️ The newer `etcdutl` tool replaces `etcdctl` for snapshot operations. Both work; the deprecation notice can be ignored.

---

## 📤 Step 5 — Copy the Snapshot Offsite

A snapshot on the master doesn't help if the master's disk dies. Copy somewhere else.

### Option A — Copy to Bastion

On master:
```bash
cp /var/backups/etcd/etcd-snapshot-*.db /tmp/
chmod 644 /tmp/etcd-snapshot-*.db
```

On bastion:
```bash
scp ubuntu@<master-private-ip>:/tmp/etcd-snapshot-*.db ~/backups/
```

### Option B — Upload to S3 (Production)

On master:
```bash
apt install -y awscli
aws configure   # one-time, enter access key/secret/region

aws s3 cp /var/backups/etcd/etcd-snapshot-*.db \
  s3://your-k8s-backups/etcd/ \
  --storage-class STANDARD_IA
```

Lifecycle policy on the bucket: hot for 30 days, Glacier for 1 year, delete after 7 years.

### Option C — Schedule it

Add to root's crontab (`crontab -e`):

```cron
# Hourly etcd snapshot (production)
0 * * * * /usr/local/bin/etcd-snapshot.sh >> /var/log/etcd-backup.log 2>&1
```

And `/usr/local/bin/etcd-snapshot.sh`:

```bash
#!/bin/bash
set -e
SNAP="/var/backups/etcd/etcd-snapshot-$(date +%F-%H%M).db"

ETCDCTL_API=3 etcdctl snapshot save "$SNAP" \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# Verify
ETCDCTL_API=3 etcdctl snapshot status "$SNAP" -w table > /dev/null

# Upload to S3
aws s3 cp "$SNAP" s3://your-k8s-backups/etcd/

# Delete snapshots older than 7 days locally
find /var/backups/etcd -name "etcd-snapshot-*.db" -mtime +7 -delete

echo "[$(date)] Snapshot saved and uploaded: $SNAP"
```

Make it executable:
```bash
chmod +x /usr/local/bin/etcd-snapshot.sh
```

---

## 🔄 Step 6 — Restoring From a Snapshot

The scary part. Hopefully you never need this.

### High-level steps

1. Stop the kube-apiserver (so nothing writes to etcd while restoring).
2. Stop etcd.
3. Move the current etcd data directory aside.
4. Restore from snapshot into a new data directory.
5. Point etcd's static pod manifest at the new directory.
6. Start etcd and apiserver.

### Commands

On master, as root:

```bash
# 1. Stop static pods by moving manifests
mkdir -p /etc/kubernetes/manifests-backup
mv /etc/kubernetes/manifests/kube-apiserver.yaml /etc/kubernetes/manifests-backup/
mv /etc/kubernetes/manifests/etcd.yaml /etc/kubernetes/manifests-backup/

# Wait for kubelet to tear them down (10-20 seconds)
sleep 20

# 2. Move old etcd data aside
mv /var/lib/etcd /var/lib/etcd.old

# 3. Restore snapshot into new directory
ETCDCTL_API=3 etcdctl snapshot restore /var/backups/etcd/etcd-snapshot-2026-12-19-1542.db \
  --data-dir=/var/lib/etcd

# 4. Fix ownership
chown -R etcd:etcd /var/lib/etcd  # or whatever user etcd runs as; often root in kubeadm setups

# 5. Put manifests back — kubelet will start them
mv /etc/kubernetes/manifests-backup/etcd.yaml /etc/kubernetes/manifests/
mv /etc/kubernetes/manifests-backup/kube-apiserver.yaml /etc/kubernetes/manifests/

# 6. Wait and verify
sleep 30
kubectl get nodes
kubectl get pods -A
```

If everything is at the snapshot's state, restore succeeded.

### Rehearse the restore

Before you need it for real, test restore on a throwaway cluster. A restore script you've never run is a wish, not a plan.

---

## 🧰 Troubleshooting

### `connection refused` on port 2379

etcd isn't running. Check the pod:
```bash
kubectl get pods -n kube-system -l component=etcd
```

### `certificate signed by unknown authority`

Wrong `--cacert` path, or using client certs from a different cluster. Use the files under `/etc/kubernetes/pki/etcd/` of the current cluster.

### `context deadline exceeded`

Either the master is overloaded, or etcd is slow. Try adding `--command-timeout=60s`.

### Snapshot file 0 bytes

The save command failed silently. Check `etcdctl` exit code (`echo $?`). Common causes: wrong endpoint, wrong certs, or etcd itself crashed during the save.

---

## 🎓 Interview Talking Points

- "etcd is the single source of truth for the cluster. Losing it means losing the cluster — the control plane components are just handlers on top of etcd."
- "I take an etcd snapshot before every change and verify it with `etcdctl snapshot status`. Non-zero `TOTAL KEYS` tells me the snapshot is a real database, not a corrupted file."
- "Snapshots are useless on the master's local disk — a master crash takes them with it. I ship to S3 or at least to the bastion."
- "In production I'd automate hourly snapshots with cron, verify each one, upload to S3 with a lifecycle policy, and rehearse the restore on a staging cluster monthly."

---

## ✅ What You Did

```
✅ Installed etcdctl
✅ Created snapshot at /var/backups/etcd/
✅ Verified snapshot with 1187 keys, 2.4 MB
✅ Ready for safe upgrades/changes
```

Next: [Phase 5c — Cluster Upgrade](09-cluster-upgrade.md) (use this backup as the safety net).
