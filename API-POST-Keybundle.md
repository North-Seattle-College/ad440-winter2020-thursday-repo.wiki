# Swagger 
[Swagger API Doc](https://app.swaggerhub.com/apis/UnTamedLaw/keymanagement/4.0)
# Test Linke
[POST/Keybundle](https://api.2edusite.com/feature-sprint2/property/1/keybundle/)
https://api.2edusite.com/feature-sprint2/property/1/keybundle/

# Post Body is in JSON raw format: 
** keybundle id is not automatically generated and must be included in the post body
Data types and example JSON below: 

* keybundle_id INT(11)
* keybundle_status_id INT(11)
* property_id (INT 11)
* keyholder_id (INT 11)

{
'keybundle_id':'5', 
'keybundle_status': '1', 
'property_id': '1',
'keyholder_id':'1'
}

# Out
200 OK if successful

# How to test in Postman: 
* Enter in Params for database connection
* Update header to Content-Type and application/json
* And set body to raw and enter in json object

