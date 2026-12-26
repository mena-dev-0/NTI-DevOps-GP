## Task 2: Build the AWS Infrastructure

### 1. Overview

The environment is built by hand in the AWS Management Console, in region **eu-north-1 (Stockholm)**. Only the load balancer is public. App servers and the database sit in private subnets with no public IP and no route from the internet. For now the app servers answer health checks with a basic NGINX page over HTTPS. The real app is deployed in Task 3.

![Architecture diagram](screenshots/Aws_Architecture.png)

**Traffic path:** Internet → Internet Gateway → Application Load Balancer (HTTPS 443, HTTP 80 redirects) → app servers in the Auto Scaling group (HTTPS 443) → PostgreSQL on EC2 (5432).

**How the requirements are met**

| Requirement | How |
| --- | --- |
| Highly available | Two AZs (1a, 1b). The ALB and the Auto Scaling group span both. |
| Self-healing | The ASG uses ELB health checks and replaces unhealthy instances. |
| Minimally exposed | Only `alb-sg` accepts traffic from the internet. App and DB servers have no public IP. |
| Least privilege | One IAM role limited to one secret, one ECR repository and SSM. Security groups chain ALB → app → DB. |
| Persistent database | PostgreSQL on EC2 with a separate encrypted EBS data volume that is kept if the instance is terminated. |
| Secrets store | AWS Secrets Manager, read at runtime through the instance role. |
| Container registry | Amazon ECR with scan on push. |
| HTTPS at the entry | ALB HTTPS listener with a self-signed certificate in ACM. HTTP only redirects. |
| Troubleshooting access | SSM Session Manager. No SSH port, no key pair, no bastion. |

---

### 2. Console Steps

#### Step 0: Budget alert and region

1. **Billing → Budgets → Create budget** (monthly cost budget, **$10**, email alert).
2. Choose **eu-north-1** in the top-right region selector and use it for everything.

*Why:* the NAT Gateway and the ALB bill by the hour even when idle.

#### Step 1: VPC, subnets, gateways, route tables

**VPC → Create VPC → VPC and more**

| Setting | Value |
| --- | --- |
| Name prefix | `flask` |
| IPv4 CIDR | `10.0.0.0/16` |
| Availability Zones | 2 (`eu-north-1a`, `eu-north-1b`) |
| Public subnets | 2 |
| Private subnets | 2 |
| NAT gateways | In 1 AZ |
| VPC endpoints | S3 Gateway |
| DNS hostnames / resolution | Enabled |

Then add a third private subnet for the database: **VPC → Subnets → Create subnet**

| Setting | Value |
| --- | --- |
| Name | `flask-subnet-db` |
| AZ | `eu-north-1a` |
| CIDR | `10.0.160.0/24` |

Associate it with `flask-rtb-private1-eu-north-1a` (**Route tables → Subnet associations → Edit**) so it gets the NAT route.

![VPC resource map](screenshots/VPC_Resource_map.png)

**Private route tables.** Each has a route to the NAT Gateway and none to the Internet Gateway, so nothing on the internet can start a connection to these subnets.

![Private route table 1](screenshots/Route_Table1.png)
![Private route table 2](screenshots/Route_Table2.png)

#### Step 2: Security groups

**EC2 → Security groups → Create security group** (always in VPC `flask-vpc`). Create `alb-sg`, then `app-sg`, then `db-sg`, then finish the outbound rule of `alb-sg`.

| Group | Inbound | Source | Outbound |
| --- | --- | --- | --- |
| `alb-sg` | TCP 443 | `0.0.0.0/0` | TCP 443 to `app-sg` only |
| `alb-sg` | TCP 80 (redirect only) | `0.0.0.0/0` | |
| `app-sg` | TCP 443 | `alb-sg` | Default (all) |
| `db-sg` | TCP 5432 | `app-sg` | Default (all) |

No group has port 22 open. Access is through SSM.

![alb-sg inbound](screenshots/Sec_Group_alb-sg_inbound.png)
![app-sg inbound](screenshots/Sec_Group_app-sg_inbound.png)
![db-sg inbound](screenshots/Sec_Group_db-sg_inbound.png)

#### Step 3: Container registry (ECR)

**ECR → Create repository**

| Setting | Value |
| --- | --- |
| Visibility | Private |
| Name | `flask-app` |
| Tag immutability | Enabled |
| Scan on push | Enabled |
| Encryption | AES-256 |

Push the Task 1 image:

```bash
aws ecr get-login-password --region eu-north-1 | \
  docker login --username AWS --password-stdin <account-id>.dkr.ecr.eu-north-1.amazonaws.com
docker tag flask-app:latest <account-id>.dkr.ecr.eu-north-1.amazonaws.com/flask-app:v1
docker push <account-id>.dkr.ecr.eu-north-1.amazonaws.com/flask-app:v1
```

A fixed tag (`v1`) and immutability make each deployment traceable and rollbacks possible.

![ECR repository](screenshots/ECR.png)

#### Step 4: Secrets Manager

**Secrets Manager → Store a new secret → Other type of secret**

| Setting | Value |
| --- | --- |
| Name | `flask-app/db` |
| Keys | `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `DB_PORT` |
| Password | Generated with `openssl rand -base64 24 \| tr -d '/+='` |
| Encryption | `aws/secretsmanager` |
| Rotation | Disabled |

`DB_HOST` is not stored: the DB's private IP is not a secret. No credentials appear in the image, the repository or the launch template.

![Secrets Manager secret](screenshots/Secret_Manager.png)

#### Step 5: IAM role (least privilege)

**IAM → Policies → Create policy** `flask-app-instance-policy`, allowing only:

| Action | Resource |
| --- | --- |
| `secretsmanager:GetSecretValue` | The ARN of `flask-app/db` only |
| `ecr:GetAuthorizationToken` | `*` (AWS does not allow restricting this action) |
| `ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer`, `ecr:BatchCheckLayerAvailability` | The `flask-app` repository only |

**IAM → Roles → Create role** `flask-app-instance-role` (trusted entity: EC2) with two policies: `flask-app-instance-policy` and the AWS managed `AmazonSSMManagedInstanceCore`. The console creates the instance profile of the same name automatically.

![IAM role permissions](screenshots/IAM-role-permissions.png)

#### Step 6: Database server

**EC2 → Launch instance**

| Setting | Value |
| --- | --- |
| Name | `flask-db` |
| AMI | Ubuntu Server 24.04 LTS |
| Type | `t3.micro` (credits: standard) |
| Key pair | None |
| Subnet | `flask-subnet-db` |
| Auto-assign public IP | Disabled |
| Security group | `db-sg` |
| Root volume | 8 GiB gp3, encrypted |
| Data volume | 10 GiB gp3, **encrypted**, **Delete on termination: No** |
| IAM instance profile | `flask-app-instance-role` |
| Metadata version | IMDSv2 only (required) |

*Why EC2 instead of RDS:* Task 3 requires Ansible to install PostgreSQL, create the user and database, restrict connections and schedule backups, which only applies to a self-managed server. The separate EBS volume keeps the data if the instance is lost. PostgreSQL itself is installed and configured in Task 3.

![Encrypted volumes](screenshots/Storage_Encrypted.png)

#### Step 7: Certificate (ACM)

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout key.pem -out cert.pem -subj "/CN=flask-app.local"
```

**Certificate Manager → Import certificate:** paste `cert.pem` as the body and `key.pem` as the private key, with no chain. The status must be **Issued**. `*.pem` files are listed in `.gitignore` and never committed.

![ACM certificate](screenshots/Cerfticate.png)

#### Step 8: Launch template

**EC2 → Launch templates → Create launch template** `flask-app-lt`

| Setting | Value |
| --- | --- |
| AMI | Ubuntu Server 24.04 LTS |
| Type | `t3.micro` (credits: standard) |
| Key pair | None |
| Security group | `app-sg` |
| Storage | 8 GiB gp3, encrypted |
| IAM instance profile | `flask-app-instance-role` |
| Metadata | IMDSv2 only, hop limit 2 |
| User data | Installs NGINX, creates a self-signed certificate on the instance, and serves HTTPS on 443 with `/healthz` (returns `OK`) and `/` (returns the hostname) |

The instance generates its own certificate, so the hop from the load balancer to the instance is encrypted too.

#### Step 9: Target group and Application Load Balancer

**Target group** `flask-app-tg`

| Setting | Value |
| --- | --- |
| Target type | Instances |
| Protocol : port | HTTPS : 443 |
| Health check | HTTPS, path `/healthz`, success code 200 |
| Healthy / unhealthy threshold | 2 / 2 |
| Interval / timeout | 15 s / 5 s |

![Target group](screenshots/Target_group.png)

**Application Load Balancer** `flask-alb`

| Setting | Value |
| --- | --- |
| Scheme | Internet-facing |
| Subnets | `flask-subnet-public1-eu-north-1a`, `flask-subnet-public2-eu-north-1b` |
| Security group | `alb-sg` only |
| Listener HTTPS 443 | Forward to `flask-app-tg`, policy `ELBSecurityPolicy-TLS13-1-2-2021-06` (TLS 1.2 and 1.3 only), certificate from ACM |
| Listener HTTP 80 | Redirect to HTTPS 443, status 301 |

![Load balancer details](screenshots/Load_balancer_details.png)
![Load balancer listeners and rules](screenshots/Load_balancer_Rules.png)

#### Step 10: Auto Scaling group

**EC2 → Auto Scaling groups → Create** `flask-app-asg`

| Setting | Value |
| --- | --- |
| Launch template | `flask-app-lt` |
| Subnets | `flask-subnet-private1-eu-north-1a`, `flask-subnet-private2-eu-north-1b` |
| Distribution | Balanced best effort |
| Load balancing | Existing target group `flask-app-tg` |
| Health checks | **ELB health checks enabled**, grace period 300 s |
| Capacity | Desired 2, min 2, max 4 |
| Scaling policies | None (fixed size) |

ELB health checks make the group self-healing: an instance that fails the load balancer's check is terminated and replaced, not only one whose EC2 status check fails.

![Auto Scaling group](screenshots/Auto_Scaling_groups.png)

---

### 3. Resources Created

| # | Type | Name | Purpose |
| --- | --- | --- | --- |
| 1 | Budget | Monthly $10 budget | Cost alert |
| 2 | VPC | `flask-vpc` (`10.0.0.0/16`) | Isolated network |
| 3 | Subnet (public) | `flask-subnet-public1-eu-north-1a` (`10.0.0.0/20`) | ALB and NAT |
| 4 | Subnet (public) | `flask-subnet-public2-eu-north-1b` (`10.0.16.0/20`) | ALB |
| 5 | Subnet (private) | `flask-subnet-private1-eu-north-1a` (`10.0.128.0/20`) | App servers |
| 6 | Subnet (private) | `flask-subnet-private2-eu-north-1b` (`10.0.144.0/20`) | App servers |
| 7 | Subnet (private) | `flask-subnet-db` (`10.0.160.0/24`) | Database server |
| 8 | Internet gateway | `flask-igw` | Public subnets' route to the internet |
| 9 | NAT gateway | `flask-nat-public1-eu-north-1a` | Outbound-only internet for private subnets |
| 10 | Elastic IP | `flask-eip-eu-north-1a` | Address of the NAT gateway |
| 11 | Route table | `flask-rtb-public` | `0.0.0.0/0` to the internet gateway |
| 12 | Route table | `flask-rtb-private1-eu-north-1a` | `0.0.0.0/0` to NAT (private1 and db subnets) |
| 13 | Route table | `flask-rtb-private2-eu-north-1b` | `0.0.0.0/0` to NAT (private2 subnet) |
| 14 | VPC endpoint (gateway) | `flask-vpce-s3` | Private path to S3 (for Task 3 backups) |
| 15 | Security group | `alb-sg` | Public entry: 443 and 80 in, 443 out to `app-sg` |
| 16 | Security group | `app-sg` | App servers: 443 from `alb-sg` only |
| 17 | Security group | `db-sg` | Database: 5432 from `app-sg` only |
| 18 | ECR repository | `flask-app` | Stores the app image (`v1`) |
| 19 | Secrets Manager secret | `flask-app/db` | DB credentials delivered at runtime |
| 20 | IAM policy | `flask-app-instance-policy` | Read one secret, pull one repository |
| 21 | IAM role + instance profile | `flask-app-instance-role` | Identity of all EC2 instances |
| 22 | EC2 instance | `flask-db` | PostgreSQL server (configured in Task 3) |
| 23 | EBS volume (10 GiB) | Data volume of `flask-db` | Persistent DB data, kept on instance termination |
| 24 | ACM certificate | `flask-app.local` (self-signed) | HTTPS on the ALB |
| 25 | Launch template | `flask-app-lt` | Blueprint for app servers |
| 26 | Target group | `flask-app-tg` | HTTPS 443 targets, health check `/healthz` |
| 27 | Application Load Balancer | `flask-alb` | Public entry point |
| 28 | Auto Scaling group | `flask-app-asg` | 2 to 4 app servers across two AZs, self-healing |
| 29 | EC2 instances (managed by the ASG) | `flask-app` | App servers |

**Billing note:** the NAT gateway, Elastic IP and ALB are billed by the hour, and EC2 and EBS are billed while they exist.

---

### 4. Evidence

#### 4.1 HTTPS through the load balancer returns a healthy response

```bash
curl -k https://<alb-dns-name>/healthz     # OK
curl -k https://<alb-dns-name>/            # Hello from ip-10-0-...  (hostname alternates)
```

`-k` skips certificate validation because the certificate is self-signed.

#### 4.2 Plain HTTP is not served

```bash
curl -I http://<alb-dns-name>/             # 301, Location: https://...
```

![HTTPS response and HTTP redirect](screenshots/Load_Balancing_AND_HTTP_ignored.png)

#### 4.3 Instances are spread across two Availability Zones

One `flask-app` instance runs in `eu-north-1a` and one in `eu-north-1b`.

![Instances in two AZs](screenshots/Instances_are_in_two_AZs.png)

#### 4.4 Terminating an instance results in an automatic replacement

One instance was terminated while a loop requested `/healthz` every two seconds. The surviving instance kept answering, the ASG launched a replacement, and the replacement became healthy in the target group.

```bash
while true; do curl -sk -o /dev/null -w "%{http_code}\n" https://<alb-dns-name>/healthz; sleep 2; done
```

![Self-healing](screenshots/Self-healing.png)

#### 4.5 App servers and the database have no direct route from the internet

| Check | Result |
| --- | --- |
| Public IPv4 address | Empty on `flask-app` instances and on `flask-db` |
| Routing | Private subnets route `0.0.0.0/0` only to the NAT gateway. No route to the internet gateway. |
| Security groups | `app-sg` accepts only 443 from `alb-sg`. `db-sg` accepts only 5432 from `app-sg`. No port 22 anywhere. |

![No public IP (1)](screenshots/NO_Public_ip_1.png)
![No public IP (2)](screenshots/NO_Public_ip_2.png)

The private route tables are shown in Step 1 and the security group rules in Step 2.

#### 4.6 Everything can be found from this guide and deleted

Every resource is listed in section 3 and is deleted in the order given in section 5.

---

### 5. Teardown

Delete in this order, because most resources can't be deleted while something still depends on them.

| # | Action | Where |
| --- | --- | --- |
| 1 | Set min, desired and max to `0`, then **delete** `flask-app-asg` | EC2 → Auto Scaling groups |
| 2 | Delete `flask-alb` (its listeners go with it) | EC2 → Load balancers |
| 3 | Delete `flask-app-tg` | EC2 → Target groups |
| 4 | Delete `flask-app-lt` | EC2 → Launch templates |
| 5 | **Terminate** `flask-db` | EC2 → Instances |
| 6 | **Delete the 10 GiB data volume manually** (it was kept on termination) | EC2 → Volumes |
| 7 | Delete `flask-nat-public1-eu-north-1a`, wait for state **Deleted** | VPC → NAT gateways |
| 8 | **Release** the Elastic IP | VPC → Elastic IPs |
| 9 | Delete the `flask-app` repository (with its images) | ECR |
| 10 | Delete the secret `flask-app/db` (the console schedules deletion after a recovery window of 7 to 30 days) | Secrets Manager |
| 11 | Delete the certificate `flask-app.local` | Certificate Manager |
| 12 | Delete the role `flask-app-instance-role`, then the policy `flask-app-instance-policy` | IAM |
| 13 | Delete `db-sg`, then `app-sg`, then `alb-sg` | EC2 → Security groups |
| 14 | Delete the VPC `flask-vpc`. This also removes the subnets, route tables, internet gateway and the S3 endpoint. | VPC → Your VPCs |
| 15 | Delete the budget if it is no longer needed | Billing → Budgets |

**Check for leftovers (they can keep billing):**

| Console page | Expected |
| --- | --- |
| EC2 → Instances | No running `flask-app` or `flask-db` |
| EC2 → Volumes | No `available` volumes |
| EC2 → Load balancers | Empty |
| VPC → NAT gateways | Only `Deleted` entries |
| VPC → Elastic IPs | Empty |
| VPC → Your VPCs | Only the default VPC |
| Secrets Manager | Secret scheduled for deletion or gone |

If a deletion is refused, check **VPC → Network interfaces** for leftover network interfaces, and the security group's "dependencies" for what still references it.

Local cleanup: delete `key.pem` and `cert.pem` from your machine.

---

### 6. Design Decisions (Task 2)

| Decision | Choice | Alternatives considered | Why |
| --- | --- | --- | --- |
| Database hosting | PostgreSQL on EC2 + separate encrypted EBS volume | RDS (managed, Multi-AZ) | Task 3 requires Ansible to configure PostgreSQL, restrict access and run backups, which only applies to a self-managed server. RDS would be more resilient, but it would remove that work. The data volume survives instance loss. |
| Server access | SSM Session Manager | SSH with key pairs, a bastion host | No inbound port, no key management, access controlled by IAM and logged. |
| Secrets | Secrets Manager | SSM Parameter Store, files in Git | Encrypted, IAM-controlled, scoped to one secret, read at runtime. |
| Certificate | Self-signed in ACM for the ALB, per-instance self-signed on NGINX | Real domain with an ACM certificate | Allowed by the task and free. Encrypts the whole path, but browsers don't trust it. |
| Health check | Target group checks `/healthz` over HTTPS | `/db-check` | A short DB outage must not mark every instance unhealthy and trigger a mass replacement. |
| Network layout | Public / private app / private DB subnets in two AZs | Everything in public subnets | Only the ALB is exposed. Routing and security groups both enforce it. |
| NAT | One NAT gateway in AZ 1a | One per AZ | Halves the cost. Trade-off: if AZ 1a fails, instances in 1b keep serving through the ALB but lose outbound internet until the NAT is restored. |
| Security groups | Chain `alb-sg` → `app-sg` → `db-sg` by group reference | CIDR-based rules | Rules survive instance IP changes, and the database accepts nothing but app servers. |
| Build method | Console first | Terraform from the start | Building by hand shows what each resource does. Terraform is the optional bonus. |
| Self-healing | ELB health checks on the ASG | EC2 status checks only | The group replaces instances that fail at the application level, not only at the hardware level. |
