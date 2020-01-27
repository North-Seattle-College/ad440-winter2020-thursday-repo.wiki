The Key Tracker app utilizes [Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html), a fully managed relational database engine that's compatible with MySQL and PostgreSQL.  Important information regarding the use of Amazon Aurora can be found [here](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html).

The database automation is comprised of two scripts in the Automation directory of the ad440-winter2020-thursday-repo: createCluster.py and createDBinstance.py.

Both scripts import the boto3 library (the AWS sdk for python).  

The [boto3](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/rds.html) client uses the 'RDS' (relational database service) of AWS.  Important and useful documentation regarding boto3 can be found [here](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/rds.html).

### **createCluster.py**
In order to create an Aurora Database with AWS, you must first create an Aurora Cluster.  This script enables that creation.  The createCluster.py script takes four command line arguments in order for it to run successfully:
1. MasterUsername
2. MasterUserPassword
3. SecurityGroupId
4. Name of the GitHub branch

The script will check to see if the name of the GitHub branch follows appropriate naming conventions.  If the GitHub branch name does not follow naming conventions, the user will be presented with an error and the script will fail.

Upon successful completion of the script a JSON object will be returned and printed to the console describing the newly created Database Cluster.  

### **createDBInstance.py**
This script creates the instance that will host and run the database itself.  This script takes one command line argument, the name of the GitHub branch that will trigger the automation.  If the GitHub branch name does not follow naming conventions, the user will be presented with an error and the script will fail.  

The instance type db.t2.medium was chosen because of the small capacity requirements of our project and also because it supports IAM authentication.  It is worth noting that we originally went with the instance type db.t3.small, but this instance type does not support IAM authentication. 

Upon successful completion of the script a JSON object will be returned and printed to the console describing the newly created Database Instance.  

In both scripts the Github branch name taken as an argument is used to construct the name of the Cluster and the DB instance in order to ensure proper naming conventions.  