This is the naming convention for the project.
This applies to API team and DevOps team.
Please name your branch and file accordingly.

#Swagger for API
Please put all of your Swagger in the same yaml file. 

#Stages (Branches)
There are 3 stages:
## prod
## dev
(This branch is used for the development of UI/client_app team(https://api.2edusite.com/dev))

## feature

API team should each of their own Feature branch for each sprint. The branch should be named `feature-sprint{number}-{developerName}-{resourceName}-{method}` all lower case. {resourceName} is identified by the resource name your method is currently under, except for keybundle, since there is 2 of them, the `property/{property_id}/keybundle `should be identified as` property_id-keybundle`.

e.g. If Deya is working on delete property on sprint 4, her repo should be named as `feature-sprint4-deya-property_id-delete`

**It is very important that you are following the naming convention**

Anything that does **NOT** follow the convention, will **NOT** be updated, till you fix it.


# Data Base
There are 2 databases (except first sprint):
* dev-cluster & dev-db
There would be a separate db cluster (feature-sprint1-cluster-anu) and db (feature-sprint1-db-anu) just for Anu to develop schema, please contact Matt for more info.
All feature and dev branches will run with Dev-DB

# API-Gateway
There is only 1 API Gateway:
* prod-api-gateway
This is the only gateway we will need. Currently is all setup manually for all the APIs that are in development as Sprint 1. If you have questions, please contact Yun.
