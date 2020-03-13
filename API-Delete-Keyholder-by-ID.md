# Swagger 
[Swagger API Doc](https://app.swaggerhub.com/apis/UnTamedLaw/keymanagement/4.0)

# Test Link
[DELETE/Keyholder](https://api.2edusite.com/feature-sprint4/keyholder/3)
https://api.2edusite.com/feature-sprint2/property/1/keybundle/

# Delete Body is in JSON raw format: 
Data types and example JSON below: 
{
'keyholder_id':'1'
}

# Out
200 OK if successful

# How to test in Postman: 
* Copy the test link above and input in Postman
* Enter in Params for database connection
* Update header to Content-Type and application/json
* And set body to raw and enter in json object
* Get ID and Access Token: 
Use this [link](https://auth.2edusite.com/login?client_id=72glcbibfefumdab16h54lff9q&response_type=token&redirect_uri=https://www.example.com) to log into the appropriate client account -- see this [link](https://github.com/North-Seattle-College/ad440-winter2020-thursday-repo/wiki/Client-Roles-and-Permissions) for client roles and permissions. They all use the same password: AD440@testaccount. Copy the id and access token from the url after successful login. 
* Set up auth to oauth 2.0 in Postman and input tokens from prior step.

