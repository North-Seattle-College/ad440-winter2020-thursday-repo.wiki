# The issue: Deploying Lambdas to the development and production environments via TravisCI
We need a way to automate the deployment of our backend services to the development and production environments when there are changes to the development and master branches.  When a change is made to either the development or master branch in our repo, TravisCI should trigger the deployment of all our API Lambda functions.  The deployment should update the function code.  (As of sprint #4, the script should update the functions.  It should not create the function if it doesn't yet exist in AWS.  That will come at a later sprint.)

## For the API Team

### The importance of naming conventions!

## TravisCI Script


## DeployLambdas Python Script