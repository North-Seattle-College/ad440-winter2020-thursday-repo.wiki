The database automation is comprised of two scripts in the Automation directory of the ad440-winter2020-thursday-repo: createCluster.py and createDBinstance.py.

Both scripts import the boto3 library (the AWS sdk for python).  

### **createCluster.py**
In order to create an Aurora Database with AWS, you must first create an Aurora Cluster.  This script enables that creation.  The createCluster.py script takes four command line arguments in order for it to run successfully:
1. MasterUsername
2. MasterUserPassword
3. SecurityGroupId
4. Name of the github branch

The script will check to see if the name of the github branch follows appropriate naming conventions.  If github branch name does not follow naming conventions, the user will be presented with an error and the script will fail.
