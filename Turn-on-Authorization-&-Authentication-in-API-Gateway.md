The project is using Amazon Cognito user pool to control who can access the API in Amazon API Gateway.
There are 3 client roles:Administrator, Employee, Keyholder.
These roles are implemented via Cognito User Pool, Identity Pool and IAM Roles an Permissions. Some of the granular role privileges are implemented inside method Lambda. Api gateway authentication is done by creating an Authorizer that is connected to User Pool.

How it works:
To use an Amazon Cognito user pool with the API, you must first create an authorizer of the COGNITO_USER_POOLS type and then configure an API method to use that authorizer. After the API is deployed, the client must first sign the user in to the user pool, obtain an identity or access token for the user, and then call the API method with one of the tokens, which are set to the request's Authorization header. The API call succeeds only if the required token is supplied and the supplied token is valid, otherwise, the client isn't authorized to make the call because the client did not have credentials that could be authorized.

The identity token is used to authorize API calls based on identity claims of the signed-in user. The access token is used to authorize API calls based on the custom scopes of specified access-protected resources. For more information, see Using Tokens with User Pools and Resource Server and Custom Scopes.


How to implement: (https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-enable-cognito-user-pool.html)
* Use the Amazon Cognito console, CLI/SDK, or API to create a user pool—or use one that's owned by another AWS account.
* Use the API Gateway console, CLI/SDK, or API to create an API Gateway authorizer with the chosen user pool.
* Use the API Gateway console, CLI/SDK, or API to enable the authorizer on selected API methods.

To call any API methods with a user pool enabled, your API clients perform the following tasks:
* Use the Amazon Cognito CLI/SDK, API, web interface or follow the [wiki](https://github.com/North-Seattle-College/ad440-winter2020-thursday-repo/wiki/Configure-Backend-To-Enable-Cognito-for-User-Authentication) to sign a user in to the chosen user pool, and obtain an identity token (id_token parameter) as currently Gateway authorizer is set to authorize request via identity token.
* Use a client-specific framework to call the deployed API Gateway API and supply the appropriate token in the Authorization header.
Header should be as "Authorization: Bearer <access_token>"