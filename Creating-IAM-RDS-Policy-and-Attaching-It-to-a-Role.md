## Introduction
A general policy is needed to connect all of the API Lambda Functions to the Aurora DB. The following scripts listed here will create a new IAM policy to connect to the database and attach it to a role used by all Lambda Functions.
## Prerequisites
1. Sign-up for and have access to necessary resources, i.e. Lambda and IAM (Identity & Access Management)
2. An active Aurora Database Instance
3. A database user with read/write access
4. An IAM role named Lambda_Role attached to each Lambda Function
## attach_policy_role.py
This is the main scripts. Run this script to create and attach and IAM rds policy to the Lambda_Role role. Running the script without a command line argument will call the make_rds_policy() method from the create_rds_policy.py script to create the **lambda-rds-policy** and attach it to the Lambda-Role to provide database access to each Lambda Function.
### The script has one optional command line argument:
* -a, --arn; enter the ARN of a currently existing policy to attach it to the Lambda_Role. No policy is created if this option is used.
## create_rds_policy.py
This is a helper script. The script's make_rds_policy() method will create a new policy named lambda-rds-policy and return the policy ARN to the calling script. The policy connects each Lambda Function to the database using the database user "lambda-func" with read/write access.
## Lambda_Role
This pre-existing role is attached to each Lambda Function. The lambda-rds-policy is attached to this role to provide Aurora Database access.
