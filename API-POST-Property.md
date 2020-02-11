### Swagger API documentation
https://app.swaggerhub.com/apis/UnTamedLaw/keymanagement/4.0
### POST /property
 [https://ez9pmaodek.execute-api.us-west-2.amazonaws.com/feature/property](https://ez9pmaodek.execute-api.us-west-2.amazonaws.com/feature/property)

##  #POST /property	
In: 
* json with property info
* example

 `{`
    `“property_name” : “main st”,`
    `“property_type” : “1",`
    `“property_address” : “999 Main ST”,`
    `“property_city”  : “Seattle”,`
    `“property_state” : “WA”,`
    `“property_zip” : “98105",`
    `“property_country” : “USA”`
`}`

***    
Out:
* 200: property created(ok)
* 400: missing required information or invalid datatype	
* 500: Internal Server Error		

