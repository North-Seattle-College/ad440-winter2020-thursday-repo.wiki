# Checkout Keybundle

## Overview
In order to checkout a keybundle for a particular property, we are able to reach this endpoint with a PUT request to our RESTful API structure.

To use, this requires knowledge of database and/or 

### OpenAPI documentation
[Swagger](https://app.swaggerhub.com/apis/UnTamedLaw/keymanagement/4.0)

***

## Path
### PUT /keybundle/{keybundle_id}
During development we can reach this at:

_Deprecated_
_- [Dev endpoint for example `{:keybundle}`](https://ez9pmaodek.execute-api.us-west-2.amazonaws.com/dev/keybundle/1)_
_- [Feature endpoint - sprint2 - example `{:keybundle}`](https://api.2edusite.com/feature-sprint2/keybundle/102)_
- [Feature endpoint - sprint5 - example `{:keybundle}`](https://api.2edusite.com/feature-sprint5/keybundle/101)


During sprint2 our function lives at:
- [AWS Lambda](https://us-west-2.console.aws.amazon.com/lambda/home?region=us-west-2#/functions/feature-sprint2-deya?tab=configuration)

During sprint5 our function lives at:
- [AWS Lambda](https://us-west-2.console.aws.amazon.com/lambda/home?region=us-west-2#/functions/feature-sprint5-api-keybundle_id-put?tab=configuration)

***
## Data
### Ingests
#### Required Parameters: 
* in path - :keybundle_id
* in body - JSON with the values for `keyholder_id`, `keybundle_status_id`, and `keybundle_id` to be updated as well as properly formatted dates
NOTE: If no checkout date entered, function will take today's date as `keybundle_checkout_date`. 
If no due date is entered, it will add 14 days to checkout date as `keybundle_due_date`.

[example]:

>        { 
>          "keyholder_id": 1, 
>          "keybundle_status_id": 2, 
>          "keybundle_id": 101,
>          "keybundle_checkout_date": "2020-02-01 23:40:01",
>          "keybundle_due_date": "2020-02-13 23:40:01"
>        }



***    
### Output
#### Status codes:
* 200: key checked in/out
* 400: bad input
* 404: not found
* 500: server error

JSON data being updated with request in body

[example]:


>        { 
>          "keybundle_id": 111,
>          "keybundle_status_id": 2,
>          "property_id": 2,
>          "keyholder_id": 1,
>          "keybundle_checkout_date": "2020-02-01 23:40:01",
>          "keybundle_due_date": "2020-02-13 23:40:01"
>        }

The dates are in SQL Datetime format.