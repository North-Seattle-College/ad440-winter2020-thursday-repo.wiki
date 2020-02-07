### Swagger API documentation
https://app.swaggerhub.com/apis/UnTamedLaw/keymanagement/4.0
### POST /user
 [https://ez9pmaodek.execute-api.us-west-2.amazonaws.com/Feature/user](https://ez9pmaodek.execute-api.us-west-2.amazonaws.com/Feature/user)
## In:
**json with keyholder info**
example
>        { 
>          "first_name": "xxx", 
>          "last_name": "xxx", 
>          "email": "xxx", 
>          "phone": 111, 
>          "keyholder_type": "xxx" 
>        }

## Out:

200: key holder created(ok)

     for the right json object

500: internal server error

     for wrong data types in json

400: not found (additional info required)

     for missing parameters in the json object