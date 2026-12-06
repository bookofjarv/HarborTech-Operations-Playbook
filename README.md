# Harborview Logistics — CloudFormation Deployment & Infrastructure Troubleshooting

## Table of Contents
- [Project Overview](#project-overview)
- [1. Business Scenario & Impact](#1-business-scenario--impact)
- [2. Deployment & CLI Troubleshooting Summary](#2-deployment--cli-troubleshooting-summary)
- [3. Corrected Deployment & Verification Procedure](#3-corrected-deployment--verification-procedure)
- [4. Deployment Record (Observed Evidence)](#4-deployment-record-observed-evidence)
- [5. Incident Investigation & Troubleshooting Framework](#5-incident-investigation--troubleshooting-framework)
- [6. Key Operational Lessons](#6-key-operational-lessons)

---

## Project Overview

This playbook entry documents the deployment and incident investigation of an AWS environment for **Harborview Logistics**, a freight forwarding and warehousing company. The objective is to deploy the provided AWS CloudFormation infrastructure template unmodified, capture stack outputs and resource mappings, and investigate an application outage affecting the company's **Shipment Status Board**.

| Project Detail | Information |
| :--- | :--- |
| **Client** | Harborview Logistics |
| **Industry** | Freight forwarding and warehousing |
| **Reported By** | Theo Marsh, Dispatch Supervisor (Support desk web form) |
| **Affected System** | Shipment Status Board |
| **AWS Services** | AWS CloudFormation, Amazon EC2, Amazon VPC, Amazon S3, AWS IAM |
| **AWS Region** | `us-east-1` (N. Virginia) |
| **Template File** | `ht-04-harborview-logistics.yaml` |
| **Stack Name** | `ht-anderson-j-final` |
| **Student Tag** | `anderson-j` *(or `ht-anderson-j` per assignment parameter requirement)* |
| **Client Name** | `Harborview Logistics` |

---

## 1. Business Scenario & Impact

* **Incident Description:** Dispatchers cannot access the Shipment Status Board. Browser requests attempt to load the page and eventually time out from both the office network and cellular connections.
* **Business Impact:** Dispatchers must contact drivers individually for shipment updates, increasing update times from seconds to several minutes and slowing shipment visibility.
* **Environment Baseline:** One web server deployed in a public subnet and a private Amazon S3 bucket containing client assets, provisioned via CloudFormation.
* **Operational Constraint:** The supplied template (`ht-04-harborview-logistics.yaml`) must be deployed unchanged first. Reaching `CREATE_COMPLETE` confirms resource provisioning, not application availability.

---

## 2. Deployment & CLI Troubleshooting Summary

### Root Cause of Initial CLI Deployment Errors
During initial deployment attempts from AWS CloudShell, `create-stack` failed with a `ValidationError` (`Parameters: [StudentTag] must have values`), and subsequent `describe-stacks` / `list-stack-resources` calls failed because the stack had not yet been created.

Inspecting the template via `aws cloudformation get-template-summary` confirmed the exact parameter keys defined in `ht-04-harborview-logistics.yaml`:

| Incorrect Parameter Key Used | Required Template Parameter Key | Supplied Value |
| :--- | :--- | :--- |
| `StudentTagKey` | `StudentTag` | `anderson-j` *(or `ht-anderson-j`)* |
| `ClientNameKey` | `ClientName` | `Harborview Logistics` |

---

## 3. Corrected Deployment & Verification Procedure

### Step 1 — Verify Active Session and Template Parameters
Confirm the active AWS account (`891432261928`) in `us-east-1` and inspect template parameters after uploading `ht-04-harborview-logistics.yaml` to CloudShell:

```bash
aws sts get-caller-identity --region us-east-1

STACK=ht-anderson-j-final
TEMPLATE=ht-04-harborview-logistics.yaml

aws cloudformation get-template-summary \
  --template-body "file://$TEMPLATE" \
  --region us-east-1 \
  --query '{Parameters:Parameters[].{Key:ParameterKey,Default:DefaultValue},Capabilities:Capabilities}' \
  --output json
```

### Step 2 — Create the CloudFormation Stack
Deploy the unmodified template using the exact parameter keys (`StudentTag` and `ClientName`):

```bash
aws cloudformation create-stack \
  --stack-name "$STACK" \
  --template-body "file://$TEMPLATE" \
  --region us-east-1 \
  --capabilities CAPABILITY_IAM CAPABILITY_NAMED_IAM \
  --parameters \
    ParameterKey=StudentTag,ParameterValue=anderson-j \
    ParameterKey=ClientName,ParameterValue="Harborview Logistics"
```

### Step 3 — Wait for `CREATE_COMPLETE` and List Stacks
Wait until provisioning completes and verify the stack status in `us-east-1`:

```bash
aws cloudformation wait stack-create-complete \
  --stack-name "$STACK" \
  --region us-east-1

aws cloudformation list-stacks \
  --region us-east-1 \
  --stack-status-filter CREATE_COMPLETE \
  --query 'StackSummaries[].{Name:StackName,Status:StackStatus}' \
  --output table
```

### Step 4 — Describe Stack Outputs and Map Resources
Capture stack outputs to `01-stack-outputs.json` and retrieve logical-to-physical ID mappings:

```bash
aws cloudformation describe-stacks \
  --stack-name "$STACK" \
  --region us-east-1 \
  --query 'Stacks[0].{Name:StackName,Status:StackStatus,Outputs:Outputs}' \
  --output json | tee 01-stack-outputs.json

aws cloudformation list-stack-resources \
  --stack-name "$STACK" \
  --region us-east-1 \
  --query 'StackResourceSummaries[].{LogicalId:LogicalResourceId,PhysicalId:PhysicalResourceId,Type:ResourceType,Status:ResourceStatus}' \
  --output table
```

---

## 4. Deployment Record (Observed Evidence)

| Field | Value |
| :--- | :--- |
| **Stack Name** | `ht-anderson-j-final` |
| **Region** | `us-east-1` |
| **Final Status** | `CREATE_COMPLETE` *(verify after stack completion)* |
| **Account ID** | `891432261928` |

### Logical-to-Physical Resource ID Mapping
*(Populate directly from `list-stack-resources` output—do not substitute placeholder IDs)*

| Logical ID | Physical ID | Resource Type |
| :--- | :--- | :--- |
| `[Logical ID 1]` | `[Physical ID 1]` | `[Resource Type]` |
| `[Logical ID 2]` | `[Physical ID 2]` | `[Resource Type]` |

---

## 5. Incident Investigation & Troubleshooting Framework

Because browser timeouts occur across both office and cellular networks, troubleshooting must systematically verify each layer along the request path rather than assuming client-side network issues or editing the template blindly:

1. **EC2 Instance Health:** Verify the instance state is `running`, system/instance status checks pass, a public IPv4 address is assigned, and the web service is listening on the expected port.
2. **VPC & Subnet Routing:** Confirm the public subnet has an Internet Gateway (`IGW`) attached to the VPC and a route table with a `0.0.0.0/0` route pointing to that `IGW`, with Network ACLs permitting inbound and return traffic.
3. **Security Group Rules:** Inspect inbound and outbound rules on the instance's security group to ensure HTTP/HTTPS traffic from dispatchers is allowed on the required application port.
4. **Amazon S3 & IAM Access:** Verify the private S3 bucket exists, contains the expected client assets, and that the EC2 instance's IAM instance profile/role (and bucket policy) allows the web application to read required objects without unnecessarily exposing the bucket publicly.
5. **Application & User-Data Logs:** Check web server service status, user-data execution logs (`/var/log/cloud-init-output.log`), and application error logs to isolate startup or configuration faults.

---

## 6. Key Operational Lessons

* **Provisioning vs. Availability:** A CloudFormation stack reaching `CREATE_COMPLETE` proves only that AWS created the declared resources—not that security groups, routes, IAM permissions, or web services are configured for end-user availability.
* **Exact Template Contracts:** CLI deployments require exact parameter key matching (`StudentTag`, `ClientName`) verified via `get-template-summary`.
* **Evidence-First Remediation:** Always capture baseline outputs (`01-stack-outputs.json`) and isolate the exact misconfiguration before applying fixes or modifying source templates.
