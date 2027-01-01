# How to Take an etcd Snapshot (Explained Simply)

This guide shows how to back up the "memory" of a Kubernetes cluster. No deep technical knowledge is needed to understand **why** we do it.

> This guide is for clusters built with `kubeadm`. It covers **taking** a backup. Restoring and upgrading are separate tasks.

## First, why?

Imagine an office with one **record book**. It says who works there, what job each person does, and which keys open which doors.

If that book is lost, the office no longer knows how it is supposed to run.

A Kubernetes cluster has the same kind of book. It is called **etcd**. A **snapshot** is a photocopy of that book, taken at one moment. If something goes badly wrong, we can go back to the photocopy.

Take a snapshot **before** an upgrade or any big change.

**Good to know:** this copies the cluster's records, not the files your applications store (such as the contents of a database). Those need their own backup.

## Words you will see

| Word | Simple meaning |
|---|---|
| Cluster | A group of computers working as one team |
| Master node | The computer that manages the team |
| etcd | The record book |
| etcdctl | The tool we use to talk to etcd |
| Certificate and key | ID card and secret proof of who you are |
| Snapshot | A photocopy of the record book |

## Questions that may confuse you

**etcd is already running. Why install anything?**
etcd is the one who *answers*. We need something that can *ask* it for a copy. That is `etcdctl`, the **client**. It is usually not installed on the master node by default.

**Why do we need certificates?**
etcd holds passwords and other secrets, so it does not talk to strangers. We check that it is the real etcd, and etcd checks that we are allowed in.

**Does this upgrade my cluster?**
No. Taking a snapshot only makes a copy. It does not change the cluster.

## Step by step

### Step 1: Go to the master node

**Why:** the record book lives there.

Log in to the master node, then become the administrator:

```bash
sudo su
```

### Step 2: Install the client

**Why:** without it, there is no way to ask etcd for a copy.

```bash
apt update
apt install -y etcd-client
etcdctl version
```

**You should see:** a version number.

### Step 3: Find the ID cards

**Why:** etcd will refuse us without them.

```bash
ls /etc/kubernetes/pki/etcd/
```

**You should see** these among the files:

| File | What it does |
|---|---|
| `ca.crt` | Lets us check that etcd is genuine |
| `server.crt` | Our ID card |
| `server.key` | The secret proof that the ID card is ours |

(We are borrowing the server's own ID card here. This is fine for a learning cluster.)

### Step 4: Take the snapshot

**Why:** this is the actual photocopy.

```bash
mkdir -p /var/backups/etcd
SNAP=/var/backups/etcd/etcd-snapshot-$(date +%F-%H%M).db

ETCDCTL_API=3 etcdctl snapshot save "$SNAP" \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
```

In plain words: "etcd, here is my ID. Please save a copy of everything into this file." The file name includes the date and time.

**You should see:** a message saying the snapshot was saved.

### Step 5: Check the copy

**Why:** a photocopy that cannot be read is useless.

```bash
ETCDCTL_API=3 etcdctl snapshot status "$SNAP" -w table
```

**You should see:** a table where `TOTAL KEYS` is more than zero.

(With etcd version 3.6 or newer tools, use `etcdutl snapshot status` instead.)

### Step 6: Keep a copy somewhere else

**Why:** if the master node's disk dies, a backup stored only there dies with it.

On the **master node**, prepare a private copy for your user:

```bash
install -o ubuntu -g ubuntu -m 600 "$SNAP" /home/ubuntu/
```

On the **other computer** (for example, the bastion), download it:

```bash
mkdir -p ~/backups
scp 'ubuntu@<master-private-ip>:etcd-snapshot-*.db' ~/backups/
```

Replace `<master-private-ip>` with your master node's address.

After checking that the file arrived, remove the temporary copy on the **master node**:

```bash
rm /home/ubuntu/etcd-snapshot-*.db
```

## Safety rules

- **Never upload the snapshot file (`.db`) to GitHub.** It contains your cluster's secrets.
- **Never upload certificate or key files** either.
- Practise restoring on a test cluster, so you know the backup really works.

## The whole idea in one line

**Get the tool, show your ID, take the copy, check it, and store it somewhere safe.**
