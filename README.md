# Week 13: AWS CloudFormation Infrastructure as Code and Failure Analysis

## Ticket and Lab Summary
This playbook entry documents Week 13 CloudFormation troubleshooting and Module 11 Infrastructure as Code (IaC) lab work across two scenarios:
- **Ticket TKT-2026-0013 (Bright Path Services):** Investigation of a failed `bps-web-dev` CloudFormation deployment in `us-west-2` caused by an invalid AMI ID (`InvalidAMIID.NotFound`) on the `WebServer` resource.
- **Module 11 Lab & Controlled Failure (`Lab` and `labfailnow` stacks in `us-east-1`):** Deployment observation of `LabVPC`, `IGW`, `VPCtoIGWConnection`, `PublicRouteTable`, `PublicRoute`, `PublicSubnet`, `PublicRouteTableAssociation`, and `AppSecurityGroup`, followed by a controlled `AppServer` image failure on stack `labfailnow` (`2026-12-01`) and template correction.

- <img width="1752" height="820" alt="Screenshot 2026-12-01 003156" src="https://github.com/user-attachments/assets/474088d7-c844-4bac-9835-65ea5c2ba7a6" />


## Virtualization Connection
In software-defined cloud infrastructure, virtual networks, subnets, route tables, security groups, and virtual server instances are provisioned and modified through declarative templates and control-plane APIs rather than physical cables or bare-metal racking. Because hardware abstraction hides underlying host placement and state transitions, engineers rely on CloudFormation dependency graphs, stack event histories, and resource IDs to trace provisioning order, isolate failures, and verify cleanup.

## Evidence Observed vs. Inferred

### Observed Evidence
- **`Lab` Stack (`us-east-1`, Stack ID `arn:aws:cloudformation:us-east-1:891432261928:stack/Lab/74a7f680-ed4f-11f1-b51f-12ffd33265f9`):** Creation began at `2026-12-01 00:21:34 UTC-0600` and reached `CREATE_COMPLETE` at `2026-12-01 00:22:07 UTC-0600` (28 events total), mapping `LabVPC` to `vpc-09ce3943fad06ed01`, `PublicSubnet` to `subnet-0e1ea56ca9b37510f`, `IGW` to `igw-062fe147a3342af4e`, `AppSecurityGroup` to `sg-059b855fdebaa0b04`, `PublicRouteTable` to `rtb-08d737ccbc52b8c26`, `PublicRoute` to `rtb-08d737ccbc52b8c26|0.0.0.0/0`, `PublicRouteTableAssociation` to `rtbassoc-0be02a00e0622d3f1`, and `VPCtoIGWConnection` to `IGW|vpc-09ce3943fad06ed01`.
- **Stage Timing on `Lab` Stack:** `IGW` and `LabVPC` started at `00:21:37` (`IGW` completed at `00:21:39`; `LabVPC` completed at `00:21:51`). `AppSecurityGroup`, `PublicRouteTable`, and `PublicSubnet` started at `00:21:51`, with `PublicSubnet` completing at `00:21:56`, `VPCtoIGWConnection` starting at `00:21:54` and completing at `00:21:57`, `AppSecurityGroup` completing at `00:22:00`, and `PublicRouteTable` completing at `00:22:03`. `PublicRoute` and `PublicRouteTableAssociation` started at `00:22:03` and both completed at `00:22:05`.
- **Controlled Failure on `labfailnow` (`us-east-1`, Stack ID `arn:aws:cloudformation:us-east-1:891432261928:stack/labfailnow/a8f082d0-ed5a-11f1-a59a-0efcb6603087`):** Created at `2026-12-01 01:41:46 UTC-0600` using a test template setting `AppServer.Properties.ImageId` to `ami-00000000000000000`. At `2026-12-01 01:42:14 UTC-0600`, `AppServer` entered `CREATE_IN_PROGRESS` and immediately failed (`CREATE_FAILED`) with `Invalid id: "ami-00000000000000000" (expecting "ami-...") (Service: Ec2, Status Code: 400, Request ID: c0e5da63-38b3-49d9-8d14-e23eae4276ee)`. At `01:42:15 UTC-0600`, `PublicRouteTable` recorded `CREATE_FAILED` (`Resource creation cancelled`), and `labfailnow` entered `ROLLBACK_IN_PROGRESS` (`The following resource(s) failed to create: [AppServer, PublicRouteTable]. Rollback requested by user.`), finishing rollback at `2026-12-01 01:44:27 UTC-0600` (`ROLLBACK_COMPLETE`) with stack resources showing `DELETE_COMPLETE`.

- 

### Inferred Analysis
- Independent resources (`IGW`, `LabVPC`, and `LabBucket`) launch concurrently once stack creation starts, while dependent resources (`PublicSubnet`, `PublicRouteTable`, `AppSecurityGroup`, `VPCtoIGWConnection`, `PublicRoute`, `PublicRouteTableAssociation`, and `AppServer`) wait for referenced (`!Ref`) or `DependsOn` prerequisites.
- Exact completion order within a dependency stage reflects individual AWS service provisioning and eventual-consistency check durations rather than a fixed static sequence.
- Hardcoding an invalid or non-existent AMI identifier bypasses template YAML syntax checks and fails only when EC2 validates the image ID during `AWS::EC2::Instance` creation.

## Root Cause and Correction
- **Root Cause:** In the controlled failure template (`labfailnow`), `AppServer` under `Resources` specified a non-existent `ImageId` (`ami-00000000000000000`) instead of resolving the SSM parameter reference `!Ref AmazonLinuxAMIID` (similar in impact to the invalid AMI ID failure in `TKT-2026-0013`).
- **Source Correction:** Restored `AppServer.Properties.ImageId` in the source YAML template back to `!Ref AmazonLinuxAMIID` so image selection resolves dynamically from the `AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>` parameter (`/aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2`). Editing only a live resource in the console would not fix the source template and would allow future deployments or updates to repeat the error or drift from code.

## Verification, Cleanup, and Limits of Authority
- **Verification:** Confirmed template acceptance upon upload in CloudFormation, captured exact event timestamps, logical IDs, status transitions, and the EC2 400 error message on `labfailnow`, and verified rollback completion (`ROLLBACK_COMPLETE`) on the failed run. Re-deploying/updating with the corrected template (`!Ref AmazonLinuxAMIID`) and completing final stack teardown are carried out through CloudFormation so live resources match the source `.yaml` file and no orphaned test resources remain. *(Only actions and outputs directly observed in console logs are claimed as completed.)*
- **Cleanup:** Practice and lab stacks are removed via CloudFormation stack deletion (`Delete stack`) so managed resources are torn down through CloudFormation rather than manual piecemeal deletion.
- **Limits of Authority:** Within this lab environment (`us-east-1`, account `8914-3226-1928`), actions are scoped to CloudFormation stack operations and lab resources permitted by the active session; broader account-wide guardrails, IAM policy changes, or multi-account organization rollouts sit outside a single stack template and require appropriate administrative permissions and change governance.
