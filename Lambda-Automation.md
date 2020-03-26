## Introduction
We have chosen to use Lambda functions for our application "Key Tracker". Lambda functions are considered serverless in that they do not run on designated servers, eliminating the need to maintain specific set of servers to run the functions of the application. For more information on Lambda Functions see [here](https://searchaws.techtarget.com/definition/AWS-Lambda-Amazon-Web-Services-Lambda).

The Lambda Automation service is made up of one script and one zip file, "create-lambda-function.py" and "function.zip". Both scripts are located in the Automation folder of the "ad440-winter2020-thursday-repo". The script uses the boto3 library, the AWS sdk provided for Python. The client for "[lambda](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/lambda.html#Lambda.Client.create_function)" was used to build the script.

## Prerequisites 

1. Sign-up for and have access to necessary resources, i.e. S3, Lambda and IAM (Identity & Access Management)
1. Create an S3 bucket (name: keycheckout)
1. Create a zip file containing basic function code for the Lambda functions (function.zip)
1. Upload zip file to the S3 bucket.

## create-lambda-function.py
This is the main script. Run this script to build a complete set of Lambda functions. The script requires only one command line argument:

* The name of the environment, i.e. dev, prod, or the # of the sprint you are creating the Lambda functions for.

Naming conventions:
* dev|prod-{resource}-{method}
* feature-sprint{#}-{resource}-{method}

Examples of Lambda names created:
* dev-keyholder-get
* prod-property_id-keybundle-get
* feature-sprint5-property-delete

This script use the "AIM Role ARN" for Lambda_Role to construct each Lambda function. The resources and methods to build each Lambda are included in a list in the script. Upon successful completion of each Lambda, the response will output to the console detailed information on the new Lambda function in JSON format.

## function.zip
This zip file contains a file named "index.js" containing basic instructions. It is stored in an S3 bucket named, "keycheckout". Each time a new Lambda function is created, the index.js file is copied to that Lambda function. 