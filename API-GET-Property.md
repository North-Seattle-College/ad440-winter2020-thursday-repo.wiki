API is handled via node app.

Endpoint:
* Permanent
https://api.2edusite.com/dev/property


*Sprint5 
Results can be limited and skipped using:

https://api.2edusite.com/feature-sprint5/property?limit={number}&skip=(number)
After this sprint this functionality will be extended to the permanent link

Create node app on command line:
npm init

Specify entry point:
entry point: index.js


To connect to database you also need to install a node module for handling mysql. 
npm install serverless-mysql

Next package all files together into a zip file. Log into AWS and go to lamda functions. Create lamda (or ask DevOps team to create one for you). Function code area has a drop down that allows to edit code inline or upload a .zip file. Don't forget to save, there is no upload button, just hit save.

Next add environment variables. From your DevOps you need:

`RDS_HOSTNAME,`

`RDS_PORT,`

`RDS_DATABASE,`

`RDS_USERNAME,`

`RDS_PASSWORD.`

Add the code for index.js. Reference module for connecting to database, reference environment variables and add query in an export handler. In current case the API Gateway handles response codes (handed to DevOps team as [swagger.yaml](https://app.swaggerhub.com/apis/UnTamedLaw/keymanagement/4.0)) and CORS headers keeping the API slim and minimal.

GET request performs a query:
SELECT * FROM property JOIN propertytype ON property.property_type_id=propertytype.property_type_id;



Expected result is array of property objects:

 {

 "property_id": 3,

 "property_name": "third property",

 "property_type_id": 1,

 "property_address": "2 Third Ave",

 "property_city": "Auburn",

 "property_state": "Washington",

 "property_zip": "98110",

 "property_country": "USA",

 "property_type": "Residential-SFH"

 }

[GET /property index.js code](https://github.com/North-Seattle-College/ad440-winter2020-thursday-repo/blob/development/API/property/GET/GetAllProperties/index.js)