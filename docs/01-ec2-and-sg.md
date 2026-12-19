# Phase 1 — EC2 Instances and Security Groups

Launch 4 EC2 instances and set up 3 security groups.

## Prerequisites

- AWS account with permission to create EC2, Security Groups, and Key Pairs
- A region selected (this guide uses `us-east-1` / N. Virginia)
- An SSH key pair created in that region (`.pem` file downloaded)

## Step 1 — Launch 4 EC2 Instances

In AWS Console → **EC2** → **Instances** → **Launch instances**.

For **each** instance, use these settings:

| Setting | Value |
|---------|-------|
| AMI | Ubuntu Server (latest LTS) |
| Architecture | 64-bit (x86) |
| Instance type | `t2.medium` (2 vCPU, 4 GB RAM) |
| Key pair | Your existing key |
| Network | Default VPC |
| Subnet | Same AZ for all 4 (e.g. `us-east-1c`) |
| Auto-assign public IP | **Enable** |
| Storage | 20 GB gp3 |

Create one by one and name them:

- `k8s-master`
- `k8s-worker-1`
- `k8s-worker-2`
- `k8s-bastion`

> ⚠️ For the first launch, you can let AWS auto-create a security group. We'll replace it in Step 2.

Wait for all 4 to show **Running** state (about 1–2 minutes each).

Take note of each instance's **Public IP** and **Private IP** — you'll need them later.

## Step 2 — Create 3 Security Groups

EC2 Console → **Security Groups** → **Create security group**.

### SG 1: `k8s-master-sg`

- **Name:** `k8s-master-sg`
- **Description:** `Kubernetes master node`
- **VPC:** Same VPC as instances
- **Inbound:** empty for now (we'll add rules after all SGs exist)
- **Outbound:** leave default (`All traffic → 0.0.0.0/0`)

### SG 2: `k8s-worker-sg`

- **Name:** `k8s-worker-sg`
- **Description:** `Kubernetes worker nodes (shared)`
- Same empty inbound, default outbound

### SG 3: `k8s-bastion-sg`

- **Name:** `k8s-bastion-sg`
- **Description:** `Bastion host for kubectl access`
- Same empty inbound, default outbound

> ⚠️ **Important:** verify the outbound rule on `k8s-bastion-sg` is `All traffic → 0.0.0.0/0`. If it defaults to "SSH 22 only", the bastion won't be able to reach package repositories, DNS, or the API server. See the [troubleshooting doc](troubleshooting.md#bastion-no-internet).

## Step 3 — Attach SGs to Instances

For each EC2 instance:

1. EC2 → Instances → select the instance
2. **Actions → Security → Change security groups**
3. **Remove** the auto-created SG
4. **Add** the matching SG:
   - `k8s-master` → `k8s-master-sg`
   - `k8s-worker-1` → `k8s-worker-sg`
   - `k8s-worker-2` → `k8s-worker-sg` (shared)
   - `k8s-bastion` → `k8s-bastion-sg`
5. **Save**

> ℹ️ Security group changes take effect immediately. No instance restart needed.

## Step 4 — Add Inbound Rules

Now that all SGs exist and are attached, add the inbound rules. Rules that reference other SGs by ID need the target SGs to exist first, which is why we did this in a second pass.

Full rule tables are in [`02-security-groups.md`](02-security-groups.md). Open that doc and apply every rule listed for each SG.

Key values you'll need:

- **ISP CIDR:** check your current public IP at [whatismyipaddress.com](https://whatismyipaddress.com), then use the `/24` range of its last octet. Example: if your IP is `103.209.197.162`, use `103.209.197.0/24`. This handles ISP IP rotation gracefully.
- **EC2 Instance Connect CIDR for us-east-1:** `18.206.107.24/29`. Other regions are listed in [AWS ip-ranges.json](https://ip-ranges.amazonaws.com/ip-ranges.json) under `service: EC2_INSTANCE_CONNECT`.

## Step 5 — Verify

Test that SSH works via EC2 Instance Connect (browser):

1. EC2 → Instances → select `k8s-bastion`
2. **Connect** → **EC2 Instance Connect** → **Connect**
3. A browser terminal should open with prompt `ubuntu@ip-172-31-X-X:~$`

If this fails, see [troubleshooting](troubleshooting.md#cant-connect-with-ec2-instance-connect).

Test the same for `k8s-master`, `k8s-worker-1`, `k8s-worker-2`.

## ✅ Done

You now have:

- 4 running EC2 instances with proper names
- 3 security groups with cross-referenced rules
- Verified SSH access to every instance

Next: [Phase 2 — Common Node Setup](03-common-node-setup.md)
