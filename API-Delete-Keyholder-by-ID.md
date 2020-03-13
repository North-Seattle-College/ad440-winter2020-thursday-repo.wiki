# Swagger 
[Swagger API Doc](https://app.swaggerhub.com/apis/UnTamedLaw/keymanagement/4.0)
# Test Linke
[POST/Keybundle](https://api.2edusite.com/feature-sprint2/property/1/keybundle/)
https://api.2edusite.com/feature-sprint2/property/1/keybundle/

# Post Body is in JSON raw format: 
** keybundle id is not automatically generated and must be included in the post body
Data types and example JSON below: 

{
'keyholder_id':'1'
}

# Out
200 OK if successful

# How to test in Postman: 
* Enter in Params for database connection
* Update header to Content-Type and application/json
* And set body to raw and enter in json object
* Get ID and Access Token per the process outlined in the wiki linked here: 

