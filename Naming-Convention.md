This is the naming convention for the project.
This applies to API team and DevOps team.
Please name your branch and file accordingly.

#Swagger for API
Please put all of your Swagger in the same yaml file. 

#Stages (Branches)
There are 3 stages:
* prod
* dev

This branch is used for the development of UI/client_app team(https://ez9pmaodek.execute-api.us-west-2.amazonaws.com/dev)

* Feature

API team should each of their own Feature branch for each sprint. The branch should be named feature-sprint{number}-{developerName}.
Currently, API developer should manually update the code of their lambda to aws under the lambda function of same naming convention for Sprint1 (i.e. feature-sprint1-sojung).Please do not change anything else.
To update code for your lambda, remember to scroll up and click **Save** after you done.
To test the your API, you should use the Feature stage (https://ez9pmaodek.execute-api.us-west-2.amazonaws.com/feature) with your API path.
For each developer, you should all have your own package.json to upload to your Lambda if needed. (For now, at least)

#Data Base
There are 2 databases (except first sprint):
*dev-cluster & dev-db
There would be a separate db cluster (feature-sprint1-cluster-anu) and db (feature-sprint1-db-anu) just for Anu to develop schema, please contact Matt for more info.
All feature and dev branches will run with Dev-DB

#API-Gateway
There is only 1 API Gateway:
* prod-api-gateway
This is the only gateway we will need. Currently is all setup manually for all the APIs that are in development as Sprint 1. If you have questions, please contact Yun.
