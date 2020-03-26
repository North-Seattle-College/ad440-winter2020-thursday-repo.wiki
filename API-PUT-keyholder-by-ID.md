# Swagger 
[Swagger API Doc](https://app.swaggerhub.com/apis/UnTamedLaw/keymanagement/4.0)

# Test Link
PUT/Keyholder: https://api.2edusite.com/feature-sprint4/keyholder/{keyholder_id}


# In (url)
The keyholder_id you wish to update should be included in the url path as seen in the test link above. Example: https://api.2edusite.com/feature-sprint5/keyholder/7 (where "7" is the id of the keyholder you want to update)

# In (body) Put Body is in JSON raw format: 
Data types and example JSON below: 

* keyholder_id INT(11)
* first_name VARCHAR(100)
* last_name VARCHAR(100)
* email VARCHAR(100)
* phone VARCHAR(14)
* keyholder_type_id INT(11)

{
	"keyholder_id": 12,
	"first_name": "Bob",
	"last_name": "Smith",
	"email": "test@test.com",
	"phone": "394-203-3432",
	"keyholder_type_id": 2
}

# Out
200 OK if successful
404 Not Found if keyholder is not found

# How to test in Postman: 
* Copy the test link above and input in Postman
* Enter in Params for database connection