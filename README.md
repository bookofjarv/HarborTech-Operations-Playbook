Week 14 Final Support Desk: CloudFormation Deployment
Overview
This support note documents the CloudFormation deployment issue
encountered while creating the Harborview Logistics environment in AWS.
AWS Region: us-east-1
Stack name: ht-anderson-j-final
Template file: ht-04-harborview-logistics.yaml
Student tag: ht-anderson-j
Client name: Harborview Logistics
Issue
The CloudFormation create-stack command returned this validation
error:
An error occurred (ValidationError) when calling the CreateStack operation:
Parameters: [StudentTag] must have values
​
The stack was not created. Subsequent describe-stacks and
list-stack-resources commands therefore returned an error stating that
ht-anderson-j-final did not exist.
Root Cause
The template summary showed that the template defines these parameter
names:
ClientName
LatestAmiId
StudentTag
However, the original deployment command supplied StudentTagKey and
ClientNameKey. CloudFormation parameter keys must match the parameter
names declared in the template exactly.
The required student tag value is ht-anderson-j.
Corrected Deployment Procedure
Run the following commands from the directory containing the template
file.
1. Set the stack and template variables
STACK=ht-anderson-j-final
TEMPLATE=ht-04-harborview-logistics.yaml
​
2. Confirm the template parameters
aws cloudformation get-template-summary \
  --template-body "file://$TEMPLATE" \
  --region us-east-1 \
  --query '{Parameters:Parameters[].{Key:ParameterKey,Default:DefaultValue},Capabilities:Capabilities}' \
  --output json
​
Confirm that the parameter names include ClientName and StudentTag.
3. Create the stack with the correct parameter keys
aws cloudformation create-stack \
  --stack-name "$STACK" \
  --template-body "file://$TEMPLATE" \
  --region us-east-1 \
  --capabilities CAPABILITY_IAM CAPABILITY_NAMED_IAM \
  --parameters \
    ParameterKey=StudentTag,ParameterValue=ht-anderson-j \
    ParameterKey=ClientName,ParameterValue="Harborview Logistics"
​
4. Wait for stack creation to complete
Run this only after create-stack has been accepted successfully:
aws cloudformation wait stack-create-complete \
  --stack-name "$STACK" \
  --region us-east-1
​
5. List completed stacks
aws cloudformation list-stacks \
  --region us-east-1 \
  --stack-status-filter CREATE_COMPLETE \
  --query 'StackSummaries[].{Name:StackName,Status:StackStatus}' \
  --output table
​
6. Describe the stack and save its outputs
aws cloudformation describe-stacks \
  --stack-name "$STACK" \
  --region us-east-1 \
  --query 'Stacks[0].{Name:StackName,Status:StackStatus,Outputs:Outputs}' \
  --output json | tee 01-stack-outputs.json
​
7. List the stack resources
aws cloudformation list-stack-resources \
  --stack-name "$STACK" \
  --region us-east-1 \
  --query 'StackResourceSummaries[].{LogicalId:LogicalResourceId,PhysicalId:PhysicalResourceId,Status:ResourceStatus}' \
  --output table
​
Parameter Correction Reference
Incorrect parameter key   Correct parameter key
StudentTagKey           StudentTagClientNameKey           ClientName
Use the student tag value ht-anderson-j, not anderson-j.
Verification and Evidence
A successful deployment should result in:
The stack ht-anderson-j-final appearing in the stack list with
status CREATE_COMPLETE.
describe-stacks returning the stack name, status, and any template
outputs.
list-stack-resources returning the stack's logical resource IDs,
physical resource IDs, and resource statuses.
The output file 01-stack-outputs.json being created in the current
working directory.
Important: The earlier attempts shown in the troubleshooting
transcript failed validation. They do not establish that the stack was
created. Do not treat the deployment as successful until the corrected
commands complete and the stack status is verified.
Support Summary
The deployment failure was caused by a mismatch between the
CloudFormation template's declared parameter names and the parameter
keys supplied in the CLI command. Correcting the keys to StudentTag
and ClientName, and supplying ht-anderson-j as the student tag
value, addresses the validation error. The stack must then be created
and verified before collecting final deployment evidence.
