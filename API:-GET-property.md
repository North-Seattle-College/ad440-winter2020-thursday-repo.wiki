API is handled via node app.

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
RDS_HOSTNAME,
RDS_PORT,
RDS_DATABASE,
RDS_USERNAME,
RDS_PASSWORD.

Add the code for index.js. Reference module for connecting to database, reference environment variables and add query in an export handler. In current case the API Gateway handles response codes (handed to DevOps team as [swagger.yaml](https://app.swaggerhub.com/apis/UnTamedLaw/keymanagement/4.0)) and CORS headers keeping the API slim and minimal.

const mysql = require('serverless-mysql')({
  config: {
    host     : process.env.RDS_HOSTNAME,
    port     : process.env.RDS_PORT,
    database : process.env.RDS_DATABASE,
    user     : process.env.RDS_USERNAME,
    password : process.env.RDS_PASSWORD
  }
});

exports.handler = async (event, context) => {
  let results = await mysql.query('SELECT * FROM property')
  await mysql.end();
  return results;
}

[GET /property](https://github.com/North-Seattle-College/ad440-winter2020-thursday-repo/blob/feature-sprint2-anu/API/property/getAllProperties.js)