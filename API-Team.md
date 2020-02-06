API-Team Wiki
##  #Swagger API documentation
`https://app.swaggerhub.com/apis/towa-hi/keyzapp_api_2/1.0.0`                         

##  #Key Management Database
`https://github.com/North-Seattle-College/ad440-winter2020-thursday-repo/wiki/Key-Management-App-Database`
##  #POST /user	
In: 
* json with keyholder info
* example
 `{`
  `"first_name": "xxx",`
  `"last_name": "xxx",`
  `"email": "xxx",`
  `"phone": 111,`
  `"keyholder_type": "xxx"`
`}`
***    
Out:
* 200: key holder created(ok)
* 500: internal server error
* 400: not found additional info required			

##  #POST /property	
In: 
* json with property info
* example

 `{`
    `“property_id” : “1",`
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



## PUT /keybundle/{keybundle_id}
In: 
* parameter in path - :keybundle_id
* JSON with info:

 `{`
    `“keyholder_id” : 1,`
    `“property_id” : 2,`
    `“keybundle_id” : 3,`
`}`


***    
Out:
* 201: key checked, JSON with info:

 `{`
    `“keyholder_id” : 1,`
    `“property_id” : 2,`
    `“keybundle_id” : 3,`
    `“keybundle_status_id” : “out”,`
    `“keybundle_checkout_date”  : "01/01/01",`
    `“keybundle_due_date” : “01/14/01”`
`}`
* 400: bad input
* 404: not found
* 500: server error

## GET /property/{pid}/key/{keyid}
IN:
* params in path - :pid, :keyid
***
Out:
* 200: key returned
* 400: not found
