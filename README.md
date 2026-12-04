# Week 14 Final Support Desk – CloudFormation Deployment

## 1. Project Information

| Item | Details |
|---|---|
| AWS Region | `us-east-1` |
| Stack Name | `ht-anderson-j-final` |
| Template File | `ht-04-harborview-logistics.yaml` |
| Student Tag | `ht-anderson-j` |
| Client Name | `Harborview Logistics` |

## 2. Issue Description

During the AWS CloudFormation deployment, the `create-stack` command returned the following validation error:

```text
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
|---|---|
| `StudentTagKey` | `StudentTag` |
