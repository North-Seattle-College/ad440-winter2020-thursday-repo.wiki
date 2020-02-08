# Checkout Keybundle

## Overview
In order to checkout a keybundle for a particular property, we are able to reach this endpoint with a PUT request to our RESTful API structure.

***

## Path
### PUT /keybundle/{keybundle_id}

***

### Ingests
#### Parameters: 
* in path - :keybundle_id
* in body - JSON with the values for `keyholder_id`, `property_id`, and `keybundle_id` to be updated

[example]:

>        { 
>          "keyholder_id": 1, 
>          "property_id": 2, 
>          "keybundle_id": 3, 
>        }



***    
### Output
#### Status codes:
* 201: key checked in/out
* 400: bad input
* 404: not found
* 500: server error

JSON data being updated with request

[example]:


>        { 
>          "keyholder_id": 1, 
>          "property_id": 2, 
>          "keybundle_id": 3,
>          "keybundle_status_id": 1,
>          "keybundle_checkout_date": "01/01/2014",
>          "keybundle_due_date": "01/14/2014"
>        }
