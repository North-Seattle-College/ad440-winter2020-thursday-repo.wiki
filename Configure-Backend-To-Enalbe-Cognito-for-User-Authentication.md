# Overview
This is for sprint3 Cognito user pool implementation only. For detail tech discussions and identity pool related topics, see [here](https://github.com/North-Seattle-College/ad440-winter2020-thursday-repo/wiki/AWS-Cognito).

# Implementation
A new user pool is created using the AWS official documentation and [this guide](https://weekly.elfitz.com/2019/01/28/how-to-protect-an-api-via-cognito-federated-identities-and-test-it-in-paw-postman/).

The setup follows the guide and chosen the no client app secret route, and use email as the sole username to log in.

## OAuth2.0 setting
Both **Authorization code grant** and **Implicit grant** are chosen as OAuth flows. 
OAuth scope is email and openid.

## Domain and URLs
We use auth.{rootdomain} as the **domain name**, and auth.{rootdomain}/logout and auth.{rootdomain}/callback for **logout** and **callback** respectively.

This generates a url for hosted login page in the following format:

`{domain name}/login?client_id={client id}&response_type=token&redirect_uri={callback}`

_For testing purpose, https://www.example.com is added to callback urls._

## Client Id
The client id for the project is can be found under **Cognito/ User Pools console/App integration/App client settings/ID**.

# To Test
* For testing purpose, go to **Cognito/ User Pools console/App integration/App client settings** find client ID.
Construct the hosted login page url in following format:

`https://auth.{root domain}/login?client_id={client id}&response_type=token&redirect_uri=www.example.com`

* Sign up with a functional email address, this will prompt Cognito send a verification link to the email address you provided.

* Click the link and verify your email account

* Sign in with your email and password

* You should see a page start with _Example Domain This domain is for use in illustrative examples..._

* Note in the address bar the `https://www.example.com/#id_token=` followed by a string value (your token) which is used later for authorization purpose in next sprint.

* Under **Cognito/ User Pools console/General settings/Users and groups** you should see a new user, click on user name, you will be able to see the email and other info provided during sign up. (You may have to refresh your web page to see the new user)
