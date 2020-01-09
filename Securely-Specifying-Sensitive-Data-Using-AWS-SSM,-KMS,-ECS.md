# How to securely pass your credentials, such as database password, API Keys, into ECS containers?

GOAL - 
Storing credentials in AWS SSM Parameter Store, then retrieves and inject in ECS Tasks.

## What we need

1. Create IAM Role with SSM policies (access to SSM, KMS)
2. Get SSM Parameters ARN
3. Create ECS task definition
4. Specify parameter ARN in the environment section of Task definition
5. Run task

 
Refs:
1) https://docs.aws.amazon.com/AmazonECS/latest/developerguide/specifying-sensitive-data.html#secrets-create-parameter

