Here is the reformatted `week14-final-support-desk.md` in Markdown format, ready to copy and paste directly into GitHub.

# Week 14 Final Support Desk – CloudFormation Deployment

## 1. Project Information

| Item          | Details                           |
| ------------- | --------------------------------- |
| AWS Region    | `us-east-1`                       |
| Stack Name    | `ht-anderson-j-final`             |
| Template File | `ht-04-harborview-logistics.yaml` |
| Student Tag   | `ht-anderson-j`                   |
| Client Name   | `Harborview Logistics`            |

## 2. Issue Description

During the AWS CloudFormation deployment, the `create-stack` command returned the following validation error:

```
An error occurred (ValidationError) when calling the CreateStack operation:
Parameters: [StudentTag] must have values
```

Subsequent commands, including `describe-stacks` and `list-stack-resources`, also failed because the stack had not been created.

## 3. Root Cause

The CloudFormation template requires the following parameter names:

- `ClientName`
- `LatestAmiId`
- `StudentTag`

However, the original AWS CLI command used incorrect parameter keys:

| Incorrect Parameter | Correct Parameter |
| ------------------- | ----------------- |
| `StudentTagKey`     | `StudentTag`      |
| `ClientNameKey`     | `ClientName`      |

CloudFormation requires parameter keys to match the names defined in the template exactly.

The correct student tag value is `ht-anderson-j`.

## 4. Corrected Deployment Procedure

### Step 1: Set Stack and Template Variables

```
STACK=ht-anderson-j-final
TEMPLATE=ht-04-harborview-logistics.yaml
```

### Step 2: Verify Template Parameters

```
aws cloudformation get-template-summary \
  --template-body "file://$TEMPLATE" \
  --region us-east-1 \
  --query '{Parameters:Parameters[].{Key:ParameterKey,Default:DefaultValue},Capabilities:Capabilities}' \
  --output json
```

Verify that the template includes `StudentTag` and `ClientName`.

### Step 3: Create the CloudFormation Stack

```
aws cloudformation create-stack \
  --stack-name "$STACK" \
  --template-body "file://$TEMPLATE" \
  --region us-east-1 \
  --capabilities CAPABILITY_IAM CAPABILITY_NAMED_IAM \
  --parameters \
    ParameterKey=StudentTag,ParameterValue=ht-anderson-j \
    ParameterKey=ClientName,ParameterValue="Harborview Logistics"
```

### Step 4: Wait for Stack Creation

```
aws cloudformation wait stack-create-complete \
  --stack-name "$STACK" \
  --region us-east-1
```

### Step 5: List Completed Stacks

```
aws cloudformation list-stacks \
  --region us-east-1 \
  --stack-status-filter CREATE_COMPLETE \
  --query 'StackSummaries[].{Name:StackName,Status:StackStatus}' \
  --output table
```

### Step 6: Describe the Stack and Save Outputs

```
aws cloudformation describe-stacks \
  --stack-name "$STACK" \
  --region us-east-1 \
  --query 'Stacks[0].{Name:StackName,Status:StackStatus,Outputs:Outputs}' \
  --output json | tee 01-stack-outputs.json
```

### Step 7: List Stack Resources

```
aws cloudformation list-stack-resources \
  --stack-name "$STACK" \
  --region us-east-1 \
  --query 'StackResourceSummaries[].{LogicalId:LogicalResourceId,PhysicalId:PhysicalResourceId,Status:ResourceStatus}' \
  --output table
```

## 5. Verification and Evidence Collection

After successful deployment, verify the following:

- CloudFormation stack `ht-anderson-j-final` exists.
- Stack status displays `CREATE_COMPLETE`.
- Stack description returns the correct stack name and status.
- CloudFormation outputs are captured in `01-stack-outputs.json`.
- Stack resources are listed with their logical IDs, physical IDs, and resource statuses.
- Deployment evidence is saved for the Week 14 assignment.

## 6. Troubleshooting Notes

The original deployment attempts failed because the supplied parameter names did not match the CloudFormation template.

The corrected parameter configuration is:

```
StudentTag = ht-anderson-j
ClientName = Harborview Logistics
```

No stack deletion is necessary because the previous failed validation attempts did not create the requested stack.

**Important:** Do not report deployment success until the corrected commands execute successfully and CloudFormation confirms `CREATE_COMPLETE`.

## 7. Final Support Summary

The CloudFormation deployment issue was caused by incorrect parameter keys in the AWS CLI `create-stack` command.

The template required `StudentTag` and `ClientName`, but the original command supplied `StudentTagKey` and `ClientNameKey`.

Correcting the parameter names and providing the appropriate student tag value resolves the identified parameter validation issue.

The final deployment must be verified through the AWS CloudFormation stack status, stack outputs, and resource listing before submitting the Week 14 technical assignment.

---

**Project:** Week 14 Final Support Desk\
**Student Tag:** `ht-anderson-j`\
**AWS Region:** `us-east-1`\
**Stack:** `ht-anderson-j-final`

**GitHub filename:** `week14-final-support-desk.md`

Copy the entire document into your GitHub repository's new file editor and commit your changes.
