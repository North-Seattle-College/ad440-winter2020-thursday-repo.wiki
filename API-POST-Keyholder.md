### Swagger API documentation
https://app.swaggerhub.com/apis/UnTamedLaw/keymanagement/4.0
### POST /keyholder
 https://api.2edusite.com/feature-sprint2/keyholder
## In:
**json with keyholder info**
example
>        { 
>          "first_name": "abc", 
>          "last_name": "xyz", 
>          "email": "abc@email.com", 
>          "phone": "111222333", 
>          "keyholder_type": "cleaner" 
>        }

## Out:

200: ok

    one record inserted

500: internal server error
     
     database connection issue

400: not found (additional info required)

     for missing values in the json object