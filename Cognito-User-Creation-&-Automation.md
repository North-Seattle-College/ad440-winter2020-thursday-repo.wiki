## Introduction

The ability to create users and assign them to groups with different roles is needed for access to the database. This page describes the process to automate the creation of a user and assigning that group to a role.

## Prerequisites

1.  Sign-up for and have access to necessary resources, e.g. Cognito.
1.  A set of existing Groups with assigned roles.

## create_cognito_user.py

This is the main scripts. Run this script to create users and assign them to Groups. Running this script without any arguments will not produce any output or take any action. To do so, one or more of the following optional commands must be used.

### Mutually Exclusive Commands:

_These three commands are mutually exclusive:_

-n, --new; Enter this flag on the command line followed by the user name to create a new user. The user is also required to enter a valid email. A randomly created temporary password will be sent to email entered.

-u, --user; Enter this command followed by the name of an existing user to add or remove the user from a group. The group name to remove or must also be entered.

-d, --delete; Enter this command followed by the user name to delete 

_These two commands are mutually exclusive:_

-g, --group; Enter this command followed by the name of the group to add. Use with new user(--new) and existing user(--user).

-r, --remove; Enter this command followed by the name of the group to remove. Use with the existing user (--user) command.
### Additional Commands

-e, email; Enter this command followed by a valid email when creating a new user (--new). If the email is invalid the script will request a valid email.

-l, list; Enter this command to get a list of all groups available to the user pool.

-p, pool; Enter this command followed by a valid User Pool ID. If this command is not used the User Pool ID for Keyzapp is used by default.
### Basic Command Line Inputs

1. Create user and assign a group: ./create_cognito_user.py -n jbrown -e jb@fakemail.com -g Employee
1. Remove existing user from a group: ./create_cognito_user.py -u tthumb -r Keyholder 
1. Delete user: ./create_cognito_user.py -d jbrown

## list_user_groups.py

This script is called by the create_cognito_user.py script. It finds all groups in the 'User Pool' and creates a Python dictionary containing the name of each group (key of the dict) and the precedence of that group (value of the dict). The main script uses this dictionary to assign the user to the correct group.

## Test Considerations

1. Create user -n with email -e with/without assigning a group -g :: expected: user created with/without group assignment, email sent to address provided.
1. Attempt to create user that already exists :: expected: error "User account already exists."
1. Create and delete users in the same command :: expected: error as these commands are mutually exclusive, "argument -d/--delete: not allowed with argument -n/--new."
1. Create user with capitol letters :: expected: user is created with all lowercase
1. Create user -n with/without invalid format email -e :: expected: user is requested to enter a valid email, "Invalid email address format" is produced if 'q' to quit is pressed instead.
1. Update user -u by adding group -g :: expected: user is added to group
1. Update user -u by removing group -r :: expected: user is removed from group
1. Update user -u without adding -g/ removing -r group :: expected: message "No action taken, add -g {groupname} or -r {groupname} at command line."
1. View list -l :: expected: list of all groups and their precedencies are displayed.
1. Create user -n by adding invalid -g with valid email -e :: expected: error message and list of valid groups are produced.
1. Delete user -d with valid User Pool ID -p :: expected: confirmation message is sent. If 'y' or 'yes' then user deleted, otherwise not.
1. Create user with invalid User Pool ID -p :: expected: error "User pool {user-pool-id} does not exist." or error for incorrect format.
1. Delete user -d that doesn't exist :: expected: error "User does not exist."


