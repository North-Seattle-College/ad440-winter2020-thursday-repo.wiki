API is handled via node app.

Endpoint:
https://api.2edusite.com/dev/keyholder/{id}
keyholder_id is required part of the path

Create node app on command line:
npm init

Specify entry point:
entry point: index.js

Install express
npm install express --save

To connect to database you also need to install a node module for handling mysql.
npm install mysql

Next package all files together into a zip file. Log into AWS and go to lamda functions. Create lamda (or ask DevOps team to create one for you). Function code area has a drop down that allows to edit code inline or upload a .zip file. Don't forget to save, there is no upload button, just hit save.

Next add environment variables. From your DevOps you need:

`RDS_HOST,`

`RDS_PORT,`

`RDS_DATABASE,`

`RDS_USERNAME,`

`RDS_PASSWORD.`

Add the code for index.js. Reference module for connecting to database, reference environment variables and add query in an export handler. In current case the API Gateway handles response codes (handed to DevOps team as [swagger.yaml](https://app.swaggerhub.com/apis/UnTamedLaw/keymanagement/4.0)) and CORS headers keeping the API slim and minimal.

PUT request performs a query:
UPDATE keyholder SET first_name =? , last_name =? , email =? , phone =? , keyholder_type_id =? WHERE keyholder_id = keyholder_id

keyholder_id is passed as part of the path and the data to be updated needs to be passed in the body of the request as json:
 
{

"first_name": "Bob",

"last_name": "Smith",

"email": "bob@smith.com",

"phone": "123",

"keyholder_type_id": 2
 
}

Expected result is:
"Rows matched: 1  Changed: 1  Warnings: 0"


[PUT/keyholder/{id} index.js code](https://github.com/North-Seattle-College/ad440-winter2020-thursday-repo/blob/feature-sprint3-anu-keyholder_id-put/API/keyholder/PUT/index.js)