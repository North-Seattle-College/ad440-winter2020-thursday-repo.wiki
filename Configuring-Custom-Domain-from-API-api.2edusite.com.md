## Introduction
When you deploy an API, API Gateway creates a default host name for the API. This default API host name is of the {restapi-id}.execute-api.{region}.amazonaws.com format. With the default host name, you can access the API's root resource with the URL of https://{restapi-id}.execute-api.{region}.amazonaws.com/{stage}/ . 

The custom domain name of api.2edusite.com for this API will allow the user to connect to the resource using the URL of https://api.2edusite.com . Currently, the base path has been left blank which means no additional mapping is allowed.
## Prerequisites
1. Sign-up for and have access to necessary resources, i.e. API Gateway
1. API domain name api.2edusite.com
1. ARN for the regional certificate 
## configure_custom_api_domain.py
