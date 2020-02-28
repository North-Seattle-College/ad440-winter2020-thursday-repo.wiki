# Swagger 
[Swagger API Doc](https://app.swaggerhub.com/apis/UnTamedLaw/keymanagement/4.0)
# Test Linke
[POST/Keybundle](https://api.2edusite.com/feature-sprint2/property/1/keybundle/)
https://api.2edusite.com/feature-sprint2/property/1/keybundle/

# GET Path
* Remember that keyholder id is automatically generated
* keyholder id is a required parameter in order to perform successful GET request

Data types and example JSON below: 

* keyholder_id INT(11)

{
'keyholder_id':'1'
}

# Out
* 200 OK if successful
* 400 Unsuccessful

# How to test in Postman: 
* Enter in Params for database connection
* Update header to Content-Type and application/json
* And set body to raw and enter in json object

