## Introduction

Different user types are need for access to the database. The users 'keyholder', 'employee' and 'admin' will be the user types for this application. Each of these three users will be assigned to different groups with access to specific set of roles. This page describes the process to automate the creation of the users and assigning of the roles.

## Prerequisites

1.  Sign-up for and have access to necessary resources, e.g. Cognito.
1.  A set of existing Groups with assigned roles.

## create_cognito_user.py

This is the main scripts. Run this script to create users and assign them to Groups. Running this script without any arguments will not produce any output or take any action. To do so, one or more of the following optional commands must be used.

### Mutually Exclusive Commands:

-c, --create; Enter this flag on the command line to create the 'admin', 'employee', and 'keyholder' users. User will be asked to input a single password to replace the temporary password created for each Cognito user created.

-u, --user USER; Enter this command followed by the name of the user to create the cognito user. User will be required to input email and password for new cognito user.

### Additional Commands

-a, --add; Enter this flag on the command line to add the user/users to their expected groups, this flag must be run with the -c or -u command or no action will be taken.

-d, --delete DELETE; Enter this command followed by the name of the user to delete the user.

### Basic Command Line Inputs

1. Bulk create users and assign groups: ./create_cognito_user.py -c -a
1. Create single user without assigning a group: ./create_cognito_user.py -u admin2
1. Delete user: ./create_cognito_user.py -d admin2

## set_user_attributes.py

This script is called by the create_cognito_user.py script. This script updates the Email Verified value to True. This activates the user to access the database.

## list_user_groups.py

This script is called by the create_cognito_user.py script. It finds all groups in the 'User Pool' and creates a Python dictionary containing the name of each group (key of the dict) and the precedence of that group (value of the dict). The main script uses this dictionary to assign the users to the correct groups.

This pre-existing role is attached to each Lambda Function. The lambda-rds-policy is attached to this role to provide Aurora Database access.

## Test Considerations

1. Create users with and without assigning groups :: expected: users are created with and without group assignments
1. Attempt to create user that already exists :: expected: error as user already exists
1. Create and delete users in the same command :: expected: user added, user deleted
1. Create user with capitol letters :: expected: user is created with all lowercase
1. Input email with invalid format :: expected: error is produced
1. Input password with invalid format :: expected: error is produced
