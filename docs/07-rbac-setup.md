# Phase 5 — RBAC: Multi-User Access Control

How to let other people use the cluster — safely. A read-only user "Rohit" is created, given a kubeconfig, and tested from the bastion.

> **Prerequisites:** cluster live (Phase 1–4 done), `kubectl` working from the bastion, admin access to the master node.

---

## 🎯 What You'll Build

By the end of this doc, you will have:

- A new Kubernetes user named **Rohit**
- An RBAC rule that lets Rohit **view the cluster** (get, list, watch) but **not change anything** (no create, update, delete)
- A kubeconfig file Rohit can take to his own laptop and use with plain `kubectl`
- A tested, verified read-only setup that demonstrably blocks mutations

---

## 🧠 RBAC Concept — In Plain English

### What is RBAC?

**RBAC = Role-Based Access Control.** It answers one question for every API request:

> *"Is this user allowed to do this action on this resource?"*

Kubernetes separates this into two independent steps:

| Step | What it decides | How it works |
|------|----------------|--------------|
| **Authentication** | *Who are you?* | The API server reads the TLS certificate sent by `kubectl`. The certificate's `CN` field is treated as the username. |
| **Authorization** | *What can you do?* | The API server checks for RBAC rules (Role/ClusterRole + RoleBinding/ClusterRoleBinding) that match the user and the requested action. |

Both must pass. A valid certificate with no matching role binding = authenticated but authorized for nothing — every request returns `403 Forbidden`.

### The Four Objects You'll Create

| Object | Purpose | Scope |
|--------|---------|-------|
| **Certificate** | Proves identity (who you are) | One per user |
| **ClusterRole** | Defines what actions are allowed | Cluster-wide |
| **ClusterRoleBinding** | Connects a user to a role | Cluster-wide |
| **Kubeconfig** | File `kubectl` reads to find the certificate + server address | One per user |

Role / RoleBinding exist too — those are namespace-scoped. For a cluster-wide viewer, we use the "Cluster" versions.

### Verbs — The Actions

RBAC rules are expressed as `(apiGroup, resource, verb)` triples. The common verbs:

| Verb | Meaning | Read/Write? |
|------|---------|-------------|
| `get` | Fetch one object by name | Read |
| `list` | List all objects of a kind | Read |
| `watch` | Stream changes to objects | Read |
| `create` | Make a new object | Write |
| `update` | Replace an existing object | Write |
| `patch` | Modify fields of an existing object | Write |
| `delete` | Remove an object | Write |
| `deletecollection` | Remove many objects at once | Write |

**Read-only = `get`, `list`, `watch` only.** That's what we'll give Rohit.

### The Mental Model

Think of a corporate office:

```
┌────────────────────────┐
│  🪪 Employee ID        │   = Certificate (the CN field = name)
│  Name: Rohit           │
│  Valid: 365 days       │
│  Signed by: HR         │   = Signed by cluster CA
└────────────────────────┘

  Access Permission Table (stored on security computer)
  ┌────────┬────────────────────────────┐
  │ Rohit  │ View all floors, no touch  │  = ClusterRoleBinding
  │ Mezba  │ Full access, 3rd floor only│
  │ Admin  │ Everything                 │
  └────────┴────────────────────────────┘
```

Showing the ID gets you recognized. The permission table decides what you can do.

### Why Not Just Share the Admin kubeconfig?

Every teammate with `admin.conf` can:

- Delete every namespace
- Read every secret in the cluster
- Create any workload, including privileged ones
- Modify RBAC itself to escalate privileges further

**Admin access doesn't belong on five laptops.** Each person gets their own kubeconfig, scoped to only what they need to do their job. If a laptop is lost, you revoke that one user's certificate — not the whole cluster.

---

## 📋 The Complete Flow — At a Glance

```
┌─────────────────────────────────────────────────────────┐
│ STEP 1 — On MASTER (admin does this)                    │
│   1a. Generate a private key for Rohit                  │
│   1b. Create a CSR (Certificate Signing Request)        │
│   1c. Sign the CSR with the cluster CA                  │
│   1d. Create a ClusterRole (what verbs are allowed)     │
│   1e. Create a ClusterRoleBinding (link Rohit → role)   │
│   1f. Build a kubeconfig file for Rohit                 │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│ STEP 2 — DELIVERY                                       │
│   Admin securely sends rohit.kubeconfig to Rohit        │
│   (encrypted email, 1Password, physical USB, etc.)      │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│ STEP 3 — On ROHIT'S LAPTOP                              │
│   3a. Install kubectl                                   │
│   3b. Save kubeconfig to ~/.kube/config                 │
│   3c. Run kubectl — Kubernetes identifies as Rohit      │
└─────────────────────────────────────────────────────────┘
```

---

## 🛠️ Step 1 — Admin Creates Rohit on Master

SSH into the master node (or open EC2 Instance Connect), then:

```bash
sudo su
cd ~
```

### 1a. Generate Rohit's Private Key

```bash
openssl genrsa -out rohit.key 2048
```

This creates `rohit.key` — a 2048-bit RSA private key. **This file is Rohit's secret** and will eventually be embedded in his kubeconfig.

### 1b. Create a Certificate Signing Request (CSR)

```bash
openssl req -new -key rohit.key -out rohit.csr -subj "/CN=rohit/O=viewers"
```

| Field | Value | Meaning |
|-------|-------|---------|
| `CN=rohit` | Common Name | The username Kubernetes will see |
| `O=viewers` | Organization | The group Kubernetes will see (useful for group-based RBAC later) |

The CSR says, *"Please sign a certificate that identifies me as 'rohit' in the 'viewers' group."*

### 1c. Sign the CSR With the Cluster CA

Kubernetes trusts its own CA (`/etc/kubernetes/pki/ca.crt`). Signing Rohit's CSR with it means the API server will accept Rohit's certificate as genuine.

```bash
openssl x509 -req -in rohit.csr \
  -CA /etc/kubernetes/pki/ca.crt \
  -CAkey /etc/kubernetes/pki/ca.key \
  -CAcreateserial \
  -out rohit.crt \
  -days 365
```

Expected output:

```
Certificate request self-signature ok
subject=CN = rohit, O = viewers
```

You now have `rohit.crt` — a signed certificate valid for one year.

### 1d. Create a ClusterRole

This defines **what** is allowed. Nothing about **who** yet.

```bash
cat <<EOF | kubectl apply -f -
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: read-only
rules:
- apiGroups: ["", "apps", "batch", "networking.k8s.io"]
  resources: ["*"]
  verbs: ["get", "list", "watch"]
EOF
```

What this says:

- Across the **core** API group (`""`), **apps**, **batch**, and **networking.k8s.io** —
- for **every** resource (`*`) —
- allow only the read verbs (`get`, `list`, `watch`).

No `create`, no `update`, no `delete`, no `patch`. Pure read-only.

### 1e. Create a ClusterRoleBinding

This links **who** to **what**.

```bash
cat <<EOF | kubectl apply -f -
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: rohit-read-only
subjects:
- kind: User
  name: rohit
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: read-only
  apiGroup: rbac.authorization.k8s.io
EOF
```

`subjects` = who (the user `rohit`). `roleRef` = what role they get (the `read-only` ClusterRole we just made). Done.

### 1f. Build Rohit's Kubeconfig File

A kubeconfig combines three things into one file:

1. **Cluster** — where to send requests (API server address + CA certificate to verify it)
2. **User** — who to send them as (client certificate + client key)
3. **Context** — pairs a cluster with a user

Build it piece by piece. Replace `<master-private-ip>` with the master's actual IP (something like `172.31.18.214`).

```bash
# 1. Cluster info (server address + CA cert embedded)
kubectl config set-cluster kubernetes \
  --server=https://<master-private-ip>:6443 \
  --certificate-authority=/etc/kubernetes/pki/ca.crt \
  --embed-certs=true \
  --kubeconfig=rohit.kubeconfig

# 2. User credentials (Rohit's certificate + key embedded)
kubectl config set-credentials rohit \
  --client-certificate=rohit.crt \
  --client-key=rohit.key \
  --embed-certs=true \
  --kubeconfig=rohit.kubeconfig

# 3. Context linking the user to the cluster
kubectl config set-context rohit-context \
  --cluster=kubernetes \
  --user=rohit \
  --kubeconfig=rohit.kubeconfig

# 4. Make that context the default
kubectl config use-context rohit-context --kubeconfig=rohit.kubeconfig
```

`--embed-certs=true` is the magic — it writes the actual certificate contents into the kubeconfig as base64. That means the file is self-contained; Rohit can take it anywhere without also carrying separate `.crt` / `.key` files.

You now have a `rohit.kubeconfig` file. This is what gets delivered to Rohit.

---

## ✅ Step 1 Verification — Admin Tests Rohit

Before handing anything off, verify the setup works. On the master, run commands "as Rohit" by pointing `kubectl` at Rohit's kubeconfig.

### Confirm identity

```bash
kubectl --kubeconfig=rohit.kubeconfig auth whoami
```

Expected:

```
ATTRIBUTE   VALUE
Username    rohit
Groups      [viewers system:authenticated]
```

### Read should work

```bash
kubectl --kubeconfig=rohit.kubeconfig get nodes
kubectl --kubeconfig=rohit.kubeconfig get pods -A
```

Both should return the real data.

### Writes should fail

```bash
kubectl --kubeconfig=rohit.kubeconfig run nginx --image=nginx
```

Expected:

```
Error from server (Forbidden): pods is forbidden: User "rohit" cannot 
create resource "pods" in API group "" in the namespace "default"
```

The error is the success. RBAC is working.

---

## 📦 Step 2 — Deliver kubeconfig to Rohit

The kubeconfig contains Rohit's private key. Treat it like a password.

### Safe delivery channels

- Encrypted email attachment (PGP, S/MIME)
- 1Password / Bitwarden secure share
- Physically handed USB drive
- A one-time URL from an internal secrets tool

### Unsafe — never do this

- Plain email
- Slack DM (unless end-to-end encrypted)
- Pasting into a chat log
- Committing to Git

If a kubeconfig is leaked, **rotate** it: delete the binding on the master, generate a new certificate, send a fresh file.

---

## 🖥️ Step 3 — Rohit Uses the Cluster From His Laptop

Rohit does this on **his own machine**, not the bastion.

### 3a. Install kubectl

Mac:
```bash
brew install kubectl
```

Linux (Ubuntu/Debian):
```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

Windows:
Download `kubectl.exe` from the official page and put it on `PATH`.

Verify:
```bash
kubectl version --client
```

### 3b. Install the Kubeconfig

```bash
mkdir -p ~/.kube
mv ~/Downloads/rohit.kubeconfig ~/.kube/config
chmod 600 ~/.kube/config
```

`~/.kube/config` is where `kubectl` looks by default. Rohit doesn't need any flag or alias — plain `kubectl` just works.

### 3c. Use the Cluster

```bash
kubectl auth whoami
# Expected: Username: rohit, Groups: [viewers system:authenticated]

kubectl get nodes
kubectl get pods -A
```

These all work — Rohit sees everything.

```bash
kubectl delete pod -A --all
# Expected: Error from server (Forbidden): User "rohit" cannot delete...
```

Blocked. He's capped at viewing.

### Network reachability

The master's API server must be reachable from Rohit's laptop. If the master is in a private subnet with no public IP (standard production), Rohit must first SSH tunnel through the bastion, or the cluster must expose the API via a load balancer with strict IP allowlisting.

For our setup the master has `--apiserver-advertise-address=<master-private-ip>` — that address works inside the VPC. For Rohit's laptop to reach it, either:

1. The master has a public IP AND the master SG allows `6443` from Rohit's IP, or
2. Rohit tunnels: `ssh -L 6443:<master-private-ip>:6443 ubuntu@<bastion-public-ip>` and then edits his kubeconfig `server:` line to `https://127.0.0.1:6443`.

Option 2 is the production pattern — nothing except the bastion is exposed.

---

## 🧪 Admin-Side Testing Shortcut — The `krohit` Alias

During development you'll want to test Rohit's permissions quickly from your admin bastion. Define a shell alias:

```bash
echo 'alias krohit="kubectl --kubeconfig /root/.kube/rohit.kubeconfig"' >> ~/.bashrc
source ~/.bashrc
```

Then:

```bash
krohit get nodes            # read as Rohit
krohit run nginx --image=nginx  # Forbidden — proves RBAC
kubectl get nodes           # read as admin — works
```

`krohit` is a shortcut that runs plain `kubectl` with the `--kubeconfig` flag pointing to Rohit's file. It doesn't exist for Rohit himself — Rohit just uses `kubectl`.

---

## 🧵 Clean Separation on the Bastion — Linux User `rohit`

For a cleaner setup where the bastion serves multiple users, create matching Linux accounts so each person's SSH session gets their own `~/.kube/config`:

```bash
# On bastion, as root
useradd -m -s /bin/bash rohit
passwd rohit                              # set an SSH password

mkdir -p /home/rohit/.kube
cp /root/.kube/rohit.kubeconfig /home/rohit/.kube/config
chown -R rohit:rohit /home/rohit/.kube
chmod 600 /home/rohit/.kube/config
```

Now Rohit SSHes into the bastion as himself:

```bash
ssh rohit@<bastion-public-ip>
kubectl get nodes      # works — his default kubeconfig
```

Benefits: SSH audit log shows `rohit`, Linux filesystem keeps Rohit's files isolated from admin's, no shared root account.

---

## 🧰 Troubleshooting

### `error: stat ~/.kube/rohit.kubeconfig: no such file or directory`

Shell tilde expansion doesn't happen when `~` directly follows `=`. Use:

- `--kubeconfig ~/.kube/rohit.kubeconfig` (space, not `=`)
- `--kubeconfig=/root/.kube/rohit.kubeconfig` (absolute path)
- `--kubeconfig=$HOME/.kube/rohit.kubeconfig`

### `error: You must be logged in to the server (Unauthorized)`

The certificate in the kubeconfig has expired, or was signed by a different CA than the current cluster, or the API server rejected it. Re-check that the CA used in `openssl x509 -CA` is the current `/etc/kubernetes/pki/ca.crt`, and that the certificate's `notAfter` hasn't passed.

### `Error from server (Forbidden): ... cannot list resource "nodes"`

Authentication succeeded but authorization failed. Check that the ClusterRoleBinding exists and references the correct username:

```bash
kubectl get clusterrolebinding rohit-read-only -o yaml
```

The `subjects.name` must exactly match the `CN` from the certificate (case-sensitive).

### `Unable to connect to the server: dial tcp ...: i/o timeout`

Network problem — nothing to do with RBAC. The laptop can't reach the API server's IP and port. Check security groups, VPC routing, and whether you need to SSH-tunnel through the bastion.

---

## 🔄 Revoking Access

When Rohit leaves the team:

```bash
# On master, as root:
kubectl delete clusterrolebinding rohit-read-only
```

That alone cuts his access instantly. Even if he still has the kubeconfig, every API request now returns `Forbidden`.

To be thorough (certificate still trusted by CA until it expires):

```bash
# Add rohit to the "denied users" group in authorization webhook, or
# Rotate the cluster CA (heavy — only for serious breaches).
```

For most purposes, deleting the binding is enough.

---

## 📐 Role vs ClusterRole — When to Pick Which

| Need | Use |
|------|-----|
| User should have access **cluster-wide** (e.g. view all nodes, all namespaces) | **ClusterRole + ClusterRoleBinding** |
| User should have access **inside one namespace only** (e.g. deploy apps in `dev`) | **Role + RoleBinding** (both scoped to the namespace) |
| Reuse the same permissions in several namespaces | **ClusterRole + RoleBinding** (yes, this mix works — role defined once, bound per namespace) |

Rohit is cluster-wide viewer → ClusterRole + ClusterRoleBinding. If we wanted a developer Mezba restricted to the `dev` namespace, we'd create a namespaced RoleBinding instead.

---

## 🎓 Interview Talking Points

- "Kubernetes separates authentication and authorization. Certificate's CN identifies the user, RBAC rules decide what they can do."
- "I used X.509 certificates signed by the cluster CA. Each user gets a self-contained kubeconfig with embedded certs — portable, no external files to lose."
- "I scoped Rohit to `get`, `list`, `watch` across core, apps, batch, and networking.k8s.io. Any mutating verb returns 403 Forbidden from the API server itself, not from kubectl — so even a hand-crafted HTTP request would be rejected."
- "Admin kubeconfig never leaves the master. Every other user gets their own scoped config, delivered through a secure channel. Revocation = delete one binding."

---

## ✅ Phase 5 Status

```
✅ Cluster live (Phase 1–4)
✅ Rohit — read-only user created, verified from bastion
⏳ Mezba — dev-namespace developer (next scenario)
⏳ CI/CD user — deploy-only ServiceAccount token
⏳ Network Policies (pod-to-pod firewall)
⏳ Secrets encryption at rest
```

Next up: more RBAC scenarios (namespaced developer, ServiceAccount for CI/CD), or move to Phase 6 — Observability (Prometheus + Grafana).
