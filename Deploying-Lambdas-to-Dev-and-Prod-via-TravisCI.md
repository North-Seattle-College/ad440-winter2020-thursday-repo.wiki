# The issue: Deploying Lambdas to the development and production environments via TravisCI
We need a way to automate the deployment of our backend services to the development and production environments when there are changes to the development and master branches.  When a change is made to either the development or master branch in our repo, TravisCI should trigger the deployment of all our API Lambda functions.  The deployment should update the function code.  (As of sprint #4, the script should update the functions.  It should not create the function if it doesn't yet exist in AWS.  That will come at a later sprint.)

## For the API Team
You will not need to deploy your own lambda functions to the development and production environments.  The TravisCI configuration and accompanying scripts will do all of that for you.  You simply need to write your code and follow naming conventions.

### The importance of naming conventions!
**It is extremely important to follow naming conventions!**
The script to deploy our projects Lambda functions is dependent upon our naming conventions and directory structure conventions.  if you don't follow the conventions, it's likely the build will fail or your lambda function will not be deployed resulting in an incomplete application.

## TravisCI Script
There are four important pieces that we will not to add to our travis script in order to deploy all of our lambdas.  
1. Create a job that will deploy the Lambdas.  We will call this job deploy_dev_prod_lambdas.  Under the Jobs section of our travis.yml, we should create a new job.  It ought to look something like this:
```
jobs:
  include:
  - name: deploy_dev_prod_lambdas
```
2. Tell TravisCI only to deploy the lambdas if the changes are on the development or master branch.  We can do this through an if clause in our travisCI deploy_dev_prod_lambdas job like such:
`if: branch IN (master, development)`
3. We will need to install a few libraries in TravisCI's environment in order to run our python script.  We need to install boto3, and pynpm.  You must add the --user tag when you tell travis to install these libraries.  The installation commands will look like this:
```
before_install:
  - pip install boto3 --user
  - pip install pynpm --user
```
4.  Deploying all of our lambdas requires more complicated commands than simple travis commands, so we will need to direct TravisCI to our deployLambdas.py Python script which will deploy all the Lambdas.  we do this like such:
`script: ./Automation/TravisScripts/deployLambdas.py`

The complete TravisCI code necessary to deploy all of our lambdas will look like this.
```
jobs:
  include:
  - name: deploy_dev_prod_lambdas
    if: branch IN (master, development)
    before_install:
      - pip install boto3 --user
      - pip install pynpm --user
    script: ./Automation/TravisScripts/deployLambdas.py
```

## DeployLambdas Python Script
There are four key steps that we will need to follow in order to deploy our lambdas to AWS. 
**The last three steps will be repeated for each lambda function**

1. Locate all the lambdas and create a list to deploy:
- To do this we will walk the whole API directory structure looking for sub directories that contain and index.js file.  If there is an index.js file we know we have reached an individual lambda function.  We will add that directory's path to our list of lambdas to deploy.
- Once we have our list of directories with lambdas to deploy, we will generate the names of our lambdas from the directory path.  For instance, if the directory looks like ./API/keyholder/id/get, then the name of the lambda function will prod-keyholder_id-get for the production environment.  
**for each lambda we will need to do the following**
2. run npm install in the directory of the lambda function:
We will need to install all the libraries that enable our lambda function to operate properly. 
3. Make a zip file from an array of Bytes of the contents in the lambda directory:
Simply zipping the file with python and uploading to AWS is not enough, it must be byte encoded.  We will create a byte encoded zip file of all the contents in a particular lambdas directory.
4. Deploy the lambda function:
Lastly we will use boto3 to connect with AWS and deploy our lambda function.  First we will update the function.  As of Sprint4 that is all we will do.  Though eventually we will want to try to update the function, if it doesn't exist yet, then we will want to create it.  

**_Note on Sprint 5 Lambda Deployment_**
Changes to the development branch will be deployed to the production environment.