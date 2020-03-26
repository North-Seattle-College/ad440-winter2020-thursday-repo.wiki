### Swagger API documentation
https://app.swaggerhub.com/apis/UnTamedLaw/keymanagement/4.0
### POST /property
* Permanent
 [https://api.2edusite.com/dev/property](https://api.2edusite.com/dev/property/)
* Sprint 5
 [https://api.2edusite.com/feature-sprint5/property/](https://api.2edusite.com/feature-sprint5/property/)
##  #POST /property	
In: 
* json with property info
* property_id is auto-incremented and shouldn't be included. 
* Make sure that the field values are the correct length and match the specific data type. 

Posting to property requires 7 field values with specific data types. 

* property_name : VARCHAR(100)
* property_type_id : INT(11)
* property_address : VARCHAR(250)
* property_city : VARCHAR(100)
* property_state : VARCHAR(50)
* property_zip : CHAR(5)
* property_country : CHAR(3)

* example

 `{`
    `“property_name” : “main st”,`
    `“property_type” : 1,`
    `“property_address” : “999 Main ST”,`
    `“property_city”  : “Seattle”,`
    `“property_state” : “WA”,`
    `“property_zip” : “98105",`
    `“property_country” : “USA”`
`}`

***    
Out:
* 201: property created(ok)
* 400: missing required information or invalid datatype	
* 500: Internal Server Error	
****
## Test Request using Postman
* In a new tab, Select POST and copy and paste https://api.2edusite.com/feature-sprint2/property into the url bar.
* Click Body then click RAW, in the orange text to the right, select JSON.
* Write the test code in the text box. 
* Click Send!
* You able to see if it successfully posted by revisiting the link. 

