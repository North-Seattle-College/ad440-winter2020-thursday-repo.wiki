# Update the API endpoint configuration to the proper endpoint at Deployment
### The issue
Our application has three different unique deployment environments: Production, Development, and Feature (sometimes referred to as staging).  The application will require several calls made to our backend Lambda functions.  However, There are different sets of functions with different API endpoint URLs dependent upon which deployment version of the app is in in use.  Manually switching these endpoints each time we want to deploy the code to the appropriate environment will be time consuming and inevitably lead to error and improperly configured endpoints.  This task is designed to correct for this and make configuring the API endpoint automated and dependent upon which branch we are making changes too.  
## Environment Variables in React
When working with React, environment variables are variables that are available through a global process.env Object. You can use these global variables anywhere throughout your react project by typing in process.env.REACT_APP_NAME_OF_VARIABLE.  This is extremely useful for we can create a variable that will be the base point reference for all of our api calls, and we can set that variable when we deploy our application.  So if we are deploying to development then we can set the endpoint to the appropriate variable and likewise for any other environment we are deploying too.  

We create a simple apiurlbase.js file that will hold our environment variable and export it to anywhere in the code it is needed.  So if our base url endpoint is "https://api.2edusite.com/dev/" Then when you import the db object, all you need to do is add db + "property" to make a call the the property api.  The right hand side of the equation will be the same regardless of the environment we deploy too.  The left hand side will change.

The idea behind this is that instead of having to go in and rewrite all the code each time a call is made to the api, you simply have one source of truth throughout the entire app as to what that endpoint is.  All api calls will be made to the same endpoint.  
## Setting the Environment variables in Travis CI
In order to set the API endpoint for the project to the appropriate url, we will use TravisCI to determine which branch changes have been made to, and then to set the endpoint when those changes have been pushed to Github.  

In our .travis.yml config file we have a job called deploy_s3 which deploys our React App to an s3 bucket.  We will add a line in the before_install: declaration that calls a custom bash script 'build_env.sh'.  This bash script uses the branch that is being run through Travis CI and determines whether the branch is a merge into the development branch, the master branch, or neither.  If the branch in question is the development branch or the master branch, then The script writes a .env file that is put into the UI directory.  Inside the .env file, the appropriate API endpoint url is determined and set for use throughout the application.  If the script is neither the development branch nor the master branch, then the .env file is not created.  In this case, The default base API endpoint is used, which is the development endpoint.  

## Files Affected
There are three files that are used to implement the configuration of the API Endpoint at deploy time.  

- The first file is the **apiurlbase.js** file. This file set's the base url variable which will be used throughout the react application.  It simply says that if REACT_APP_API_ENDPOINT exists, use that endpoint.  If it doesn't use www.api.2edusite.com/dev/.

- The second file is the **build_end.sh** bash script.  This file is used by Travis CI in the deploy s3 bucket job to determine which branch is being built, and to build a .env file for the React Apps usage.  The .env file will determine what the value of REACT_APP_API_ENDPOINT is.

- Lastly the third file is the **.travis.yml.**  We added a line in this file which executes the build_env.sh script in the deploy_s3 job.   

## **UI Team** Using the Environment variable within your React App
The apiurlbase.js file is in the UI/src/ directory
You would import it into your Javascript file and use it like the example below

```
import apiurlbase from "../apiurlbase.js";

var url = apiurlbase + "/property/";
```