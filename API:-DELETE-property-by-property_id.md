# Delete Property by ID
## Overview
This function will delete a property from the database by the property_id in the path.

API is handled via node app.

Endpoint: https://api.2edusite.com/dev/property

Create node app on command line: npm init

Specify entry point: entry point: index.js

Install express npm install express --save

To connect to database you also need to install a node module for handling serverless-mysql: npm install serverless-mysql

Next package all files together into a zip file. Log into AWS and go to lamda functions. Create lamda (or ask DevOps team to create one for you). Function code area has a drop down that allows to edit code inline or upload a .zip file. Don't forget to save, there is no upload button, just hit save.

Next add environment variables. From your DevOps you need:

RDS_HOSTNAME,

RDS_PORT,

RDS_DATABASE,

RDS_USERNAME,

RDS_PASSWORD.

Add the code for index.js. Reference module for connecting to database, reference environment variables and add query in an export handler. In current case the API Gateway handles response codes and CORS headers keeping the API slim and minimal.


### OpenAPI documentation
[Swagger](https://app.swaggerhub.com/apis/UnTamedLaw/keymanagement/4.0)

***

## Path
### DELETE /property/{property_id}
Please don't actually run this unless you want to delete something.

***
## Data
### Ingests
#### Required Parameters: 
* in path - :property_id


***    
### Output
#### Status codes:
* 200: property_id id={property_id} deleted!
* 400: invalid property_id
* 404: There is no property with this id!

