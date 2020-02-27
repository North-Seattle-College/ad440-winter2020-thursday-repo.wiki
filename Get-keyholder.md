### Swagger API documentation
https://app.swaggerhub.com/apis/UnTamedLaw/keymanagement/4.0
### GET/keyholde
https://api.2edusite.com/feature-sprint3/keyholder
return: all keyholders ordered by keyholder_id from db
## In:
limit= number of keyholder object to display
skip = count of keyholder object to skip from top 
example: https://api.2edusite.com/feature-sprint3/keyholder?limit=20&skip=0   ...return the first set of 20 keyholder object
         https://api.2edusite.com/feature-sprint3/keyholder?limit=20&skip=20  ...return the second set of 20 keyholder object
         https://api.2edusite.com/feature-sprint3/keyholder?limit=20&skip=40  ...return the third set of 20 keyholder object
## Out:

200: ok

    Keyholder object returned

500: internal server error
     
     database connection issue

