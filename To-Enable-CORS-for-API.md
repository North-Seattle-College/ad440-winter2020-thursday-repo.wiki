# Overview
This article is about actual implementation of CORS in the project API. For technical notes and front end integration, [read here](https://github.com/North-Seattle-College/ad440-winter2020-thursday-repo/wiki/Cross-Origin-Resource-Sharing-(CORS)).

# Manual experiment with API Gateway
Since the AWS gateway **Enable CORS** button does not work as expected, [tutorial](https://enable-cors.org/server_awsapigateway.html) is followed to test the validity of implementation on CORS.

# Script for Actual Deployment
[Boto 3 script to enable CORS](https://github.com/North-Seattle-College/ad440-winter2020-thursday-repo/blob/feature-sprint3-Yun/Automation/api_gateway/cors_enable_apiGateway.py) is constructed to read in an existing API's resources, methods, and responses for each method. It will add OPTIONS method if the API resources do not have them. Then it will implement all the CORS parameters for each response.

Currently it has 4 methods:

* X-Requested-With <- this is set to wildcard for now, but will be able to limit specific Ajax comes in.
* Access-Control-Allow-Headers <- allowed headers
* Access-Control-Allow-Origin <- restrict the domain request originated from, currently set for all sub domains of project root domain.
* Access-Control-Allow-Methods <- all allowed methods for the resource

Deployment of the CORS are currently manually done.

# To Test:
Use:

`curl -v -X {method} -H "Access-Control-Request-Method: {method}" -H "Origin: {domain name}" {url}`

or POSTMAN

For `OPTIONS` `api.2edusite.com` `https://api.2edusite.com/dev/keybundle`

Expected to get back response headers.

For `GET` `api.2edusite.com` `https://api.2edusite.com/dev/keybundle`

Expected to get back response headers and list of keybundles.

For `OPTIONS` `www-dev.2edusite.com` `https://api.2edusite.com/dev/keybundle`

Expected to get back response headers.

For `OPTIONS` `2edusite.com` `https://api.2edusite.com/dev/keybundle`

Expected to get back response headers.

For `OPTIONS` `2eudsite.com` `https://api.2edusite.com/dev/keybundle`

Expected to get error as Origin is not with in the allowable range.

