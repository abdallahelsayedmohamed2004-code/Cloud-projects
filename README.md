# Secure Private EC2 Networking on AWS

A hands-on AWS networking lab that builds a segmented VPC, demonstrates Bastion-based SSH access, replaces inbound SSH with AWS Systems Manager Session Manager, enables private Amazon S3 access through a Gateway VPC Endpoint, and connects two VPCs with VPC Peering.

> **Project type:** Manual AWS Console lab  
> **Cloud provider:** Amazon Web Services (AWS)  
> **Primary services:** Amazon VPC, Amazon EC2, AWS Systems Manager, AWS PrivateLink, Amazon S3, IAM  
> **Level:** Beginner to intermediate  
> **Infrastructure as Code:** Not included; this repository documents a console-based implementation.

---

## Table of contents

- [Project overview](#project-overview)
- [Learning objectives](#learning-objectives)
- [Target architecture](#target-architecture)
- [AWS console reference screenshots](#aws-console-reference-screenshots)
- [Your implementation screenshots](#your-implementation-screenshots)
- [IP addressing plan](#ip-addressing-plan)
- [Resource inventory](#resource-inventory)
- [Prerequisites](#prerequisites)
- [Implementation](#implementation)
  - [Phase 1: Build the main VPC](#phase-1-build-the-main-vpc)
  - [Phase 2: Deploy EC2 instances and test Bastion access](#phase-2-deploy-ec2-instances-and-test-bastion-access)
  - [Phase 3: Demonstrate Network ACL behavior](#phase-3-demonstrate-network-acl-behavior)
  - [Phase 4: Configure Systems Manager Session Manager](#phase-4-configure-systems-manager-session-manager)
  - [Phase 5: Access S3 privately](#phase-5-access-s3-privately)
  - [Phase 6: Connect the VPCs with VPC Peering](#phase-6-connect-the-vpcs-with-vpc-peering)
- [Final security configuration](#final-security-configuration)
- [Validation and expected results](#validation-and-expected-results)
- [Troubleshooting](#troubleshooting)
- [Security considerations](#security-considerations)
- [Cost considerations](#cost-considerations)
- [Cleanup](#cleanup)
- [Key concepts demonstrated](#key-concepts-demonstrated)
- [References](#references)

---

## Project overview

The goal is to deploy a private EC2 workload that can be administered without exposing SSH to the public internet. The project begins with a traditional Bastion Host design so that the role of Security Groups and Network ACLs can be observed. It then transitions to Session Manager, which uses an SSM Agent running on the EC2 instance and outbound communication to AWS Systems Manager.

The private instance is also given private access to Amazon S3 through an S3 Gateway Endpoint. Finally, a second VPC is created and connected to the first VPC through VPC Peering.

The lab is intentionally divided into phases. Complete and validate each phase before moving to the next one.

### What the final environment demonstrates

1. A public subnet and a private subnet inside a VPC.
2. Controlled SSH access from a Bastion Host to a private EC2 instance.
3. Stateful Security Group behavior compared with stateless Network ACL behavior.
4. Session Manager access without an inbound SSH rule on the private instance.
5. Private S3 connectivity without a NAT Gateway or general internet route.
6. Private IPv4 connectivity between two non-overlapping VPCs using VPC Peering.

## Learning objectives

By completing this project, you should be able to:

- Design a VPC using CIDR blocks and subnet ranges.
- Distinguish public subnet routing from private subnet routing.
- Explain how an Internet Gateway differs from a NAT Gateway.
- Configure Security Group rules using CIDRs, Security Group references, and managed prefix lists.
- Explain stateful versus stateless traffic filtering.
- Configure Network ACL rules for SSH and ephemeral return ports.
- Explain how SSM Agent establishes Session Manager connectivity.
- Create Interface and Gateway VPC Endpoints and explain how they differ.
- Use an S3 managed prefix list in a Security Group rule.
- Configure routes in both VPCs for a Peering connection.
- Troubleshoot failures by separating network connectivity from IAM authorization.

---

## Target architecture

### Logical architecture

```mermaid
flowchart TB
    USER[Administrator browser / AWS Console]

    subgraph A[VPC A — 10.0.0.0/16]
      IGW[Internet Gateway]
      subgraph PUB[Public subnet — 10.0.1.0/24]
        BASTION[Bastion EC2\nPublic IPv4]
      end
      subgraph PRIV[Private subnet — 10.0.2.0/24]
        APP[Private EC2\n10.0.2.100]
        SSMEP[Interface endpoints\nssm and ssmmessages]
        S3EP[S3 Gateway endpoint]
      end
    end

    SSM[AWS Systems Manager]
    S3[Amazon S3]

    subgraph B[VPC B — 10.1.0.0/16]
      subgraph PEERSUB[Private subnet — 10.1.1.0/24]
        PEER[Peer EC2\n10.1.1.100]
      end
    end

    PCX[VPC Peering connection]

    USER -->|EC2 Instance Connect for initial demo| BASTION
    BASTION -->|SSH TCP 22 — initial demo only| APP
    USER -->|Start Session| SSM
    APP <-->|Outbound HTTPS 443 control/data channels| SSMEP
    SSMEP <--> SSM
    APP -->|HTTPS 443 via route table| S3EP
    S3EP <--> S3
    APP <-->|Private IP traffic| PCX
    PCX <--> PEER
    BASTION --- IGW
```

### Network flows

| Flow | Source | Destination | Protocol / port | Path |
|---|---|---|---|---|
| Initial administrator access | Browser / EC2 Instance Connect service | Bastion EC2 | TCP 22 | Public subnet and Internet Gateway |
| Initial private-host access | Bastion EC2 | Private EC2 | TCP 22 | VPC local route |
| Session Manager | Private EC2 / SSM Agent | Systems Manager endpoints | TCP 443 | Interface VPC Endpoints |
| S3 access | Private EC2 | Amazon S3 | TCP 443 | S3 Gateway Endpoint |
| VPC-to-VPC test | Private EC2 in VPC A | Peer EC2 in VPC B | ICMP | VPC Peering |

The Bastion and SSH flow is a **temporary learning stage**. In the final design, Session Manager is used for administration and the private instance does not require an inbound SSH rule.


## AWS console reference screenshots

The images below are **real AWS Management Console screenshots published in AWS documentation or AWS technical blog posts**. They are included as visual references to help identify the relevant console pages and configuration areas.

> **Important:** These are reference screenshots from AWS-published examples, not screenshots of resources deployed in this repository author's AWS account. Names, IDs, Regions, layouts, and console controls can differ. Use the implementation screenshots in the next section as evidence of your own deployment.

### VPC Resource Map

The VPC Resource Map provides a visual overview of a VPC, its subnets, route tables, and network connections. For this lab, use it to inspect the relationship between the public and private subnets and the Internet Gateway / Gateway Endpoint connections.

![AWS VPC Resource Map console example](https://d2908q01vomqb2.cloudfront.net/59129aacfb6cebbe2c52f30ef3424209f7252e82/2023/03/20/2023-vpc-resource-map-header.jpg)

*Reference: AWS VPC Resource Map. See the [official VPC Resource Map documentation](https://docs.aws.amazon.com/vpc/latest/userguide/view-vpc-resource-map.html).*

### Interface VPC Endpoint creation

This screenshot shows the AWS VPC Endpoint creation wizard and the endpoint service/type selection. For the Systems Manager portion of this lab, select the relevant regional `ssm` and `ssmmessages` services and choose **Interface** as the endpoint type.

![AWS VPC endpoint creation wizard](https://d2908q01vomqb2.cloudfront.net/5b384ce32d8cdef02bc3a139d4cac0a22bb029e8/2024/09/18/Screenshot-1.png)

*Reference: AWS Networking & Content Delivery Blog, [Migrate your workloads to use VPC endpoints with minimum downtime](https://aws.amazon.com/blogs/networking-and-content-delivery/migrate-your-workloads-to-use-vpc-endpoints-with-minimum-downtime/), 23 September 2024. The screenshot is an example of the endpoint wizard; service selection in your lab will differ.*

### Systems Manager Session Manager

The following AWS console example shows the **Start a session** page and a managed instance selected as a session target. Your private EC2 instance should appear here after the SSM Agent, IAM instance role, DNS, and endpoint connectivity are configured correctly.

![AWS Systems Manager Session Manager Start a session console example](https://d2908q01vomqb2.cloudfront.net/972a67c48192728a34979d9a35164c1295401b71/2020/12/31/alice_start-session-1024x469.png)

*Reference: AWS Cloud Operations Blog, [Configuring AWS Systems Manager Session Manager run as support for federated users using session tags](https://aws.amazon.com/blogs/mt/configuring-aws-systems-manager-session-manager-support-federated-users-using-session-tags/), 7 January 2021. The console layout may have changed since publication.*

### S3 Gateway Endpoint route-table association

This AWS documentation screenshot illustrates selecting the S3 Gateway Endpoint and associating it with route tables. In this lab, associate the endpoint with `SAA-Demo-Private-RT`.

![AWS S3 Gateway Endpoint route table selection](https://docs.aws.amazon.com/images/AmazonRDS/latest/UserGuide/images/vpc-endpoint-route-table-selected.png)

*Reference: AWS documentation image from [Troubleshooting for Amazon RDS for Db2](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/db2-troubleshooting.html). AWS documentation is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).*


## Your implementation screenshots

To make this repository a credible project portfolio, add screenshots captured from **your own AWS account after completing each phase**. Reference images above explain what a console page looks like; your own screenshots demonstrate that you built and tested this architecture.

Save your images in `screenshots/your-lab/` using the suggested filenames below. Add them to GitHub and embed them beside the relevant implementation section when ready.

| Suggested filename | Capture from your AWS account | What it demonstrates |
|---|---|---|
| `01-vpc-resource-map.png` | VPC → Your VPCs → select `SAA-Demo-VPC` → Resource map | VPC, subnets, route tables, and network connections |
| `02-subnets.png` | VPC → Subnets | Public and private subnet CIDRs and Availability Zone |
| `03-route-tables.png` | VPC → Route tables → Routes | Public default route and private route-table entries |
| `04-bastion-and-private-sg.png` | EC2 → Security Groups | Bastion-to-private SSH rule during the temporary SSH phase |
| `05-private-nacl.png` | VPC → Network ACLs → select custom NACL → Inbound/Outbound rules | SSH ingress, ephemeral-port egress, and rule numbering |
| `06-session-manager.png` | Systems Manager → Session Manager → Start session | Private EC2 listed as a managed node and successful session |
| `07-interface-endpoints.png` | VPC → Endpoints | `ssm` and `ssmmessages` endpoints in Available state |
| `08-s3-gateway-endpoint.png` | VPC → Endpoints and private route table | S3 Gateway Endpoint association and managed prefix-list route |
| `09-vpc-peering.png` | VPC → Peering connections and both route tables | Active peering connection and routes in both directions |
| `10-connectivity-tests.png` | Session Manager terminal | Successful `aws s3 ls` and `ping` tests, plus failed public `curl` test |

### Screenshot hygiene

Before publishing screenshots:

- Crop out account IDs, personal email addresses, public IP addresses, resource IDs you do not want public, and unrelated browser tabs.
- Never include access keys, secret keys, passwords, private keys, session tokens, or credential/configuration pages.
- Do not upload `.pem` files, terminal history containing secrets, or unredacted command output that contains sensitive data.
- Use a descriptive filename and add one or two sentences explaining what the screenshot proves.
- Avoid screenshots that only show a button click. Prefer a completed resource in `Available` / `Active` state or a successful validation result.

Example Markdown for adding one of your screenshots:

```markdown
### Session Manager validation

The private EC2 instance is available as a Systems Manager managed node. A browser-based shell session was started without opening inbound SSH on the instance.

![My Session Manager test](../screenshots/your-lab/06-session-manager.png)
```

The folder `screenshots/your-lab/` contains a README placeholder until you add your own captures. Do not describe a stage as completed until you have validated it in your AWS account.

---

## IP addressing plan

All CIDR blocks are examples for this lab. Keep the ranges consistent throughout the implementation and make sure they do not overlap with any existing VPC or connected network.

| Network / resource | Name | IPv4 CIDR or address |
|---|---|---|
| Main VPC | `SAA-Demo-VPC` | `10.0.0.0/16` |
| Public subnet | `SAA-Demo-Public-Subnet` | `10.0.1.0/24` |
| Private subnet | `SAA-Demo-Private-Subnet` | `10.0.2.0/24` |
| Private EC2 | `SAA-Demo-Private-App` | `10.0.2.100` |
| Second VPC | `SAA-Demo-VPC-B` | `10.1.0.0/16` |
| Peer private subnet | `SAA-Demo-Peer-Subnet` | `10.1.1.0/24` |
| Peer EC2 | `SAA-Demo-Peer-EC2` | `10.1.1.100` |

## Resource inventory

| Resource | Suggested name | Purpose |
|---|---|---|
| VPC A | `SAA-Demo-VPC` | Main network |
| Internet Gateway | `SAA-Demo-IGW` | Internet path for the Bastion subnet |
| Public route table | `SAA-Demo-Public-RT` | Default route to the Internet Gateway |
| Private route table | `SAA-Demo-Private-RT` | Local route, endpoint route, and Peering route |
| Bastion EC2 | `SAA-Demo-Bastion` | Temporary SSH jump host |
| Bastion Security Group | `SAA-Demo-Bastion-SG` | Allows controlled administrator access |
| Private EC2 | `SAA-Demo-Private-App` | Main private workload |
| Private Security Group | `SAA-Demo-Private-SG` | Restricts workload ingress and egress |
| Custom Network ACL | `SAA-Demo-Private-NACL` | Demonstrates stateless filtering |
| Endpoint Security Group | `SAA-Demo-Endpoint-SG` | Allows HTTPS from the private EC2 to interface endpoints |
| SSM Interface Endpoints | `SAA-Demo-SSM-Endpoint`, `SAA-Demo-SSMMessages-Endpoint` | Private Systems Manager connectivity |
| Optional legacy endpoint | `SAA-Demo-EC2Messages-Endpoint` | Compatibility for Regions/configurations that still use `ec2messages` |
| S3 Gateway Endpoint | `SAA-Demo-S3-Endpoint` | Private S3 connectivity |
| VPC B | `SAA-Demo-VPC-B` | Second network for Peering demonstration |
| Peering connection | `SAA-Demo-Peering` | Connects VPC A and VPC B |
| Peer EC2 Security Group | `SAA-Demo-Peer-SG` | Allows the ICMP test from VPC A |

---

## Prerequisites

Before starting, make sure you have:

- An active AWS account and permission to create VPC, EC2, IAM, Systems Manager, and VPC Endpoint resources.
- One AWS Region selected for the entire lab. Use the same Region for both VPCs and the S3 bucket in this exercise.
- Permission to create or pass an EC2 IAM role to an instance (`iam:PassRole`).
- An EC2 key pair for the temporary SSH demonstration.
- A test S3 bucket in the selected Region, or permission to create one.
- A terminal capable of running AWS CLI commands inside the private EC2 instance. Confirm the AWS CLI is installed with `aws --version`.
- A budget alert or another way to monitor resource charges.

**Instance type:** A small instance such as `t3.micro` can be used where available and appropriate. Instance availability and pricing vary by Region and account. Check current pricing before launching resources.

**IAM safety:** Use a sandbox account or a dedicated lab role. Avoid using long-lived root credentials. For a production environment, replace broad administrative permissions with least-privilege policies.

---

# Implementation

## Phase 1: Build the main VPC

### 1.1 Create VPC A

Open **VPC → Your VPCs → Create VPC**.

| Setting | Value |
|---|---|
| Name | `SAA-Demo-VPC` |
| IPv4 CIDR | `10.0.0.0/16` |
| IPv6 CIDR | None for this lab |

Enable both VPC DNS attributes:

- DNS resolution (`enableDnsSupport`)
- DNS hostnames (`enableDnsHostnames`)

These settings are required for the private DNS names used by Interface VPC Endpoints.

### 1.2 Create the public subnet

Open **VPC → Subnets → Create subnet**.

| Setting | Value |
|---|---|
| VPC | `SAA-Demo-VPC` |
| Name | `SAA-Demo-Public-Subnet` |
| Availability Zone | Choose one AZ |
| IPv4 CIDR | `10.0.1.0/24` |

Enable auto-assign public IPv4 addresses for this subnet. This is required for the Bastion Host's public IPv4 connectivity in this lab.

### 1.3 Create the private subnet

Create a second subnet.

| Setting | Value |
|---|---|
| VPC | `SAA-Demo-VPC` |
| Name | `SAA-Demo-Private-Subnet` |
| Availability Zone | Use the same AZ for this single-AZ lab |
| IPv4 CIDR | `10.0.2.0/24` |

Do not enable auto-assign public IPv4 addresses.

### 1.4 Create and attach an Internet Gateway

1. Open **VPC → Internet Gateways → Create internet gateway**.
2. Name it `SAA-Demo-IGW`.
3. Create it.
4. Select the gateway and choose **Actions → Attach to VPC**.
5. Attach it to `SAA-Demo-VPC`.

### 1.5 Create the public route table

1. Open **VPC → Route Tables → Create route table**.
2. Name it `SAA-Demo-Public-RT`.
3. Select `SAA-Demo-VPC`.
4. Open **Routes → Edit routes** and add:

| Destination | Target |
|---|---|
| `10.0.0.0/16` | `local` (created automatically) |
| `0.0.0.0/0` | `SAA-Demo-IGW` |

5. Open **Subnet associations → Edit subnet associations**.
6. Associate `SAA-Demo-Public-Subnet`.

### 1.6 Create the private route table

1. Create a route table named `SAA-Demo-Private-RT` in `SAA-Demo-VPC`.
2. Associate it with `SAA-Demo-Private-Subnet`.
3. Confirm that it contains only the automatically created local route:

| Destination | Target |
|---|---|
| `10.0.0.0/16` | `local` |

Do **not** add a default route (`0.0.0.0/0`) to an Internet Gateway or NAT Gateway. The private instance will reach selected AWS services through VPC Endpoints later.

### Phase 1 validation

- The VPC exists with CIDR `10.0.0.0/16`.
- Both subnets are associated with the intended route tables.
- The public route table has a default route to the Internet Gateway.
- The private route table has no default internet route.

---

## Phase 2: Deploy EC2 instances and test Bastion access

### 2.1 Create the Bastion Security Group

Open **EC2 → Security Groups → Create security group**.

| Setting | Value |
|---|---|
| Name | `SAA-Demo-Bastion-SG` |
| VPC | `SAA-Demo-VPC` |

For browser-based EC2 Instance Connect, add this inbound rule:

| Type | Port | Source |
|---|---:|---|
| SSH | TCP 22 | Regional EC2 Instance Connect managed prefix list |

The managed prefix list name follows this format:

```text
com.amazonaws.<region>.ec2-instance-connect
```

Replace `<region>` with the Region code, such as `eu-west-1` or `us-east-1`. Select the managed prefix list from the console rather than entering its IP ranges manually.

If connecting directly from your laptop using an SSH client instead of browser-based EC2 Instance Connect, use your current public IP address with `/32` as the source. Do not open SSH to `0.0.0.0/0`.

The Bastion Security Group needs outbound connectivity to initiate SSH to the private instance. The default allow-all outbound rule is acceptable for this temporary learning phase; it should be restricted for a production Bastion design.

### 2.2 Launch the Bastion EC2 instance

Open **EC2 → Instances → Launch instances**.

| Setting | Value |
|---|---|
| Name | `SAA-Demo-Bastion` |
| AMI | Amazon Linux 2023 |
| Instance type | A small supported type, for example `t3.micro` |
| VPC | `SAA-Demo-VPC` |
| Subnet | `SAA-Demo-Public-Subnet` |
| Auto-assign public IP | Enable |
| Security Group | `SAA-Demo-Bastion-SG` |
| Key pair | Create or select the lab key pair |

Launch the instance and wait for its status checks to pass.

### 2.3 Create the private Security Group

Create a Security Group named `SAA-Demo-Private-SG` in `SAA-Demo-VPC`.

For the initial Bastion demonstration, add:

| Type | Port | Source |
|---|---:|---|
| SSH | TCP 22 | `SAA-Demo-Bastion-SG` |

Use a Security Group reference as the source, not a manually maintained list of Bastion IP addresses. This allows traffic from network interfaces associated with the referenced Security Group.

Leave the default outbound rule in place for this initial stage. We will restrict egress later.

### 2.4 Launch the private EC2 instance

| Setting | Value |
|---|---|
| Name | `SAA-Demo-Private-App` |
| AMI | Amazon Linux 2023 |
| Instance type | A small supported type, for example `t3.micro` |
| VPC | `SAA-Demo-VPC` |
| Subnet | `SAA-Demo-Private-Subnet` |
| Auto-assign public IP | Disable |
| Private IPv4 address | `10.0.2.100` |
| Security Group | `SAA-Demo-Private-SG` |
| Key pair | Use the lab key pair |

Confirm that the instance has no public IPv4 address.

### 2.5 Connect to the Bastion Host

In the EC2 console:

1. Select `SAA-Demo-Bastion`.
2. Choose **Connect**.
3. Select **EC2 Instance Connect**.
4. Connect using the browser terminal.

If the console connection fails, verify the Bastion public IPv4 address, the Internet Gateway route, the EC2 Instance Connect package/AMI support, the regional managed prefix list, and the IAM permissions for EC2 Instance Connect.

### 2.6 Connect from the Bastion to the private EC2 instance

The private key needed for this SSH demonstration must be available to the SSH client running on the Bastion. For a temporary lab, transfer it using a controlled method and remove it immediately after the demonstration. Never leave a private key on a Bastion Host in a production environment. Prefer Session Manager or a managed key-forwarding approach for real environments.

From the Bastion terminal, run:

```bash
chmod 400 SAA-Demo-Key.pem
ssh -i SAA-Demo-Key.pem ec2-user@10.0.2.100
```

Accept the host fingerprint when prompted. After connecting, verify the destination:

```bash
hostname
ip -brief address
```

The shell should now be running on the private EC2 instance.

### Why this works

- The private EC2 Security Group allows inbound SSH from the Bastion Security Group.
- The public and private subnets are in the same VPC, so the VPC local route handles their private IPv4 traffic.
- The private instance does not need a public IP address to receive traffic from the Bastion.
- Security Groups are stateful. Response traffic for an allowed inbound SSH connection is automatically permitted, even if no matching outbound rule was explicitly created.

### Phase 2 validation

- Bastion has a public IPv4 address.
- Private EC2 has private IP `10.0.2.100` and no public IP.
- EC2 Instance Connect reaches the Bastion.
- SSH from the Bastion to `10.0.2.100` succeeds.

---

## Phase 3: Demonstrate Network ACL behavior

This phase is intentionally temporary. It demonstrates why a Network ACL requires explicit rules for both directions.

### 3.1 Create a custom Network ACL

1. Open **VPC → Network ACLs → Create network ACL**.
2. Name it `SAA-Demo-Private-NACL`.
3. Select `SAA-Demo-VPC`.
4. Create it.
5. Open **Subnet associations → Edit subnet associations**.
6. Associate `SAA-Demo-Private-Subnet`.

A newly created custom Network ACL has deny-by-default behavior until rules are added.

### 3.2 Add an inbound SSH rule

Open **Inbound rules → Edit inbound rules** and add:

| Rule number | Type | Protocol | Port range | Source | Action |
|---:|---|---|---:|---|---|
| 100 | SSH | TCP | 22 | `10.0.1.0/24` | Allow |

This permits the SSH request from the public subnet to reach the private subnet.

### 3.3 Add an outbound ephemeral-port rule

Open **Outbound rules → Edit outbound rules** and add:

| Rule number | Type | Protocol | Port range | Destination | Action |
|---:|---|---|---:|---|---|
| 100 | Custom TCP | TCP | `1024-65535` | `10.0.1.0/24` | Allow |

The SSH client on the Bastion uses a temporary client-side port. The private instance's SSH response is sent to that client-side ephemeral port. The Network ACL is stateless, so the return path must be allowed explicitly.

The ephemeral-port range above is a broad example suitable for this lab. In production, confirm the actual client operating-system port range and design the narrowest practical rules.

### 3.4 Verify SSH connectivity

From the Bastion, connect again:

```bash
ssh -i SAA-Demo-Key.pem ec2-user@10.0.2.100
```

The connection should succeed while both NACL rules are present.

### 3.5 Demonstrate rule evaluation order

Add this inbound rule:

| Rule number | Type | Protocol | Port range | Source | Action |
|---:|---|---|---:|---|---|
| 90 | SSH | TCP | 22 | `10.0.1.0/24` | Deny |

Because rule `90` is evaluated before rule `100`, matching SSH traffic is denied. The later Allow rule is not evaluated. Retry SSH and observe the timeout.

Remove the test Deny rule after observing the result.

### 3.6 Restore the default Network ACL

1. Open **VPC → Network ACLs**.
2. Select the VPC's default Network ACL (the one marked **Default: Yes**).
3. Open **Subnet associations → Edit subnet associations**.
4. Associate `SAA-Demo-Private-Subnet` with the default Network ACL.
5. Confirm that the private subnet is no longer associated with the custom NACL.

The default NACL allows all inbound and outbound traffic unless modified. This reset keeps the later endpoint and Peering steps focused on Security Groups and route tables.

### Key takeaway

| Feature | Security Group | Network ACL |
|---|---|---|
| Scope | Network interface / instance | Subnet |
| State | Stateful | Stateless |
| Allow rules | Yes | Yes |
| Explicit deny rules | No | Yes |
| Rule evaluation | No numbered first-match sequence | Lowest rule number first; first match wins |
| Return traffic | Automatically allowed for tracked connections | Must be allowed by the rules in the opposite direction |

---

## Phase 4: Configure Systems Manager Session Manager

The objective is to administer the private EC2 instance without opening inbound SSH to it and without requiring a Bastion Host for ongoing management.

### 4.1 Create an EC2 IAM role for Systems Manager

1. Open **IAM → Roles → Create role**.
2. Trusted entity: **AWS service**.
3. Use case: **EC2**.
4. Attach the AWS managed policy `AmazonSSMManagedInstanceCore`.
5. Name the role `SAA-Demo-SSM-Role`.
6. Create the role.

Attach this role to `SAA-Demo-Private-App` through **EC2 → Instances → Actions → Security → Modify IAM role**.

The EC2 instance role provides the permissions used by SSM Agent. The IAM identity used by the administrator in the AWS Console also needs permission to start and manage Session Manager sessions. These are separate permission requirements.

### 4.2 Verify SSM Agent

Amazon Linux 2023 AMIs provided by AWS usually include SSM Agent. From an existing shell on the instance, verify its status:

```bash
sudo systemctl status amazon-ssm-agent
```

If installed but not running:

```bash
sudo systemctl enable amazon-ssm-agent
sudo systemctl start amazon-ssm-agent
```

If the service is not found, install the agent using the current AWS documentation for Amazon Linux 2023.

### 4.3 Create the Interface Endpoint Security Group

Create a Security Group named `SAA-Demo-Endpoint-SG` in `SAA-Demo-VPC`.

Inbound rule:

| Type | Protocol | Port | Source |
|---|---|---:|---|
| HTTPS | TCP | 443 | `SAA-Demo-Private-SG` |

This permits the private EC2 instance to connect to the endpoint network interfaces on HTTPS.

### 4.4 Restrict the private instance's outbound rules

Edit `SAA-Demo-Private-SG` outbound rules.

Remove the default allow-all rule and add:

| Type | Protocol | Port | Destination | Purpose |
|---|---|---:|---|---|
| HTTPS | TCP | 443 | `SAA-Demo-Endpoint-SG` | Systems Manager Interface Endpoints |

The Security Group reference restricts this egress rule to the endpoint interfaces associated with the endpoint Security Group.

### 4.5 Create the Systems Manager Interface Endpoints

Open **VPC → Endpoints → Create endpoint**.

For each endpoint:

- Service category: AWS services.
- Endpoint type: Interface.
- VPC: `SAA-Demo-VPC`.
- Subnet: `SAA-Demo-Private-Subnet`.
- Security Group: `SAA-Demo-Endpoint-SG`.
- Enable private DNS name: Yes.

Create these endpoints in the selected Region:

| Endpoint service name | Requirement |
|---|---|
| `com.amazonaws.<region>.ssm` | Required for Systems Manager service API connectivity |
| `com.amazonaws.<region>.ssmmessages` | Required for Session Manager message/control channels |
| `com.amazonaws.<region>.ec2messages` | Legacy/compatibility endpoint; use only where supported and required by the Region/agent configuration |

**Current endpoint guidance:** `ssmmessages` is the preferred message endpoint for current SSM Agent versions. `ec2messages` is not supported in Regions launched in 2024 or later. For a new lab, create `ssm` and `ssmmessages`; add `ec2messages` only when required for an older Region or older agent configuration.

Private DNS allows the standard AWS service hostname to resolve to the endpoint's private IP addresses. The VPC must have DNS resolution and DNS hostnames enabled.

### 4.6 Start a Session Manager session

1. Open **Systems Manager → Session Manager → Start session**.
2. Locate `SAA-Demo-Private-App` under managed nodes.
3. Select it and start the session.
4. Verify the host:

```bash
hostname
```

If the instance does not appear, check the instance role, SSM Agent status, endpoint state, endpoint Security Group, private DNS settings, and the Region-specific endpoint requirements.

### 4.7 Remove inbound SSH from the private instance

After Session Manager works:

1. Open `SAA-Demo-Private-SG`.
2. Remove the inbound SSH rule from `SAA-Demo-Bastion-SG`.
3. Confirm there are no inbound rules required for Session Manager.

Session Manager uses communication initiated by SSM Agent. It does not require an inbound SSH rule on the managed instance.

The Bastion Host can be retained until the rest of the lab is complete, or terminated if it is no longer needed.

### Phase 4 validation

- The private EC2 instance has an instance profile with `AmazonSSMManagedInstanceCore`.
- SSM Agent is running.
- `ssm` and `ssmmessages` Interface Endpoints are available.
- Endpoint Security Group allows TCP 443 from the private instance Security Group.
- Session Manager can open a shell to the private instance.
- The private instance no longer has an inbound SSH rule.

---

## Phase 5: Access S3 privately

The objective is to allow the private instance to reach an S3 bucket without creating a general internet route.

### 5.1 Prepare a test S3 bucket and IAM permissions

Use an existing test bucket or create a new bucket in the same Region. Keep **Block Public Access** enabled.

Attach a least-privilege S3 policy to the EC2 instance role. For a bucket named `YOUR-UNIQUE-BUCKET-NAME`, a basic read/list policy can look like this:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListLabBucket",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::YOUR-UNIQUE-BUCKET-NAME"
    },
    {
      "Sid": "ReadLabObjects",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-UNIQUE-BUCKET-NAME/*"
    }
  ]
}
```

Replace the bucket name with your actual bucket name. This policy does not grant permission to list every bucket in the AWS account. The bucket policy and any organization-level controls must also permit the requested access.

### 5.2 Test S3 before creating the endpoint

From the private EC2 Session Manager shell, run:

```bash
aws --version
aws s3 ls s3://YOUR-UNIQUE-BUCKET-NAME/
```

Before the Gateway Endpoint exists, the network request should fail because the private subnet has no route to the public S3 service endpoint. The exact CLI error can vary.

If you receive `AccessDenied`, the network path may already be working; investigate IAM and bucket policies separately.

### 5.3 Create the S3 Gateway Endpoint

1. Open **VPC → Endpoints → Create endpoint**.
2. Name it `SAA-Demo-S3-Endpoint`.
3. Service category: AWS services.
4. Search for the S3 service in the selected Region.
5. Select the endpoint with **Type: Gateway**, not Interface.
6. Select `SAA-Demo-VPC`.
7. Associate `SAA-Demo-Private-RT`.
8. Use the default endpoint policy for this learning lab, or apply a more restrictive policy if required.
9. Create the endpoint.

A Gateway Endpoint is associated with route tables. It does not create endpoint network interfaces in a subnet.

### 5.4 Verify the route table update

Open **VPC → Route Tables → SAA-Demo-Private-RT → Routes**.

A route for the S3 managed prefix list should have been added automatically. Its target should be the S3 Gateway Endpoint.

Conceptually, the route table now contains:

| Destination | Target |
|---|---|
| `10.0.0.0/16` | `local` |
| S3 regional managed prefix list | `SAA-Demo-S3-Endpoint` |

The prefix list represents AWS-maintained S3 IP ranges. Do not copy static S3 IP ranges into the route table.

### 5.5 Allow S3 HTTPS egress in the private Security Group

Edit outbound rules for `SAA-Demo-Private-SG` and add:

| Type | Protocol | Port | Destination |
|---|---|---:|---|
| HTTPS | TCP | 443 | S3 managed prefix list for the selected Region |

Select the AWS-managed S3 prefix list from the console. Do not enter a manually maintained CIDR list.

A Gateway Endpoint route does not bypass Security Group egress filtering. The instance Security Group must still allow the traffic.

### 5.6 Test S3 access again

From the private EC2 Session Manager shell:

```bash
aws s3 ls s3://YOUR-UNIQUE-BUCKET-NAME/
```

The command should succeed if the route, Security Group, endpoint policy, IAM role, and bucket policy all permit the request.

### 5.7 Confirm that general internet access is still unavailable

Run:

```bash
curl --connect-timeout 5 --max-time 10 https://checkip.amazonaws.com
```

The request should fail or time out because the private subnet has no general internet route. At the same time, the S3 command should work through the Gateway Endpoint.

This demonstrates the difference between **private access to a specific AWS service** and **general internet access**.

### Phase 5 validation

- S3 Gateway Endpoint is available.
- It is associated with `SAA-Demo-Private-RT`.
- The S3 managed prefix-list route points to the endpoint.
- Private EC2 Security Group allows TCP 443 to the S3 prefix list.
- IAM and bucket policies allow the test operation.
- S3 access succeeds while the public `curl` test fails.

---

## Phase 6: Connect the VPCs with VPC Peering

The objective is to allow the private EC2 instance in VPC A to communicate with an EC2 instance in VPC B using private IP addresses.

### 6.1 Create VPC B

Open **VPC → Your VPCs → Create VPC**.

| Setting | Value |
|---|---|
| Name | `SAA-Demo-VPC-B` |
| IPv4 CIDR | `10.1.0.0/16` |

Create a subnet:

| Setting | Value |
|---|---|
| Name | `SAA-Demo-Peer-Subnet` |
| VPC | `SAA-Demo-VPC-B` |
| Availability Zone | Choose an AZ |
| IPv4 CIDR | `10.1.1.0/24` |

Create a route table named `SAA-Demo-VPC-B-RT` and associate it with `SAA-Demo-Peer-Subnet`. Initially, it should contain the local route only.

### 6.2 Launch the peer EC2 instance

Launch an Amazon Linux 2023 instance with:

| Setting | Value |
|---|---|
| Name | `SAA-Demo-Peer-EC2` |
| VPC | `SAA-Demo-VPC-B` |
| Subnet | `SAA-Demo-Peer-Subnet` |
| Private IPv4 address | `10.1.1.100` |
| Auto-assign public IP | Disabled |
| Security Group | `SAA-Demo-Peer-SG` |

For the ICMP test, the destination instance's Security Group will later allow ICMP from VPC A. No public IP is required.

### 6.3 Allow outbound ICMP from the source EC2

Edit `SAA-Demo-Private-SG` outbound rules and add:

| Type | Protocol | Destination |
|---|---|---|
| All ICMP - IPv4 | ICMP | `10.1.0.0/16` |

### 6.4 Test before creating Peering

From the private EC2 instance in VPC A, run:

```bash
ping -c 4 10.1.1.100
```

The packets should not reach the peer instance because there is no Peering connection or route between the VPCs yet.

### 6.5 Create and accept the VPC Peering connection

1. Open **VPC → Peering connections → Create peering connection**.
2. Name it `SAA-Demo-Peering`.
3. Requester VPC: `SAA-Demo-VPC`.
4. Accepter VPC: `SAA-Demo-VPC-B`.
5. Create the connection.
6. Select the new Peering connection.
7. Choose **Actions → Accept request**.
8. Confirm its status becomes `Active`.

Creating and accepting the Peering connection does not automatically add routes to your route tables.

### 6.6 Add the route in VPC A

Open `SAA-Demo-Private-RT` and add:

| Destination | Target |
|---|---|
| `10.1.0.0/16` | `SAA-Demo-Peering` (`pcx-...`) |

### 6.7 Add the reverse route in VPC B

Open `SAA-Demo-VPC-B-RT` and add:

| Destination | Target |
|---|---|
| `10.0.0.0/16` | `SAA-Demo-Peering` (`pcx-...`) |

Both directions need routes. The source VPC must know how to reach the peer CIDR, and the destination VPC must know how to return traffic to the source CIDR.

### 6.8 Allow inbound ICMP on the destination EC2

Edit `SAA-Demo-Peer-SG` inbound rules and add:

| Type | Protocol | Source |
|---|---|---|
| All ICMP - IPv4 | ICMP | `10.0.0.0/16` |

The source Security Group already permits outbound ICMP to VPC B. Security Groups are stateful, so response traffic for the permitted ICMP flow is automatically allowed.

Make sure both subnets are associated with Network ACLs that permit the traffic. The default Network ACL allows all traffic unless it has been customized.

### 6.9 Test Peering connectivity

From `SAA-Demo-Private-App`, run:

```bash
ping -c 4 10.1.1.100
```

You should receive ICMP replies from the peer EC2 instance.

### Phase 6 validation

- VPC A and VPC B have non-overlapping CIDR ranges.
- The Peering connection status is `Active`.
- VPC A has a route to `10.1.0.0/16` through the Peering connection.
- VPC B has a route to `10.0.0.0/16` through the Peering connection.
- Source egress and destination ingress Security Group rules permit ICMP.
- Ping succeeds between the private IP addresses.

---

## Final security configuration

The following is the intended final configuration after the temporary Bastion/SSH and custom NACL demonstrations have been completed.

### Private EC2 Security Group — `SAA-Demo-Private-SG`

**Inbound rules:** None required for Session Manager.

**Outbound rules:**

| Type | Port | Destination | Purpose |
|---|---:|---|---|
| HTTPS | TCP 443 | `SAA-Demo-Endpoint-SG` | Connect to Systems Manager Interface Endpoints |
| HTTPS | TCP 443 | S3 managed prefix list | Access S3 through Gateway Endpoint |
| All ICMP - IPv4 | ICMP | `10.1.0.0/16` | Test VPC Peering connectivity |

### Interface Endpoint Security Group — `SAA-Demo-Endpoint-SG`

| Direction | Type | Port | Source / destination |
|---|---|---:|---|
| Inbound | HTTPS | TCP 443 | `SAA-Demo-Private-SG` |

### Peer EC2 Security Group — `SAA-Demo-Peer-SG`

| Direction | Type | Source / destination |
|---|---|---|
| Inbound | All ICMP - IPv4 | `10.0.0.0/16` |

### Final private route table — `SAA-Demo-Private-RT`

| Destination | Target | Purpose |
|---|---|---|
| `10.0.0.0/16` | `local` | Communication inside VPC A |
| S3 managed prefix list | S3 Gateway Endpoint | Private S3 access |
| `10.1.0.0/16` | VPC Peering connection | Communication with VPC B |

There is intentionally no `0.0.0.0/0` default route in the private route table.

---

## Validation and expected results

Use these tests to confirm the environment behaves as designed.

| Test | Command / action | Expected result |
|---|---|---|
| Connect to Bastion | EC2 Instance Connect in browser | Bastion terminal opens |
| SSH from Bastion to private EC2 | `ssh -i SAA-Demo-Key.pem ec2-user@10.0.2.100` | Works during Phase 2 and the NACL demonstration |
| NACL priority | Add inbound Deny rule `90` above Allow `100` | SSH is blocked |
| Session Manager | Systems Manager → Session Manager → Start session | Private EC2 shell opens without inbound SSH |
| S3 access before endpoint | `aws s3 ls s3://YOUR-UNIQUE-BUCKET-NAME/` | Network connection fails if no alternative S3 path exists |
| S3 access after endpoint | Same S3 command | Succeeds when network and IAM policies allow it |
| General internet test | `curl --connect-timeout 5 --max-time 10 https://checkip.amazonaws.com` | Fails or times out from the private EC2 |
| Peering before routes | `ping -c 4 10.1.1.100` | Fails |
| Peering after routes and SG rules | `ping -c 4 10.1.1.100` | Receives replies |

**Important:** A timeout and an authorization failure indicate different classes of problems. A timeout generally points toward routing, filtering, DNS, or service reachability. `AccessDenied` generally means the request reached AWS but the identity, bucket policy, endpoint policy, or resource policy did not authorize it.

---

## Troubleshooting

| Symptom | Checks |
|---|---|
| Cannot connect to Bastion using EC2 Instance Connect | Confirm the Bastion has a public IPv4 address, the public route table targets the Internet Gateway, the Security Group allows TCP 22 from the regional EC2 Instance Connect prefix list, the AMI supports EC2 Instance Connect, and the operator has required IAM permissions. |
| SSH from Bastion to private EC2 times out | Check the private instance is running, the source Security Group reference is correct, the VPC local route is present, the SSH key is available to the Bastion SSH client, and the private subnet NACL permits the request and response. |
| SSH fails after associating the custom NACL | Check inbound TCP 22 from `10.0.1.0/24` and outbound TCP `1024-65535` to `10.0.1.0/24`. Check rule numbers and the first-match behavior. |
| Private instance is missing from Session Manager | Check the EC2 instance role, `AmazonSSMManagedInstanceCore`, SSM Agent status, Region support, endpoint state, endpoint Security Group, DNS hostnames/resolution, and private DNS. |
| Session Manager session cannot start | Verify outbound TCP 443 from the instance to endpoint ENIs and inbound TCP 443 on the endpoint Security Group from the instance Security Group. Confirm `ssmmessages` is available and allowed. |
| S3 command times out | Check the S3 Gateway Endpoint is available, associated with the private route table, the route uses the S3 prefix list, and the instance Security Group allows TCP 443 to that prefix list. |
| S3 returns `AccessDenied` | Check the EC2 role, bucket policy, endpoint policy, bucket name, and required actions such as `s3:ListBucket` or `s3:GetObject`. |
| Public `curl` test succeeds unexpectedly | Inspect the private route table for a NAT Gateway or other default route, check whether the instance has a public IP, and inspect any proxy configuration. |
| Peering connection is Active but ping fails | Check both route tables, the source egress rule, the peer inbound rule, Network ACLs, and the peer operating system's ICMP/firewall behavior. |
| Peering route cannot be created or does not work | Confirm the VPC CIDR blocks do not overlap, the target is the correct Peering connection, and the connection is Active. |

---

## Security considerations

This is a learning environment, not a production reference architecture. Apply the following principles before adapting it to a real workload:

- Do not expose SSH (`TCP 22`) to `0.0.0.0/0`.
- Prefer Session Manager over maintaining a public Bastion Host when it meets the operational requirements.
- Do not store long-lived private SSH keys on a Bastion Host in production.
- Remove temporary SSH rules after completing the Bastion demonstration.
- Use least-privilege IAM policies for the EC2 role, administrator, S3 bucket, and VPC Endpoint policy.
- Restrict Security Group egress to the destinations and ports the workload actually needs.
- Use multiple Availability Zones for production workloads and Interface Endpoints where resilience requires it. This lab uses one AZ to reduce complexity and cost.
- Enable appropriate logging and auditing, such as Systems Manager session logging and CloudTrail, according to your organization's requirements.
- Review route tables, Security Groups, NACLs, endpoint policies, and bucket policies as separate controls. A successful route does not imply that traffic is authorized.
- VPC Peering is non-transitive. Do not design a hub-and-spoke transit architecture by chaining Peering connections; evaluate Transit Gateway or another suitable network hub when needed.

---

## Cost considerations

AWS pricing varies by Region and can change. Check the current pricing pages before deployment.

| Resource | Cost consideration |
|---|---|
| EC2 instances | Compute charges while running; EBS volumes can continue to incur storage charges after an instance is stopped |
| Public IPv4 address | Public IPv4 charges may apply while allocated/associated, depending on the service and current pricing |
| Interface VPC Endpoints | Hourly endpoint charges per enabled Availability Zone plus data processing charges |
| S3 Gateway Endpoint | No additional endpoint hourly or data-processing charge; normal S3 storage, request, and data-transfer charges may still apply |
| S3 bucket | Storage, request, and applicable data-transfer charges |
| VPC Peering | No separate hourly fee for the Peering connection itself; applicable data transfer charges can apply |
| CloudWatch / logging | Charges may apply if logs, metrics, or retention are enabled |

For a low-cost learning run:

1. Use one Availability Zone for the lab.
2. Do not create a NAT Gateway for this design.
3. Keep Interface Endpoints only while testing them.
4. Stop or terminate EC2 instances when finished.
5. Delete unused Elastic IPs and public IPv4 resources where applicable.
6. Empty and delete the test S3 bucket if it is no longer needed.
7. Check the AWS Billing and Cost Management console after cleanup.

---

## Cleanup

Delete resources in an order that avoids dependency errors:

1. **Terminate the EC2 instances**: `SAA-Demo-Bastion`, `SAA-Demo-Private-App`, and `SAA-Demo-Peer-EC2`.
2. **Delete VPC Endpoints**: SSM, SSMMessages, optional EC2Messages, and S3 Gateway Endpoint.
3. **Delete the VPC Peering connection** after removing any routes that target it, if the console requires that order.
4. **Remove custom routes** that target the Peering connection or any remaining endpoints, if they have not already been removed automatically.
5. **Delete custom Security Groups** after no network interfaces or instances use them. Do not attempt to delete the default Security Group.
6. **Delete the custom Network ACL** after disassociating it from all subnets.
7. **Delete subnets and non-main route tables** in VPC A and VPC B.
8. **Detach and delete the Internet Gateway** from VPC A.
9. **Delete VPC A and VPC B** after all dependent resources are removed.
10. **Delete the lab IAM role and instance profile**, only if they were created solely for this lab and are no longer in use.
11. **Delete the test S3 bucket**, only after confirming that its contents are no longer needed.
12. **Delete the lab EC2 key pair** if it is no longer needed. Deleting the AWS key pair does not delete any downloaded private-key file; remove that file securely from your computer.

Verify the VPC Endpoints and EC2 instances are gone, and check Billing and Cost Management for remaining resources.

---

## Key concepts demonstrated

| Concept | Main takeaway |
|---|---|
| Public subnet | A subnet whose associated route table has a route to an Internet Gateway; a resource also needs a public address and suitable security rules for direct internet reachability. |
| Private subnet | In this lab, a subnet without a default route to an Internet Gateway or NAT Gateway. |
| Security Group | Stateful virtual firewall associated with network interfaces. |
| Network ACL | Stateless subnet-level filter with numbered Allow and Deny rules. |
| Ephemeral ports | Temporary client-side ports used by protocols such as TCP; relevant to stateless return-path rules. |
| Managed prefix list | AWS-maintained set of IP prefixes that can be referenced in supported route and Security Group rules. |
| Interface VPC Endpoint | Creates endpoint network interfaces in selected subnets and uses AWS PrivateLink for private service connectivity. |
| Gateway VPC Endpoint | Adds a service prefix-list route to selected route tables; supported for Amazon S3 and DynamoDB. |
| Session Manager | Uses SSM Agent and outbound communication so inbound SSH is not required for management. |
| VPC Peering | Private connectivity between two VPCs using private IP routing; requires routes on both sides and does not provide transitive routing. |

---

## References

Official AWS documentation used to verify the service behavior and implementation details:

- [EC2 Instance Connect: configure inbound access from the service](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-connect-tutorial.html)
- [EC2 Instance Connect prerequisites](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-connect-prerequisites.html)
- [Security groups for your VPC](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [Network ACLs for your VPC](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
- [Systems Manager: configure VPC endpoints](https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-create-vpc.html)
- [Systems Manager: `ssm`, `ssmmessages`, and `ec2messages` behavior](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-setting-up-messageAPIs.html)
- [Find AMIs with SSM Agent preinstalled](https://docs.aws.amazon.com/systems-manager/latest/userguide/ami-preinstalled-agent.html)
- [Configure an Interface VPC Endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/interface-endpoints.html)
- [Gateway Endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)
- [Gateway Endpoints for Amazon S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)
- [What is VPC Peering?](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html)
- [Update route tables for a VPC Peering connection](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-routing.html)
- [AWS PrivateLink pricing](https://aws.amazon.com/privatelink/pricing/)

---

## Author's implementation notes

- The CIDR ranges and resource names in this repository form a consistent example topology. Adjust them if they overlap with networks in your AWS account.
- The project is documented as a manual AWS Console lab. The repository does not claim that resources are deployed automatically.
- The initial Bastion/SSH configuration and custom NACL are temporary teaching stages. The intended final management path is Session Manager.
- The exact endpoint set for Systems Manager depends on Region launch date and SSM Agent version. Use `ssm` and `ssmmessages` as the baseline for current configurations; consult the linked AWS documentation before adding `ec2messages`.
- Review all AWS pricing and service availability in the target Region before running the lab.
