# Overview
AWS Cognito is the authentication management service on AWS.

Using Cognito, user's can sign in directly with a user name and password, third party login is also supported by Cognito.

Cognito consist **user pool** and **identity pool**:
    * user sign in through a user pool on client, tokens is sent to client after successful authentication
    * tokens exchanged for AWS credentials via client
    * client use credentials to access AWS services
![AWS Cognito work-flow](https://docs.aws.amazon.com/cognito/latest/developerguide/images/scenario-cup-cib2.png)

# User Pool

## Create User Pool
This create an user directory and allows sign-in, sign-up on the client.

* On Console, choose **Manage User pools**
* Choose **Create a user pool** on top-right
* Name the user pool and choose **Review defaults**
* On top-left, in **Attributes**, choose **Email address or phone number** and **Allow email addresses**, then choose **Next step**
* On top-left, choose **Review**, then **Create pool**

## Add an App to Enable the Hosted Web ui
This adds a client to use the user pool.
* On Console, from **Manage User Pools**/**General settings**/**App clients**, choose **Add an app client**
* Name your app, clear the option **Generate client secret**, choose **Create app client**
* Note the **App client ID**
* Choose **Return to pool details**
* **Configure the app**

    1. In **App client setting**, select **Cognito User Pool** as the **Enabled Identity Providers**

    2. Give a callback URL for Cognito authorization server to call after users are authenticated. For a web app, the URL should be SSL secured. A logout page can also be assigned.

    3. Select **Authorization code grant** to return an authorization code in exchange of tokens. For mobile, it is recommended to couple this with Proof Key for Code Exchange ([PKCE](https://tools.ietf.org/html/rfc7636)).

       Under **Allowed OAuth Flow** select **Implicit grant** to have user pool JSON web tokens(JWT) return to client from Cognito.

       Both **Authorization code grant** and **Implicit grant** can be enabled at the same time, and use as needed. Select the check boxes for all of the **Allowed OAuth scopes**.

    4. **Save changes**

* **Configure a user pool domain**

    1. On the **Domain name** page, choose **Use your own domain**

    2. auth.{projectroot} is used, and *.{projectroot} cert is used for certification

    3. use the cloud front url, and construct an A type alias with auth.{projectroot} in R53

    3. **Save changes**

Sign-in page can be viewed with following URL,`response_type=code` for the authorization code grant.

`{domainName}/login?client_id={clientId}&response_type=token&scope=email+openid&redirect_uri={callback url}`

response_type=token reflex you want the id token as response.
JWT can be found after `#idtoken=` parameter in the response. 

## Customizing the Built-in Sign-in and Sign-up Webpages
[See reference here for official doc.](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-app-ui-customization.html)

# Identity Pools

## Create Federated Identities
This allows you to create unique identities and assign permissions for users. With an identity pool, a temporary credential with pre-defined permissions to directly access other AWS services or access API.

* On Cognito console, **Manage Identity Pools**/**Create new identity pool**
* Name the pool
* **Enable access to unauthenticated identities** from **Unauthenticated identities** (Sprint 3)
* configure [**Authentication providers**](https://weekly.elfitz.com/2019/01/28/how-to-protect-an-api-via-cognito-federated-identities-and-test-it-in-paw-postman/)
* **Create Pool**
* Choose **Allow** to create 2 default roles associated with your identity pool - one for authenticated, one for unauthenticated. These default roles provide your identity pool access to Amazon Cognito Sync.

## Install the AWS SDK
[Set up SDK for JS (node)](http://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/setting-up.html)
[Role-Based Access Control (RBAC) and React Apps](https://auth0.com/blog/role-based-access-control-rbac-and-react-apps/)

## Getting Credentials
Cognito identity pool allows user user pool identity tokens to exchange (authenticated) credentials through AWS Security Token Service (AWS STS) 

### JavaScript
Use `AWS.CognitoIdentityCredentials` to authenticate users. [See details at JS section](https://docs.aws.amazon.com/cognito/latest/developerguide/getting-credentials.html)

To retrieve a Cognito Identity:

`var identityId = AWS.config.credentials.identityId;`

# API Gateway Integration
Currently the gateway authorization and role base access control is not implemented due to insufficient development of the client and api. But the following has been tested and verified working.

## Setup Authorizers

## Manual Method
In left side tab of API Gateway **Authorizer** - **Create New Authorizer** type in name for authorizer, choose **Cognito** as **Type**, choose **Cognito User Pool**, **Token Source** is the key for authorizer that client uses in the request headers.

### Script Method
See script method section of the Method Request Integration below.

## Method Request Integration
### Manual Method
In each of the method of the API, go to **Method Request** - **Settings** - **Authorization** choose the **Cognito user pool Authorizer** that you want to use (by name)

Left the OAuth Scopes as empty.

### Script Method
`authorizer_enable_apiGateway_cognito.py` is setup for both creating a new authorizer and attach the authorizer of all methods of the gateway. The default authorizer name is `prod-api-authorizer`, for each gateway authorizer name must be unique, so if the gateway already has an authorizer of the default name, either name your new authorizer something else, or delete the old one.

# API(Lambda) Integration
## Over View
Some of the RBAC cannot be implemented by API Gateway Integration and user pool associated IAM roles, but require the corresponding API lambda function implementing the RBAC based on the IAM role passed. Since user can join multiple groups and hence have many IAM roles associated with it. The role for RBAC lambda functions should look for is the `cognito:preferred_role`  in the request authentication code.

## Passing Role to Lambdas
The current request mapping should pass the `cognito:preferred_role` to the lambda as part of standard request. But this is NOT verified with the API team due to lag development. If the mapping does not work, it should be augmented to include `{

    "context" : {

        "cognito:preferred_role" : "$context.authorizer.claims.cognito:preferred_role"

    }

}`

