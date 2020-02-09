**Objective**
  Add a new user to the key control database.  


**Input**

**Output**

**JSON**
   { 
     "first_name": "xxx", 
     "last_name": "xxx", 
     "email": "xxx", 
     "phone": 111, 
     "keyholder_type": "xxx" 
   }

Output Return Codes:
   200: key holder created (Successful)
   500: internal server error - for incorrect data types in JSON
   400: not found (additional info required)  - for missing parameters in the JSON


**Related Issues**
#    Description
-------------------------------------------------------------------------------------
92   Create UI Flows
