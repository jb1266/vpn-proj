# IPsec VPN Server — AWS Infrastructure Setup

Deploy the [`hwdsl2/docker-ipsec-vpn-server`](https://github.com/hwdsl2/docker-ipsec-vpn-server) Docker image on AWS using ECS (EC2 launch type), EFS for persistent certificate storage, and CloudFormation for infrastructure provisioning.

---

## Table of Contents

- [Networking Overview](#networking-overview)
- [Prerequisites](#prerequisites)
- [Repository Structure](#repository-structure)
- [Step 1 — Networking Setup](#step-1--networking-setup)
- [Step 2 — IAM Roles](#step-2--iam-roles)
- [Step 3 — Secrets Manager](#step-3--secrets-manager)
- [Step 4 — EFS Volume](#step-4--efs-volume)
- [Step 5 — CloudFormation Stack (ECS Cluster + EC2)](#step-5--cloudformation-stack-ecs-cluster--ec2)
- [Step 6 — ECS Task Definition](#step-6--ecs-task-definition)
- [Step 7 — ECS Service](#step-7--ecs-service)
- [Step 8 — Associate Elastic IP](#step-8--associate-elastic-ip)
- [Verify Deployment](#verify-deployment)
- [References](#references)

---

## Networking Overview

```
Internet
    │
    │  UDP :500 (IKE)
    │  UDP :4500 (NAT-T)
    ▼
┌─────────────────────────────────┐
│       Internet Gateway          │
│         (igw-xxxxxxxx)          │
└────────────────┬────────────────┘
                 │
┌────────────────▼────────────────┐
│     VPC  (e.g. 10.0.0.0/16)    │
│                                 │
│  ┌──────────────────────────┐   │
│  │   Public Subnet          │   │
│  │   (e.g. 10.0.1.0/24)    │   │
│  │                          │   │
│  │   Route Table:           │   │
│  │   0.0.0.0/0 → igw        │   │
│  │                          │   │
│  │  ┌────────────────────┐  │   │
│  │  │   EC2 Instance     │  │   │
│  │  │   + Elastic IP     │  │   │
│  │  │                    │  │   │
│  │  │  SG: ec2-vpn-sg    │  │   │
│  │  │  ├ UDP 500  in     │  │   │
│  │  │  ├ UDP 4500 in     │  │   │
│  │  │  └ SSH 22   in     │  │   │
│  │  └────────────────────┘  │   │
│  │                          │   │
│  │  ┌────────────────────┐  │   │
│  │  │   EFS Mount Target │  │   │
│  │  │                    │  │   │
│  │  │  SG: efs-vpn-sg    │  │   │
│  │  │  └ TCP 2049 from   │  │   │
│  │  │    ec2-vpn-sg      │  │   │
│  │  └────────────────────┘  │   │
│  └──────────────────────────┘   │
│                                 │
│  DNS Hostnames: Enabled ✓       │
│  DNS Resolution: Enabled ✓      │
└─────────────────────────────────┘
```

### Security groups

**`ec2-vpn-sg`** — attached to the EC2 instance:

| Type | Protocol | Port | Source |
|---|---|---|---|
| Custom UDP | UDP | 500 | 0.0.0.0/0 |
| Custom UDP | UDP | 4500 | 0.0.0.0/0 |
| SSH | TCP | 22 | your IP |

**`efs-vpn-sg`** — attached to the EFS mount target:

| Type | Protocol | Port | Source |
|---|---|---|---|
| NFS | TCP | 2049 | ec2-vpn-sg |

---

## Prerequisites

- AWS account with permissions to create ECS, EC2, EFS, IAM, CloudFormation, and Secrets Manager resources
- AWS CLI installed and configured (optional but recommended)
- A VPC with a public subnet and internet gateway already configured
- An EC2 key pair created in your target region

---

## Repository Structure

```
.
├── README.md
├── cloudformation/
│   └── vpn-cluster.yaml              # CloudFormation stack: ECS cluster + EC2 ASG
├── iam/
│   ├── ec2-instance-role.json        # IAM policy for the EC2 instance role
│   ├── ecs-task-role.json            # IAM policy for the ECS task role
│   └── ecs-task-execution-role.json  # IAM policy for the ECS task execution role
└── ecs/
    └── task-definition.json          # ECS task definition for ipsec-vpn-server
```

---

## Step 1 — Networking Setup

### 1.1 VPC settings

Ensure your VPC has both DNS options enabled — required for EFS hostname resolution:

1. Go to **VPC → Your VPCs → your VPC → Actions → Edit VPC settings**
2. Enable **DNS hostnames** ✓
3. Enable **DNS resolution** ✓

### 1.2 Create security groups

**EC2 security group (`ec2-vpn-sg`)**

1. Go to **EC2 → Security Groups → Create security group**
2. Name: `ec2-vpn-sg`
3. VPC: your VPN VPC
4. Add inbound rules:
   - UDP 500 from `0.0.0.0/0`
   - UDP 4500 from `0.0.0.0/0`
   - TCP 22 from your IP address

**EFS security group (`efs-vpn-sg`)**

1. Create a second security group named `efs-vpn-sg`
2. Add one inbound rule:
   - TCP 2049 — source: `ec2-vpn-sg` (select the security group, not an IP range)

### 1.3 Allocate an Elastic IP

1. Go to **EC2 → Elastic IPs → Allocate Elastic IP address**
2. Pool: Amazon's pool of IPv4 addresses
3. Network border group: leave as default (matches your region)
4. Add tag: `Name = ipsec-vpn-eip`
5. Click **Allocate** and note the IP address — this is what VPN clients connect to

---

## Step 2 — IAM Roles

Three IAM roles are required. See [`iam/`](./iam/) for the full policy documents.

### 2.1 EC2 instance role

**Purpose:** Allows the ECS agent on the EC2 instance to register with the cluster and report status.

1. Go to **IAM → Roles → Create role**
2. Trusted entity: **AWS service → EC2**
3. Attach the AWS managed policy: `AmazonEC2ContainerServiceforEC2Role`
4. Name: `ecsInstanceRole-vpn`

> The `AmazonEC2ContainerServiceforEC2Role` managed policy is the only policy this role needs. It grants the ECS agent permission to register the instance, pull task definitions, and publish logs.

### 2.2 ECS task role

**Purpose:** Grants the running container permission to fetch secrets from Secrets Manager and mount EFS.

1. Go to **IAM → Roles → Create role**
2. Trusted entity: **AWS service → Elastic Container Service → Elastic Container Service Task**
3. Attach the custom inline policy from [`iam/ecs-task-role.json`](./iam/ecs-task-role.json)
4. Name: `ecsTaskRole-vpn`

> Covers `secretsmanager:GetSecretValue`, `kms:Decrypt`, `elasticfilesystem:ClientMount`, `elasticfilesystem:ClientWrite`, and `elasticfilesystem:ClientRootAccess` — scoped to your specific secret and EFS file system ARNs.

### 2.3 ECS task execution role

**Purpose:** Allows ECS to pull the Docker image and inject Secrets Manager values as environment variables before the container starts.

1. Go to **IAM → Roles → Create role**
2. Trusted entity: **AWS service → Elastic Container Service → Elastic Container Service Task**
3. Attach the AWS managed policy: `AmazonECSTaskExecutionRolePolicy`
4. Attach the additional inline policy from [`iam/ecs-task-execution-role.json`](./iam/ecs-task-execution-role.json)
5. Name: `ecsTaskExecutionRole`

> **Note:** Replace `REGION`, `ACCOUNT_ID`, and `EFS_ID` placeholders in all policy documents with your actual values before attaching them.

---

## Step 3 — Secrets Manager

Store all three VPN credentials as key/value pairs inside a single secret.

1. Go to **Secrets Manager → Store a new secret**
2. Secret type: **Other type of secret**
3. Add three key/value pairs:

| Key | Value |
|---|---|
| `VPN_IPSEC_PSK` | a random string of 20+ characters |
| `VPN_USER` | your VPN username |
| `VPN_PASSWORD` | your VPN password |

4. Secret name: `vpn/ipsec-psk`
5. Encryption key: `aws/secretsmanager` (default — leave as-is)
6. Automatic rotation: **Disabled**
7. After creation, open the secret and copy the full **Secret ARN** from the detail page:

```
arn:aws:secretsmanager:REGION:ACCOUNT_ID:secret:vpn/ipsec-psk-XXXXXX
```

> **Important:** The ARN includes a 6-character random suffix appended by AWS (e.g. `-TpCGSr`). Always copy the ARN directly from the Secrets Manager console — never construct it manually from the secret name alone. The suffix is required in both the IAM policy and the ECS task definition.

---

## Step 4 — EFS Volume

1. Go to **EFS → Create file system**
2. Name: `ikev2-vpn-data`
3. Storage class: **Standard**
4. Automatic backups: **Enabled**
5. Lifecycle management: **None** (both transition dropdowns)
6. Encryption at rest: **Enabled** (default)
7. Under **Network**:
   - VPC: your VPN VPC
   - Mount target subnet: your public subnet — must be in the **same Availability Zone** as your EC2 instance
   - Security group: `efs-vpn-sg`
8. File system policy: leave blank
9. After creation, note the **File System ID** (format: `fs-0abc1234def56789`) — needed for the task definition and IAM policy

---

## Step 5 — CloudFormation Stack (ECS Cluster + EC2)

The template at [`cloudformation/vpn-cluster.yaml`](./cloudformation/vpn-cluster.yaml) creates:

- An ECS cluster named `vpn-cluster`
- An EC2 launch template using the ECS-optimized Amazon Linux 2023 AMI
- An Auto Scaling Group locked to exactly 1 instance that auto-registers with the cluster on boot

### Deploy the stack

1. Go to **CloudFormation → Create stack → With new resources**
2. Select **Template is ready → Upload a template file**
3. Upload `cloudformation/vpn-cluster.yaml`
4. Fill in parameters:

| Parameter | Description | Where to find it |
|---|---|---|
| `ClusterName` | ECS cluster name | Leave as `vpn-cluster` |
| `InstanceType` | EC2 instance size | Leave as `t3.small` |
| `KeyPairName` | EC2 key pair for SSH | **EC2 → Key Pairs** |
| `VpcId` | Your VPN VPC | **VPC → Your VPCs** |
| `SubnetId` | Your public subnet | **VPC → Subnets** |
| `SecurityGroupId` | `ec2-vpn-sg` ID | **EC2 → Security Groups** |
| `EC2InstanceProfileArn` | Instance profile ARN of `ecsInstanceRole-vpn` | **IAM → Roles → ecsInstanceRole-vpn** → scroll to Instance profile ARN |

5. Stack name: `vpn-ecs-stack`
6. On the Review page check **"I acknowledge that AWS CloudFormation might create IAM resources"**
7. Click **Submit**

Wait for status `CREATE_COMPLETE` (~3-4 minutes). Then verify the EC2 instance registered:

**ECS → Clusters → vpn-cluster → Infrastructure tab → Container instances → ACTIVE**

> **Note:** The `EC2InstanceProfileArn` is not the same as the Role ARN. The instance profile ARN format is `arn:aws:iam::ACCOUNT_ID:instance-profile/ROLE_NAME` and is visible at the bottom of the role summary page in IAM.

---

## Step 6 — ECS Task Definition

See the full task definition at [`ecs/task-definition.json`](./ecs/task-definition.json).

1. Go to **ECS → Task Definitions → Create new task definition → Create new task definition with JSON**
2. Paste the contents of `ecs/task-definition.json`, replacing all placeholder values:
   - `ACCOUNT_ID` — your AWS account ID
   - `REGION` — your AWS region (e.g. `us-east-1`)
   - `fs-YOUR_EFS_ID` — your EFS file system ID from Step 4
   - `vpn/ipsec-psk-XXXXXX` — the full secret ARN including the 6-character suffix from Step 3
3. Click **Create**

Key settings in the task definition and why they are required:

| Setting | Value | Reason |
|---|---|---|
| `networkMode` | `host` | IPsec UDP packets don't route correctly through Docker bridge NAT |
| `privileged` | `true` | Required to load kernel modules (`af_key`, `xfrm_user`) for IPsec |
| `linuxParameters.capabilities.add` | `NET_ADMIN` | Required to manage network interfaces for the VPN tunnel |
| `memory` | `1800` | Sized for `t3.small` — leaves headroom for OS and ECS agent overhead |
| `secrets[*].valueFrom` | `full_arn:KEY::` | References individual keys from the single Secrets Manager secret |

> **Note:** The `secrets[*].valueFrom` field requires the exact full ARN including the 6-character suffix, followed by `:KEY_NAME::` to extract a specific key. Wildcards are not supported in this field at runtime.

---

## Step 7 — ECS Service

1. Go to **ECS → Clusters → vpn-cluster → Services tab → Create**
2. Configure as follows:

| Setting | Value |
|---|---|
| Compute option | Launch type |
| Launch type | EC2 |
| Application type | Service |
| Task definition family | `ipsec-vpn-server` |
| Revision | Latest |
| Service name | `ipsec-vpn-service` |
| Desired tasks | `1` |
| Deployment type | Rolling update |
| Min healthy percent | `0` |
| Max percent | `100` |
| Load balancer | None |
| Service discovery | Disabled |
| Auto scaling | Disabled |

3. Under **Placement** → Add constraint → type: `distinctInstance`
4. Click **Create**

> **Why `distinctInstance`:** Prevents ECS from placing two VPN tasks on the same EC2 instance, which would cause a UDP port conflict since both tasks share the host network interface via `host` network mode.

> **Why min healthy = 0%:** With one EC2 instance and one desired task, ECS must stop the old task before starting the new one during deployments. Setting min to 0% allows this brief downtime window (~30 seconds).

> **Why no load balancer:** AWS load balancers do not support UDP on arbitrary ports. VPN clients must connect directly to the Elastic IP.

---

## Step 8 — Associate Elastic IP

1. Go to **EC2 → Elastic IPs**
2. Select the Elastic IP allocated in Step 1
3. **Actions → Associate Elastic IP address**
4. Resource type: **Instance**
5. Instance: `vpn-ecs-instance`
6. Click **Associate**

> If the EC2 instance is ever replaced by the Auto Scaling Group, re-associate the Elastic IP to the new instance.

---

## Verify Deployment

### Check the task is running

1. Go to **ECS → Clusters → vpn-cluster → Tasks tab**
2. Confirm one task shows status **RUNNING**
3. If the task shows **STOPPED**, click the task ID and check the **Stopped reason** and **Logs tab** for the error

### Read the container logs

1. Click the running task → **Logs tab**
2. Confirm output similar to:

```
Connect to your new VPN with these details:

Server IP:  <your Elastic IP>
IPsec PSK:  <your psk>
Username:   <your username>
Password:   <your password>
```

### Verify ports are reachable

From your local machine:

```bash
nc -vzu YOUR_ELASTIC_IP 500
nc -vzu YOUR_ELASTIC_IP 4500
```

Both should return `succeeded`. If they time out, verify the `ec2-vpn-sg` inbound rules for UDP 500 and 4500.

---

## References

| File | Description |
|---|---|
| [`cloudformation/vpn-cluster.yaml`](./cloudformation/vpn-cluster.yaml) | CloudFormation template — ECS cluster, EC2 launch template, Auto Scaling Group |
| [`iam/ec2-instance-role.json`](./iam/ec2-instance-role.json) | IAM policy for the EC2 instance role |
| [`iam/ecs-task-role.json`](./iam/ecs-task-role.json) | IAM policy for the ECS task role (Secrets Manager + EFS access) |
| [`iam/ecs-task-execution-role.json`](./iam/ecs-task-execution-role.json) | IAM policy for the ECS task execution role (secret injection) |
| [`ecs/task-definition.json`](./ecs/task-definition.json) | ECS task definition — container config, secrets, EFS mount, Linux parameters |

| Reference | Description |
|---|---|
| [hwdsl2/docker-ipsec-vpn-server](https://github.com/hwdsl2/docker-ipsec-vpn-server) | Source Docker image repository |
| [AWS ECS EC2 launch type](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/launch_types.html) | ECS EC2 vs Fargate documentation |
| [Amazon EFS — ECS integration](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/efs-volumes.html) | EFS volumes with ECS tasks |
| [Secrets Manager — ECS integration](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/specifying-sensitive-data-secrets.html) | Injecting secrets into ECS containers |
| [AWS CloudFormation — ECS cluster](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-ecs-cluster.html) | CloudFormation ECS cluster resource reference |