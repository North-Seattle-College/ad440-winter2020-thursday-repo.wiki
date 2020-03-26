# Get Keybundles by Property

## Overview
In order to find the information for a subset of keybundles, we are able to reach this endpoint with a GET request to our RESTful API structure.

To use, this requires knowledge of database and/or our backend

### OpenAPI documentation
[Swagger](https://app.swaggerhub.com/apis/UnTamedLaw/keymanagement/4.0)

***

## Path
### GET /property/{property_id}/keybundle
During development we can reach this at:
- [Dev endpoint for example `{:property_id}`](https://ez9pmaodek.execute-api.us-west-2.amazonaws.com/dev/property/1/keybundle)
- [Feature endpoint - sprint3 - example `{:property_id}`](https://api.2edusite.com/feature-sprint4/property/1/keybundle)


During sprint3 our function lives at:
- [AWS Lambda](https://us-west-2.console.aws.amazon.com/lambda/home?region=us-west-2#/functions/feature-sprint4-api-property_id-keybundle-get?tab=configuration)

***
## Data
### Ingests
#### Required Parameters: 
* in path - :property_id


***    
### Output
#### Status codes:
* 200: information returned
* 400: bad input
* 404: not found
* 500: server error

JSON data for each `keybundle` in array being requested is returned in body:

`property_name, property_type_id, property_address, property_city, property_state, property_zip, property_country`


[example]:


>      [
>        { 
>          "property_id": 1, 
>          "property_name": "first property",
>          "property_type_id": 5,
>          "property_address": "123 First Ave",
>          "property_city": "Seattle",
>          "property_state": "Washington",
>          "property_zip": "98100",
>          "property_country": "USA"
>        }, 
>        { 
>          "property_id": 2, 
>          "property_name": "second property",
>          "property_type_id": 1,
>          "property_address": "123 Fake St",
>          "property_city": "Seattle",
>          "property_state": "Washington",
>          "property_zip": "98999",
>          "property_country": "USA"
>        }
>      ]
