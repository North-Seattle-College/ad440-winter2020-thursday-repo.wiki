# **Objective**
  Add a new user to the key control user database.    

# **Input**
Keyholder Type table

# **Output**
User table

# **File**
components/AddUser.js

# **JSON**
*  https://github.com/North-Seattle-College/ad440-winter2020-thursday-repo/wiki/API-POST-user

*     { 
*       "first_name": "xxx", 
*       "last_name": "xxx", 
*       "email": "xxx", 
*       "phone": 111, 
*       "keyholder_type": "xxx" 
*     }

# **Output Return Codes:**
*    200: key holder created (Successful)
*    500: internal server error - for incorrect data types in JSON
*    400: not found (additional info required)  - for missing parameters in the JSON


# **Related Issues**
Issue Number    Description
-------------------------------------------------------------------------------------
* 02              Create Add a User page
* 15              Test Add a User page
* 32              Test API Add USER
* 69              T2: POST User connected to the DB
* 82              Add User connected to API
* 92              Create UI Flows
