# The issue: Deploying Lambdas to the development and production environments via TravisCI
We need a way to automate the deployment of our backend services to the development and production environments when there are changes to the development and master branches.  When a change is made to either the development or master branch in our repo, TravisCI should trigger the deployment of all our API Lambda functions.  The deployment should update the function code.  (As of sprint #4, the script should update the functions.  It should not create the function if it doesn't yet exist in AWS.  That will come at a later sprint.)

## For the API Team

### The importance of naming conventions!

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
There are 

####1. Locate all the lambdas and create a list to deploy

**for each lambda we will need to do the following**
####2. run npm install in the directory of the lambda function.
####3. Make a zip file from an array of Bytes of the contents in the lambda directory
####4. Deploy the lambda function.