### Swagger API documentation
https://app.swaggerhub.com/apis/UnTamedLaw/keymanagement/4.0
### POST /property
 [https://api.2edusite.com/feature-sprint5/property/{property_id}](https://api.2edusite.com/feature-sprint5/property/2)

##  #PUT /property/{property_id}	
In: 
* existing property with property_id must be in path
* json with property data


Updating to property requires 7 field values with specific data types. 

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
* 200 status returned: updated property record
* 400 status returned: Bad Request !
* 404 status returned: Not Found ! (property_id not found)
* 500 status returned: Server Error !
****
## Test Request using Postman
* In a new tab, Select PUT and copy and paste https://api.2edusite.com/feature-sprint5/property/{property_id} into the url bar.
* Click Body then click RAW, in the orange text to the right, select JSON.
* Write the test code (like example above) in the text box. 
* Click send!
* If property was updated the response shows updated property. If there was an error, the response will display an error message. 

