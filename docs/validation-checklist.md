# Lab Validation Checklist

Use this checklist while implementing the project. Complete each phase before moving to the next one.

## Phase 1 — Main VPC

- [ ] Create `SAA-Demo-VPC` with `10.0.0.0/16`.
- [ ] Enable VPC DNS resolution and DNS hostnames.
- [ ] Create public subnet `10.0.1.0/24`.
- [ ] Create private subnet `10.0.2.0/24`.
- [ ] Attach an Internet Gateway.
- [ ] Associate the public subnet with a route table containing `0.0.0.0/0 → IGW`.
- [ ] Associate the private subnet with a route table containing only the local route.

## Phase 2 — Bastion and private EC2

- [ ] Create `SAA-Demo-Bastion-SG` with SSH from the regional EC2 Instance Connect prefix list (or your public IP `/32` for direct SSH).
- [ ] Launch Bastion EC2 in the public subnet with a public IPv4 address.
- [ ] Create `SAA-Demo-Private-SG` with SSH from `SAA-Demo-Bastion-SG`.
- [ ] Launch private EC2 with private IP `10.0.2.100` and no public IP.
- [ ] Connect to Bastion.
- [ ] SSH from Bastion to the private EC2 instance.

## Phase 3 — Network ACL behavior

- [ ] Create and associate `SAA-Demo-Private-NACL` with the private subnet.
- [ ] Add inbound TCP 22 from `10.0.1.0/24` at rule `100`.
- [ ] Add outbound TCP `1024-65535` to `10.0.1.0/24` at rule `100`.
- [ ] Verify SSH succeeds.
- [ ] Add inbound Deny SSH from `10.0.1.0/24` at rule `90`.
- [ ] Verify SSH fails because the lower-numbered rule is evaluated first.
- [ ] Remove the Deny test rule.
- [ ] Reassociate the private subnet with the default Network ACL.

## Phase 4 — Systems Manager

- [ ] Create an EC2 IAM role with `AmazonSSMManagedInstanceCore`.
- [ ] Attach the role to the private EC2 instance.
- [ ] Verify SSM Agent is installed and running.
- [ ] Create `SAA-Demo-Endpoint-SG` allowing inbound TCP 443 from `SAA-Demo-Private-SG`.
- [ ] Restrict private EC2 egress to TCP 443 toward the endpoint Security Group.
- [ ] Create the `ssm` Interface Endpoint.
- [ ] Create the `ssmmessages` Interface Endpoint.
- [ ] Add `ec2messages` only if required for the selected Region/agent configuration.
- [ ] Enable private DNS for the Interface Endpoints.
- [ ] Confirm VPC DNS resolution and DNS hostnames are enabled.
- [ ] Start a Session Manager session successfully.
- [ ] Remove inbound SSH from the private EC2 Security Group.

## Phase 5 — S3 Gateway Endpoint

- [ ] Create or select a private test S3 bucket.
- [ ] Add least-privilege S3 permissions to the EC2 role.
- [ ] Test S3 access before the endpoint and observe the network failure.
- [ ] Create an S3 Gateway Endpoint.
- [ ] Associate it with `SAA-Demo-Private-RT`.
- [ ] Verify the S3 managed prefix-list route is present.
- [ ] Allow TCP 443 egress to the S3 managed prefix list.
- [ ] Verify `aws s3 ls s3://YOUR-BUCKET/` succeeds.
- [ ] Verify the public `curl` test still fails.

## Phase 6 — VPC Peering

- [ ] Create `SAA-Demo-VPC-B` with `10.1.0.0/16`.
- [ ] Create peer subnet `10.1.1.0/24` and associate its route table.
- [ ] Launch peer EC2 at `10.1.1.100` without a public IP.
- [ ] Allow outbound ICMP from the source EC2 to `10.1.0.0/16`.
- [ ] Verify Ping fails before Peering.
- [ ] Create and accept `SAA-Demo-Peering`.
- [ ] Add `10.1.0.0/16 → Peering connection` in VPC A's private route table.
- [ ] Add `10.0.0.0/16 → Peering connection` in VPC B's route table.
- [ ] Allow inbound ICMP from `10.0.0.0/16` in the peer EC2 Security Group.
- [ ] Verify Ping succeeds.

## Final review

- [ ] Private EC2 has no public IPv4 address.
- [ ] Private EC2 has no inbound SSH rule.
- [ ] Session Manager access works.
- [ ] S3 is reachable through the Gateway Endpoint.
- [ ] General internet access from the private EC2 remains unavailable.
- [ ] VPC A and VPC B can communicate through Peering.
- [ ] Unused resources are deleted and billing has been checked.


## Screenshot evidence for GitHub

- [ ] Capture the VPC Resource Map.
- [ ] Capture the public and private subnet list.
- [ ] Capture the public and private route tables.
- [ ] Capture the temporary Bastion and private Security Group rules.
- [ ] Capture the custom Network ACL inbound and outbound rules.
- [ ] Capture a successful Session Manager session.
- [ ] Capture the `ssm` and `ssmmessages` Interface Endpoints in Available state.
- [ ] Capture the S3 Gateway Endpoint and its private route-table entry.
- [ ] Capture the Active VPC Peering connection and routes on both VPCs.
- [ ] Capture successful S3 and Ping tests and the expected public Internet failure.
- [ ] Redact secrets and identifiers before committing screenshots.
