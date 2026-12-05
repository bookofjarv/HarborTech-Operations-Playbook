# Harborview Logistics — CloudFormation Deployment & Infrastructure Troubleshooting

## Project Overview

This project documents the deployment and troubleshooting of a simulated AWS environment for **Harborview Logistics**, a freight forwarding and warehousing company. The assignment focuses on deploying an infrastructure template with AWS CloudFormation, verifying the resources created by AWS, and investigating an application availability incident affecting the company's Shipment Status Board.

The project is part of the HarborTech Operations Playbook and demonstrates practical cloud operations skills, including infrastructure deployment, AWS CLI usage, resource identification, evidence collection, and incident troubleshooting.

| Project Detail | Information |
|---|---|
| Client | Harborview Logistics |
| Industry | Freight forwarding and warehousing |
| Reported By | Theo Marsh, Dispatch Supervisor |
| Affected Application | Shipment Status Board |
| AWS Service | AWS CloudFormation |
| AWS Region | `us-east-1` (N. Virginia) |
| Template | `ht-04-harborview-logistics.yaml` |
| Stack Name | `ht-anderson-j-final` |
| Student Tag Parameter | `anderson-j` |
| Client Name Parameter | `Harborview Logistics` |

---

## 1. Business Scenario

### Incident Description

Theo Marsh, Dispatch Supervisor at Harborview Logistics, reported that dispatchers could no longer access the Shipment Status Board.

When users attempted to open the application, the browser continued loading until the request timed out. The issue was reproduced from both the office network and a cellular connection.

### Business Impact

The outage affected the dispatch team's ability to retrieve shipment information efficiently.

Before the incident, dispatchers could access shipment updates through the status board within seconds. During the outage, employees had to contact drivers individually to obtain shipment information. Each update consequently took several minutes.

This created operational delays and reduced the team's ability to monitor shipments efficiently.

### Existing Environment

The assignment describes an environment containing:

- One web server deployed in a public subnet.
- A private Amazon S3 bucket containing client assets.
- An AWS CloudFormation template used to deploy the environment.

An important assignment requirement is that the CloudFormation template must initially be deployed **without modification**.

The stack is expected to reach `CREATE_COMPLETE`. However, successful infrastructure provisioning does not establish that the application is configured correctly or accessible.

---

## 2. Project Objectives

The objectives of this assignment are to:

1. Establish an active AWS Learner Lab session.
2. Verify the AWS account and deployment Region.
3. Deploy the supplied CloudFormation template without modifying it.
4. Monitor CloudFormation deployment events.
5. Verify the final stack status.
6. Capture the CloudFormation stack outputs.
7. Identify AWS resources and map their logical IDs to physical IDs.
8. Investigate the Shipment Status Board connectivity issue.
9. Collect evidence to support troubleshooting conclusions.
10. Document the deployment and operational findings.

The primary operational lesson is that **infrastructure deployment success and application availability are two different things**.

---

## 3. AWS Environment and Architecture

### Services and Components

| Component | Purpose |
|---|---|
| AWS CloudFormation | Provisions and manages the infrastructure defined in the YAML template |
| Amazon EC2 | Hosts the Shipment Status Board web application |
| Amazon VPC | Provides the network environment for the deployed resources |
| Public Subnet | Hosts the web server described in the assignment |
| Amazon S3 | Stores client assets in a private bucket |
| AWS CloudShell | Provides a browser-based terminal for AWS CLI operations |
| AWS IAM | Controls permissions for AWS resources and services |

*Note: These are the services and architectural elements relevant to the assignment. The actual resource configuration and logical IDs must be verified against the supplied YAML template and deployed stack.*

### Simplified Architecture

```text
                 Dispatch Users
                       |
                       |
                Shipment Status
                     Board
                       |
                       |
               Public Web Server
                  (Amazon EC2)
                       |
                 Amazon VPC
                       |
              Private S3 Bucket
               Client Assets
```

The diagram represents the environment described in the assignment, not a verified network-flow diagram. Actual connectivity between the EC2 instance and S3 must be confirmed through the deployed configuration.

---

## 4. Deployment Preparation

### Step 1 — Start AWS Learner Lab

Before deploying resources:

1. Start the AWS Learner Lab.
2. Open the AWS Management Console.
3. Confirm the selected Region is **US East (N. Virginia) — `us-east-1`**.
4. Open AWS CloudShell.
5. Verify that the AWS CLI session is active.

### Step 2 — Verify AWS Identity

Run:

```bash
aws sts get-caller-identity --region us-east-1
```

This command returns the identity associated with the active AWS session.

It provides:

- AWS account ID.
- IAM identity information.
- User or role identifier.

This verification is important because AWS Learner Lab sessions may expire, and commands must run under the intended account and Region.

### Step 3 — Upload the CloudFormation Template

The supplied file is:

```text
ht-04-harborview-logistics.yaml
```

Upload the original file into CloudShell using:

**Actions → Upload file**

Do not edit the template before the initial deployment. The assignment specifically requires deploying the original configuration so that the resulting infrastructure can be investigated.

### Step 4 — Inspect the Template Parameters

Run:

```bash
TEMPLATE=ht-04-harborview-logistics.yaml

aws cloudformation get-template-summary \
  --template-body "file://$TEMPLATE" \
  --region us-east-1 \
  --query '{Parameters:Parameters[].{Key:ParameterKey,Default:DefaultValue},Capabilities:Capabilities}' \
  --output json
```

The template inspection confirmed these parameter names:

| Parameter Key | Value |
|---|---|
| `StudentTag` | `anderson-j` |
| `ClientName` | `Harborview Logistics` |

The stack name and student tag parameter serve different purposes:

- Stack name: `ht-anderson-j-final`
- Student tag parameter: `anderson-j`

Using the exact parameter keys is important. Incorrect parameter names can cause CloudFormation validation errors before the deployment begins.

---

## 5. CloudFormation Deployment

### Step 1 — Create the Stack

The primary stack is named:

```bash
STACK=ht-anderson-j-final
TEMPLATE=ht-04-harborview-logistics.yaml
```

Create the stack using:

```bash
aws cloudformation create-stack \
  --stack-name "$STACK" \
  --template-body "file://$TEMPLATE" \
  --region us-east-1 \
  --parameters \
    ParameterKey=StudentTag,ParameterValue=anderson-j \
    ParameterKey=ClientName,ParameterValue="Harborview Logistics"
```

This command submits the original YAML template to AWS CloudFormation and supplies the required parameters.

### Step 2 — Monitor Stack Creation

Wait for CloudFormation to finish provisioning:

```bash
aws cloudformation wait stack-create-complete \
  --stack-name "$STACK" \
  --region us-east-1
```

The expected final status is:

```text
CREATE_COMPLETE
```

The CloudFormation Events tab can also be used to monitor the deployment and record the order in which resources are created.

**Important:** `CREATE_COMPLETE` means CloudFormation completed the requested resource provisioning. It does not mean the application is functioning correctly.

### Step 3 — List the CloudFormation Stack

To list active stacks in the Region:

```bash
aws cloudformation list-stacks \
  --region us-east-1 \
  --stack-status-filter CREATE_IN_PROGRESS CREATE_COMPLETE UPDATE_COMPLETE ROLLBACK_COMPLETE \
  --query 'StackSummaries[].{Name:StackName,Status:StackStatus}' \
  --output table
```

The expected result includes:

```text
ht-anderson-j-final
CREATE_COMPLETE
```

### Step 4 — Describe the Stack and Save Outputs

Run:

```bash
aws cloudformation describe-stacks \
  --stack-name "$STACK" \
  --region us-east-1 \
  --query 'Stacks[0].{Name:StackName,Status:StackStatus,Outputs:Outputs}' \
  --output json | tee 01-stack-outputs.json
```

This command retrieves:

- Stack name.
- Current stack status.
- CloudFormation outputs.

The `tee` command displays the JSON in the terminal and saves a copy to:

```text
01-stack-outputs.json
```

### Step 5 — List Deployed Resources

Run:

```bash
aws cloudformation list-stack-resources \
  --stack-name "$STACK" \
  --region us-east-1 \
  --query 'StackResourceSummaries[].{LogicalId:LogicalResourceId,PhysicalId:PhysicalResourceId,Type:ResourceType,Status:ResourceStatus}' \
  --output table
```

This command identifies the resources created by CloudFormation.

It provides four important fields:

| Field | Description |
|---|---|
| Logical ID | Resource name defined inside the CloudFormation template |
| Physical ID | Actual identifier assigned by AWS |
| Type | AWS resource type |
| Status | Current provisioning status of the resource |

---

## 6. Deployment Record

The assignment requires recording the stack information and mapping at least two logical resource IDs to their AWS-assigned physical IDs.

### Deployment Information

| Field | Value |
|---|---|
| Stack Name | `ht-anderson-j-final` |
| Region | `us-east-1` |
| Student Tag | `anderson-j` |
| Client | Harborview Logistics |
| Final Status | `CREATE_COMPLETE` — verify against actual stack output |
| Account ID | Obtain from `aws sts get-caller-identity` |

### Logical-to-Physical Resource Mapping

Replace the placeholders with the actual values returned by `list-stack-resources`.

| Logical ID | Physical ID | Resource Type |
|---|---|---|
| `[Logical ID 1]` | `[Physical ID 1]` | `[Resource Type]` |
| `[Logical ID 2]` | `[Physical ID 2]` | `[Resource Type]` |

Do not substitute example identifiers for actual AWS resource IDs. These values must come from the deployed stack.

---

## 7. Incident Investigation and Troubleshooting

### Observed Symptoms

The incident involves the following observations from the assignment:

- Dispatchers cannot access the Shipment Status Board.
- Browser requests eventually time out.
- The issue occurs from both the office network and a cellular connection.
- The environment was deployed from a CloudFormation template.
- The environment contains a public-subnet web server and a private S3 bucket.

Because the issue occurs from two different network connections, the investigation should not assume that the office network alone is responsible.

### Troubleshooting Approach

The investigation should follow the application request path and verify each dependency.

#### A. EC2 Instance Health

Determine whether the web server instance is running and passing its instance status checks.

Questions to investigate:

- Is the EC2 instance in the `running` state?
- Are both EC2 status checks passing?
- Is the application process running?
- Is the web server listening on the expected port?
- Does the instance have a valid public IPv4 address or another intended access path?

#### B. VPC and Subnet Configuration

Verify that the public subnet has the network configuration required for external access.

Investigate:

- Subnet association.
- Route table entries.
- Internet gateway attachment.
- Default route to the internet gateway.
- Network ACL rules.

A subnet being labeled public does not, by itself, prove that the web server is reachable from the internet.

#### C. Security Group Configuration

Inspect the security group associated with the EC2 instance.

Verify:

- Inbound rules.
- Required application ports.
- Source restrictions.
- Outbound rules.

The security group must permit the traffic required by the application while maintaining appropriate access restrictions.

#### D. Amazon S3 Access

The assignment describes a private S3 bucket containing client assets.

Investigate:

- Whether the bucket exists.
- Whether the expected assets are present.
- Whether the bucket policy permits the intended access.
- Whether the EC2 instance has the required IAM permissions.
- Whether the application is requesting the correct S3 objects.
- Whether the application is configured to retrieve assets through the intended access method.

A private bucket should not automatically be made public to resolve an application issue. The intended access path must first be identified.

#### E. Application Configuration

Even when the EC2 instance is running and the network is configured correctly, the application may still be unavailable.

Investigate:

- Web server service status.
- Application startup logs.
- Instance user data execution.
- Configuration files.
- Application dependencies.
- Web server access and error logs.

### Evidence-Based Troubleshooting Principle

The assignment emphasizes that the stack is not necessarily the problem simply because the application is unavailable.

The investigation must distinguish between:

1. CloudFormation deployment success.
2. EC2 instance health.
3. Network reachability.
4. Security group permissions.
5. S3 access and IAM permissions.
6. Application service health.

No specific root cause should be documented until the deployed configuration and supporting evidence establish it.

---

## 8. Deployment and Troubleshooting Errors Encountered

This section documents the command and configuration issues encountered while preparing the deployment.

### Error 1 — Stack Does Not Exist

Observed error:

```text
ValidationError:
Stack with id ht-anderson-j-final does not exist
```

**Cause:**

CloudFormation could not find a stack with that exact name in the selected Region.

The issue occurred because the stack had not yet been created under the expected name.

**Resolution:**

Verify the Region and list existing stacks:

```bash
aws cloudformation list-stacks \
  --region us-east-1 \
  --query 'StackSummaries[].{Name:StackName,Status:StackStatus}' \
  --output table
```

Create the stack before running `describe-stacks` or `list-stack-resources`.

### Error 2 — Incorrect CloudFormation Parameter Names

Observed issue:

```text
Parameters: [StudentTag] must have values
```

**Cause:**

The parameter keys supplied to CloudFormation did not match the keys defined in the YAML template.

**Resolution:**

Inspect the template using:

```bash
aws cloudformation get-template-summary \
  --template-body file://ht-04-harborview-logistics.yaml \
  --region us-east-1 \
  --query 'Parameters[].{Key:ParameterKey,Default:DefaultValue}' \
  --output table
```

Use the exact parameter names returned by the template:

```text
StudentTag
ClientName
```

### Error 3 — Incorrect JMESPath Expression

An incorrect attempt to replace the `StackName` field inside the query caused a JMESPath parsing error.

**Cause:**

The query field name was changed instead of using the actual CloudFormation response field.

**Resolution:**

Keep the original query:

```bash
--query 'Stacks[0].{Name:StackName,Status:StackStatus,Outputs:Outputs}'
```

The stack name belongs in the `--stack-name` argument, not in place of `StackName` inside the query.

### Error 4 — Incorrect AWS CLI Command Syntax

An earlier command attempt used an incorrect option instead of `--stack-name`. Another attempt began with a shell redirection character (`>`), which caused the shell to interpret the command differently.

**Resolution:**

Use the correct command structure:

```bash
aws cloudformation describe-stacks \
  --stack-name "$STACK" \
  --region us-east-1
```

Commands should begin with `aws`, not `> aws`.

---

## 9. Evidence Collection and Documentation

Evidence is important because it allows another technician to understand what happened without relying on assumptions.

The following artifacts should be retained as part of the project:

| Artifact | Purpose |
|---|---|
| `ht-04-harborview-logistics.yaml` | Original CloudFormation deployment template |
| `01-stack-outputs.json` | Stack name, status, and outputs |
| CloudFormation Events | Resource creation order and provisioning results |
| CloudFormation Resources | Logical IDs, physical IDs, resource types, and statuses |
| `aws sts get-caller-identity` output | Confirms the active AWS identity |
| EC2 instance details | Documents instance state and health |
| Security group details | Documents inbound and outbound access rules |
| VPC and route table details | Documents network configuration |
| S3 bucket and IAM details | Documents asset storage and access permissions |
| Application logs | Helps identify application-level failures |

Evidence should be collected before making infrastructure changes.

---

## 10. Operational Lessons Learned

### Infrastructure Deployment Does Not Guarantee Application Availability

CloudFormation can successfully provision resources even when the resulting application is inaccessible. Infrastructure status and application health must be evaluated independently.

### Verify the AWS Environment Before Making Changes

Confirming the AWS account, active session, and Region prevents unnecessary troubleshooting caused by working in the wrong environment.

### Use Exact Resource and Parameter Names

CloudFormation parameter keys and stack names must be used exactly as defined. Small naming differences can prevent deployment or cause commands to target the wrong stack.

### Understand Logical IDs and Physical IDs

Logical IDs describe resources in the template, while physical IDs identify the actual resources created by AWS. Mapping both makes infrastructure easier to investigate and document.

### Protect Private Storage

A private S3 bucket should remain private unless the architecture explicitly requires a different access model. Application access should be investigated through the intended IAM and storage configuration.

### Collect Evidence Before Changing Infrastructure

A structured investigation makes it possible to identify the actual cause instead of changing multiple resources based on assumptions.

### Document the Final Outcome

A professional operations record should identify the incident, environment, deployment status, resources, evidence, troubleshooting actions, and confirmed resolution.

---

## 11. Final Project Status

The assignment's initial deployment phase requires a successful CloudFormation deployment and a deployment record.

The following items should be verified before marking the phase complete:

- [ ] AWS Learner Lab session verified.
- [ ] Correct Region selected: `us-east-1`.
- [ ] Original YAML template uploaded without modification.
- [ ] Correct CloudFormation parameters supplied.
- [ ] Stack created with the name `ht-anderson-j-final`.
- [ ] Stack reached `CREATE_COMPLETE`.
- [ ] CloudFormation Events reviewed.
- [ ] Stack outputs saved to `01-stack-outputs.json`.
- [ ] At least two logical-to-physical resource ID mappings recorded.
- [ ] AWS identity and account information recorded.
- [ ] Initial application symptoms documented.
- [ ] Troubleshooting evidence collected.
- [ ] Root cause and resolution documented only after verification.

**Final assessment:** This project demonstrates the difference between deploying cloud infrastructure and operating a functioning cloud application. The objective is not simply to create an AWS stack, but to verify what was deployed, understand how the resources relate to one another, and use operational evidence to investigate an application outage.

---

## 12. References and Documentation

- [AWS CloudFormation User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)
- [AWS CloudFormation CLI Reference](https://docs.aws.amazon.com/cli/latest/reference/cloudformation/)
- [Amazon EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
- [Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [AWS IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)

---

*HarborTech Operations Playbook — Harborview Logistics Infrastructure Deployment and Troubleshooting*  
*Environment: AWS Learner Lab | Region: us-east-1 | Assignment Template: ht-04-harborview-logistics.yaml*
