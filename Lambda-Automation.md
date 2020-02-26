## Introduction
We have chosen to use Lambda functions for our application "Key Tracker". Lambda functions are considered serverless in that they do not run on designated servers, eliminating the need to maintain specific set of servers to run the functions of the application. For more information on Lambda Functions see [here](https://searchaws.techtarget.com/definition/AWS-Lambda-Amazon-Web-Services-Lambda).

The Lambda Automation service is made up of two scripts and one zip file, "create-lambda-function.py", "create-iam-role.py" and "function.zip". Both scripts are located in the Automation folder of the "ad440-winter2020-thursday-repo". Both scripts use the boto3 library, the AWS sdk provided for Python. The clients for "[iam](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/iam.html#IAM.Client.create_role)" and "[lambda](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/lambda.html#Lambda.Client.create_function)" were used to build these scripts.

## Prerequisites 

1. Sign-up for and have access to necessary resources, i.e. S3, Lambda and IAM (Identity & Access Management)
1. Create an S3 bucket (name: keycheckout)
1. Create a zip file containing basic function code for the Lambda functions (function.zip)
1. Upload zip file to the S3 bucket.

## create-lambda-function.py
This is the main scripts. Run this script to build a new Lambda function. The script requires only one command line argument:

* The name of the Lambda function you are creating, e.g. feature-sprint{number}-api-{resourceName}-{method}

This script calls the create-iam-role.py first to obtain an "AIM Role ARN" and then uses this return value to construct a new Lambda function. Upon successful completion of the script, the response will output to the console detailed information on the new Lambda function in JSON format.

## create-iam-role.py
This is a helper script. It will not produce any output if run directly from the command prompt. The primary method of this script takes the Lambda function name provided by the client, creates an IAM role name, creates the role, and then returns the ARN of that role to be used to build the Lambda function. 

Upon successful completion of the script, the response will output to the console detailed information on the new IAM role in JSON format.

## function.zip
This zip file contains a file named "index.js" containing basic instructions. It is stored in an S3 bucket named, "keycheckout". Each time a new Lambda function is created, the index.js file is copied to that Lambda function. 