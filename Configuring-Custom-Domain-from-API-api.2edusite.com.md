## Introduction
When you deploy an API, API Gateway creates a default host name for the API. This default API host name is of the {restapi-id}.execute-api.{region}.amazonaws.com format. With the default host name, you can access the API's root resource with the URL of https://{restapi-id}.execute-api.{region}.amazonaws.com/{stage}/ . 

The custom domain name of api.2edusite.com for this API will allow the user to connect to the resource using the URL of https://api.2edusite.com . Currently, the base path has been left blank which means no additional mapping is allowed.
## Prerequisites
1. Sign-up for and have access to necessary resources, i.e. API Gateway
1. API domain name api.2edusite.com
1. ARN for the regional certificate 
1. Region for deployment, i.e. us-west-2
## configure_custom_api_domain.py
This is a stand-alone script. Running this script will create a custom domain name for the API and set-up the base path. There are no arguments used with this script. To run this script enter ./configure_custom_api_domain.py from the Automation directory of the main repository. Upon successful completion of the script, the response will output to the console detailed information in Python dictionary(dict) format.

_Running this script a second time will produce the following errors unless the custom domain name is deleted first:_

An error occurred (BadRequestException) when calling the CreateDomainName operation: The domain name you provided already exists.

An error occurred (ConflictException) when calling the CreateBasePathMapping operation: Only one base path mapping is allowed if the base path is empty.

