# Overview
Cross Origin Resource Sharing (CORS) allows client to bypass the [same-origin policy (SOP)](https://en.wikipedia.org/wiki/Same-origin_policy) of multiple origin to pass scripts regardless the origin.
Preflight CORS utilize an OPTIONS method which is used solely for returning request with header that contain information of allowable origin (required) and format, method, etc..
The preflight CORS process is basically a process of sending origin of visit and server response back the matching allowable origin before doing the actual request from the same origin.
CORS supports HTTP methods including GET. It allows error handling with HTTP style status and response body.

# Preflight CORS example (a front end perspective)
`=> OPTIONS https://api.2exxsite.com/property`

`- HEADERS -`

`Origin: https://2exxsite.com`

`Access-Control-Request-Method: POST`

`<= HTTP/1.1 204 No Content`

`- RESPONSE HEADERS-`

`Access-Control-Allow-Methods: GET, POST, OPTIONS`

`Access-Control-Allow-Origin: https://2exxsite.com`

`=> POST https://api.2exxsite.com/property`

`- HEADERS -`

`Origin: https://2exxsite.com`

`Access-Control-Request-Method: POST`

`Content-Type: application/json; `

`<= HTTP/1.1 200 OK`

`- RESPONSE HEADERS -`

`Access-Control-Allow-Origin: https:// 2exxsite.com`

`Content-Type: application/json`

`Content-Length:`


`- RESPONSE BODY -`

`{'xx':'xxx', 'yy':'yyy'}`

# Enabling CORS on API Gateway
AWS API Gateway simple button in gateway console is only capable of enable CORS support for 200 status code, and no JQuery header support.
In order to setup correct preflight CORS for all methods and all HTTP status codes.

## Manual Method
* Add OPTIONS method to each resource
* Set **Intergration Type** to mock
* For each method of a resource
* Add all response method codes that should be supported
* For each response code, set **Response Headers** to
    * X-Requested-With
    * Access-Control-Allow-Headers
    * Access-Control-Allow-Origin
    * Access-Control-Allow-Methods
* In **Integration Response**, select response code, then **Header Mappings**
* Insert default values for headers
    * X-Requested-With:'*'
    * Access-Control-Allow-Headers:'{all allowed headers}' 
    * Access-Control-Allow-Origin:'*'
    * Access-Control-Allow-Methods: {all allowed methods of the resource}' 
* Repeat for all methods and all resources, including OPTIONS
* Deploy the API to stage

## Script Method
boto3, use API Gateway(V1) code.

* client:
`client = boto3.client('apigateway')`
* put Method Response Headers
`client.put_method_response(`

    `restApiId = 'string',`

    `resourceId = 'string',`

    `httpMethod = 'string,`

    `statusCode = 'string'`

`)`

* put Integration Response Headers
`client.put_integration_response(`

    `restApiId = 'string',`

    `resourceId = 'string',`

    `httpMethod = 'string,`

    `statusCode = 'string',`

    `selectionPattern = 'string',`

    `responseParameters = dict`

`)`

** for more than one status code, selectionPattern is also required.
* delete existing Integration Response Headers
`client.delete_integration_response(`

    `restApiId = 'string',`

    `resourceId =  'string',`

    `httpMethod = 'string',`

    `statsCode = 'string'`

`)`

# Use of Wild Card In CORS
Only '\*' is allowed wild card, other regex like '\*.exxsite.com' is not supported.
To enable wild card for a domain, just put it as `https://exxsite.com` which will accept all subdomains with the same base root.