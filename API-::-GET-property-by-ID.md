# Get Property by ID

## Overview
In order to find the information for a particular property, we are able to reach this endpoint with a GET request to our RESTful API structure.

To use, this requires knowledge of database and/or our backend

### OpenAPI documentation
[Swagger](https://app.swaggerhub.com/apis/UnTamedLaw/keymanagement/4.0)

***

## Path
### GET /property/{property_id}
During development we can reach this at:
- [Dev endpoint for example `{:property_id}`](https://ez9pmaodek.execute-api.us-west-2.amazonaws.com/dev/property/5)
- [Feature endpoint - sprint3 - example `{:property_id}`](https://api.2edusite.com/feature-sprint2/property/5)


During sprint3 our function lives at:
- [AWS Lambda](https://us-west-2.console.aws.amazon.com/lambda/home?region=us-west-2#/functions/feature-sprint3-deya?tab=configuration)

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

JSON data for the `property` being requested by its ID is returned in body:

`property_name, property_type_id, property_address, property_city, property_state, property_zip, property_country`


[example]:


>        { 
>          "property_id": 1, 
>          "property_name": "first property",
>          "property_type_id": 5,
>          "property_address": "123 First Ave",
>          "property_city": "Seattle",
>          "property_state": "Washington",
>          "property_zip": "98100",
>          "property_country": "USA"
>        }
