API is handled via node app.

Endpoint:
https://api.2edusite.com/feature-sprint2/property

Create node app on command line:
npm init

Specify entry point:
entry point: index.js

Install express
npm install express --save

To connect to database you also need to install a node module for handling mysql. Node module mysql gives a connection error with our setup in AWS, serverless-mysql handles authorization slightly differently without errors:
npm install serverless-mysql

Next package all files together into a zip file. Log into AWS and go to lamda functions. Create lamda (or ask DevOps team to create one for you). Function code area has a drop down that allows to edit code inline or upload a .zip file. Don't forget to save, there is no upload button, just hit save.

Next add environment variables. From your DevOps you need:
`RDS_HOSTNAME,`
`RDS_PORT,`
`RDS_DATABASE,`
`RDS_USERNAME,`
`RDS_PASSWORD.`

Add the code for index.js. Reference module for connecting to database, reference environment variables and add query in an export handler. In current case the API Gateway handles response codes (handed to DevOps team as [swagger.yaml](https://app.swaggerhub.com/apis/UnTamedLaw/keymanagement/4.0)) and CORS headers keeping the API slim and minimal.

Expected result is array of property objects:

`{`
`property_id: 1,`
`property_name: "first property",`
`property_type_id: 5,`
`property_address: "123 First Ave",`
`property_city: "Seattle",`
`property_state: "Washington",`
`property_zip: "98100", `
`property_country "USA"`
`}`

[GET /property index.js code](https://github.com/North-Seattle-College/ad440-winter2020-thursday-repo/blob/development/API/property/GET/GetAllProperties/index.js)