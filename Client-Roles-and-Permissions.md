# Overview 
There are 3 client roles:

* Administrator 

* Employee

* Keyholder

These roles are implemented via Cognito User Pool, Identity Pool and IAM Roles an Permissions. Some of the granular role privileges are implemented inside method Lambda.

# List of Roles and Their Privileges

## Administrator
- add property
- delete property
- modify property
- lookup property
- add keyholder
- delete keyholder
- modify keyholder
- lookup keyholder
- add key
- delete key
- modify key
- lookup key

## Employee
- lookup property
- lookup keyholder
- lookup key
- checkin keys
- checkout keys

## Keyholder
- lookup mykeys

# Implementation In IAM Roles and Policies

There are 3 roles implemented corresponding to the demands:

**Administrator** - **Cognito_Keyzapp_Administrator**

**Employee** - **Cognito_Keyzapp_Employee**

**Keyholder** - **Cognito_Keyzapp_Keyholder**

For **Cognito_Keyzapp_Employee** and **Cognito_Keyzapp_Keyholder** has assign custom policy **API_Employee_Access** and **API_Kyeholder_Access** which limits the employee access to only GET and PUT methods of the API, and keyholder only to GET methods of the API.

# Implementation of IAM Roles in Cognito
## User Pools
3 new users `admin, employee, keyholder` are created in the Cognito User Pool. 3 new (users) groups `Administrator, Employee, Keyholder` are created with precedence 1, 3, 5. Users are assigned into corresponding groups, if a user is in multiple group the role associated with the lowest precedence group will be applied.

* Administrator is associated with role Cognito_Keyzapp_Admin
* Employee is associated with role Cognito_Keyzapp_Employee
* Keyholder is associated with role Cognito_Keyzapp_Keyholder

## Identity Pool
**Authentication providers** is set to the Cognito User Pool, **Authenticated role selection** is set to Choose r`ole from token`, **Role resolution** is set to `DENY`.

## Output
In addition to the id token, the call back contain an additional access token, which contain the user role info.
